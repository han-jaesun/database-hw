# Chapter 08 확장 실습 답안
 
> **과제:** JOIN과 집계로 서비스 질문에 답하기
 
---
 
## 제출 전 주의
 
이 파일과 캡처 화면에는 실제 비밀번호, 전체 DB 접속 URL, API Key, 개인정보를 기록하지 않았습니다.
 
```text
GitHub 계정 또는 별칭: han-jaesun
과제 작성일: 2026-12-20 (12번 개인 프로젝트 SQL은 2026-12-23 실행)
최종 수정일: 2026-12-24
사용한 AI 도구: Claude
```
 
---
 
# 1. Chapter 07 기준 상태 확인
 
실행한 파일:
 
```text
code/chapter08/00_check_course_project.sql
```
 
## 1-1. 사전 검사 결과
 
```text
검증 메시지: Chapter 08 prerequisite check passed
 
students 행 수: 3
instructors 행 수: 2
courses 행 수: 3
enrollments 행 수: 5
 
전체 신청 건수: 5
전체 recorded_amount: 590000
활성 신청 건수: 3
활성 recorded_amount: 340000
취소 제외 신청 건수: 4
취소 제외 recorded_amount: 440000
```
 
기준값:
 
```text
students = 3
instructors = 2
courses = 3
enrollments = 5
 
전체 = 5 / 590000
활성 = 3 / 340000
취소 제외 = 4 / 440000
```
 
### 기준값이 다르면 그대로 진행하면 안 되는 이유
 
```text
이번 과제는 "내 SQL의 결과가 기준값과 같은가"로 맞고 틀림을 판단한다.
출발 데이터가 다르면 SQL이 맞아도 숫자가 달라지고, SQL이 틀려도 우연히 맞을 수 있어서
결과가 이상할 때 SQL 문제인지 데이터 문제인지 구분할 수 없다.
그래서 기준값이 다르면 멈추고 Chapter 07의 reset → 01 → 02 → 03 순서로 기준 상태를 다시 만든 뒤 시작한다.
```
 
### 증거 화면
 
![STEP 01 사전 검사 통과](./step01_prerequisite.png)
 
---
 
# 2. 업무 질문을 SQL보다 먼저 정의하기
 
## 질문 A
 
```text
업무 질문: 신청 한 건마다 어느 학생이 어떤 강의를 신청했고, 그 강의의 강사는 누구인가?
결과 한 행의 의미: 신청 한 건
포함 상태: 신청, 수강중, 완료, 취소 (전부)
제외 상태: 없음
JOIN할 테이블: enrollments, students, courses, instructors
JOIN 경로: enrollments.student_id → students.id
           enrollments.course_id → courses.id
           courses.instructor_id → instructors.id
INNER JOIN / LEFT JOIN 선택: INNER JOIN
그 이유: 신청 행은 외래키 때문에 학생과 강의가 반드시 존재한다(고아 행 0건).
         부모가 없는 신청을 보여 줄 이유가 없으므로 모두 연결되는 행만 보면 된다.
예상 행 수: 5 (신청 5건 그대로)
```
 
## 질문 B
 
```text
업무 질문: 강의별로 취소를 제외한 신청이 몇 건이고 recorded_amount 합계는 얼마인가?
결과 한 행의 의미: 강의 한 개
포함 상태: 신청, 수강중, 완료
제외 상태: 취소
JOIN할 테이블: courses, enrollments
JOIN 경로: courses.id = enrollments.course_id (취소 제외 조건은 ON에 둔다)
집계 대상: COUNT(e.id), SUM(e.recorded_amount)
예상 결과: 301 = 2건 / 200000, 302 = 2건 / 240000, 303 = 0건 / 0
```
 
## 질문 C
 
```text
업무 질문: 취소를 제외한 신청이 한 건도 없는 학생은 누구인가?
결과 한 행의 의미: 학생 한 명
포함 상태: 신청, 수강중, 완료
제외 상태: 취소
0건인 부모도 보여야 하는가: 예. 신청이 없는 학생을 찾는 것이 목적이므로 학생(부모)을 기준으로 봐야 한다.
NULL을 어떻게 해석할 것인가: LEFT JOIN 후 e.id가 NULL이면 "연결된 취소 제외 신청이 없다"는 뜻이다.
예상 결과: 박서연 1명 (유일한 신청 1004가 취소)
```
 
---
 
# 3. INNER JOIN과 다중 JOIN
 
## 3-1. 신청 한 건마다 학생 이름과 강의 제목 조회
 
실행 전 예상:
 
```text
결과 한 행 = 신청 한 건
예상 행 수 = 5
JOIN 경로 = enrollments → students, enrollments → courses
```
 
내가 실행한 SQL:
 
```sql
SELECT e.id AS enrollment_id, s.name AS student_name, c.title AS course_title,
       e.status, e.recorded_amount
FROM course_project.enrollments AS e
JOIN course_project.students AS s ON e.student_id = s.id
JOIN course_project.courses AS c ON e.course_id = c.id
ORDER BY e.id;
```
 
실제 결과:
 
```text
실제 행 수: 5
예상과 일치 여부: 일치
(1001 김민지 / 1002 김민지 / 1003 이준호 / 1004 박서연 / 1005 이준호)
```
 
### 학생 이름이 여러 번 보이는 것이 중복 오류가 아닐 수 있는 이유
 
```text
결과 한 행은 학생이 아니라 "신청 한 건"이다.
김민지는 신청이 2건(1001, 1002)이라 이름이 두 줄에 나온다. 같은 학생의 서로 다른 신청이므로 오류가 아니다.
학생 1명 : 신청 N건(1:N)이어서 JOIN하면 부모 쪽 값이 자식 수만큼 반복된다.
```
 
## 3-2. 학생·강의·강사까지 연결
 
```text
결과 한 행 = 신청 한 건
강사까지 가는 JOIN 경로 = enrollments → courses(course_id) → instructors(courses.instructor_id)
```
 
```sql
SELECT e.id AS enrollment_id, s.name AS student_name, c.title AS course_title,
       i.name AS instructor_name, e.status, e.recorded_amount
FROM course_project.enrollments AS e
JOIN course_project.students AS s ON e.student_id = s.id
JOIN course_project.courses AS c ON e.course_id = c.id
JOIN course_project.instructors AS i ON c.instructor_id = i.id
ORDER BY e.id;
```
 
실제 행 수:
 
```text
5 (JOIN 후에도 신청 5건 그대로. 각 신청에서 학생·강의·강사가 모두 정확히 1개씩 연결되기 때문)
```
 
### 증거 화면
 
![STEP 03 다중 JOIN 결과](./step03_inner_join.png)
 
---
 
# 4. LEFT JOIN과 0건 표현
 
## 4-1. 강의별 취소 제외 신청 수
 
신청이 없는 강의도 결과에 남도록 작성합니다.
 
실행 전:
 
```text
결과 한 행 = 강의 한 개
강의 303의 예상 실제 신청 수 = 0 (유일한 신청 1004가 취소)
강의 303의 예상 고유 학생 수 = 0
강의 303의 예상 recorded_amount = 0
```
 
내 SQL:
 
```sql
SELECT c.id AS course_id, c.title,
       COUNT(e.id) AS enrollment_count,
       COUNT(DISTINCT e.student_id) AS student_count,
       COALESCE(SUM(e.recorded_amount), 0) AS total_recorded_amount
FROM course_project.courses AS c
LEFT JOIN course_project.enrollments AS e
       ON c.id = e.course_id AND e.status <> '취소'
GROUP BY c.id, c.title
ORDER BY c.id;
```
 
실제 결과:
 
```text
강의 301: 2건 / 고유 학생 2명 / 200000
강의 302: 2건 / 고유 학생 2명 / 240000
강의 303: 0건 / 고유 학생 0명 / 0
```
 
## 4-2. `COUNT(*)`와 `COUNT(e.id)` 비교
 
강의 303을 기준으로 작성합니다.
 
```text
COUNT(*) 결과: 1
COUNT(e.id) 결과: 0
COUNT(DISTINCT e.student_id) 결과: 0
```
 
### 왜 `COUNT(*) = 1`인데 실제 신청 수는 0일 수 있나요?
 
```text
LEFT JOIN은 연결되는 신청이 없어도 부모(강의 303) 행을 남기고 신청 쪽 열을 NULL로 채운 한 줄을 만든다.
COUNT(*)는 이 "빈 한 줄"도 한 행으로 세기 때문에 1이 나온다.
실제 신청은 한 건도 없다.
```
 
### 자식 사건 수를 셀 때 `COUNT(child.id)`가 더 적절한 이유
 
```text
COUNT(e.id)는 NULL이 아닌 값만 센다. 신청이 없어서 NULL로 채워진 줄은 세지 않으므로
"실제 신청한 사건이 몇 건인가"가 정확히 나온다. 자식 사건 수를 묻는 질문에는 자식의 id를 세는 것이 맞다.
```
 
---
 
# 5. `LEFT JOIN`에서 `ON`과 `WHERE` 조건 비교
 
취소 제외 신청만 연결한다고 가정합니다.
 
## 5-1. 조건을 `ON`에 둔 경우
 
```sql
SELECT s.id, s.name, COUNT(e.id) AS non_cancelled_count
FROM course_project.students AS s
LEFT JOIN course_project.enrollments AS e
       ON s.id = e.student_id AND e.status <> '취소'
GROUP BY s.id, s.name
ORDER BY s.id;
```
 
```text
결과 학생 수: 3
박서연 포함 여부: 포함 (신청 0건으로 표시)
```
 
## 5-2. 조건을 `WHERE`에 둔 경우
 
```sql
SELECT s.id, s.name, COUNT(e.id) AS non_cancelled_count
FROM course_project.students AS s
LEFT JOIN course_project.enrollments AS e
       ON s.id = e.student_id
WHERE e.status <> '취소'
GROUP BY s.id, s.name
ORDER BY s.id;
```
 
```text
결과 학생 수: 2
박서연 포함 여부: 제외됨
```
 
## 5-3. 차이 설명
 
```text
ON 조건이 LEFT JOIN의 오른쪽 연결 대상을 제한하는 방식:
JOIN 하는 도중에 "신청 중 취소가 아닌 것만 연결 후보로 삼아라"고 제한한다.
연결할 것이 없으면 부모(학생) 행은 그대로 남고 신청 쪽만 NULL이 된다.
 
WHERE 조건이 JOIN 이후 결과 행을 제거하는 방식:
먼저 연결을 다 끝낸 뒤 완성된 결과 행을 하나씩 검사해서 조건을 만족하지 않는 행을 지운다.
 
이번 사례에서 ON = 3명, WHERE = 2명이 되는 이유:
박서연의 유일한 신청은 취소다.
ON 방식에서는 그 신청이 연결 후보에서 빠지고 박서연 행이 NULL과 함께 남아 3명이 된다.
WHERE 방식에서는 박서연이 취소 신청과 연결된 뒤 "status <> '취소'"에서 걸러져 행 자체가 사라져 2명이 된다.
즉 WHERE에 오른쪽 테이블 조건을 두면 LEFT JOIN이 사실상 INNER JOIN처럼 동작한다.
```
 
---
 
# 6. 신청이 없는 학생 찾기 — 두 방법 비교
 
## 방법 1. `LEFT JOIN ... IS NULL`
 
```sql
SELECT s.id, s.name
FROM course_project.students AS s
LEFT JOIN course_project.enrollments AS e
       ON s.id = e.student_id AND e.status <> '취소'
WHERE e.id IS NULL;
```
 
## 방법 2. `NOT EXISTS`
 
```sql
SELECT s.id, s.name
FROM course_project.students AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM course_project.enrollments AS e
    WHERE e.student_id = s.id AND e.status <> '취소'
);
```
 
```text
방법 1 결과: 103 박서연 (1명)
방법 2 결과: 103 박서연 (1명)
두 결과가 같은가: 같다
찾아진 학생: 박서연
```
 
### 두 방식의 공통 의미를 자신의 말로 설명
 
```text
둘 다 "취소가 아닌 신청과 짝이 되지 못한 학생"을 찾는다.
LEFT JOIN 방식은 일단 다 붙여 보고 짝이 없어 NULL이 된 학생을 고르고,
NOT EXISTS 방식은 학생마다 "그 학생의 취소 제외 신청이 있는가?"를 물어서 없는 학생을 고른다.
동아리 명단에서 "회비 낸 사람 명단에 이름이 없는 사람"을 찾는 것과 같다.
```
 
---
 
# 7. 기본 집계 검산
 
다음 결과를 직접 확인합니다.
 
| 분석 범위 | 예상 건수 | 실제 건수 | 예상 금액 | 실제 금액 | 일치? |
| --- | ---: | ---: | ---: | ---: | --- |
| 전체 신청 | 5 | 5 | 590000 | 590000 | 일치 |
| 활성 신청 | 3 | 3 | 340000 | 340000 | 일치 |
| 취소 제외 | 4 | 4 | 440000 | 440000 | 일치 |
| 취소 | 1 | 1 | 150000 | 150000 | 일치 |
 
## 7-1. 전체 평균 `recorded_amount`
 
```text
예상 평균: 118000 (590000 ÷ 5)
실제 평균: 118000.00
```
 
## 7-2. 취소 제외 평균
 
```text
예상 평균: 110000 (440000 ÷ 4)
실제 평균: 110000.00
```
 
### `recorded_amount`를 실제 회계 매출이라고 부르면 안 되는 이유
 
```text
recorded_amount는 신청할 때 기록해 둔 금액일 뿐이다.
이 프로젝트에는 결제 승인·실패·환불이 없어서 실제로 돈이 들어왔는지 알 수 없다.
취소된 신청(1004)도 150000이 그대로 남아 있어 전체 합 590000은 매출이 아니라 "신청 기록 금액 합계"다.
```
 
---
 
# 8. `GROUP BY`, `HAVING`, `FILTER`
 
## 8-1. 상태별 신청 건수
 
```sql
SELECT status, COUNT(*) AS enrollment_count, SUM(recorded_amount) AS recorded_amount_total
FROM course_project.enrollments
GROUP BY status
ORDER BY CASE status WHEN '신청' THEN 1 WHEN '수강중' THEN 2 WHEN '완료' THEN 3 WHEN '취소' THEN 4 END;
```
 
결과:
 
```text
신청: 2건 / 240000
수강중: 1건 / 100000
완료: 1건 / 100000
취소: 1건 / 150000
상태별 합계: 5건 / 590000
```
 
### 상태별 건수 합이 전체 신청 5건과 맞는지 검산
 
```text
2 + 1 + 1 + 1 = 5건으로 전체 신청 5건과 같다.
금액도 240000 + 100000 + 100000 + 150000 = 590000으로 전체 합계와 같다.
상태가 4가지로만 나뉘고 어느 상태에도 속하지 않는 행이 없다는 뜻이다.
```
 
## 8-2. 강의별 취소 제외 신청 수와 금액
 
```sql
SELECT c.id AS course_id, c.title,
       COUNT(e.id) AS enrollment_count,
       COALESCE(SUM(e.recorded_amount), 0) AS total_recorded_amount
FROM course_project.courses AS c
LEFT JOIN course_project.enrollments AS e
       ON c.id = e.course_id AND e.status <> '취소'
GROUP BY c.id, c.title
ORDER BY c.id;
```
 
```text
강의 301: 2건 / 200000
강의 302: 2건 / 240000
강의 303: 0건 / 0
강의별 합계를 다시 더한 값: 4건 / 440000
전체 취소 제외 기준 440000과 일치 여부: 일치
```
 
## 8-3. `HAVING` 사용
 
취소 제외 신청이 2건 이상인 강의를 조회합니다.
 
```sql
SELECT c.id AS course_id, c.title, COUNT(e.id) AS non_cancelled_count
FROM course_project.courses AS c
JOIN course_project.enrollments AS e ON c.id = e.course_id
WHERE e.status <> '취소'
GROUP BY c.id, c.title
HAVING COUNT(e.id) >= 2
ORDER BY c.id;
```
 
```text
예상 강의 수: 2 (301, 302)
실제 강의 수: 2 (301, 302)
(WHERE는 묶기 전에 취소를 걸러 내고, HAVING은 묶은 뒤 건수가 2 이상인 묶음만 남긴다)
```
 
---
 
# 9. 과대 집계 오류 직접 관찰
 
강사 201의 강의 가격 합계를 구한다고 가정합니다.
 
## 9-1. 신청까지 JOIN해서 잘못 집계한 결과
 
```sql
SELECT SUM(c.price) AS wrong_price_sum
FROM course_project.instructors AS i
JOIN course_project.courses AS c ON i.id = c.instructor_id
JOIN course_project.enrollments AS e ON c.id = e.course_id
WHERE i.id = 201;
```
 
```text
강사 201 잘못된 가격 합계: 440000
```
 
본문 기준:
 
```text
440000
```
 
## 9-2. 강의 수준에서 올바르게 집계
 
```sql
SELECT SUM(price) AS correct_price_sum
FROM course_project.courses
WHERE instructor_id = 201;
```
 
```text
강사 201 올바른 가격 합계: 220000
```
 
본문 기준:
 
```text
220000
```
 
## 9-3. 왜 두 결과가 달라졌나요?
 
```text
JOIN 전 강의 행 수: 2 (강의 301, 302)
JOIN 후 강의가 반복된 이유: 강의 하나에 신청이 여러 건 붙어 있어서(301은 1001·1003, 302는 1002·1005)
                            신청 수만큼 강의 행이 복사되어 4행이 되었다.
SUM이 무엇을 반복해서 더했는가: 강의 가격을 신청 수만큼 반복해서 더했다.
                                (100000×2 + 120000×2 = 440000)
```
 
### `SUM(DISTINCT c.price)`를 일반적인 해결책으로 사용하면 안 되는 이유
 
```text
DISTINCT는 "강의"가 아니라 "가격 숫자"의 중복을 지운다.
서로 다른 두 강의의 가격이 우연히 같으면(예: 둘 다 100000) 한 강의의 가격이 사라져 합계가 틀린다.
이번 데이터에서는 가격이 모두 달라 우연히 맞을 뿐이다.
올바른 해결은 JOIN 전에 강의 수준에서 집계하거나 강의 행이 반복되지 않게 질문 단위를 맞추는 것이다.
```
 
### 증거 화면
 
![STEP 09 과대 집계 비교](./step09_over_aggregation.png)
 
---
 
# 10. 상세 결과 ↔ 집계 결과 교차 검산
 
강의 하나를 선택합니다.
 
```text
선택한 course_id: 301
강의 제목: 데이터베이스 입문
```
 
## 10-1. 상세 신청 행 조회
 
```sql
SELECT e.id AS enrollment_id, s.name AS student_name, e.status, e.recorded_amount
FROM course_project.enrollments AS e
JOIN course_project.students AS s ON e.student_id = s.id
WHERE e.course_id = 301 AND e.status <> '취소'
ORDER BY e.id;
```
 
```text
상세 행 수: 2 (1001 김민지 완료 100000 / 1003 이준호 수강중 100000)
상세 recorded_amount를 직접 더한 값: 200000
```
 
## 10-2. 집계 SQL
 
```sql
SELECT COUNT(*) AS enrollment_count, SUM(recorded_amount) AS total_recorded_amount
FROM course_project.enrollments
WHERE course_id = 301 AND status <> '취소';
```
 
```text
집계 건수: 2
집계 금액: 200000
```
 
## 10-3. 비교
 
```text
상세 행 수와 COUNT 결과 일치 여부: 일치 (2 = 2)
상세 금액 합과 SUM 결과 일치 여부: 일치 (200000 = 200000)
다르다면 원인: 해당 없음
(8-2의 강의 301 결과 2건 / 200000과도 같다)
```
 
---
 
# 11. 자동 완료 게이트
 
실행한 파일:
 
```text
code/chapter08/03_join_aggregation_validation.sql
```
 
```text
최종 검증 메시지: Chapter 08 join and aggregation validation passed
```
 
기대 메시지:
 
```text
Chapter 08 join and aggregation validation passed
```
 
![STEP 11 자동 검증 통과](./step11_validation.png)
 
### 자동 검증이 통과했어도 사람이 SQL 의미를 설명해야 하는 이유
 
```text
자동 검증은 숫자가 기준값과 같은지만 확인한다.
그 SQL이 질문에 맞는 JOIN 경로와 상태 범위를 골랐는지, 왜 그 숫자가 나왔는지는 알려 주지 않는다.
의미를 이해하지 못하면 개인 프로젝트처럼 기준값이 없는 새 테이블에서는 같은 실수(과대 집계, WHERE로 LEFT JOIN 무력화)를 해도 알아챌 수 없다.
```
 
---
 
# 12. 개인 프로젝트 업무 질문 3개 만들기
 
Chapter 07에서 작성한 개인 프로젝트(SmartBankCore)를 사용합니다.
실행 환경: 본인 PC PostgreSQL 18, 데이터베이스 `smartbank` (schema `public`), 2026-12-23 실행.
 
| 질문 ID | 업무 질문 | 결과 한 행 | 포함/제외 범위 | JOIN 경로 | 집계 대상 | 검산 방법 |
| --- | --- | --- | --- | --- | --- | --- |
| P08-Q01 | 고객별로 계좌가 몇 개이고 총 잔액은 얼마인가? 계좌가 없는 고객도 보고 싶다. | 고객 한 명 | 모든 고객 포함, 계좌 상태 제한 없음 | customers LEFT JOIN accounts (accounts.customer_id = customers.customer_id) | COUNT(a.account_no), SUM(a.balance) | 고객별 계좌 수 합 = accounts 행 수, 고객별 잔액 합 = accounts 전체 잔액 합 |
| P08-Q02 | 상품별로 계좌 수·예치 잔액과 대출 건수·대출 잔액은 얼마인가? | 상품 한 개 | 계좌·대출이 없는 상품도 포함(0으로 표시) | products 기준, 계좌와 대출은 각각 서브쿼리로 집계 | COUNT·SUM(accounts), COUNT·SUM(loans) | 상품별 계좌 수 합 = accounts 행 수, 대출 건수 합 = loans 행 수 |
| P08-Q03 | 거래가 한 건도 없는 계좌는 어느 것인가? | 계좌 한 개 | 모든 계좌 | accounts LEFT JOIN transactions (transactions.account_no = accounts.account_no) | 없음 (IS NULL 찾기) | NOT EXISTS 결과와 같은지, 거래 있는 계좌 수 + 없는 계좌 수 = 전체 계좌 수 |
 
## 12-1. 질문 1 SQL
 
```sql
SELECT c.customer_id,
       COUNT(a.account_no) AS account_count,
       COALESCE(SUM(a.balance), 0) AS total_balance
FROM customers AS c
LEFT JOIN accounts AS a ON a.customer_id = c.customer_id
GROUP BY c.customer_id
ORDER BY c.customer_id;
```
 
검산 SQL:
 
```sql
SELECT COUNT(*) AS customer_rows,
       SUM(account_count) AS sum_account_count,
       (SELECT COUNT(*) FROM accounts) AS accounts_rows,
       SUM(total_balance) AS sum_total_balance,
       (SELECT SUM(balance) FROM accounts) AS accounts_balance
FROM (
    SELECT c.customer_id, COUNT(a.account_no) AS account_count,
           COALESCE(SUM(a.balance), 0) AS total_balance
    FROM customers AS c
    LEFT JOIN accounts AS a ON a.customer_id = c.customer_id
    GROUP BY c.customer_id
) AS q;
```
 
```text
예상 결과: 고객 수(150명)만큼 행이 나오고, 계좌 없는 고객은 0개 / 0원으로 남는다.
          LEFT JOIN이라 COUNT(*)가 아니라 COUNT(a.account_no)로 계좌를 센다.
실제 결과: 고객 150행
검산 결과: 고객별 계좌 수 합 232 = accounts 행 수 232 (일치)
          고객별 잔액 합 3,400,963,033 = accounts 전체 잔액 3,400,963,033 (일치)
          → JOIN 때문에 계좌가 중복되거나 빠진 곳이 없다.
```
 
## 12-2. 질문 2 SQL
 
```sql
SELECT p.product_code,
       (SELECT COUNT(*) FROM accounts AS a WHERE a.product_code = p.product_code) AS account_count,
       (SELECT COALESCE(SUM(a.balance), 0) FROM accounts AS a WHERE a.product_code = p.product_code) AS deposit_total,
       (SELECT COUNT(*) FROM loans AS l WHERE l.product_code = p.product_code) AS loan_count,
       (SELECT COALESCE(SUM(l.loan_balance), 0) FROM loans AS l WHERE l.product_code = p.product_code) AS loan_balance_total
FROM products AS p
ORDER BY p.product_code;
```
 
검산 SQL:
 
```sql
SELECT SUM(account_count) AS sum_accounts, (SELECT COUNT(*) FROM accounts) AS accounts_rows,
       SUM(loan_count) AS sum_loans, (SELECT COUNT(*) FROM loans) AS loans_rows
FROM (
    SELECT p.product_code,
           (SELECT COUNT(*) FROM accounts AS a WHERE a.product_code = p.product_code) AS account_count,
           (SELECT COUNT(*) FROM loans AS l WHERE l.product_code = p.product_code) AS loan_count
    FROM products AS p
) AS q;
```
 
```text
예상 결과: 상품마다 한 행(9개). accounts와 loans를 한 번에 JOIN하면 계좌 수 × 대출 수만큼 행이 부풀기 때문에
          각각 따로 센다(이번 과제 9번의 과대 집계와 같은 원리).
실제 결과: 9행
  D001  계좌 134 / 예치 2,695,875,550 / 대출 0
  D002  계좌 16  / 예치   614,387,483 / 대출 0
  D009  계좌 0   / 예치 0             / 대출 0   (가입 계좌가 없어도 0으로 남음)
  L001  계좌 0 / 대출 13건 / 대출 잔액 143,311,115
  L002  계좌 0 / 대출 14건 / 대출 잔액  20,415,346
  L003  계좌 0 / 대출 4건  / 대출 잔액 322,551,002
  S001  계좌 59 / 예치 65,800,000 / 대출 0
  S002  계좌 11 / 예치 10,500,000 / 대출 0
  S003  계좌 12 / 예치 14,400,000 / 대출 0
검산 결과: 상품별 계좌 수 합 232 = accounts 행 수 232 (일치)
          상품별 대출 건수 합 31 = loans 행 수 31 (일치)
          상품별 예치 잔액 합 3,400,963,033 = 질문 1의 accounts 전체 잔액과 일치
          대출 상품(L)에는 계좌가, 예금·적금 상품(D, S)에는 대출이 0건이라
          "대출 상품으로 계좌 개설 금지, 예금 상품으로 대출 금지" 트리거 규칙과도 맞는다.
```
 
## 12-3. 질문 3 SQL
 
```sql
SELECT a.account_no
FROM accounts AS a
LEFT JOIN transactions AS t ON t.account_no = a.account_no
WHERE t.account_no IS NULL;
```
 
검산 SQL:
 
```sql
SELECT
    (SELECT COUNT(*) FROM accounts AS a LEFT JOIN transactions AS t ON t.account_no = a.account_no
      WHERE t.account_no IS NULL) AS no_txn_left_join,
    (SELECT COUNT(*) FROM accounts AS a
      WHERE NOT EXISTS (SELECT 1 FROM transactions AS t WHERE t.account_no = a.account_no)) AS no_txn_not_exists,
    (SELECT COUNT(DISTINCT account_no) FROM transactions) AS accounts_with_txn,
    (SELECT COUNT(*) FROM accounts) AS accounts_rows;
```
 
```text
예상 결과: 거래가 없는 계좌의 번호 목록 (0행일 수도 있다)
실제 결과: 4개 계좌
검산 결과: LEFT JOIN 방식 4 = NOT EXISTS 방식 4 (일치)
          거래 있는 계좌 228 + 거래 없는 계좌 4 = 전체 계좌 232 (일치)
          → 이번 과제 6번(신청이 없는 학생 찾기)과 같은 방식으로 두 방법의 결과가 같았다.
```
 
---
 
# 13. AI를 JOIN·집계 리뷰어로 활용
 
## 13-1. 내가 AI에게 전달한 질문
 
템플릿과 과제 안내를 전달하고 대화로 진행했다. 요청한 내용을 정리하면 다음과 같다.
 
```text
1. 첨부한 Chapter 08 템플릿의 질문에 맞는 JOIN·집계 SQL을 하나씩 실행할 수 있게 작성해 줘.
2. 내가 실행한 결과 화면을 보고 예상 결과와 맞는지 확인해 줘.
3. 개인 프로젝트(SmartBankCore)용 질문과 SQL, 검산 SQL도 만들어 줘.
```
 
## 13-2. 내 SQL과 AI SQL 비교
 
AI(Claude)가 SQL 초안을 작성했고, 나는 그 SQL을 DBeaver에서 실행해 기준값·검산 결과로 확인했다.
 
| 검토 항목 | 내 판단/SQL | AI 제안 | 최종 선택 | 이유 |
| --- | --- | --- | --- | --- |
| 결과 한 행 | 질문마다 신청 한 건 / 강의 한 개 / 학생 한 명이 맞는지 확인 | 같은 기준으로 SQL 작성 | AI SQL 사용 | 3-1에서 학생 이름이 두 번 나와도 신청 단위라 정상임을 확인 |
| 상태 범위 | 취소 제외 = 신청·수강중·완료 | `e.status <> '취소'` | 사용 | status가 CHECK로 4가지만 허용되어 `<> '취소'`와 같은 범위 |
| JOIN 경로 | enrollments → students / courses → instructors | 같은 경로 | 사용 | 3-2 결과 5행, 고아 관계 0 |
| INNER/LEFT 선택 | 0건 부모가 보여야 하면 LEFT | 취소 조건을 ON에 둠 | 사용 | 5-2(WHERE)와 비교해 박서연이 사라지는 것을 직접 확인 |
| COUNT 대상 | 자식 사건 수는 자식 id | `COUNT(e.id)` | 사용 | 강의 303에서 COUNT(*) = 1, COUNT(e.id) = 0 |
| 과대 집계 위험 | 강의 가격은 강의 수준에서 합산 | 9-2처럼 신청을 JOIN하지 않음 | 사용 | 9-1(440000)과 9-2(220000) 비교 |
| 상세 검산 방법 | 상세 행 합 = 집계 결과 | 개인 프로젝트에도 검산 SQL을 따로 작성 | 사용 | SmartBankCore에서 232 = 232, 31 = 31, 228 + 4 = 232 확인 |
 
### AI가 만든 SQL에서 발견한 위험 또는 확인한 점
 
```text
1. 처음에 SQLite 파일(smartbank.db)에 연결해 실행해서 오류가 났고, PostgreSQL의 smartbank DB로 바꿔 다시 실행했다.
   SQL이 맞아도 어느 DB에서 실행하는지 확인해야 한다.
2. SUM(DISTINCT c.price)는 가격이 같은 서로 다른 강의가 있으면 하나를 지워 버리므로 해결책으로 쓰지 않았다(교재 README 주의사항).
```
 
### AI SQL이 실행 성공했다고 바로 정답이라고 할 수 없는 이유
 
```text
오류 없이 실행되는 것과 질문에 맞는 숫자를 내는 것은 다르다.
9-1은 문법 오류 없이 440000을 내지만 실제 가격 합계(220000)와 다르다.
그래서 AI SQL도 결과 한 행의 의미, 상태 범위를 확인하고, 상세 결과·전체 합계와 맞춰 본 뒤에만 정답으로 썼다.
```
 
---
 
# 14. 최종 성찰
 
```text
1. JOIN SQL을 작성하기 전에 가장 먼저 정해야 하는 것은
   결과 한 행이 무엇을 뜻하는지(신청 한 건인지, 강의 한 개인지, 학생 한 명인지)이다.
 
2. LEFT JOIN에서 COUNT(*) 대신 COUNT(child.id)를 검토해야 하는 이유는
   자식이 없어도 LEFT JOIN이 NULL로 채운 한 줄을 만들고, COUNT(*)는 그 줄까지 세서 0건을 1건으로 잘못 보여 주기 때문이다.
 
3. ON과 WHERE 조건 위치가 중요한 이유는
   ON은 연결 대상만 제한해서 부모 행을 남기고, WHERE는 JOIN 후 행을 지워서 0건인 부모(박서연)가 사라질 수 있기 때문이다.
 
4. 여러 1:N 관계를 JOIN한 뒤 바로 SUM하면 위험한 이유는
   부모 행이 자식 수만큼 반복되어 같은 값을 여러 번 더하게 되고, 합계가 실제보다 부풀어 오르기 때문이다.
 
5. 집계 결과를 신뢰하기 전에 가장 좋은 검산 방법 중 하나는
   집계 결과의 건수와 금액을 상세 행을 직접 조회해서 세고 더한 값과 맞춰 보는 것이다.
```
 
---
 
# 15. 제출 체크리스트
 
- [x] `chapter08_answer.md`를 본인 저장소에 만들었다.
- [x] `00_check_course_project.sql`이 통과했다.
- [x] 업무 질문마다 결과 한 행을 먼저 정의했다.
- [x] INNER JOIN과 다중 JOIN을 실행했다.
- [x] LEFT JOIN에서 0건 부모를 확인했다.
- [x] `COUNT(*)`와 `COUNT(child.id)` 차이를 설명했다.
- [x] ON과 WHERE 조건 위치 차이를 직접 비교했다.
- [x] `LEFT JOIN ... IS NULL`과 `NOT EXISTS`를 비교했다.
- [x] 전체/활성/취소 제외 기준값을 직접 검산했다.
- [x] `GROUP BY`, `HAVING`을 사용했다.
- [x] 과대 집계 오류와 수정 결과를 비교했다.
- [x] 상세 결과와 집계 결과를 교차 검산했다.
- [x] `03_join_aggregation_validation.sql`이 통과했다.
- [x] 개인 프로젝트 업무 질문 3개를 작성했다.
- [x] AI SQL을 실행 성공 여부가 아니라 의미와 검산 결과로 평가했다.
- [x] 핵심 캡처는 3~4장 정도만 사용했다.
- [x] 비밀번호·개인정보·비밀정보가 없다.
- [x] GitHub 웹에서 Markdown과 이미지가 정상적으로 보인다.
- [x] 최종 답안을 commit/push했다.
 
---
 
# 16. LMS 제출 URL
 
내 제출 URL:
 
```text
https://github.com/han-jaesun/database-hw/blob/main/assignments/chapter08/chapter08_answer.md
```
 
