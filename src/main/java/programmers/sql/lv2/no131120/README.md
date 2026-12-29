# Lv 2. 3월에 태어난 여성 회원 목록 출력하기 (No. 131120)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/131120)

## 문제 설명

다음은 식당 리뷰 사이트의 회원 정보를 담은 `MEMBER_PROFILE` 테이블입니다. `MEMBER_PROFILE` 테이블은 다음과 같으며 `MEMBER_ID`, `MEMBER_NAME`, `TLNO`, `GENDER`, `DATE_OF_BIRTH`는 각각 회원 ID, 회원 이름, 회원 연락처, 성별, 생년월일을 의미합니다.

| COLUMN NAME | TYPE | NULLABLE |
|---|---|---|
| MEMBER_ID | VARCHAR (100) | FALSE |
| MEMBER_NAME | VARCHAR (50) | FALSE |
| TLNO | VARCHAR (50) | TRUE |
| GENDER | VARCHAR (1) | TRUE |
| DATE_OF_BIRTH | DATE | TRUE |

## 문제

`MEMBER_PROFILE` 테이블에서 생일이 3월인 여성 회원의 ID, 이름, 성별, 생년월일을 조회하는 SQL문을 작성해주세요. 이때 전화번호가 `NULL`인 경우는 출력대상에서 제외시켜 주시고, 결과는 회원ID를 기준으로 오름차순 정렬해주세요.

## 예시

`MEMBER_PROFILE` 테이블이 다음과 같을 때

| MEMBER_ID | MEMBER_NAME | TLNO | GENDER | DATE_OF_BIRTH |
|---|---|---|---|---|
| jiho92@naver.com | 이지호 | 01076432111 | W | 1992-02-12 |
| jiyoon22@hotmail.com | 김지윤 | 01032324117 | W | 1992-02-22 |
| jihoon93@hanmail.net | 김지훈 | 01023258688 | M | 1993-02-23 |
| seoyeons@naver.com | 박서연 | 01076482209 | W | 1993-03-16 |
| yoonsy94@gmail.com | 윤서연 | NULL | W | 1994-03-19 |

SQL을 실행하면 다음과 같이 출력되어야 합니다.

| MEMBER_ID | MEMBER_NAME | GENDER | DATE_OF_BIRTH |
|---|---|---|---|
| seoyeons@naver.com | 박서연 | W | 1993-03-16 |

## 주의사항

`DATE_OF_BIRTH`의 데이트 포맷이 예시와 동일해야 정답처리 됩니다.

## 풀이

```sql
SELECT 
    MEMBER_ID, 
    MEMBER_NAME, 
    GENDER, 
    DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') DATE_FORMAT
FROM MEMBER_PROFILE
WHERE MONTH(DATE_OF_BIRTH) = 3 
    AND GENDER = 'W' 
    AND TLNO IS NOT NULL
ORDER BY MEMBER_ID;
```

- 날짜 함수
    | 함수 | 설명 | 반환 타입 | 예시 결과 |
    |---|---|---|---|
    | `YEAR()` | 연도 추출 | `INT` | 1993 |
    | `MONTH()` | 월 추출 | `INT` | 3 |
    | `DAY()` | 일 추출 | `INT` | 16 |
    | `DATE_FORMAT()` | 날짜를 지정한 형식의 문자열로 변환 | `VARCHAR` | '1993-03-16' |
    - `MONTH(DATE_OF_BIRTH) = 3`: 출생 연도와 관계없이 3월생 조회
    - `DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d')`: 생년월일을 YYYY-MM-DD 형식으로 출력
- `NULL` 비교
    - `IS NOT NULL`: `NULL`이 아닌 데이터 조회
        - `TLNO != NULL`은 올바른 `NULL` 비교 방법이 아님
        - `NULL`은 `=`, `!=` 아닌 `IS NULL`, `IS NOT NULL`로 비교

## 다른 풀이

```sql
SELECT
    MEMBER_ID,
    MEMBER_NAME,
    GENDER,
    DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE DATE_FORMAT(DATE_OF_BIRTH, '%m') = '03'
    AND GENDER = 'W'
    AND TLNO IS NOT NULL
ORDER BY MEMBER_ID ASC;
```

- `DATE_FORMAT()` 월 추출 형식 비교
    | 형식 | 설명 | 반환 타입 | 결과 |
    |---|---|---|---|
    | `%m` | 월 (01~12) | `VARCHAR` | '03' |
    | `%c` | 월 (1~12) | `VARCHAR` | '3' |
    | `MONTH()` | 월을 숫자로 추출 | `INT` | 3 |
- `DATE_FORMAT()`은 문자열 반환, `MONTH()`는 정수 반환

```sql
SELECT
    MEMBER_ID,
    MEMBER_NAME,
    GENDER,
    DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE MONTH(DATE_OF_BIRTH) BETWEEN 3 AND 3
    AND GENDER = 'W'
    AND TLNO IS NOT NULL
ORDER BY MEMBER_ID ASC;
```

- `BETWEEN`: 시작값과 종료값 모두 포함하는 범위 조건
    ```sql
    컬럼 BETWEEN 시작값 AND 종료값
    ```
    - 주의: 위 문제에서는 생일이 3월인 회원을 연도와 관계없이 조회해야 하므로, 다음과 같이 작성 X. 특정 월 하나만 조회할 때는 `MONTH() = 3`이 간결
        ```sql
        WHERE DATE_OF_BIRTH BETWEEN '1993-03-01' AND '1993-03-31'
        -- 1993년 3월생만 조회
        ```
- 추천
    - 특정 월 조회: `MONTH(DATE_OF_BIRTH) = 3`
    - 월 범위 조회: `MONTH(DATE_OF_BIRTH) BETWEEN 3 AND 5` 
    - 특정 날짜 범위 조회: `DATE_OF_BIRTH BETWEEN '2026-03-01' AND '2026-03`