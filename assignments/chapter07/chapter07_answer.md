# Chapter 07 확장 실습 답안
 
> **과제:** 실전 프로젝트 1 — 온라인 강의 수강신청 DB 완성하기
 
---
 
## 제출 전 주의
 
이 파일과 캡처 화면에는 실제 비밀번호, 전체 DB 접속 URL, API Key, 개인정보를 기록하지 않았습니다.
 
```text
GitHub 계정 또는 별칭: han-jaesun
과제 작성일: 2026-12-20
최종 수정일: 2026-12-24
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
| `search_path` | public, "$user" | 테이블 이름을 찾는 순서다. |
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
reset_course_project.sql로 비운 뒤 01을 실행했다.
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
순서를 건너뛰거나 이전 데이터가 남아 있으면 1005가 없는 등 다른 상태가 될 수 있다.
04 validation은 행 수·합계·고아 관계·중복을 기준값과 비교해 "정답 상태인가"를 판정하므로,
이 게이트를 통과해야 프로젝트가 완료되었다고 말할 수 있다.
```
 
### 증거 화면
 
![STEP 04 validation PASS](./step08_vaildation.png)
 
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
 
![활성 중복 신청이 거부된 화면](./step09_integrity.png)
 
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
재실행의 최종 결과: 수행하지 않음 (reset부터 04까지 순서대로 1회만 실행해 passed를 확인했고,
                    두 번째 실행 비교는 하지 않았다)
두 결과가 일치했는가: 해당 없음 (재실행 전)
중간에 수동 수정이 필요했는가: 아니오. 순서대로 실행했을 때는 수동 수정이 없었다.
                              다만 그 전에 실행 순서가 섞여 오류가 난 적이 있어 reset부터 순서대로 다시 실행했다.
```
 
### 다른 사람이 같은 순서로 실행해 같은 결과를 얻는 것이 중요한 이유
 
```text
내 컴퓨터에서 손으로 고쳐서 겨우 맞춘 결과는 다른 사람이 확인할 수 없다.
정해진 파일을 정해진 순서로 돌리면 누구든 같은 결과가 나와야 팀원·교수님이 검증할 수 있고,
문제가 생겨도 처음부터 다시 만들어 원인을 찾을 수 있다.
```
 
---
 
# 11. Chapter 01~06 개인 프로젝트를 중간 프로젝트 초안으로 확장
 
> 학기 프로젝트 SmartBankCore(모의 코어뱅킹)를 Chapter 07 방식(요구사항 / 프로젝트 결정 / 미확정 질문 / 완료 기준)으로 다시 정리했다.
 
## 11-1. 프로젝트 기본 정보
 
```text
프로젝트 이름: SmartBankCore — 모의 코어뱅킹(계좌·이체·대출·영업점 상담) DB
 
해결하려는 문제:
은행 장부에서 "어느 계좌에서, 얼마가, 언제 움직였는가"를 틀리지 않게 기록하는 것이다.
이체 도중 오류로 출금만 반영되거나, 동시 요청이 같은 잔액을 읽고 둘 다 통과하거나,
거래 기록을 나중에 고칠 수 있으면 장부를 믿을 수 없다.
이를 화면 코드가 아니라 DB 구조(트랜잭션·행 잠금·제약조건·트리거)로 막고,
검증 쿼리로 실제로 지켜지는지 확인한다.
 
주요 사용자:
고객(계좌 개설·이체·대출·방문 예약), 행원(창구 상담 기록·상품 추천),
관리자(상품·고객 관리, 장부 점검)
```
 
## 11-2. 포함 범위 / 제외 범위
 
```text
[포함]
1. 고객·상품·지점·행원 기본 정보
2. 계좌 개설과 계좌의 현재 잔액
3. 계좌 간 이체 (출금 거래와 입금 거래를 한 쌍으로 묶어 기록, 수수료 포함)
4. 모든 입출금 거래 기록 (한 번 남기면 수정·삭제 불가)
5. 대출 실행과 회차별 상환
6. 영업점 방문 예약과 창구 상담 기록
 
[제외]
1. 타행 이체, 결제망 연동
2. 로그인·비밀번호·암호화 등 인증과 보안
3. 잘못된 거래를 바로잡는 정정 화면 (구조는 막아 두었지만 화면은 미구현)
4. 같은 요청을 두 번 보내는 경우의 중복 방지
```
 
## 11-3. 요구사항
 
| ID | 요구사항 | 관련 테이블/관계 | 검증 방법 후보 |
| --- | --- | --- | --- |
| P07-MR01 | 고객의 전화번호와 이메일은 각각 중복될 수 없다. | customers.phone UNIQUE, customers.email UNIQUE | 같은 전화번호 INSERT 실패 테스트 |
| P07-MR02 | 계좌 잔액은 0보다 작을 수 없다. | accounts.balance CHECK (≥ 0) | 음수 잔액 UPDATE 실패, 음수 잔액 계좌 수 = 0 |
| P07-MR03 | 계좌는 예금·적금 상품으로만 열 수 있고, 대출은 대출 상품으로만 실행할 수 있다. | accounts·loans와 products (트리거) | 대출 상품으로 계좌 INSERT 실패 |
| P07-MR04 | 거래는 반드시 한 계좌에 속하고 금액은 0보다 커야 한다. | accounts 1:N transactions, amount CHECK | 0원 거래·없는 계좌 거래 INSERT 실패 |
| P07-MR05 | 거래 기록은 수정하거나 삭제할 수 없다. | transactions (트리거) | UPDATE·DELETE 실패 후 거래 건수 그대로 |
| P07-MR06 | 이체 한 건은 출금 거래 1건과 입금 거래 1건의 쌍으로 기록하고, 출금액은 입금액 + 수수료와 같다. | transfers → transactions 2개 (각각 UNIQUE) | 장부 검증 쿼리 3, 같은 거래를 두 이체에 연결하면 실패 |
| P07-MR07 | 실패한 이체는 거래 기록을 한 줄도 남기지 않는다. | 이체 트랜잭션 (accounts, transactions, transfers) | 잔액보다 큰 이체 전후의 거래 건수 비교 |
| P07-MR08 | 동시에 이체가 들어와도 음수 잔액이 생기지 않고 두 계좌의 합계가 보존된다. | 행 잠금 (FOR UPDATE, 계좌번호 순) | 동시 이체 실험 후 음수 잔액 0건, 합계 비교 |
| P07-MR09 | 대출은 고객 본인의 계좌로만 실행할 수 있다. | loans → accounts (account_no, customer_id) 복합 FK | 남의 계좌로 대출 INSERT 실패 |
| P07-MR10 | 같은 대출 안에서 상환 회차는 중복될 수 없다. | loans 1:N loan_repayments, 회차 UNIQUE | 같은 회차 INSERT 실패 |
| P07-MR11 | 예약 한 건에는 상담 기록이 최대 한 건만 붙는다. | branch_reservations 1:1 consultation_logs (UNIQUE) | 같은 예약에 두 번째 상담 INSERT 실패 |
| P07-MR12 | 상담 기록을 쓴 행원의 소속 지점은 예약한 지점과 같아야 한다. | consultation_logs (트리거) | 다른 지점 행원으로 INSERT 실패 |
 
## 11-4. 프로젝트 결정
 
| ID | 이번 프로젝트에서 내린 결정 | 이유 | 구현 후보 |
| --- | --- | --- | --- |
| P07-MD01 | 현재 잔액(accounts.balance)과 거래 이력(transactions)을 둘 다 저장한다. | 잔액은 가장 자주 하는 조회라 매번 더하지 않으려고 저장하고, 이력은 누가 언제 얼마를 움직였는지 설명하기 위해 남긴다. | 두 값이 어긋나는지 장부 검증 쿼리 1·2로 감시 |
| P07-MD02 | 거래 기록은 지우지 않고, 잘못된 거래는 반대 방향 거래를 추가해 바로잡는다. | 원래 기록과 정정 기록이 모두 남아야 추적할 수 있다. | 수정·삭제를 거절하는 트리거 2개 |
| P07-MD03 | 대출 금리는 실행할 때의 값을 대출 행에 복사해 저장한다. | 상품 금리가 바뀌어도 이미 계약한 대출의 금리는 바뀌면 안 된다. | loans.interest_rate 복사, 상품 금리와 달라져도 감시하지 않음 |
| P07-MD04 | 외래키는 모두 ON DELETE RESTRICT로 둔다. | CASCADE면 고객을 지울 때 계좌와 거래 기록까지 함께 지워진다. | 자식이 있으면 부모 삭제 거절 |
| P07-MD05 | 이체 한 건은 하나의 트랜잭션으로 묶고, 두 계좌는 항상 계좌번호가 작은 쪽부터 잠근다. | 일부만 반영되는 것을 막고, A→B와 B→A가 동시에 와도 서로 기다리는 교착을 막기 위해서다. | BEGIN … COMMIT/ROLLBACK, SELECT … ORDER BY account_no FOR UPDATE |
 
## 11-5. 미확정 질문
 
```text
P07-MQ01. 같은 이체 요청이 두 번 들어오면 한 번만 처리할지?
          (지금은 별개의 이체로 보고 둘 다 처리한다. 최종보고서 12장의 한계와 같은 문제다.
           정해지기 전에는 중복 요청을 막는 규칙을 만들지 않는다)
P07-MQ02. 출금 계좌와 입금 계좌가 같은 이체(자기 계좌로 이체)를 허용할지?
P07-MQ03. 정정 거래를 만들 때 원래 거래와 연결하고 정정 사유를 저장할지?
P07-MQ04. 잔액이 남은 계좌를 해지할 수 있게 할지? (accounts.status 열은 있지만 해지 절차는 정하지 않았다)
P07-MQ05. 연체된 대출에 연체 이자나 수수료를 붙일지? (지금은 연체 회차와 금액만 집계한다)
```
 
---
 
# 12. 개인 프로젝트 ERD와 한 행 의미
 
## 12-1. 테이블 후보
 
| 테이블 | 한 행의 의미 | PK | FK | 주요 규칙 |
| --- | --- | --- | --- | --- |
| customers | 고객 한 명 | customer_id | 없음 | phone UNIQUE, email UNIQUE, credit_grade(1 최우수 ~ 10 최하) |
| products | 금융 상품 하나(예금·적금·대출) | product_code | 없음 | name UNIQUE, max_credit_grade(받아주는 가장 낮은 등급) |
| branches | 영업점 한 곳 | branch_code | 없음 | name UNIQUE |
| tellers | 행원 한 명 | teller_id | branch_code | 행원은 한 지점에 소속 |
| accounts | 계좌 한 개 | account_no | customer_id, product_code | balance ≥ 0, UNIQUE (account_no, customer_id), 대출 상품으로는 개설 불가 |
| transactions | 계좌에서 일어난 입금·출금 한 건 | txn_id | account_no | amount > 0, balance_after 저장, 수정·삭제 불가 |
| transfers | 이체 한 건(출금 거래 1 + 입금 거래 1) | transfer_id | out_txn_id, in_txn_id | 두 FK 각각 UNIQUE, fee(수수료) |
| loans | 대출 한 건 | loan_id | (account_no, customer_id) 복합, product_code | 대출 잔액 ≤ 원금, interest_rate 복사, 대출 상품만 허용 |
| loan_repayments | 대출의 상환 회차 한 줄 | repay_id | loan_id | UNIQUE (loan_id, installment_no), "납부 완료인데 납부일 없음" 금지 |
| branch_reservations | 영업점 방문 예약 한 건 | reservation_id | customer_id, branch_code | UNIQUE (customer_id, reserved_at), status 목록 CHECK |
| consultation_logs | 창구 상담 기록 한 건 | consult_id | reservation_id, teller_id, recommended_product | reservation_id UNIQUE, recommended_product는 NULL 허용, 지점 일치 트리거 |
 
## 12-2. 관계 문장
 
```text
1. customers ↔ accounts:
   한 고객은 0개 이상의 계좌를 가질 수 있다. / 한 계좌는 정확히 한 고객에 속한다.
 
2. accounts ↔ transactions:
   한 계좌는 0건 이상의 거래를 가질 수 있다. / 한 거래는 정확히 한 계좌에 속한다.
 
3. transactions ↔ transfers:
   한 이체는 정확히 두 거래(출금 1건, 입금 1건)를 가리킨다. /
   한 거래는 최대 한 이체의 출금 쪽 또는 입금 쪽에 쓰인다. (FK 컬럼에 UNIQUE를 붙여 1:1로 만든다)
 
4. accounts·customers ↔ loans:
   한 대출은 "어느 고객의, 어느 계좌로" 실행되는지를 (account_no, customer_id) 쌍으로 가리킨다.
   customer_id와 account_no에 FK를 따로 걸면 남의 계좌를 붙여도 통과하므로, 쌍을 통째로 참조한다.
 
5. loans ↔ loan_repayments:
   한 대출은 여러 상환 회차를 가진다. / 한 회차는 정확히 한 대출에 속한다.
 
6. branch_reservations ↔ consultation_logs:
   한 예약은 0개 또는 1개의 상담 기록을 가진다. / 한 상담 기록은 정확히 한 예약을 참조한다. (1:1)
```
 
### 다대다(N:M) 관계가 있는가
 
```text
없다. 모든 관계가 부모 1건에 자식 여러 건이 붙는 1:N이고,
1:1이 필요한 곳(이체의 두 거래, 예약과 상담 기록)은 FK 컬럼에 UNIQUE를 붙여 표현했다.
```
 
## 12-3. ERD
 
![SmartBankCore 개인 프로젝트 ERD](./personal_project_erd.png)
 
### Chapter 05~06 ERD에서 이번에 바꾼 점
 
```text
1. 주제를 팀플 협업 도구(TaskHub)에서 모의 코어뱅킹(SmartBankCore)으로 바꿨다.
   팀플 관리는 기록을 쌓고 세는 업무가 중심이라 여러 테이블이 동시에 바뀌는 상황이 드물었다.
   은행 업무는 이체처럼 한 번에 여러 테이블이 바뀌어야 하는 작업이 많아 수업 개념을 적용하기 좋다. (교수님 승인 후 변경)
2. Chapter 07의 enrollments처럼 "현재 상태"와 "일어난 일"을 나눴다.
   accounts는 현재 잔액, transactions는 입출금 이력, transfers는 이체 한 건을 묶는 기록이다.
3. 중복 저장(balance, balance_after, loan_balance)은 이유를 적고 검증 쿼리로 감시하게 했다.
4. 남의 계좌로 대출이 실행되지 않도록 복합 외래키를 사용했다.
5. 미확정 정책(중복 요청, 자기 계좌 이체 등)은 제약조건으로 만들지 않고 질문으로 남겼다.
```
 
---
 
# 13. 개인 프로젝트 완료 기준 만들기
 
| 번호 | 완료 기준 | 자동 SQL 검증 가능? | 검증 방법 |
| ---: | --- | --- | --- |
| 1 | 모든 계좌에서 accounts.balance가 그 계좌 거래의 입출금 합계와 같다. (불일치 0행) | 예 | 장부 검증 쿼리 1 |
| 2 | 모든 계좌에서 마지막 거래의 balance_after가 현재 잔액과 같다. (불일치 0행) | 예 | 장부 검증 쿼리 2 |
| 3 | 모든 이체에서 출금액이 입금액 + 수수료와 같다. (불일치 0행) | 예 | 장부 검증 쿼리 3 |
| 4 | 모든 대출에서 대출 잔액이 원금 − 납부 완료된 원금 합계와 같다. (불일치 0행) | 예 | 장부 검증 쿼리 4 |
| 5 | 음수 잔액 계좌는 0건이고, 잔액을 음수로 바꾸는 UPDATE는 DB가 거부한다. | 예 | COUNT(balance < 0) = 0, 실패 테스트의 오류 확인 |
| 6 | 거래 기록의 UPDATE·DELETE는 모두 거부되고, 거부 후에도 거래 건수와 잔액 합계가 그대로다. | 예 | 시도 전후 COUNT(*)·SUM(balance) 비교 |
| 7 | 잔액보다 큰 이체는 거부되고, 거부된 이체는 거래와 이체 기록을 한 줄도 남기지 않는다. | 예 | 시도 전후 transactions·transfers 건수 비교 |
| 8 | 한 계좌에서 20건, 두 계좌 사이(A↔B)에서 40건을 동시에 이체한 뒤 음수 잔액이 0건이고 두 계좌의 합계가 이체 전과 같으며 장부 검증 쿼리 4개가 모두 0행이다. | 반자동 | 동시 이체 테스트 + 검증 쿼리 실행 |
| 9 | 다른 고객의 계좌로 대출을 연결하는 INSERT는 DB가 거부한다. | 예 | 실패 테스트의 FK 오류 확인 |
| 10 | 이체로 기록된 거래 중 transfers와 연결되지 않은 거래는 0건이다. | 예 | transactions와 transfers를 LEFT JOIN해서 연결 없는 이체 거래 수 = 0 |
| 11 | 가상 데이터를 다시 만든 뒤에도 장부 검증 쿼리 4개가 모두 0행이다. (행 수가 완전히 같을 필요는 없다) | 반자동 | seed 재실행 후 검증 쿼리 결과 비교 |
 
---
 
# 14. AI를 프로젝트 리뷰어로 사용
 
## 14-1. AI에게 전달한 핵심 자료
 
```text
요구사항: 최종보고서 2장의 문제 6가지(R-1~R-6)와 목표
 
테이블/ERD 설명: 최종보고서 3.2, 4.1~4.3의 테이블·관계·키 설명.
                 이후 smartbank DB에서 조회한 실제 테이블·열·인덱스 목록도 전달
 
프로젝트 결정: 최종보고서 4.2, 5.1의 잔액+이력 저장, 대출 금리 복사, RESTRICT, 이체 트랜잭션과 잠금 순서
 
미확정 질문: 최종보고서 12장의 한계(중복 이체 요청, 정정 거래 기능 없음 등)
 
완료 기준: 최종보고서 8장의 장부 검증 쿼리 4개와 동시 이체 테스트 조건
```
 
## 14-2. 내가 사용한 프롬프트
 
AI(Claude)와 대화로 진행했다. 그중 리뷰와 관련해 요청한 내용을 정리하면 다음과 같다.
 
```text
1. AI가 보류했다고 적은 내용(자기 계좌 이체, 중복 요청)이 무슨 뜻인지 설명해 줘.
2. 작성한 답안에 틀린 내용이 없는지 최종보고서와 실제 DB 구조를 기준으로 다시 확인해 줘.
```
 
## 14-3. AI 제안 검토
 
AI 제안은 실제 DB 구조와 최종보고서를 기준으로 확인했다.
 
| AI 제안 | 수용 / 수정 / 보류 / 거절 | 실제 근거 | 반영 내용 |
| --- | --- | --- | --- |
| 행원 테이블 이름을 `employees`, 여러 테이블의 기본키를 `id`로 적은 초안 | 수정 | smartbank DB의 열·인덱스 목록 조회 결과 `tellers`, `customer_id`, `txn_id`, `loan_id` 등이었음 | 12-1 표와 ERD를 실제 이름으로 고침 |
| 장부 검증 쿼리 4개는 잔액·합계를 비교하므로, 이체 거래가 transfers와 연결되지 않은 경우를 따로 확인하자 | 수용 | P07-MR06 (이체는 거래 두 건의 쌍), 최종보고서 8.2의 쿼리 4개 내용 | 13번 완료 기준 10번으로 추가 (아직 실행하지는 않음) |
| 재현성 기준은 "행 수가 같다"가 아니라 "검증 쿼리 4개가 0행"으로 쓰자 | 수용 | 최종보고서 3.1에 다시 만들면 "거의 같은 데이터"가 나온다고 적혀 있음 | 13번 완료 기준 11번에 반영 |
| 출금 계좌와 입금 계좌가 같은 이체를 어떻게 할지 정해야 한다 | 보류 | 최종보고서에 이 경우의 정책이 적혀 있지 않음 | 11-5 미확정 질문 P07-MQ02로 추가, 규칙은 만들지 않음 |
| 같은 이체 요청이 두 번 들어오는 경우 요청 번호에 UNIQUE를 거는 방법이 있다 | 보류 | 최종보고서 12장에서 한계로 남긴 문제 | 11-5 미확정 질문 P07-MQ01로 정리, 규칙은 만들지 않음 |
 
### AI가 미확정 정책을 임의로 확정하려 한 부분이 있었나요?
 
```text
없었다. 중복 이체 요청과 자기 계좌 이체는 규칙으로 만들지 않고 미확정 질문으로 남겼다.
다만 확인되지 않은 테이블 이름과 열 이름을 추정해서 적은 부분은 있었고, 실제 DB를 조회해 고쳤다.
```
 
### AI가 제안한 규칙 중 아직 배우지 않은 기능이라 보류한 것이 있나요?
 
```text
없다. 보류한 두 가지(자기 계좌 이체, 중복 요청)는 어떻게 할지 아직 정하지 않아서 보류했다.
```
 
### AI 활용 후 실제로 좋아진 부분
 
```text
장부 검증 쿼리 4개만으로는 "이체 거래가 이체 기록과 연결되어 있는가"를 확인하지 못한다는 점을 알게 되어 완료 기준에 추가했다.
또 AI가 쓴 이름도 실제 DB와 대조해야 한다는 것을 확인했고, 정하지 않은 정책을 제약조건과 구분해서 질문으로 남겼다.
```
 
---
 
# 15. 최종 성찰
 
```text
1. 데이터베이스 프로젝트가 완료되었다고 판단하려면
   SQL 파일이나 화면이 동작하는 것보다 장부 검증 쿼리가 모두 0행이고 실패해야 하는 테스트가 실제로 실패하는 것이 중요하다.
 
2. Seed 데이터의 목적은 단순히 화면을 채우는 것이 아니라
   실제 이체·대출 업무 함수를 수천 번 호출해 만들어서, 생성 자체가 업무 함수의 시험이 되게 하는 것이다.
 
3. 실패 테스트가 필요한 이유는
   잔액 부족 이체, 거래 기록 수정, 남의 계좌 대출 같은 잘못된 요청을 DB가 실제로 거부하는지 확인해야 하고,
   잠금을 일부러 뺀 대조 실험에서 테스트가 실패해야 테스트가 믿을 만하다는 것을 알 수 있기 때문이다.
 
4. 요구사항과 프로젝트 결정을 구분해야 하는 이유는
   요구사항은 반드시 지켜야 하는 것이고 결정은 이번 버전에서 고른 방법이라(예: 잔액을 저장할지 계산할지),
   나중에 바꿀 때 무엇을 바꿔도 되는지 알 수 있기 때문이다.
 
5. 내가 만든 개인 프로젝트에서 가장 먼저 추가 확인해야 할 정책은
   같은 이체 요청이 두 번 들어왔을 때 한 번만 처리할지(P07-MQ01)이다.
```
 
---
 
# 16. 제출 체크리스트
 
- [x] `chapter07_answer.md`를 본인 저장소에 만들었다.
- [x] 시작 환경과 현재 DB를 확인했다.
- [x] 프로젝트 포함/제외 범위를 설명했다.
- [x] 요구사항/결정/미확정 질문을 구분했다.
- [x] 네 테이블의 한 행 의미와 관계를 설명했다.
- [x] `01_course_project_schema.sql`을 실행하고 결과를 확인했다.
- [x] `02_course_project_seed.sql`의 기준 상태를 확인했다.
- [x] `03_course_project_changes.sql` 전후 상태를 비교했다.
- [x] `04_course_project_validation.sql` PASS를 확인했다.
- [x] 허용 경계값 1개 이상을 확인했다.
- [x] 실패 테스트 2개 이상을 한 구간씩 실행했다.
- [x] 실패 후 validation을 다시 실행했다.
- [x] 개인 프로젝트 요구사항 8개 이상을 작성했다.
- [x] 프로젝트 결정 3개 이상과 미확정 질문 3개 이상을 작성했다.
- [x] 개인 프로젝트 ERD를 작성했다.
- [x] 검증 가능한 완료 기준 6개 이상을 작성했다.
- [x] AI 제안을 수용/수정/보류/거절로 구분했다.
- [x] 핵심 캡처는 3~4장 정도로 정리했다.
- [x] 캡처에 비밀번호나 개인정보가 없다.
- [x] GitHub 웹에서 Markdown과 이미지가 정상적으로 보인다.
- [x] 최종 파일을 commit/push했다.
 
---
 
# 17. LMS 제출 URL
 
내 제출 URL:
 
```text
https://github.com/han-jaesun/database-hw/blob/main/assignments/chapter07/chapter07_answer.md
```
 
