# Lv 2. 입양 시각 구하기(1) (No. 59412)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/59412)

## 문제 설명

`ANIMAL_OUTS` 테이블은 동물 보호소에서 입양 보낸 동물의 정보를 담은 테이블입니다. `ANIMAL_OUTS` 테이블 구조는 다음과 같으며, `ANIMAL_ID`, `ANIMAL_TYPE`, `DATETIME`, `NAME`, `SEX_UPON_OUTCOME`는 각각 동물의 아이디, 생물 종, 입양일, 이름, 성별 및 중성화 여부를 나타냅니다.

| NAME | TYPE | NULLABLE |
|---|---|---|
| ANIMAL_ID | VARCHAR (N) | FALSE |
| ANIMAL_TYPE | VARCHAR (N) | FALSE |
| DATETIME | DATETIME | FALSE |
| NAME | VARCHAR (N) | TRUE |
| SEX_UPON_OUTCOME | VARCHAR (N) | FALSE |

보호소에서는 몇 시에 입양이 가장 활발하게 일어나는지 알아보려 합니다. 09:00부터 19:59까지, 각 시간대별로 입양이 몇 건이나 발생했는지 조회하는 SQL문을 작성해주세요. 이때 결과는 시간대 순으로 정렬해야 합니다.

## 예시

SQL문을 실행하면 다음과 같이 나와야 합니다.

| HOUR | COUNT |
|---|---|
| 9 | 1 |
| 10 | 2 |
| 11 | 13 |
| 12 | 10 |
| 13 | 14 |
| 14 | 9 |
| 15 | 7 |
| 16 | 10 |
| 17 | 12 |
| 18 | 16 |
| 19 | 2 |

## 풀이

```sql
SELECT EXTRACT(HOUR FROM DATETIME) AS HOUR,
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
WHERE EXTRACT(HOUR FROM DATETIME) BETWEEN 9 AND 19
GROUP BY EXTRACT(HOUR FROM DATETIME)
ORDER BY HOUR;
```

- `EXTRACT(추출 단위 FROM 날짜·시간 값)`: 날짜·시간 데이터에서 연도, 월, 일, 시간 등의 특정 부분을 추출하는 표준 SQL 함수. 숫자 값을 반환하므로 `BETWEEN` 조건에서도 문자열 `'9'`, `'19'`가 아닌 숫자 `9`, `19`를 사용하는 것이 적절
    - 괄호 안에 들어가는 값
        1. 추출 단위

            | 추출 단위 | 의미 | 예시 |
            |---|---|---|
            | `YEAR` | 연도 | `EXTRACT(YEAR FROM DATETIME)` |
            | `MONTH` | 월 | `EXTRACT(MONTH FROM DATETIME)` |
            | `DAY` | 일 | `EXTRACT(DAY FROM DATETIME)` |
            | `HOUR` | 시 | `EXTRACT(HOUR FROM DATETIME)` |
            | `MINUTE` | 분 | `EXTRACT(MINUTE FROM DATETIME)` |
            | `SECOND` | 초 | `EXTRACT(SECOND FROM DATETIME)` |
        2. 날짜·시간 값

            | 구분 | 설명 | 예시 |
            |------|------|------|
            | 컬럼명 | 날짜·시간 정보를 가진 컬럼 | `DATETIME` |
            | 컬럼의 자료형 | 날짜·시간 정보를 저장하는 자료형 | `DATE`, `TIME`, `DATETIME`, `TIMESTAMP` |
            | 문자열 | 날짜·시간 형식으로 작성한 문자열 | `'2026-12-14 09:30:00'` |
            | 표현식 | 날짜·시간 값을 반환하는 함수나 연산식 | `NOW()`, `DATE_ADD(DATETIME, INTERVAL 1 DAY)` | 
    - 반환 자료형: 숫자형(단, 추출 단위 및 DBMS에 따라 구체적인 숫자형은 상이할 수 있음)

## 다른 풀이

```sql
SELECT EXTRACT(HOUR FROM DATETIME) AS HOUR,
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
GROUP BY EXTRACT(HOUR FROM DATETIME)
HAVING HOUR BETWEEN 9 AND 19
ORDER BY HOUR;
```

1. `GROUP BY`: 그룹 생성
2. `HAVING`: 그룹화(`GROUP BY`)한 결과에 조건 적용하여, 특정 그룹만 조회
- `WHERE` vs `HAVING`
    | 구분 | WHERE | HAVING |
    |---|---|---|
    | 실행 시점 | `GROUP BY` 이전 | `GROUP BY` 이후 |
    | 필터링 대상 | 개별 행 | 그룹화된 결과 |
    | 집계 함수 사용 | 직접 사용 불가 | 사용 가능 |
    | 주요 용도 | 원본 데이터 조건 | 집계 결과 조건 |
    - `WHERE`: 
        - `GROUP BY` 실행 전에 9시부터 19시까지의 데이터만 필터링
        - 불필요한 시간대의 데이터를 그룹화하지 않아도 됨
        - 그룹화 이전에 필터링 가능한 조건이라면 일반적으로 `WHERE` 사용이 적절
    - `HAVING`:
        - `GROUP BY`로 전체 시간대를 그룹화한 후 조건에 맞는 그룹만 조회
        - 집계 결과를 기준으로 필터링 시 사용
        - `SELECT`에서 지정한 별칭 `HOUR` 사용 가능(MySQL 기준)
    - 참고
        - SQL의 논리적 실행 순서: `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`
        - MySQL에서는 `HAVING`에서 `SELECT` 별칭 사용 가능하나, 표준 SQL에서는 일반적으로 허용되지 않음
        - DBMS 간 호환성 고려 시 원본 표현식이나 서브쿼리를 활용하는 것을 추천

```sql
SELECT HOUR(DATETIME) AS HOUR, 
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
WHERE HOUR(DATETIME) BETWEEN 9 AND 19
GROUP BY HOUR(DATETIME)
ORDER BY HOUR;
```

- `HOUR(날짜·시간 값)`: 날짜·시간 값에서 시간 부분을 추출하는 MySQL 함수
    - 괄호 안에 들어가는 값
        | 구분 | 설명 | 예시 |
        |------|------|------|
        | 컬럼명 | 시간 정보를 가진 컬럼 | `DATETIME` |
        | 컬럼의 자료형 | 시간 정보를 저장하는 자료형 | `TIME`, `DATETIME`, `TIMESTAMP` |
        | 문자열 | 날짜·시간 또는 시간 형식의 문자열 | `'09:30:00'`, `'2026-12-14 09:30:00'` |
        | 표현식 | 날짜·시간 값을 반환하는 함수나 연산식 | `NOW()` |
    - 반환 자료형: 정수형
    - 예시 
        ```sql
        SELECT HOUR('2026-12-14 09:30:00');
        -- 결과: 9

        SELECT HOUR('15:45:30');
        -- 결과: 15

        SELECT HOUR('25:30:00');
        -- 결과: 25

        SELECT HOUR(NOW());
        -- 현재 날짜·시간의 시간 부분 반환
        ```
        - 일반적인 시각은 0~23시이나, MySQL의 `TIME` 자료형은 경과 시간도 표현할 수 있어 23을 초과하는 시간도 추출 가능

```sql
SELECT HOUR(DATETIME) AS HOUR, 
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
GROUP BY HOUR
HAVING HOUR BETWEEN 9 AND 19
ORDER BY HOUR;
```

```sql
SELECT DATE_FORMAT(DATETIME, '%H') AS HOUR,
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
WHERE DATE_FORMAT(DATETIME, '%H') BETWEEN '09' AND '19'
GROUP BY HOUR
ORDER BY HOUR;
```

- `DATE_FORMAT(날짜·시간 값, '서식 문자열')`: 날짜·시간 값을 지정한 형식의 문자열로 변환하는 MySQL 함수
    - 괄호 안에 들어가는 값
        1. 날짜·시간 값
            | 구분 | 설명 | 예시 |
            |------|------|------|
            | 컬럼명 | 날짜·시간 정보를 가진 컬럼 | `DATETIME` |
            | 컬럼의 자료형 | 날짜·시간 정보를 저장하는 자료형 | `DATE`, `DATETIME`, `TIMESTAMP` |
            | 문자열 | 날짜·시간 형식으로 작성한 문자열 | `'2026-12-14 09:30:45'` |
            | 표현식 | 날짜·시간 값을 반환하는 함수나 연산식 | `NOW()` |
        2. 서식 문자열: 날짜·시간의 출력 형식을 지정하는 문자열
            | 서식 | 의미 | 예시 |
            |---|---|---|
            | `%Y` | 연도(4자리) | 2026 |
            | `%m` | 월(2자리) | 12 |
            | `%d` | 일(2자리) | 14 |
            | `%H` | 시간(00~23) | 09 |
            | `%h` | 시간(01~12) | 09 |
            | `%i` | 분(00~59) | 30 |
            | `%s` | 초(00~59) | 45 |
    - 반환 자료형: 문자열
        - 예시
            ```sql
            SELECT DATE_FORMAT('2026-12-14 09:30:45', '%H');
            -- 결과: '09'

            SELECT DATE_FORMAT('2026-12-14 09:30:45', '%Y-%m-%d');
            -- 결과: '2026-12-14'

            SELECT DATE_FORMAT('2026-12-14 09:30:45', '%Y-%m-%d %H:%i:%s');
            -- 결과: '2026-12-14 09:30:45'
          ```  
- `HOUR()` vs `DATE_FORMAT()`
    | 구분 | HOUR() | DATE_FORMAT() |
    |---|---|---|
    | 목적 | 시간 추출 | 날짜 및 시간 형식 지정 |
    | 문법 | `HOUR(날짜·시간 값)` | `DATE_FORMAT(날짜·시간 값, '서식 문자열')` |
    | 반환 자료형 | 정수 | 문자열 |
    | 반환 예시 | `9` | `'09'` |
    | 특징 | 시간만 추출할 때 간단함 | 다양한 날짜·시간 형식 지정 가능 |
- 참고: `DATE_FORMAT(DATETIME, '%H')`는 시간을 `'09'`, `'19'`와 같은 두 자리 문자열로 반환. 주어진 결과 예시처럼 숫자형으로 반환하려면 `CAST()`를 사용하여 정수형으로 변환. 단, 시간 부분만 숫자로 추출하는 것이 목적이라면 HOUR()를 사용하는 것이 간단

```sql
SELECT CAST(DATE_FORMAT(DATETIME, '%H') AS UNSIGNED) AS HOUR,
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
WHERE DATE_FORMAT(DATETIME, '%H') BETWEEN '09' AND '19'
GROUP BY HOUR
ORDER BY HOUR;
```

- `CAST(변환할 값 또는 표현식 AS 변환할 자료형)`: 데이터의 자료형을 다른 자료형으로 변환하는 함수 
    - 괄호 안에 들어가는 값
        1. 변환할 값 또는 표현식
            | 구분 | 설명 | 예시 |
            |------|------|------|
            | 컬럼명 | 변환할 값이 저장된 컬럼 | `DATETIME`, `NAME` |
            | 문자열 | 문자 형태로 작성한 값 | `'123'`, `'2026-12-14'` |
            | 숫자 | 정수 또는 소수 형태의 값 | `123`, `12.345` |
            | 표현식 | 함수 또는 연산을 통해 반환되는 값 | `DATE_FORMAT(DATETIME, '%H')`, `10 / 2` |
        2. 변환할 자료형
            - 표준 SQL 기준
                | 자료형 | 설명 | 변환 예시 |
                |---|---|---|
                | `INTEGER` | 정수 | `'123'` → `123` |
                | `SMALLINT` | 작은 범위의 정수 | `'100'` → `100` |
                | `BIGINT` | 큰 범위의 정수 | `'1234567890'` → `1234567890` |
                | `CHAR(n)` | 고정 길이 문자열 | `123` → `'123'` |
                | `VARCHAR(n)` | 가변 길이 문자열 | `123` → `'123'` |
                | `DATE` | 날짜 | `'2026-12-14'` → 날짜 |
                | `TIME` | 시간 | `'09:30:00'` → 시간 |
                | `TIMESTAMP` | 날짜 + 시간 | 문자열 → 날짜·시간 |
                | `DECIMAL(p,s)` | 전체 유효 자릿수(p)와 소수 자릿수(s)를 지정한 숫자 | `'12.345'` → `12.35` (`DECIMAL(5,2)`) |
            - MySQL 기준
                | 자료형 | 설명 | 변환 예시 |
                |---|---|---|
                | `SIGNED` | 부호 있는 정수 | `'-123'` → `-123` |
                | `UNSIGNED` | 부호 없는 정수 | `'123'` → `123` |
                | `CHAR` | 문자열 | `123` → `'123'` |
                | `DATE` | 날짜 | `'2026-12-14'` → 날짜 |
                | `DATETIME` | 날짜 + 시간 | 문자열 → 날짜·시간 |
                | `DECIMAL(M,D)` | 전체 유효 자릿수(M)와 소수 자릿수(D)를 지정한 숫자 | `'12.345'` → `12.35` (`DECIMAL(5,2)`) |
    - 반환 자료형: 지정한 목표 자료형

- `HOUR()` vs `DATE_FORMAT()` vs `CAST()`
    | 함수 | 역할 | 괄호 안에 들어가는 값 | 예시 |
    |---|---|---|---|
    | `HOUR()` | 시간 추출 | 날짜·시간 값 | `09:30:00` → `9` |
    | `DATE_FORMAT()` | 날짜·시간 형식 지정 | 날짜·시간 값, 서식 문자열 | `09:30:00` → `'09'` |
    | `CAST()` | 자료형 변환 | 변환할 값 또는 표현식, 목표 자료형 | `CAST('09' AS UNSIGNED)` → `9` (MySQL) |
