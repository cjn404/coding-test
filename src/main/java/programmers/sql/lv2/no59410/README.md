# Lv 2. NULL 처리하기 (No. 59410)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/59410)

## 문제 설명

`ANIMAL_INS` 테이블은 동물 보호소에 들어온 동물의 정보를 담은 테이블입니다. `ANIMAL_INS` 테이블 구조는 다음과 같으며, `ANIMAL_ID`, `ANIMAL_TYPE`, `DATETIME`, `INTAKE_CONDITION`, `NAME`, `SEX_UPON_INTAKE`는 각각 동물의 아이디, 생물 종, 보호 시작일, 보호 시작 시 상태, 이름, 성별 및 중성화 여부를 나타냅니다.

| NAME | TYPE | NULLABLE |
|---|---|---|
| ANIMAL_ID | VARCHAR (N) | FALSE |
| ANIMAL_TYPE | VARCHAR (N) | FALSE |
| DATETIME | DATETIME | FALSE |
| INTAKE_CONDITION | VARCHAR (N) | FALSE |
| NAME | VARCHAR (N) | TRUE |
| SEX_UPON_INTAKE | VARCHAR (N) | FALSE |

입양 게시판에 동물 정보를 게시하려 합니다. 동물의 생물 종, 이름, 성별 및 중성화 여부를 아이디 순으로 조회하는 SQL문을 작성해주세요. 이때 프로그래밍을 모르는 사람들은 `NULL`이라는 기호를 모르기 때문에, 이름이 없는 동물의 이름은 "No name"으로 표시해 주세요.

## 예시

예를 들어 `ANIMAL_INS` 테이블이 다음과 같다면

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
|---|---|---|---|---|---|
| A350276 | Cat | 2017-08-13 13:50:00 | Normal | Jewel | Spayed Female |
| A350375 | Cat | 2017-03-06 15:01:00 | Normal | Meo | Neutered Male |
| A368930 | Dog | 2014-06-08 13:20:00 | Normal | NULL | Spayed Female |

마지막 줄의 개는 이름이 없기 때문에, 이 개의 이름은 "No name"으로 표시합니다. 따라서 SQL문을 실행하면 다음과 같이 나와야 합니다.

| ANIMAL_TYPE | NAME | SEX_UPON_INTAKE |
|---|---|---|
| Cat | Jewel | Spayed Female |
| Cat | Meo | Neutered Male |
| Dog | No name | Spayed Female |

※ 컬럼 이름은 일치하지 않아도 됩니다.

## 풀이

```sql
SELECT ANIMAL_TYPE,
       COALESCE(NAME, 'No name') NAME,
       SEX_UPON_INTAKE
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

- `COALESCE(값1, 값2, ...)`: `NULL` 값을 처리하거나 대체 값 제공 시 사용 
    1. 기본: 전달된 인수 중 `NULL`이 아닌 첫 번째 값 반환하는 표준 SQL 함수
        - 예시:

            ```sql
            SELECT COALESCE(NULL, NULL, 'Hello', 'World') AS result;
            -- 결과: 'Hello'
            ```

    2. 컬럼 값 대체 
        - 예시: 
        
            ```sql
            SELECT COALESCE(NAME, 'No name') AS NAME
            ```
            `NAME`이 `NULL`이면 `'No name'` 반환, 아니면 기존 `NAME` 값을 반환

    3. 여러 컬럼 중 첫 번째 `NULL`이 아닌 값 반환
        - 예시

            ```sql
            SELECT COALESCE(tel_no1, tel_no2, tel_no3) AS contact_number
            FROM Customers;
            -- tel_no1, tel_no2, tel_no3 중 NULL이 아닌 첫 번째 값 반환
            ```

    - 다른 함수와 비교

        | 함수 | 주요 기능 | 인수 개수 | 특징 |
        |---|---|---|---|
        | `COALESCE(값1, 값2, ...)` | `NULL`이 아닌 첫 번째 값 반환 | 2개 이상 | 표준 SQL, 여러 값 처리 가능 |
        | `IFNULL(값1, 값2)` | 첫 번째 값이 `NULL`이면 두 번째 값 반환 | 2개 | MySQL에서 사용 |
        | `NVL(값1, 값2)` | 첫 번째 값이 `NULL`이면 두 번째 값 반환, 아니면 첫 번째 값 반환 | 2개 | Oracle에서 사용 |
        | `NULLIF(값1, 값2)` | 두 값이 같으면 `NULL`, 다르면 첫 번째 값 반환 | 2개 | 특정 값을 `NULL`로 변환할 때 사용 |
        | `CASE WHEN` | 조건에 따라 다른 값 반환 | 조건에 따라 다름 | 여러 조건 처리 가능, 표준 SQL |
        | `IF(조건, 값1, 값2)` | 조건이 참이면 첫 번째 값, 거짓이면 두 번째 값 반환 | 3개 | MySQL에서 사용 |

        - 핵심
            - 단순 NULL 처리: `COALESCE()`, `IFNULL()`, `NVL()`
            - 특정 값을 `NULL`로 변환: `NULLIF()`
            - 복잡한 조건 처리: `CASE WHEN`
            - 간단한 조건 분기(MySQL): `IF()`

## 다른 풀이

```sql
-- IFNULL 활용
SELECT 
    ANIMAL_TYPE,
    IFNULL(NAME, 'No name') AS NAME,
    SEX_UPON_INTAKE
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

- `IFNULL(컬럼명, 값)`: 컬럼 값이 `NULL`이면 값으로 대체, 아니면 기존 값 반환

```sql
-- CASE WHEN 활용
SELECT 
    ANIMAL_TYPE,
    CASE WHEN NAME IS NULL 
        THEN 'No name'
    ELSE NAME
    END AS NAME,
    SEX_UPON_INTAKE
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

1. `WHEN NAME IS NULL`: 이름이 `NULL`인지 확인
2. `THEN 'No name'`: `NULL`이면 `'No name'` 반환
3. `ELSE NAME`: `NULL`이 아니면 기존 이름 반환. `ELSE`는 생략 가능하며, 생략하면 모든 `WHEN` 조건이 거짓일 때 `NULL` 반환
4. `END AS NAME`: 조건문을 종료하고 컬럼명을 `NAME`으로 지정. `AS` 생략 가능
- `CASE`, `WHEN`, `THEN`, `END` 필수

```sql
-- IF 활용
SELECT ANIMAL_TYPE,
       IF(NAME IS NULL, 'No name', NAME) AS NAME,
       SEX_UPON_INTAKE
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

- `IF(조건, 참일 때 값, 거짓일 때 값)`
    - `NAME IS NULL`이 `TRUE` → `'No name'`
    - `NAME IS NULL이 FALSE` → `NAME`