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

- `EXTRACT()`: 날짜·시간 데이터에서 연도, 월, 일, 시간 등의 특정 부분을 추출하는 표준 SQL 함수. 숫자 값을 반환하므로 문자열 '9', '19'가 아닌 숫자 9, 19 사용이 적절

## 다른 풀이

```sql
SELECT EXTRACT(HOUR FROM DATETIME) AS HOUR,
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
GROUP BY EXTRACT(HOUR FROM DATETIME)
HAVING HOUR BETWEEN 9 AND 19
ORDER BY HOUR;
```

```sql
SELECT HOUR(DATETIME) AS HOUR, 
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
WHERE HOUR(DATETIME) BETWEEN 9 AND 19
GROUP BY HOUR(DATETIME)
ORDER BY HOUR;
```

- `HOUR()`: 날짜·시간 값에서 시간 부분을 추출하는 MySQL 함수. `TIME`, `DATETIME`, `TIMESTAMP` 등에 사용 가능. 일반적인 시각은 0~23시이나, MySQL의 `TIME` 자료형은 경과 시간도 표현할 수 있어 23을 초과하는 시간도 추출 가능
    - 예시: 
        ```sql
        SELECT HOUR('25:30:00');  -- 25
        ```

```sql
SELECT HOUR(DATETIME) AS HOUR, 
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
GROUP BY HOUR
HAVING HOUR BETWEEN 9 AND 19
ORDER BY HOUR;
```

- `HAVING`: 그룹화한(`GROUP BY`) 결과에 조건 적용
- `WHERE` vs `HAVING`
    - `WHERE`: 
        - `GROUP BY` 실행 전에 9시부터 19시까지의 데이터만 필터링
        - 불필요한 시간대의 데이터를 그룹화하지 않아도 됨 → 그룹화 이전에 필터링 가능한 조건이라면 일반적으로 `WHERE` 사용이 적절
    - `HAVING`:
        - `GROUP BY`로 전체 시간대를 그룹화한 후 조건에 맞는 그룹만 조회
        - `SELECT`에서 지정한 별칭 `HOUR` 사용 가능(MySQL 기준)

    | 구분 | WHERE | HAVING |
    |---|---|---|
    | 실행 시점 | `GROUP BY` 이전 | `GROUP BY` 이후 |
    | 필터링 대상 | 개별 행 | 그룹화된 결과 |
    | 집계 함수 사용 | 직접 사용 불가 | 사용 가능 |
    | 주요 용도 | 원본 데이터 조건 | 집계 결과 조건 |

    - 참고
        - SQL의 논리적 실행 순서: `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`
        - MySQL에서는 `HAVING`에서 `SELECT` 별칭을 사용할 수 있으나, 표준 SQL에서는 일반적으로 비허용. DBMS 간 호환성 고려 시 원본 표현식이나 서브쿼리를 활용하는 것을 추천

```sql
SELECT DATE_FORMAT(DATETIME, '%H') AS HOUR,
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
WHERE DATE_FORMAT(DATETIME, '%H') BETWEEN '09' AND '19'
GROUP BY HOUR
ORDER BY HOUR;
```

- `HOUR()` vs `DATE_FORMAT()`

    | 구분 | HOUR() | DATE_FORMAT() |
    |---|---|---|
    | 목적 | 시간 추출 | 날짜 및 시간 형식 지정 |
    | 사용법 | `HOUR(DATETIME)` | `DATE_FORMAT(DATETIME, '%H')` |
    | 반환 자료형 | 정수 | 문자열 |
    | 반환 예시 | `9` | `'09'` |
    | 특징 | 시간만 추출할 때 간단함 | 다양한 날짜·시간 형식 지정 가능 |

- `DATE_FORMAT()` 주요 서식

    | 서식 | 의미 | 예시 |
    |---|---|---|
    | `%Y` | 연도(4자리) | 2026 |
    | `%m` | 월(2자리) | 12 |
    | `%d` | 일(2자리) | 14 |
    | `%H` | 시간(00~23) | 09 |
    | `%h` | 시간(01~12) | 09 |
    | `%i` | 분(00~59) | 30 |
    | `%s` | 초(00~59) | 45 |

- `DATE_FORMAT(DATETIME, '%H')`는 시간을 `'09'`, `'19'`와 같은 문자열로 반환하므로, 주어진 결과 예시처럼 숫자 `9`, `19`로 반환하려면 `CAST()`를 사용하여 정수형으로 변환

```sql
SELECT CAST(DATE_FORMAT(DATETIME, '%H') AS UNSIGNED) AS HOUR,
       COUNT(*) AS COUNT
FROM ANIMAL_OUTS
WHERE DATE_FORMAT(DATETIME, '%H') BETWEEN '09' AND '19'
GROUP BY HOUR
ORDER BY HOUR;
```

- `CAST(값 AS 변환할 자료형)`: 데이터의 자료형을 다른 자료형으로 변환하는 함수 
- `CAST()` 주요 변환 자료형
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

- `HOUR()` vs `DATE_FORMAT()` vs `CAST()`

    | 함수 | 역할 | 예시 |
    |---|---|---|
    | `HOUR()` | 시간 추출 | `09:30:00` → `9` |
    | `DATE_FORMAT()` | 날짜·시간 형식 지정 | `09:30:00` → `'09'` |
    | `CAST()` | 자료형 변환 | `CAST('09' AS UNSIGNED)` → `9` (MySQL) |

