# LV 2. 고양이와 개는 몇 마리 있을까 (No. 59040)

[🔗 문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/59040)

## 문제 설명

`ANIMAL_INS` 테이블은 동물 보호소에 들어온 동물의 정보를 담은 테이블입니다. `ANIMAL_INS` 테이블 구조는 다음과 같으며, `ANIMAL_ID`, `ANIMAL_TYPE`, `DATETIME`, `INTAKE_CONDITION`, `NAME`, `SEX_UPON_INTAKE` 는 각각 동물의 아이디, 생물 종, 보호 시작일, 보호 시작 시 상태, 이름, 성별 및 중성화 여부를 나타냅니다.

| NAME | TYPE | NULLABLE |
|---|---|---|
| ANIMAL_ID | VARCHAR (N) | FALSE |
| ANIMAL_TYPE | VARCHAR (N) | FALSE |
| DATETIME | DATETIME | FALSE |
| INTAKE_CONDITION | VARCHAR (N) | FALSE |
| NAME | VARCHAR (N) | TRUE |
| SEX_UPON_INTAKE | VARCHAR (N) | FALSE |

동물 보호소에 들어온 동물 중 고양이와 개가 각각 몇 마리인지 조회하는 SQL문을 작성해주세요. 이때 고양이를 개보다 먼저 조회해주세요.

## 예시

예를 들어 `ANIMAL_INS` 테이블이 다음과 같다면

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
|---|---|---|---|---|---|
| A373219 | Cat | 2014-07-29 11:43:00 | Normal | Ella | Spayed Female |
| A377750 | Dog | 2017-10-25 17:17:00 | Normal | Lucy | Spayed Female |
| A354540 | Cat | 2014-12-11 11:48:00 | Normal | Tux | Neutered Male |

고양이는 2마리, 개는 1마리 들어왔습니다. 따라서 SQL문을 실행하면 다음과 같이 나와야 합니다.

| ANIMAL_TYPE | count |
|---|---|
| Cat | 2 |
| Dog | 1 |

본 문제는 Kaggle의 "Austin Animal Center Shelter Intakes and Outcomes"에서 제공하는 데이터를 사용하였으며 ODbL 의 적용을 받습니다.

## 풀이

```sql
SELECT ANIMAL_TYPE, 
       COUNT(*) count                -- 4. 결과 출력
FROM ANIMAL_INS                      -- 1. 테이블 조회
WHERE ANIMAL_TYPE IN ('Cat', 'Dog')  -- 2. Cat과 Dog만 필터링
GROUP BY ANIMAL_TYPE                 -- 3. 동물 유형별 그룹화 
ORDER BY ANIMAL_TYPE;                -- 5. 오름차순 정렬
```

- `GROUP BY`: 같은 값을 가진 행을 그룹화
    - 위 문제에선 `Cat`과 `Dog`을 각각 그룹화
- 알파벳 순서상 `Cat`이 `Dog`보다 먼저 나오므로 오름차순(`ASC`)만으로도 조건 만족

## 다른 풀이

```sql
SELECT ANIMAL_TYPE, 
       COUNT(*) AS count
FROM ANIMAL_INS
WHERE ANIMAL_TYPE IN ('Cat', 'Dog')
GROUP BY ANIMAL_TYPE
ORDER BY 
    CASE
        WHEN ANIMAL_TYPE = 'Cat' THEN 1
        WHEN ANIMAL_TYPE = 'Dog' THEN 2
    END;
```

- `CASE WHEN`으로 정렬 우선순위 직접 지정

## 오답 풀이

```sql
SELECT ANIMAL_TYPE,
       COUNT(ANIMAL_TYPE IN ('Cat', 'Dog')) AS count
FROM ANIMAL_INS
GROUP BY ANIMAL_TYPE
ORDER BY ANIMAL_TYPE;
```

1. `GROUP BY`: 데이터를 그룹화할 뿐, 조건에 맞지 않는 데이터를 제외하지 않음
2. `NIMAL_TYPE IN ('Cat', 'Dog')`: `Cat` 또는 `Dog`이면 `TRUE`, 아니면 `FALSE` 반환
3. `COUNT()`: `TRUE(1)`와 `FALSE(0)`를 구분하지 않고 `NULL`이 아닌 값을 모두 집계

    | ANIMAL_TYPE| IN 조건 결과 | COUNT 집계 대상 |
    |---|---|---|
    | Bird | FALSE (0) | O |
    | Cat | TRUE (1) | O |
    | Dog | TRUE (1) | O |

즉, `COUNT(IN 조건)`은 조건을 만족하는 행만 세는 것 X

- 출력 예시:

    | ANIMAL_TYPE | count |
    |---|---|
    | Bird | 2 |
    | Cat | 2 |
    | Dog | 3 |


```sql
SELECT COUNT(*) AS count
FROM ANIMAL_INS
WHERE ANIMAL_TYPE IN ('Cat', 'Dog');
```

1. `WHERE`: Cat과 Dog에 해당하는 행만 선택
2. `COUNT(*)`: 선택된 전체 행의 개수 계산
3. `GROUP BY` 생략: `Cat`과 `Dog`를 구분하여 집계하지 않음

즉 `GROUP BY` 없이 `COUNT(*)`를 사용하면 동물 유형별(`Cat`,  `Dog`) 개수가 아니라 전체 개수 계산
또한 `GROUP BY` 없이 `ANIMAL_TYPE`과 `COUNT(*)`를 함께 조회 시 SQL 설정에 따라 오류 발생 가능

(MySQL은 `ONLY_FULL_GROUP_BY` 모드가 활성화된 경우 오류 발생)

- 출력 예시:

    | count |
    |---|
    | 5 |