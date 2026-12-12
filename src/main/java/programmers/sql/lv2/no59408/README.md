# Lv 2. 중복 제거하기 (No. 59408)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/59408)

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

동물 보호소에 들어온 동물의 이름은 몇 개인지 조회하는 SQL 문을 작성해주세요. 이때 이름이 `NULL`인 경우는 집계하지 않으며, 중복되는 이름은 하나로 칩니다.

## 예시

예를 들어 `ANIMAL_INS` 테이블이 다음과 같다면

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
|---|---|---|---|---|---|
| A562649 | Dog | 2014-03-20 18:06:00 | Sick | NULL | Spayed Female |
| A412626 | Dog | 2016-03-13 11:17:00 | Normal | *Sam | Neutered Male |
| A563492 | Dog | 2014-10-24 14:45:00 | Normal | *Sam | Neutered Male |
| A513956 | Dog | 2017-06-14 11:54:00 | Normal | *Sweetie | Spayed Female |

보호소에 들어온 동물의 이름은 `NULL`, `*Sam`, `*Sam`, `*Sweetie`입니다. 이 중 `NULL`을 제외하고 중복되는 이름을 하나로 계산하면 서로 다른 이름은 `*Sam`, `*Sweetie`로 총 2개입니다. 따라서 SQL문을 실행하면 다음과 같이 나와야 합니다.

| count |
|---|
| 2 |

※ 컬럼 이름 (위 예제에서는 `count`)은 일치하지 않아도 됩니다.

## 풀이

```sql
SELECT COUNT(DISTINCT NAME) COUNT
FROM ANIMAL_INS;
```

- `COUNT(컬럼명)`: `NULL`이 아닌 값의 개수를 계산하므로, `WHERE 컬럼명 IS NOT NULL` 조건 불필요
- `DISTINCT 컬럼명`: 해당 컬럼에서 중복된 값을 하나로 취급

## 다른 풀이

```sql
SELECT COUNT(*) AS COUNT
FROM (
    SELECT DISTINCT NAME
    FROM ANIMAL_INS
    WHERE NAME IS NOT NULL
) AS UNIQUE_NAME;
```

- 서브쿼리의 별칭 사용 여부는 DBMS에 따라 상이함
    - 표준 SQL: 별칭 생략 가능
    - MySQL: 별칭 필수. 생략 시 git 오류 발생 