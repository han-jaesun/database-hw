# Chapter 07 확장 실습 답안

> **과제:** 실전 프로젝트 1 — 온라인 강의 수강신청 DB 완성하기

---

## 제출 전 주의

이 파일과 캡처 화면에는 실제 비밀번호, 전체 DB 접속 URL, API Key, 개인정보를 기록하지 않았습니다.

```text
GitHub 계정 또는 별칭: han-jaesun
과제 작성일: 2026-12-20
사용한 AI 도구: Claude
```

---

# 1. 시작 환경 확인

```sql
SELECT current_database();
SELECT current_user;
SELECT current_schema();
SHOW search_path;
SHOW transaction_read_only;
```

| 확인 항목 | 실제 결과 | 의미 |
| --- | --- | --- |
| `current_database()` | ai_database_book | 실습용 DB에 정확히 연결되어 있다. |
| `current_user` | hanjaesun | 내 실습 계정으로 접속했다. |
| `current_schema()` | public | 스키마 이름을 생략하면 public을 먼저 찾는다. 그래서 프로젝트 SQL은 `course_project.테이블`처럼 스키마를 명시한다. |
| `search_path` | "$user", public | 테이블 이름을 찾는 순서다. |
| `transaction_read_only` | off | 읽기 전용이 아니므로 CREATE/INSERT/UPDATE가 가능하다. |

- [x] 현재 DB가 `ai_database_book`이다.
- [x] 쓰기 가능한 연결인지 확인했다.
- [x] 실행할 SQL 범위를 확인했다. (`course_project` 스키마만 만들고 바꾼다)
- [x] Auto-commit 상태를 확인했다. (DBeaver 툴바 Auto-commit 켜짐)

### 프로젝트 SQL을 실행하기 전에 시작 상태를 확인해야 하는 이유

```text
다른 DB나 읽기 전용 연결에서 실행하면 SQL이 실패하거나, 엉뚱한 곳에 테이블이 만들어진다.
또 이미 course_project 스키마가 있는 상태에서 01을 실행하면 "이미 존재합니다"로 중단된다.
어디에서, 어떤 상태로 시작하는지 먼저 확인해야 결과가 예상과 다를 때 원인을 찾을 수 있다.
```

---

# 2. 프로젝트 범위와 요구사항 읽기

## 2-1. 포함 범위

```text
1. 학생과 강사 기본 정보(이름, 이메일)를 저장한다.
2. 강사 한 명이 맡는 강의와 그 강의의 현재 가격을 저장한다.
3. 어떤 학생이 어떤 강의를 언제 신청했는지 신청 한 건 단위로 기록한다.
4. 신청 상태(신청/수강중/완료/취소)와 신청할 때 기록한 금액을 남긴다.
```

## 2-2. 제외 범위

```text
1. 실제 결제 승인·실패·환불 처리는 하지 않는다.
2. 강의 정원, 대기열은 다루지 않는다.
3. 상태가 언제 어떻게 바뀌었는지의 전체 이력은 남기지 않는다. (현재 상태만 저장)
4. 진도·수료증·강의 콘텐츠, 쿠폰·할인은 다루지 않는다.
```

### 범위를 명확하게 정해야 하는 이유

```text
범위가 없으면 "결제도 넣자, 정원도 넣자"처럼 기능이 끝없이 늘어나 완성할 수 없다.
또 제외한 기능은 테이블이나 제약조건을 만들 필요가 없다는 기준이 생긴다.
무엇을 만들지와 함께 무엇을 만들지 않을지 정해야 검증 범위도 정해진다.
```

## 2-3. 요구사항 / 프로젝트 결정 / 미확정 질문 구분

| ID | 종류 | 내용 요약 | DB 구조/규칙에 미치는 영향 |
| --- | --- | --- | --- |
| P07-R01 | 요구사항 | 학생 정보(이름, 이메일, 가입일)를 저장한다. | `students` 테이블, name/email NOT NULL, 빈 문자열 금지 CHECK |
| P07-R05 | 요구사항 | 학생이 강의를 신청한 사건을 한 건씩 기록한다. | `enrollments` 테이블, student_id·course_id FK |
| P07-R07 | 요구사항 | 같은 테이블 안에서 이메일은 중복될 수 없다. | `uq_course_students_email`, `uq_course_instructors_email` |
| P07-D02 | 프로젝트 결정 | 할인 기능이 없으므로 신규 신청 시 `courses.price`를 `recorded_amount`에 복사한다. | 03 파일의 1005 INSERT가 price를 조회해 복사, recorded_amount ≥ 0 CHECK |
| P07-D03 | 프로젝트 결정 | 진행 중(신청·수강중) 신청은 같은 학생·강의에 중복될 수 없다. 취소·완료 후 재신청은 허용한다. | 부분 고유 인덱스 `uq_course_enrollments_active` (WHERE status IN ('신청','수강중')) |
| P07-Q01 | 미확정 질문 | 학생과 강사 사이에서도 이메일을 전역으로 고유하게 할 것인가? | 아직 정책이 없으므로 테이블 간 제약은 만들지 않음 |

### 미확정 질문을 바로 제약조건으로 만들면 안 되는 이유

```text
제약조건은 DB가 데이터를 거부하는 강한 규칙이다.
정책이 확정되지 않았는데 규칙을 넣으면, 나중에 "강사가 학생으로도 수강할 수 있다"로 결정됐을 때
정상 데이터가 들어가지 못한다. 그럴듯해 보여도 근거(요구사항/결정)가 생긴 뒤에 제약으로 만든다.
```

---

# 3. 네 테이블의 한 행 의미와 관계

## 3-1. 한 행 의미

```text
course_project.students 한 행 = 학생 한 명

course_project.instructors 한 행 = 강사 한 명

course_project.courses 한 행 = 개설된 강의 한 개 (담당 강사 1명, 현재 가격 포함)

course_project.enrollments 한 행 = 특정 학생이 특정 강의를 신청한 사건 한 건
```

## 3-2. 키와 중요 규칙

| 테이블 | PK | FK | 중요 규칙 |
| --- | --- | --- | --- |
| students | id | 없음 | name·email NOT NULL, email UNIQUE, 빈 문자열 금지 CHECK |
| instructors | id | 없음 | name·email·specialty NOT NULL, email UNIQUE |
| courses | id | instructor_id → instructors.id (ON DELETE RESTRICT) | level은 basic/intermediate/advanced, price ≥ 0, description은 NULL 허용 |
| enrollments | id | student_id → students.id, course_id → courses.id (ON DELETE RESTRICT) | status는 신청/수강중/완료/취소, recorded_amount ≥ 0, 진행 중 중복 신청 금지(부분 고유 인덱스) |

## 3-3. 관계를 양방향 문장으로 작성

```text
instructors ↔ courses:
한 강사는 0개 이상의 강의를 담당할 수 있다. / 한 강의는 정확히 한 강사를 참조한다.

students ↔ enrollments:
한 학생은 0개 이상의 신청을 가질 수 있다. / 한 신청은 정확히 한 학생을 참조한다.

courses ↔ enrollments:
한 강의는 0개 이상의 신청을 가질 수 있다. / 한 신청은 정확히 한 강의를 참조한다.
```

### 학생과 강의의 N:M 관계가 `enrollments`를 통해 어떻게 바뀌는지 설명

```text
학생 한 명은 여러 강의를, 강의 하나는 여러 학생을 가질 수 있어서 학생-강의는 N:M이다.
이것을 테이블 하나로 직접 연결할 수 없으므로 가운데에 enrollments를 둔다.
students 1 ── N enrollments N ── 1 courses
즉 N:M 하나가 1:N 관계 두 개로 바뀌고, "누가 무엇을 신청했나"는 enrollments 한 행이 된다.
```

### `enrollments`가 단순 연결 테이블이 아니라 사건 테이블이라고 볼 수 있는 이유

```text
학생 ID와 강의 ID만 있는 것이 아니라 신청 일시(enrolled_at), 상태(status), 신청 당시 금액(recorded_amount)을 가진다.
이 값들은 학생의 정보도, 강의의 정보도 아니고 "그 신청 한 번"에 속한 사실이다.
콘서트 예매 내역이 관객 정보나 공연 정보가 아니라 "예매 한 건"의 기록인 것과 같다.
```

---

# 4. `recorded_amount`의 의미 이해

```text
courses.price = 지금 이 강의의 기준 가격 (나중에 바뀔 수 있음)

enrollments.recorded_amount = 그 신청이 만들어질 때 신청 행에 적어 둔 금액
```

### 두 값이 처음에는 같아도 같은 의미가 아닌 이유

```text
할인이 없어서 신청할 때 price를 그대로 복사하므로 처음엔 값이 같다.
하지만 다음 달 강의 가격이 올라도, 이미 신청한 사람의 기록 금액은 그대로여야 한다.
price는 "현재 가격표", recorded_amount는 "신청할 때 적어 둔 영수증 금액"이라 시간이 지나면 달라질 수 있다.
```

### `recorded_amount`를 실제 결제 성공액이나 회계 매출로 해석하면 안 되는 이유

```text
이 프로젝트는 결제 승인·실패·환불을 다루지 않는다(제외 범위).
취소된 신청(1004)도 recorded_amount 150000이 그대로 남아 있다.
따라서 이 값을 더한 590000은 "신청 기록 금액 합계"일 뿐, 실제로 들어온 돈이나 매출이 아니다.
```

---

# 5. STEP 01 — 스키마와 테이블 생성

실행 파일:

```text
code/chapter07/01_course_project_schema.sql
```

## 5-1. 실행 전 예상

```text
course_project 스키마 존재 여부: 없음 (reset 후 실행)
예상 테이블 수: 4
예상 데이터 행 수: 0
예상되는 명명 제약조건 수: 15
예상되는 NOT NULL 열 수: 20
부분 고유 인덱스 존재 여부: 있음 (uq_course_enrollments_active)
```

## 5-2. 실행 결과

```text
실제 테이블 수: 4
실제 명명 제약조건 수: 15
실제 NOT NULL 열 수: 20
부분 고유 인덱스: uq_course_enrollments_active 존재
네 테이블의 실제 행 수: 0 / 0 / 0 / 0
통과 메시지: Chapter 07 course project schema creation passed
```

### 예상과 실제 비교

```text
예상과 실제가 모두 일치했다. 구조만 만들고 데이터는 아직 0행이다.
처음에는 스키마가 이미 있는 상태에서 실행해 중단된 적이 있어,
reset_course_project.sql로 비운 뒤 01을 다시 실행했다.
```

### 증거 화면

![STEP 01 스키마 생성 검증](./step05_schema.png)

---

# 6. STEP 02 — Seed 데이터 입력

실행 파일:

```text
code/chapter07/02_course_project_seed.sql
```

## 6-1. 실행 전 예상

```text
students: 3
instructors: 2
courses: 3
enrollments: 4
recorded_amount 합계: 470000
학생 101 신청 건수: 2
강의 301 신청 건수: 2
강사 201 담당 강의 수: 2
활성 중복 신청: 0
```

## 6-2. 실제 결과

```text
students: 3
instructors: 2
courses: 3
enrollments: 4
recorded_amount 합계: 470000
학생 101 신청 건수: 2
강의 301 신청 건수: 2
강사 201 담당 강의 수: 2
활성 중복 신청: 0
1001 상태: 수강중
1004 상태: 신청
1005 존재 여부: 없음 (03에서 추가될 예정)
통과 메시지: Chapter 07 course project seed passed
```

### Seed 데이터를 단순 예제가 아니라 검증 데이터라고 볼 수 있는 이유

```text
값이 의도적으로 설계되어 있다. 학생 101은 2건, 강의 301은 2건, 상태도 신청·수강중이 섞여 있다.
그래서 "합계가 470000인가, 101이 2건인가"처럼 정답을 미리 알고 결과와 비교할 수 있다.
화면을 채우는 예시가 아니라, 구조와 쿼리가 맞는지 판정하는 기준 데이터다.
```

---

# 7. STEP 03 — 변경 시나리오 실행

실행 파일:

```text
code/chapter07/03_course_project_changes.sql
```

## 7-1. 실행 전에 상태 변화를 예상

| 신청 ID | 변경 전 예상 상태 | 변경 후 예상 상태 | 예상 recorded_amount |
| ---: | --- | --- | ---: |
| 1001 | 수강중 | 완료 | 100000 |
| 1004 | 신청 | 취소 | 150000 |
| 1005 | 없음 | 신청 | 120000 |

```text
변경 후 예상 enrollments 행 수: 5
변경 후 예상 전체 recorded_amount 합계: 590000
변경 후 예상 취소 제외 건수: 4
변경 후 예상 취소 제외 recorded_amount 합계: 440000
```

## 7-2. 실제 결과

```text
1001 상태 / recorded_amount: 완료 / 100000
1004 상태 / recorded_amount: 취소 / 150000
1005 상태 / recorded_amount: 신청 / 120000 (학생 102, 강의 302의 price를 복사)
최종 enrollments 행 수: 5
전체 recorded_amount 합계: 590000
취소 제외 건수: 4
취소 제외 recorded_amount 합계: 440000
활성 중복 신청: 0
통과 메시지: Chapter 07 course project changes passed
```

### 조건부 UPDATE에서 예상 이전 상태를 확인해야 하는 이유

```text
"1001을 완료로 바꿔라"가 아니라 "1001이 수강중일 때만 완료로 바꿔라"로 실행한다.
누군가 이미 취소했거나 상태가 다르면, 확인 없이 덮어쓰면 다른 작업 결과를 망가뜨린다.
조건이 맞지 않으면 0행이 바뀌고, 이를 오류로 보고 멈춰야 잘못된 변경을 막을 수 있다.
```

### 증거 화면

![STEP 03 변경 후 결과](./step07_changes.png)

---

# 8. STEP 04 — 최종 완료 게이트 실행

실행 파일:

```text
code/chapter07/04_course_project_validation.sql
```

## 8-1. 최종 검증 결과

```text
최종 행 수 students/instructors/courses/enrollments: 3 / 2 / 3 / 5
서비스 JOIN 결과 행 수: 5
학생 101 신청 수: 2
강의 301 신청 수: 2
강사 201 강의 수: 2
고아 관계 수: 0
활성 중복 신청 수: 0
전체 recorded_amount: 590000
취소 제외 recorded_amount: 440000
통과 메시지: Chapter 07 course project validation passed
```

### SQL 파일 4개가 모두 실행되었다는 사실과 프로젝트 검증 PASS가 다른 이유

```text
파일이 오류 없이 실행됐다고 해서 데이터가 원하는 상태라는 보장은 없다.
실제로 처음에 reset만 하고 03을 바로 실행해 테이블이 없어 실패했고,
순서를 건너뛰면 1005가 없는 등 다른 상태가 될 수 있었다.
04 validation은 행 수·합계·고아 관계·중복을 기준값과 비교해 "정답 상태인가"를 판정하므로,
이 게이트를 통과해야 프로젝트가 완료되었다고 말할 수 있다.
```

### 증거 화면

![STEP 04 validation PASS](./step08_validation.png)

---

# 9. 무결성 테스트

실행 파일:

```text
code/chapter07/05_course_project_integrity_tests.sql
```

## 9-1. 허용되어야 하는 경계값 1개

```text
테스트 내용: 무료 강의(1801, price=0, description=NULL)와 무료 신청(1802, 학생 103, recorded_amount=0) 입력 후 삭제
기대 결과: 성공
실제 결과: INSERT 2건 성공, 확인 후 임시 행 2건 삭제
왜 허용되어야 하는가: 규칙은 price ≥ 0, recorded_amount ≥ 0이므로 0은 정상 값이다(무료 강의).
                    설명은 필수 항목이 아니므로 NULL이어도 된다.
```

## 9-2. 실패해야 하는 테스트 1 — 잘못된 참조 또는 값

```text
테스트 내용: 존재하지 않는 학생 999로 신청 1908 입력 (강의 303)
기대 결과: 실패
실제 오류 핵심: violates foreign key constraint "fk_course_enrollments_student"
동작한 제약조건/규칙: FK enrollments.student_id → students.id
왜 실패해야 하는가: 없는 학생의 신청은 주인이 없는 기록(고아 행)이 되어 JOIN에서 사라지고 집계를 틀리게 만든다.
```

## 9-3. 실패해야 하는 테스트 2 — 활성 중복 신청

```text
테스트 내용: 학생 101이 이미 '신청' 상태인 강의 302에 '수강중'으로 신청 1910 추가
기대 결과: 실패
실제 오류 핵심: duplicate key value violates unique constraint "uq_course_enrollments_active"
동작한 인덱스/규칙: 부분 고유 인덱스 (student_id, course_id) WHERE status IN ('신청','수강중')
왜 실패해야 하는가: 같은 강의를 동시에 두 번 진행 중으로 신청하면 금액이 이중으로 잡힌다(P07-D03).
                    단 취소·완료된 신청은 인덱스 대상이 아니므로 재신청은 가능하다.
```

## 9-4. 실패 후 기준 상태 재검증

```text
04 validation 재실행 결과: Chapter 07 course project validation passed
기준 데이터가 유지되었는가: 예. 실패 테스트와 경계값 테스트 후에도 3/2/3/5, 590000, 4건 440000이 그대로였다.
```

### 실패 테스트가 프로젝트 품질 검증에 필요한 이유

```text
정상 데이터가 들어가는 것만 보면 "잘못된 데이터도 들어가는지"는 알 수 없다.
일부러 잘못된 값을 넣었을 때 DB가 거부해야 규칙이 실제로 작동한다는 증거가 된다.
그리고 실패 후에도 기준 상태가 그대로여야 테스트가 데이터를 망가뜨리지 않았다는 것을 알 수 있다.
```

### 증거 화면

![무결성 테스트와 기준 상태 유지](./step09_integrity.png)

---

# 10. 재현성 실험

실행 순서:

```text
reset_course_project.sql
→ 01_course_project_schema.sql
→ 02_course_project_seed.sql
→ 03_course_project_changes.sql
→ 04_course_project_validation.sql
```

```text
처음 실행의 최종 결과: 3/2/3/5, 전체 590000, 취소 제외 4건 440000, validation passed
재실행의 최종 결과: 수행하지 않음 (오늘 reset부터 04까지 순서대로 1회만 실행해 passed를 확인했고,
                    두 번째 실행 비교는 시간상 생략했다)
두 결과가 일치했는가: 해당 없음 (재실행 전)
중간에 수동 수정이 필요했는가: 아니오. 순서대로 실행했을 때는 수동 수정이 없었다.
                              다만 이전에 순서를 건너뛰어 테이블이 없는 상태로 03을 실행했을 때는 실패했고,
                              reset부터 순서대로 다시 실행해서 해결했다.
```

### 다른 사람이 같은 순서로 실행해 같은 결과를 얻는 것이 중요한 이유

```text
내 컴퓨터에서 손으로 고쳐서 겨우 맞춘 결과는 다른 사람이 확인할 수 없다.
정해진 파일을 정해진 순서로 돌리면 누구든 같은 결과가 나와야 팀원·교수님이 검증할 수 있고,
문제가 생겨도 처음부터 다시 만들어 원인을 찾을 수 있다.
```

---

# 11. Chapter 01~06 개인 프로젝트를 중간 프로젝트 초안으로 확장

## 11-1. 프로젝트 기본 정보

```text
프로젝트 이름: 물류대행(3PL) 창고 입출고·재고 관리 DB

해결하려는 문제:
소규모 온라인 쇼핑몰(화주)은 상품을 물류대행 창고에 맡기는데,
창고별로 상품이 몇 개 남았는지, 어떤 주문이 출고됐는지를 엑셀·메신저로 따로 관리해
재고 수량이 실제와 맞지 않고, 없는 재고로 출고 약속을 하는 문제가 생긴다.
입고·출고·재고를 한 DB에서 기록해 "현재 재고"와 "왜 그렇게 됐는지(변동 이력)"를 함께 확인하게 한다.

주요 사용자:
창고 운영 담당자(입고·출고 처리), 화주(쇼핑몰 운영자, 자기 상품 재고·주문 조회)
```

## 11-2. 포함 범위 / 제외 범위

```text
[포함]
1. 화주, 창고, 화주의 상품(SKU) 정보
2. 창고별·상품별 현재 재고 수량
3. 입고 기록과 출고 요청 주문(주문 상품 여러 줄 포함), 출고 처리 기록
4. 재고가 바뀔 때마다 남기는 재고 변동 이력(+입고, −출고)

[제외]
1. 택배사 연동, 실제 배송 추적
2. 보관료·물류비 정산과 결제
3. 창고 안의 위치(랙·선반 번호), 유통기한·로트 관리
```

## 11-3. 요구사항

| ID | 요구사항 | 관련 테이블/관계 | 검증 방법 후보 |
| --- | --- | --- | --- |
| P07-MR01 | 화주는 이름과 사업자번호를 가지며 사업자번호는 중복될 수 없다. | shippers | 같은 사업자번호 INSERT 실패 테스트 |
| P07-MR02 | 상품은 반드시 한 화주에 속하고 SKU는 중복될 수 없다. | shippers 1:N products | 없는 화주 참조 FK 실패, SKU 중복 실패 |
| P07-MR03 | 한 창고에서 한 상품의 재고는 한 행으로만 관리한다. | inventories (warehouse_id, product_id) UNIQUE | 같은 창고·상품 재고 행 중복 INSERT 실패 |
| P07-MR04 | 재고 수량은 0보다 작을 수 없다. | inventories.quantity CHECK ≥ 0 | 음수 수량 UPDATE 실패 |
| P07-MR05 | 주문은 한 화주, 한 출고 창고에 속하며 여러 상품 줄을 가질 수 있다. | orders 1:N order_items, products 1:N order_items | 주문별 상품 줄 수 집계 |
| P07-MR06 | 주문 상태는 출고대기 / 출고완료 / 취소 중 하나다. | orders.status CHECK | '배송중' 같은 값 입력 실패 |
| P07-MR07 | 한 주문은 최대 한 번만 출고 처리된다. | orders 1:1 outbound_shipments (order_id UNIQUE) | 같은 주문 두 번째 출고 INSERT 실패 |
| P07-MR08 | 입고·출고로 재고가 바뀔 때마다 변동 이력을 남긴다. | inventory_movements | 상품별 변동 합계 = 현재 재고 수량 비교 |

## 11-4. 프로젝트 결정

| ID | 이번 프로젝트에서 내린 결정 | 이유 | 구현 후보 |
| --- | --- | --- | --- |
| P07-MD01 | 취소된 주문은 삭제하지 않고 status = '취소'로 남긴다. | 취소 기록도 화주 문의·분쟁 확인에 필요하다. | status CHECK, 주문 관련 FK ON DELETE RESTRICT |
| P07-MD02 | 현재 재고(inventories)와 변동 이력(inventory_movements)을 둘 다 저장한다. | 현재 수량은 빨리 조회하고, 수량이 왜 바뀌었는지는 이력으로 설명하기 위해서다. | 입고·출고 시 두 테이블을 함께 변경 (Chapter 09 트랜잭션으로 묶음) |
| P07-MD03 | 주문 1건은 한 창고에서만 출고한다(창고 분할 출고 없음). | 처음 버전에서는 구조를 단순하게 유지한다. | orders.warehouse_id 하나만 둔다 |

## 11-5. 미확정 질문

```text
P07-MQ01. 재고가 부족할 때 주문을 아예 받지 않을지, '출고대기'로 받아 두고 입고를 기다릴지?
          (정해지기 전에는 주문 INSERT 시 재고 검사 규칙을 만들지 않는다)
P07-MQ02. 같은 SKU 문자열을 서로 다른 화주가 써도 되는가? (지금은 전체 고유로 두었지만 화주별 고유로 바뀔 수 있다)
P07-MQ03. 출고완료된 주문을 반품받으면 새 입고로 볼지, 별도 반품 테이블을 둘지?
P07-MQ04. 입고를 inbound_receipts와 inventory_movements에 둘 다 기록할지, 한쪽으로 합칠지?
P07-MQ05. 같은 상품을 한 주문 안에 두 줄로 넣는 것을 허용할지?
```

---

# 12. 개인 프로젝트 ERD와 한 행 의미

## 12-1. 테이블 후보

| 테이블 | 한 행의 의미 | PK 후보 | FK 후보 | 주요 규칙 |
| --- | --- | --- | --- | --- |
| shippers | 화주(쇼핑몰) 한 곳 | id | 없음 | name NOT NULL, business_no UNIQUE |
| warehouses | 창고 한 곳 | id | 없음 | name NOT NULL |
| products | 화주가 맡긴 상품(SKU) 하나 | id | shipper_id | sku UNIQUE |
| inventories | 한 창고에 있는 한 상품의 현재 재고 | id | warehouse_id, product_id | quantity ≥ 0, (warehouse_id, product_id) UNIQUE |
| orders | 화주가 요청한 출고 주문 한 건 | id | shipper_id, warehouse_id | status IN (출고대기, 출고완료, 취소) |
| order_items | 주문 안의 상품 한 줄 | id | order_id, product_id | quantity > 0 |
| inbound_receipts | 창고에 상품이 들어온 입고 사건 한 건 | id | warehouse_id, product_id | quantity > 0 |
| outbound_shipments | 주문이 창고에서 나간 출고 사건 한 건 | id | order_id | order_id UNIQUE |
| inventory_movements | 재고 수량이 바뀐 사건 한 번 | id | warehouse_id, product_id | change_qty ≠ 0, reason(입고/출고) |

## 12-2. 관계 문장

```text
1. 한 화주는 0개 이상의 상품을 가질 수 있다. / 한 상품은 정확히 한 화주에 속한다.
2. 창고와 상품은 N:M이다. 한 창고에 여러 상품, 한 상품이 여러 창고에 있을 수 있어
   inventories가 "창고 1곳 × 상품 1개의 재고"로 이를 1:N 두 개로 풀어 준다.
3. 한 주문은 1개 이상의 주문 상품 줄을 가진다. / 한 주문 상품 줄은 정확히 한 주문과 한 상품을 참조한다.
4. 한 주문은 0개 또는 1개의 출고 기록을 가진다. / 한 출고 기록은 정확히 한 주문을 참조한다. (1:1)
```

## 12-3. ERD

![물류대행 창고 개인 프로젝트 ERD](./personal_project_erd.png)

### Chapter 05~06 ERD에서 이번에 바꾼 점

```text
1. 주제를 팀플 협업 도구(TaskHub)에서 물류대행(3PL) 창고 관리로 바꿨다.
   팀플 관리는 많이 다뤄지는 주제여서, 수량 계산과 정합성이 중요한 물류 도메인으로 바꿨다.
2. Chapter 06에서 배운 "사실의 주인" 기준으로, 재고 수량은 상품(products)이 아니라
   창고·상품 조합(inventories)에 두었다. 상품에 수량을 넣으면 창고가 여러 개일 때 표현할 수 없다.
3. Chapter 07의 enrollments처럼 사건 테이블(inbound_receipts, outbound_shipments, inventory_movements)을
   분리해 "현재 상태"와 "일어난 일"을 구분했다.
4. 미확정 정책(재고 부족 주문, 반품)은 제약조건으로 만들지 않고 질문으로 남겼다.
```

---

# 13. 개인 프로젝트 완료 기준 만들기

| 번호 | 완료 기준 | 자동 SQL 검증 가능? | 검증 방법 |
| ---: | --- | --- | --- |
| 1 | Seed 작성 후 shippers/warehouses/products/inventories/orders/order_items 행 수를 확정하고(예: 3/2/6/8/5/9), 실행 결과가 그 숫자와 같다. | 예 | 테이블별 COUNT(*) 비교 |
| 2 | 존재하지 않는 화주·창고·상품·주문을 참조하는 행은 0건이다. | 예 | LEFT JOIN … WHERE 부모.id IS NULL 건수 = 0 |
| 3 | 재고 수량이 음수인 행은 0건이고, 음수로 바꾸는 UPDATE는 DB가 거부한다. | 예 | COUNT(quantity < 0) = 0, 실패 테스트 오류 확인 |
| 4 | 허용되지 않은 주문 상태('배송중') 입력은 DB가 거부한다. | 예 | 실패 테스트에서 status CHECK 오류 확인 |
| 5 | 같은 주문으로 두 번째 출고 기록을 넣으면 DB가 거부한다. | 예 | outbound_shipments order_id UNIQUE 오류 확인 |
| 6 | 창고·상품별 inventory_movements의 change_qty 합계가 inventories.quantity와 모두 같다. | 예 | GROUP BY 합계와 재고 JOIN 후 불일치 건수 = 0 |
| 7 | 주문의 화주와 주문 상품의 화주가 다른 행은 0건이다. | 예 | orders, order_items, products를 JOIN해서 shipper_id가 다른 행 수 = 0 |
| 8 | 상태가 출고완료인 주문 수와 출고 기록(outbound_shipments) 수가 같다. | 예 | 두 COUNT(*)를 비교 |
| 9 | reset → 생성 → seed → 변경 → 검증을 두 번 실행해 같은 PASS 메시지가 나온다. | 반자동 | 두 번 실행 결과 비교 |

---

# 14. AI를 프로젝트 리뷰어로 사용

## 14-1. AI에게 전달한 핵심 자료

```text
요구사항: 11-3의 P07-MR01~MR08

테이블/ERD 설명: 12-1의 9개 테이블 한 행 의미, PK/FK, 주요 규칙과 ERD 이미지

프로젝트 결정: P07-MD01~MD03 (취소는 상태로 보존, 현재 재고+변동 이력 둘 다 저장, 한 주문은 한 창고 출고)

미확정 질문: P07-MQ01~MQ03 (재고 부족 주문, SKU 고유 범위, 반품 처리)

완료 기준: 13번 표의 리뷰 전 기준 7개 (1~6번과 재현성 기준)
```

## 14-2. 내가 사용한 프롬프트

```text
나는 데이터베이스 수업을 듣는 대학생이고, 물류대행 창고 입출고·재고 관리 DB를 설계 중이야.
아래 요구사항, 테이블, 프로젝트 결정, 미확정 질문, 완료 기준을 보고
설계를 대신 완성하지 말고 다음만 찾아 줘.
1) 요구사항인데 테이블이나 제약조건에 반영되지 않은 것
2) 근거 없이 추가된 제약조건
3) 중복 저장 때문에 값이 서로 어긋날 수 있는 곳
4) 검증할 수 없게 모호하게 쓴 완료 기준
미확정 질문은 네가 정책을 정하지 말고, 정해야 할 선택지만 알려 줘.
(요구사항/테이블/결정/질문/완료 기준 붙여넣기)
```

## 14-3. AI 제안 검토

| AI 제안 | 수용 / 수정 / 보류 / 거절 | 실제 근거 | 반영 내용 |
| --- | --- | --- | --- |
| 다른 화주의 상품이 한 주문에 섞여 들어갈 수 있다. | 수정 | P07-MR02(상품은 한 화주에 속함), P07-MR05(주문은 한 화주에 속함) | 복합 FK는 아직 배우지 않아 보류하고, 대신 13번 완료 기준 7번에 SQL로 확인하는 기준을 추가 |
| orders.status와 outbound_shipments가 같은 사실을 중복 저장해 어긋날 수 있다. | 수용 | P07-MR06, MR07 | 13번 완료 기준 8번에 "출고완료 주문 수 = 출고 기록 수"를 추가 |
| inbound_receipts와 inventory_movements에 입고가 겹쳐 기록된다. | 보류 | 둘을 합칠지 유지할지 아직 정하지 않음 | 11-5 미확정 질문 P07-MQ04로 추가 |
| 같은 상품이 한 주문에 두 줄로 들어갈 수 있다. | 보류 | 허용 여부 정책이 없음 | 11-5 미확정 질문 P07-MQ05로 추가, UNIQUE는 만들지 않음 |
| 완료 기준 1번의 행 수는 Seed가 없어 검증할 수 없다. | 수정 | Seed SQL을 아직 작성하지 않음 | 1번 기준에 "Seed 작성 후 숫자를 확정한다"를 덧붙임 |

### AI가 미확정 정책을 임의로 확정하려 한 부분이 있었나요?

```text
이번 리뷰에서는 정책을 정하지 말고 선택지만 알려 달라고 요청했고, AI도 확정하지 않았다.
재고 부족 주문은 "주문 거부"와 "출고대기로 받고 입고 대기"라는 두 선택지만 제시했고,
이 질문은 P07-MQ01로 그대로 남겼다.
```

### AI가 제안한 규칙 중 아직 배우지 않은 기능이라 보류한 것이 있나요?

```text
다른 화주 상품 섞임을 DB가 막으려면 복합 외래키(여러 열을 묶은 FK)나 트리거가 필요한데,
수업에서 배우지 않았다. 그래서 지금은 규칙으로 만들지 않고 검증 SQL(완료 기준 7번)로 확인하기로 했다.
```

### AI 활용 후 실제로 좋아진 부분

```text
테이블 구조만 볼 때는 보이지 않던 "표끼리 어긋나는 경우"(화주 섞임, 상태와 출고 기록 불일치)를 찾았다.
또 Seed가 없는데 행 수를 확정해 둔 완료 기준을 고쳤고,
제약조건으로 만들 것과 질문으로 남길 것을 구분해서 정리했다.
```

---

# 15. 최종 성찰

```text
1. 데이터베이스 프로젝트가 완료되었다고 판단하려면
   SQL 파일의 존재보다 정해진 순서로 실행했을 때 검증 SQL이 기준값과 같은 결과(PASS)를 내는 것 이 중요하다.

2. Seed 데이터의 목적은 단순히 화면을 채우는 것이 아니라
   정답을 미리 알고 있는 기준 상태를 만들어, 구조와 쿼리가 맞는지 숫자로 비교할 수 있게 하는 것 이다.

3. 실패 테스트가 필요한 이유는
   잘못된 데이터가 들어오려 할 때 DB가 실제로 거부하는지, 그리고 거부 후에도 기존 데이터가 그대로인지 확인해야 하기 때문 이다.

4. 요구사항과 프로젝트 결정을 구분해야 하는 이유는
   요구사항은 반드시 지켜야 하는 것이고 결정은 이번 버전에서 고른 방법이라, 나중에 바꿀 때 무엇을 바꿔도 되는지 알 수 있기 때문 이다.

5. 내가 만든 개인 프로젝트에서 가장 먼저 추가 확인해야 할 정책은
   재고가 부족할 때 주문을 거부할지, 출고대기로 받아 둘지(P07-MQ01) 이다.
```

---

# 16. 제출 체크리스트

- [o] `chapter07_answer.md`를 본인 저장소에 만들었다.
- [o] 시작 환경과 현재 DB를 확인했다.
- [o] 프로젝트 포함/제외 범위를 설명했다.
- [o] 요구사항/결정/미확정 질문을 구분했다.
- [o] 네 테이블의 한 행 의미와 관계를 설명했다.
- [o] `01_course_project_schema.sql`을 실행하고 결과를 확인했다.
- [o] `02_course_project_seed.sql`의 기준 상태를 확인했다.
- [o] `03_course_project_changes.sql` 전후 상태를 비교했다.
- [o] `04_course_project_validation.sql` PASS를 확인했다.
- [o] 허용 경계값 1개 이상을 확인했다.
- [o] 실패 테스트 2개 이상을 한 구간씩 실행했다.
- [o] 실패 후 validation을 다시 실행했다.
- [o] 개인 프로젝트 요구사항 8개 이상을 작성했다.
- [o] 프로젝트 결정 3개 이상과 미확정 질문 3개 이상을 작성했다.
- [o] 개인 프로젝트 ERD를 작성했다.
- [o] 검증 가능한 완료 기준 6개 이상을 작성했다.
- [o] AI 제안을 수용/수정/보류/거절로 구분했다.
- [o] 핵심 캡처는 3~4장 정도로 정리했다.
- [o] 캡처에 비밀번호나 개인정보가 없다.
- [o] GitHub 웹에서 Markdown과 이미지가 정상적으로 보인다.
- [o] 최종 파일을 commit/push했다.

---

# 17. LMS 제출 URL

내 제출 URL:

```text
https://github.com/han-jaesun/database-hw/blob/main/assignments/chapter07/chapter07_answer.md
```
