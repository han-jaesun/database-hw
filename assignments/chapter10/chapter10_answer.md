# Chapter 10 확장 실습 답안
 
> **과제:** 실행 계획으로 인덱스 효과 검증하기
 
---
 
## 제출 전 주의
 
이 파일과 캡처 화면에는 실제 비밀번호, 전체 DB 접속 URL, API Key, 개인정보를 기록하지 않았습니다.
 
```text
GitHub 계정 또는 별칭: han-jaesun
과제 작성일: 2026-12-24
최종 수정일: 2026-12-24
사용한 AI 도구: Claude
```
 
---
 
# 1. PostgreSQL 버전과 시작 환경 확인
 
```sql
SELECT version();
SELECT current_database();
SELECT current_user;
SELECT current_schema();
SHOW search_path;
```
 
| 확인 항목 | 실제 결과 | 의미 |
| --- | --- | --- |
| PostgreSQL 버전 | 18.6 (Homebrew) | 교재 기준(16)보다 높아서 일부 실행 계획이 교재와 다를 수 있다 |
| `current_database()` | ai_database_book | 실습용 DB에 연결되어 있다 |
| `current_user` | hanjaesun | 스키마를 만들 수 있는 내 실습 계정이다 |
| `current_schema()` | public | 실습 SQL은 `performance_lab.테이블`처럼 스키마를 명시하므로 영향이 없다 |
| `search_path` | public, "$user" | 스키마 이름을 생략했을 때 테이블을 찾는 순서다 |
 
### PostgreSQL 버전을 기록해야 하는 이유
 
```text
같은 SQL, 같은 데이터라도 버전에 따라 DB가 고르는 실행 계획이 달라질 수 있다.
예를 들어 B-tree Skip Scan은 18에서 추가되어 16에는 없는 계획이 나올 수 있다.
버전을 적어 두지 않으면 다른 사람이 다른 결과를 얻었을 때 이유를 알 수 없다.
```
 
---
 
# 2. Chapter 07·08 기준 상태 확인
 
### 실제 확인 결과
 
```text
students: 3
instructors: 2
courses: 3
enrollments: 5
전체 recorded_amount: 590000
활성 신청 건수/금액: 3건 / 340000
취소 제외 건수/금액: 4건 / 440000
 
확인 방법: 01 파일의 사전 검사와 07 파일의 최종 검증이 위 기준과 다르면 예외를 내고 멈춘다.
          두 파일 모두 통과 메시지가 나왔으므로 실습 전후에 기준 상태가 유지되었다.
```
 
### 성능 실험을 기존 `course_project`에 대량 데이터를 넣지 않고 별도 스키마에서 하는 이유
 
```text
인덱스 효과를 보려면 신청 10만 건 같은 대량 데이터가 필요하다.
이것을 course_project에 넣으면 Chapter 07~09에서 검증한 기준(5건, 590000)이 깨져 앞 장의 검증을 다시 할 수 없다.
별도 performance_lab에서 하면 기준 데이터를 지키면서 마음껏 실험하고, 필요하면 그 스키마만 지우고 다시 시작할 수 있다.
```
 
---
 
# 3. `performance_lab` 생성과 대량 데이터 확인
 
실행한 파일:
 
```text
code/chapter10/01_performance_lab_schema.sql  → Chapter 10 performance lab schema validation passed
code/chapter10/02_performance_lab_seed.sql    → 아래 행 수로 결과 확인
```
 
## 3-1. 생성 후 행 수
 
| 테이블 | 기대 행 수 | 실제 행 수 | 일치? |
| --- | ---: | ---: | --- |
| `performance_lab.students` | 10003 | 10003 | 일치 |
| `performance_lab.instructors` | 2 | 2 | 일치 |
| `performance_lab.courses` | 2003 | 2003 | 일치 |
| `performance_lab.enrollments` | 100005 | 100005 | 일치 |
 
## 3-2. 데이터 분포 확인
 
| 조건 | 기대 행 수 | 실제 행 수 | 대략적 비율 |
| --- | ---: | ---: | ---: |
| `performance5000@example.com` | 1 | 1 | 약 0.010% (학생 10003명 중) |
| `student_id = 5000` | 10 | 10 | 약 0.010% |
| `course_id = 1500` | 50 | 50 | 약 0.050% |
| `course_id = 1500 AND status='수강중'` | 15 | 15 | 약 0.015% |
| 전체 `status='수강중'` | 30001 | 30001 | 약 30.0% |
 
### 선택도가 낮은 조건과 많은 행을 반환하는 조건은 인덱스 판단에서 어떻게 다르게 볼 수 있나요?
 
```text
student_id = 5000처럼 10만 행 중 10행만 고르는 조건은, 인덱스로 필요한 몇 페이지만 찾아가면 되므로 효과가 크다.
status = '수강중'처럼 30%를 가져오는 조건은 거의 모든 페이지에 해당 행이 흩어져 있어서,
인덱스를 거쳐도 결국 테이블 대부분을 읽게 된다.
책에서 단어 하나를 찾을 때는 찾아보기가 빠르지만, 책의 30%를 읽을 거라면 처음부터 넘기는 편이 나은 것과 같다.
```
 
### 증거 화면
 
![STEP 03 데이터 규모와 분포](./step03_data_scale.png)
 
---
 
# 4. 인덱스 생성 전 기준 계획 기록
 
실행한 파일:
 
```text
code/chapter10/03_baseline_explain.sql → Chapter 10 baseline explain validation passed
(후보 인덱스 0개, 전체 인덱스 6개인 상태에서 실행)
```
 
아래 숫자는 03 실행 직후, 03과 같은 SELECT를 `EXPLAIN (ANALYZE, BUFFERS)`로 한 번 더 실행해 표 하나로 모은 값이다. 인덱스를 만든 뒤에도 같은 방법으로 기록했다.
 
## Query A
 
```text
업무 질문: 학생 5000이 신청한 강의의 이름과 상태는 무엇인가?
WHERE / JOIN / ORDER BY / LIMIT: WHERE e.student_id = 5000, enrollments JOIN students JOIN courses
예상 반환 행 수: 10
실제 반환 행 수: 10
```
 
```sql
SELECT e.id, s.name AS student_name, c.title AS course_title, e.status, e.recorded_amount
FROM performance_lab.enrollments AS e
JOIN performance_lab.students AS s ON s.id = e.student_id
JOIN performance_lab.courses AS c ON c.id = e.course_id
WHERE e.student_id = 5000;
```
 
| 관찰 항목 | 기록 |
| --- | --- |
| 주요 Scan/계획 노드 | Nested Loop, `Seq Scan on enrollments` (students·courses는 PK Index Scan) |
| estimated rows | 10 |
| actual rows | 10 |
| Filter | `student_id = 5000` (Rows Removed by Filter: 99995) |
| Index Cond | enrollments에는 없음 (students `id = 5000`, courses `id = e.course_id`) |
| Buffers hit/read | shared hit=769 (이 중 enrollments가 736), read 없음 |
| Planning Time | 0.296 ms |
| Execution Time | 11.360 ms |
 
## Query B
 
```text
업무 질문: 강의 1500에서 지금 수강중인 신청은 무엇인가?
WHERE / JOIN / ORDER BY / LIMIT: WHERE course_id = 1500 AND status = '수강중'
예상 반환 행 수: 15
실제 반환 행 수: 15
```
 
```sql
SELECT id, student_id, course_id, status, recorded_amount
FROM performance_lab.enrollments
WHERE course_id = 1500
  AND status = '수강중';
```
 
| 관찰 항목 | 기록 |
| --- | --- |
| 주요 Scan/계획 노드 | `Seq Scan on enrollments` |
| estimated rows | 15 |
| actual rows | 15 |
| Filter | `course_id = 1500 AND status = '수강중'` (Rows Removed by Filter: 99990) |
| Index Cond | 없음 |
| Buffers hit/read | shared hit=736, read 없음 |
| Execution Time | 5.173 ms |
 
## Query C
 
```text
업무 질문: 강의 1500의 전체 신청은 무엇인가?
WHERE / JOIN / ORDER BY / LIMIT: WHERE course_id = 1500
예상 반환 행 수: 50
실제 반환 행 수: 50
```
 
```sql
SELECT id, student_id, course_id, status, recorded_amount
FROM performance_lab.enrollments
WHERE course_id = 1500;
```
 
| 관찰 항목 | 기록 |
| --- | --- |
| 주요 Scan/계획 노드 | `Seq Scan on enrollments` |
| estimated rows | 50 |
| actual rows | 50 |
| Filter | `course_id = 1500` (Rows Removed by Filter: 99955) |
| Index Cond | 없음 |
| Buffers hit/read | shared hit=736, read 없음 |
| Execution Time | 8.137 ms |
 
### `cost`와 실제 실행 시간이 같은 개념이 아닌 이유
 
```text
cost는 DB가 실행 전에 통계로 계산한 "예상 작업량 점수"이고 단위가 ms가 아니다.
실행 시간은 실제로 걸린 시간이라 캐시, 다른 프로그램, 장비 상태의 영향을 받는다.
실제로 Query B는 cost가 2236.07로 Query C의 1986.06보다 높았지만, 실행 시간은 5.173 ms로 Query C의 8.137 ms보다 짧았다.
```
 
### `EXPLAIN ANALYZE`는 실제 SQL을 실행한다는 점을 왜 기억해야 하나요?
 
```text
EXPLAIN만 쓰면 계획만 보여 주지만, ANALYZE를 붙이면 SQL을 진짜로 실행하고 시간을 잰다.
SELECT는 괜찮지만 DELETE나 UPDATE에 붙이면 데이터가 실제로 바뀐다.
오래 걸리는 SQL이면 그만큼 DB에 부담도 준다. 그래서 이번 실습은 SELECT에만 사용했다.
```
 
### 증거 화면
 
인덱스 생성 전, `ORDER BY title LIMIT 20`의 기준 계획이다. (Seq Scan + Sort, Buffers 34)
 
![STEP 04 인덱스 생성 전 실행 계획](./step04_before_plan.png)
 
---
 
# 5. 후보 인덱스를 만들기 전에 이유 작성
 
| 후보 인덱스 | 대응 조회 패턴 | 예상 이점 | 컬럼 순서 이유 | 예상 비용/단점 |
| --- | --- | --- | --- | --- |
| `idx_performance_courses_title` | `WHERE title = ?`, `ORDER BY title LIMIT 20` | 제목 1건을 바로 찾고, 제목순 목록에서 정렬을 생략 | 컬럼이 title 하나 | 강의 등록·제목 수정 때마다 인덱스도 수정. 제목은 글자가 길어 크기도 커짐 |
| `idx_performance_enrollments_student_id` | `WHERE student_id = ?`, 학생별 신청 JOIN | 10만 행 중 10행만 찾아가면 됨 | 컬럼이 student_id 하나 | 신청이 들어올 때마다 인덱스 쓰기 추가 |
| `idx_performance_enrollments_course_status` | `WHERE course_id = ?`, `WHERE course_id = ? AND status = ?` | 강의별 조회와 강의+상태 조회를 인덱스 하나로 처리 | 두 조회에 모두 나오는 course_id를 앞에 둠. course_id가 50행까지 좁혀 주고 status가 그 안에서 더 좁힘 | 신청 추가와 상태 변경 때마다 인덱스 수정. status만으로 찾는 조회에는 도움이 적음 |
 
### “중요한 컬럼이므로 인덱스를 만든다”는 설명이 부족한 이유
 
```text
인덱스는 컬럼이 중요해서가 아니라, 그 컬럼으로 자주 찾거나 정렬하는 SQL이 있어서 만드는 것이다.
status는 업무에서 중요한 컬럼이지만 '수강중'이 30%라서 단독 조회에는 (course_id, status) 인덱스가 쓰이지 않았다(8번).
어떤 SQL의 어떤 조건에, 몇 행을 찾기 위해 쓰는지까지 말해야 근거가 된다.
```
 
### `(course_id, status)`와 `(status, course_id)`가 항상 같은 효과가 아닌 이유
 
```text
복합 인덱스는 첫 번째 컬럼으로 먼저 정렬하고, 그 안에서 두 번째 컬럼으로 정렬한다.
전화번호부가 성 → 이름 순서라서 성으로는 바로 찾지만 이름만으로는 찾기 어려운 것과 같다.
(course_id, status)는 course_id만 있는 조회에도 쓰이지만, (status, course_id)는 course_id만 있는 조회에 쓰기 어렵다.
두 조건이 모두 있으면 비슷할 수 있으나, 이번에는 course_id 단독 조회도 있어서 course_id를 앞에 두는 쪽이 맞다.
```
 
---
 
# 6. 후보 인덱스 생성
 
실행한 파일:
 
```text
code/chapter10/04_create_candidate_indexes.sql → Chapter 10 candidate index creation passed
```
 
```text
후보 인덱스 수: 3
전체 인덱스 수: 9 (자동 인덱스 6 + 후보 3, 모두 valid / ready)
```
 
### PRIMARY KEY나 UNIQUE가 이미 인덱스를 만들 수 있는데 같은 목적의 인덱스를 또 만들면 어떤 문제가 생기나요?
 
```text
같은 찾아보기를 두 권 만드는 셈이라 조회는 빨라지지 않고 저장 공간과 쓰기 비용만 더 든다.
실제로 학생 이메일 조회는 후보 인덱스를 만들기 전에도 UNIQUE가 만든 uq_performance_students_email로 Index Scan이 되었고
Buffers가 3이었다. 여기에 email 인덱스를 또 만들 이유가 없다.
```
 
---
 
# 7. 같은 SQL로 인덱스 후 재측정
 
실행한 파일:
 
```text
code/chapter10/05_after_index_explain.sql → Chapter 10 after-index explain validation passed
```
 
## Query A 전후 비교
 
| 항목 | Before | After | 해석 |
| --- | --- | --- | --- |
| 주요 계획 노드 | Seq Scan on enrollments | Index Scan using idx_performance_enrollments_student_id | 전체 읽기가 사라졌다 |
| actual rows | 10 | 10 | 결과 행 수가 같다 |
| Buffers hit/read | hit=769 | hit=36 | 약 95% 감소. enrollments만 보면 736 → 3 |
| Execution Time | 11.360 ms | 0.265 ms | 줄었지만 한 번 잰 값이다 |
| Index Cond | 없음 (Filter로 99995행 버림) | `student_id = 5000` | 버리는 행 없이 바로 찾아간다 |
 
```text
결과 행이 동일했는가: 예. 10행으로 같고, 07 파일의 별도 COUNT 검증도 통과했다.
읽은 버퍼가 줄었는가: 예. 769 → 36. After의 36 중 30은 courses를 PK로 10번 찾는 데 쓰였고 Before에도 같았다.
계획이 바뀌었는가: 예. enrollments 읽기가 Seq Scan에서 Index Scan으로 바뀌었다. JOIN 방식(Nested Loop)은 그대로다.
실행 시간 한 번만으로 결론낼 수 있는가: 아니다. 같은 계획도 시간이 달라졌다(8번).
                                    그래서 계획 노드와 Buffers가 함께 바뀐 것을 근거로 판단했다.
```
 
## Query B 전후 비교
 
| 항목 | Before | After | 해석 |
| --- | --- | --- | --- |
| 주요 계획 노드 | Seq Scan on enrollments | Bitmap Index Scan on idx_performance_enrollments_course_status → Bitmap Heap Scan | 인덱스에서 위치를 모은 뒤 해당 페이지만 읽는다 |
| actual rows | 15 | 15 | 결과 행 수가 같다 |
| Buffers hit/read | hit=736 | hit=17 | 약 98% 감소 (인덱스 2 + 테이블 15) |
| Execution Time | 5.173 ms | 0.040 ms | 줄었지만 한 번 잰 값이다 |
| Index Cond | 없음 | `course_id = 1500 AND status = '수강중'` | 두 조건이 모두 인덱스에서 처리되었다 |
 
## Query C 전후 비교
 
| 항목 | Before | After | 해석 |
| --- | --- | --- | --- |
| 주요 계획 노드 | Seq Scan on enrollments | Bitmap Index Scan on idx_performance_enrollments_course_status → Bitmap Heap Scan | 복합 인덱스의 첫 컬럼만으로도 사용되었다 |
| actual rows | 50 | 50 | 결과 행 수가 같다 |
| Buffers hit/read | hit=736 | hit=52 | 약 93% 감소 (인덱스 2 + 테이블 50) |
| Execution Time | 8.137 ms | 0.439 ms | 줄었지만 한 번 잰 값이다 |
| Index Cond | 없음 | `course_id = 1500` | course_id 단독 인덱스를 따로 만들 필요가 없다 |
 
### `Index Scan`으로 바뀌었다는 사실만으로 성공이라고 할 수 없는 이유
 
```text
인덱스를 써도 읽는 양이 줄지 않으면 이득이 아니다.
실제로 ORDER BY title 전체 조회는 Seq Scan + Sort에서 Index Scan으로 바뀌었지만 Buffers는 34 → 48로 오히려 늘었다.
정렬을 생략한 대신 인덱스 페이지까지 읽었기 때문이다.
결과 행이 같은지, Buffers가 줄었는지, 그 조회가 자주 쓰이는지, 쓰기·저장 비용을 감당할 만한지까지 봐야 한다.
```
 
### 증거 화면
 
인덱스 생성 후, Query B(`course_id = 1500 AND status = '수강중'`)의 사후 계획이다. (화면의 `5_course_status`, Bitmap Heap Scan, Buffers 17)
위쪽 `4_course_id`는 Query C의 사후 계획 일부다. 4번 증거 화면은 다른 SQL(`ORDER BY title LIMIT 20`)이며, 그 전후 비교는 9번에 적었다.
 
![STEP 07 인덱스 생성 후 실행 계획](./step07_after_plan.png)
 
---
 
# 8. `status` 단독 조회와 Seq Scan 해석
 
```text
예상 행 수 = 30001 (DB의 추정은 30072)
실제 행 수 = 30001
주요 계획 노드 = Seq Scan on enrollments (인덱스 생성 전후 모두 같음)
Buffers = 736 → 736 (변화 없음)
Execution Time = 7.513 ms → 22.236 ms (계획과 Buffers가 같은데 시간만 달라짐)
```
 
### 인덱스가 존재해도 PostgreSQL이 Seq Scan을 선택할 수 있는 이유
 
```text
PostgreSQL은 가능한 방법들의 cost를 비교해서 싼 쪽을 고른다.
'수강중'은 30001행으로 테이블 전체 736페이지에 흩어져 있어서, 인덱스를 써도 결국 거의 모든 페이지를 읽게 된다.
게다가 (course_id, status)에서 status는 두 번째 컬럼이라 인덱스에서 한곳에 모여 있지도 않다.
그래서 인덱스를 거치는 비용까지 더하느니 처음부터 끝까지 읽는 쪽을 선택했다.
```
 
### “Seq Scan = 나쁜 계획”이라고 단정하면 안 되는 이유
 
```text
많은 행을 가져오거나 테이블이 작을 때는 전체를 순서대로 읽는 것이 가장 싼 방법일 수 있다.
이번 status 조회는 읽은 행의 30%를 실제로 사용하므로 낭비가 크지 않다.
반대로 Query A는 10행을 얻으려고 99995행을 버렸기 때문에 Seq Scan이 비효율적이었다.
Seq Scan인지가 아니라 읽은 양에 비해 얼마나 쓰는지를 봐야 한다.
```
 
### PostgreSQL 16과 18 이상에서 복합 B-tree 후행 컬럼 조건의 계획이 다를 수 있는 이유
 
```text
18에는 B-tree Skip Scan이 추가되어, 첫 컬럼 조건이 없어도 첫 컬럼의 값마다 건너뛰며 두 번째 컬럼을 찾을 수 있다.
그래서 status 단독 조건도 18에서는 (course_id, status) 인덱스를 쓰는 계획이 나올 가능성이 있다.
하지만 내 환경(18.6)에서도 이 조회는 Seq Scan이었다. course_id 값이 약 2000개라 건너뛸 횟수가 많고,
가져올 행도 30%라서 이득이 없다고 판단한 것으로 해석했다. 기능이 있다는 것과 실제로 선택된다는 것은 다르다.
```
 
---
 
# 9. `ORDER BY`와 `LIMIT`에서 인덱스 관찰
 
```text
ORDER BY title 계획:
  Before: Seq Scan on courses → Sort (quicksort, Memory 179kB), 2003행, Buffers 34, 2.199 ms
  After : Index Scan using idx_performance_courses_title, 2003행, Buffers 48, 0.418 ms
 
ORDER BY title LIMIT 20 계획:
  Before: Seq Scan on courses(2003행) → Sort (top-N heapsort, Memory 26kB) → Limit 20행, Buffers 34, 1.870 ms
  After : Index Scan using idx_performance_courses_title(20행) → Limit 20행, Buffers 3, 0.015 ms
```
 
### LIMIT이 있을 때 PostgreSQL이 전체 정렬보다 인덱스 순서를 활용하는 것이 유리할 수 있는 이유
 
```text
인덱스는 이미 title 순서로 정렬되어 있어서 앞에서부터 20개만 읽고 멈출 수 있다.
인덱스가 없으면 20개만 필요해도 어떤 것이 앞의 20개인지 알기 위해 2003개를 모두 읽어야 한다.
그래서 LIMIT 20은 Buffers가 34 → 3으로 줄었지만, 전체를 가져오는 조회는 34 → 48로 줄지 않았다.
```
 
### 실제 계획에서 Sort 노드 또는 Index Scan을 어떻게 확인했나요?
 
```text
Before에는 "Sort", "Sort Key: title", "Sort Method" 줄이 있고 그 아래에 "Seq Scan on courses (rows=2003)"가 있었다.
After에는 Sort 관련 줄이 모두 사라지고 "Index Scan using idx_performance_courses_title"만 있었다.
LIMIT 20의 After에서는 Index Scan의 actual rows가 2003이 아니라 20이어서, 필요한 만큼만 읽고 멈춘 것을 확인했다.
```
 
---
 
# 10. 인덱스 검토
 
실행한 파일:
 
```text
code/chapter10/06_index_review.sql → Chapter 10 index review validation passed
```
 
## 10-1. 인덱스별 판단
 
| 인덱스 | 크기/사용 관찰 | 유지 / 보류 / 제거 | 판단 근거 |
| --- | --- | --- | --- |
| `idx_performance_enrollments_student_id` | 936 kB / idx_scan 5 | 유지 | 학생별 신청 조회에서 enrollments Buffers 736 → 3 |
| `idx_performance_enrollments_course_status` | 960 kB / idx_scan 18 | 유지 | 강의별(736 → 52), 강의+상태(736 → 17) 두 조회를 하나로 처리 |
| `idx_performance_courses_title` | 120 kB / idx_scan 11 | 보류 | 제목 검색(34 → 3)과 LIMIT 20(34 → 3)에는 효과가 있지만, 인덱스가 없어도 34페이지뿐이다. 제목 조회가 얼마나 자주 있는지 확인한 뒤 결정 |
| `enrollments_pkey` | 2208 kB / idx_scan 0 | 유지 | 사용 횟수는 0이지만 PRIMARY KEY의 중복 금지를 담당한다 |
 
### `idx_scan = 0`이라는 이유 하나만으로 인덱스를 삭제하면 안 되는 이유
 
```text
이번 결과에서 enrollments_pkey와 uq_performance_instructors_email의 idx_scan이 0이었다.
하지만 하나는 신청 번호 중복을, 하나는 강사 이메일 중복을 막는 제약조건이라 지우면 안 된다.
또 idx_scan은 통계가 초기화된 뒤부터의 횟수라서, 관찰 기간이 짧거나 월말에만 쓰는 조회라면 0일 수 있다.
```
 
### 외래키 자식 컬럼 인덱스가 무결성 자체의 필수 조건은 아니지만 성능상 필요할 수 있는 이유
 
```text
외래키 검사는 부모 테이블의 PK 인덱스로 하므로 자식 컬럼에 인덱스가 없어도 규칙은 지켜진다.
실제로 students_pkey의 idx_scan이 100014, courses_pkey가 100072인데, 신청 약 10만 건을 넣을 때 부모를 확인한 횟수로 보인다.
하지만 "학생 5000의 신청"처럼 자식 쪽에서 찾거나, 부모를 삭제할 때 자식이 남아 있는지 확인하려면
자식 컬럼에 인덱스가 없을 경우 신청 10만 행을 다 읽어야 한다.
```
 
### 인덱스를 많이 만들었을 때 생기는 쓰기·저장 비용
 
```text
저장: 후보 3개가 120 + 960 + 936 = 2016 kB를 차지했다.
      enrollments의 후보 2개만 1896 kB로, 테이블 크기(736페이지 × 8 kB = 5888 kB)의 약 32%다.
쓰기: 신청 1건을 넣으면 테이블 1곳과 PK 인덱스만 고치면 됐는데, 이제 인덱스 2개를 더 고쳐야 한다.
      상태를 바꿀 때도 status가 들어 있는 복합 인덱스를 함께 고쳐야 한다. (쓰기 시간은 이번에 측정하지 않았다)
```
 
---
 
# 11. 자동 완료 게이트
 
실행한 파일:
 
```text
code/chapter10/07_result_validation.sql
```
 
```text
최종 검증 결과: Chapter 10 performance result validation passed
```
 
![STEP 11 최종 검증 통과](./step11_validation.png)
 
### 실행 계획 비교와 별도로 결과 행 동일성을 검증해야 하는 이유
 
```text
EXPLAIN ANALYZE는 조회 결과가 아니라 계획만 보여 주기 때문에, 빨라졌다는 것만으로는 답이 맞는지 알 수 없다.
틀린 답을 빨리 내는 것은 개선이 아니다. 인덱스는 찾는 방법만 바꾸고 결과는 바꾸지 않아야 하므로,
07 파일처럼 행 수(1 / 1 / 10 / 50 / 15 / 30001)와 데이터 상태를 따로 확인해야 한다.
```
 
---
 
# 12. 인덱스 만능론 반박
 
## 주장 1
 
```text
선택한 주장: B. 인덱스를 만들었는데 Seq Scan이면 실패다.
 
나의 반박:
Seq Scan은 PostgreSQL이 비용을 비교한 뒤 고른 정상적인 선택일 수 있다. 많은 행을 가져오거나 테이블이 작으면
인덱스를 거치는 것이 오히려 손해다.
 
실행 계획에서 확인한 근거:
status = '수강중'은 (course_id, status) 인덱스를 만든 뒤에도 Seq Scan이었고 Buffers도 736으로 같았다.
30001행(30%)을 가져오는 조회라 전체를 읽는 것이 합리적이었다.
같은 인덱스가 course_id 조건에서는 736 → 52로 효과를 냈으므로, 인덱스 자체가 실패한 것도 아니다.
```
 
## 주장 2
 
```text
선택한 주장: D. 실행 시간이 한 번이라도 빨라졌으면 효과가 입증됐다.
 
나의 반박:
실행 시간은 캐시와 장비 상태에 따라 달라지므로 한 번의 숫자는 우연일 수 있다. 계획 노드와 Buffers가 함께 바뀌었는지 봐야 한다.
 
실행 계획에서 확인한 근거:
status 조회는 전후 계획(Seq Scan)과 Buffers(736)가 완전히 같은데도 7.513 ms와 22.236 ms로 약 3배 차이가 났다.
또 인덱스를 만들기 전의 ORDER BY title LIMIT 20도 같은 계획, 같은 Buffers(34)로 4.813 ms와 1.870 ms가 나왔다.
계획과 읽은 양이 같아도 2~3배는 달라질 수 있으므로, 시간 한 번으로는 인덱스 효과를 증명할 수 없다.
```
 
---
 
# 13. 개인 프로젝트 조회 패턴과 인덱스 후보
 
개인 프로젝트 SmartBankCore(모의 코어뱅킹, PostgreSQL `smartbank` DB)를 사용한다.
현재 행 수는 transactions 7511, transfers 1777, loan_repayments 720, accounts 232행(통계 기준)이다.
 
| ID | 반복 조회 질문 | WHERE | JOIN | ORDER BY/LIMIT | 예상 반환 비율 | 후보 인덱스 |
| --- | --- | --- | --- | --- | --- | --- |
| P10-Q01 | 이 계좌의 최근 거래내역은? | `account_no = ?` + 기간(`created_at` 범위) | 없음 | `ORDER BY created_at DESC` | 계좌당 평균 약 0.4% (거래 7511 ÷ 계좌 232 ≒ 32건) | `transactions (account_no, created_at)` |
| P10-Q02 | 납기가 지났는데 아직 내지 않은 상환 회차는? | `status = ?` + `due_date < 오늘` | loans, customers, products | 대출별 GROUP BY | 연체가 적으면 낮음 (비율은 미측정) | `loan_repayments (status, due_date)` |
 
## 후보 1
 
```text
후보 인덱스: idx_txn_account_created ON transactions (account_no, created_at)
컬럼 순서: account_no → created_at
이 조회에 도움이 될 것으로 예상한 이유:
계좌번호는 = 조건이라 앞에 두고, 기간 조건과 정렬에 쓰는 거래 시각을 뒤에 두었다.
한 계좌의 거래가 시간순으로 모여 있어 정렬 없이 최신 거래부터 읽을 수 있다.
최종보고서 6.2의 실험(개발 환경, 거래 300,002건, 200회 평균)에서 21.000 ms → 0.116 ms,
계획은 Parallel Seq Scan → Index Scan Backward로 바뀌었다.
쓰기/저장 비용: 거래는 계속 쌓이는 표라 입출금마다 인덱스 쓰기가 추가된다. 이체 1건이면 거래 2건이라 2번이다.
              거래 기록은 수정·삭제가 금지되어 있어 UPDATE로 인한 인덱스 수정은 없다.
현재 바로 적용 / 후보로 보류: 적용 (이미 smartbank에 만들어져 있고, 실험으로 계획 변화를 확인했다)
```
 
## 후보 2
 
```text
후보 인덱스: idx_repay_status_due ON loan_repayments (status, due_date)
컬럼 순서: status → due_date
이 조회에 도움이 될 것으로 예상한 이유:
납부 상태는 = 조건, 납기일은 범위 조건이라 = 조건인 status를 앞에 두었다.
쓰기/저장 비용: 회차를 납부할 때마다 status가 바뀌므로 인덱스도 함께 고쳐야 한다.
현재 바로 적용 / 후보로 보류: 보류
최종보고서 6.2의 실험에서 인덱스가 있어도 계획은 Seq Scan 그대로였고, 시간도 0.073 ms → 0.081 ms로 차이가 없었다.
DB에는 이미 만들어져 있지만, 720행에서는 효과가 확인되지 않았으므로 데이터가 늘어난 뒤 다시 측정해서 유지 여부를 정한다.
```
 
### 개인 프로젝트 데이터가 너무 적어 성능 검증이 어렵다면
 
```text
필요한 데이터 규모: loan_repayments 10만 행 이상 (이번 실습의 enrollments와 비슷한 규모)
필요한 데이터 분포: 납부 완료가 대부분이고 연체 회차는 1% 안팎인 분포와, 연체가 30%인 분포를 각각 준비해 비교
비교할 SQL: 납기가 지난 미납 회차를 찾는 조회(P10-Q02)를 인덱스 전후에 똑같이 사용
비교할 지표: 계획 노드, actual rows, Buffers, Index Cond, 여러 번 실행한 시간의 평균
현재 판단 상태: 보류 (후보 1은 최종보고서 6.2의 거래 30만 건 실험에서 계획 변화를 확인)
```
 
---
 
# 14. AI를 실행 계획 리뷰어로 활용
 
AI(Claude)에게 실제 실행 결과를 전달해 인덱스를 검토하게 했다.
 
## 14-1. AI에게 전달한 정보
 
```text
업무 질문: 03·05 파일의 조회 8개 (이메일, 제목, 학생별 신청, 강의별, 강의+상태, 상태 단독, 제목순, 제목순 20개)
PostgreSQL 버전: 18.6 (Homebrew)
테이블 행 수: students 10003 / instructors 2 / courses 2003 / enrollments 100005
데이터 분포: student_id 5000 = 10행, course_id 1500 = 50행, 강의 1500 + 수강중 = 15행, 수강중 전체 = 30001행
기존 인덱스: 자동 6개 + 후보 3개의 정의, 크기, idx_scan. 그리고 smartbank DB의 인덱스 목록과 행 수
SQL: 03_baseline_explain.sql, 05_after_index_explain.sql의 SELECT 8개
EXPLAIN (ANALYZE, BUFFERS) 핵심 결과: 인덱스 생성 전 68줄, 생성 후 70줄의 전체 계획
```
 
## 14-2. AI 제안 검토
 
| AI 제안 | 수용 / 수정 / 보류 / 거절 | 실제 계획/데이터 근거 | 최종 판단 |
| --- | --- | --- | --- |
| `(course_id, status)`가 있으니 `course_id` 단독 인덱스는 만들지 않아도 된다 | 수용 | course_id만 있는 조회도 복합 인덱스를 사용했고 Buffers 736 → 52 | 추가하지 않는다 |
| `status` 단독 인덱스는 권하지 않는다 | 수용 | 수강중이 30001행(30%)이고, 전후 모두 Seq Scan에 Buffers 736으로 같음 | 추가하지 않는다 |
| `idx_performance_courses_title`은 효과가 있어도 보류하라 | 수용 | 제목 검색 34 → 3은 효과가 있지만 원래 34페이지로 작고, 제목순 전체 조회는 34 → 48로 늘어남 | 보류. 조회 빈도를 확인한 뒤 결정 |
| smartbank의 `idx_repay_status_due`는 유지할 근거가 아직 부족하다 | 수용 | 최종보고서 6.2에서 Seq Scan → Seq Scan, 0.073 → 0.081 ms | 바로 지우지는 않고, 데이터를 늘려 다시 측정할 때까지 보류 |
 
### AI가 제안한 인덱스 중 만들지 않기로 한 것이 있다면 이유
 
```text
이번 검토에서 AI가 새로 만들자고 한 인덱스는 없었다. 오히려 course_id 단독, status 단독 인덱스를 만들지 말자는 의견이었다.
course_id 단독은 복합 인덱스와 역할이 겹친다는 것을 실행 계획으로 확인했다.
status 단독은 직접 만들어 비교하지는 않았지만, 30%를 가져오는 조건이라 효과가 작을 것으로 보고 만들지 않았다.
```
 
### AI가 PostgreSQL 버전이나 데이터 분포를 무시하고 단정한 내용이 있었나요?
 
```text
버전 18.6과 데이터 분포, 실제 계획을 전달한 뒤 검토했고, 이를 무시하고 단정한 내용은 찾지 못했다.
다만 "status 조회에 Skip Scan이 선택되지 않은 이유"는 계획에 직접 나오는 내용이 아니라 해석이므로, 8번에도 해석이라고 적었다.
```
 
### AI가 만든 인덱스 제안을 실제 계획 없이 채택하면 위험한 이유
 
```text
AI는 내 데이터의 행 수와 분포를 직접 볼 수 없어서, 전달하지 않으면 일반적인 규칙으로 추천한다.
"WHERE에 나오는 컬럼에 인덱스를 만들라"는 말만 따르면 status 단독 인덱스까지 만들게 되고,
조회는 별로 나아지지 않으면서 저장 공간과 쓰기 비용만 늘 수 있다. 채택 여부는 내 DB의 계획과 Buffers로 정해야 한다.
```
 
---
 
# 15. 최종 성찰
 
```text
1. 인덱스가 필요한지 판단할 때 가장 먼저 확인할 것은
   자주 반복되는 조회의 조건이 무엇이고, 그 조건이 전체 중 몇 %의 행을 가져오는지이다.
 
2. 같은 SQL의 인덱스 전후를 비교할 때 통제해야 할 조건은
   SQL 문장, 데이터, 통계(ANALYZE), PostgreSQL 버전과 설정을 똑같이 두고 인덱스만 바꾸는 것이다.
 
3. Seq Scan이 항상 나쁜 것이 아닌 이유는
   가져올 행이 많거나 테이블이 작으면, 인덱스를 거치는 것보다 처음부터 순서대로 읽는 편이 더 싸기 때문이다.
 
4. 실행 시간 한 번보다 계획과 Buffers를 함께 보는 이유는
   같은 계획으로 같은 736페이지를 읽어도 시간이 7.5 ms와 22.2 ms로 달라질 만큼, 시간은 흔들리기 때문이다.
 
5. 내 개인 프로젝트에서 아직 인덱스를 보류한 후보가 있다면 그 이유는
   loan_repayments (status, due_date)가 720행에서는 Seq Scan 그대로여서 효과를 확인하지 못했기 때문이다.
```
 
---
 
# 16. 제출 체크리스트
 
- [x] `chapter10_answer.md`를 본인 저장소에 만들었다.
- [x] PostgreSQL 버전을 기록했다.
- [x] Chapter 07·08 기준 상태를 확인했다.
- [x] `performance_lab`의 10003 / 2 / 2003 / 100005 기준을 확인했다.
- [x] `03_baseline_explain.sql`을 후보 인덱스 생성 전에 실행했다.
- [x] 기준 실행 계획을 최소 3개 기록했다.
- [x] 후보 인덱스 3개의 근거를 작성했다.
- [x] 동일 SQL의 인덱스 전후 계획을 비교했다.
- [x] 실행 시간뿐 아니라 Scan, actual rows, Buffers, Index Cond를 확인했다.
- [x] `status` 단독 조건의 계획을 해석했다.
- [x] `ORDER BY`와 `LIMIT` 계획을 확인했다.
- [x] 인덱스 만능론 주장 2개를 반박했다.
- [x] `07_result_validation.sql`로 최종 상태를 확인했다.
- [x] 개인 프로젝트의 반복 조회 2개와 인덱스 후보를 작성했다.
- [x] AI 제안을 실제 실행 계획과 비교했다.
- [x] 핵심 캡처 3~4장만 넣었다.
- [x] 캡처에 비밀번호·개인정보가 없다.
- [x] GitHub 웹에서 Markdown과 이미지가 정상적으로 보인다.
- [x] 최종 답안을 commit/push했다.
 
---
 
# 17. LMS 제출 URL
 
내 제출 URL:
 
```text
https://github.com/han-jaesun/database-hw/blob/main/assignments/chapter10/chapter10_answer.md
```
 
