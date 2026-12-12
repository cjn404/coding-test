# Lv 2. 중성화 여부 파악하기 (No. 59409)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/59409)

## 문제 설명

`ANIMAL_INS` 테이블은 동물 보호소에 들어온 동물의 정보를 담은 테이블입니다. 각 컬럼은 동물의 아이디, 생물 종, 보호 시작일, 보호 시작 시 상태, 이름, 성별 및 중성화 여부를 나타냅니다.

| NAME | TYPE | NULLABLE |
|---|---|---|
| ANIMAL_ID | VARCHAR (N) | FALSE |
| ANIMAL_TYPE | VARCHAR (N) | FALSE |
| DATETIME | DATETIME | FALSE |
| INTAKE_CONDITION | VARCHAR (N) | FALSE |
| NAME | VARCHAR (N) | TRUE |
| SEX_UPON_INTAKE | VARCHAR (N) | FALSE |

보호소의 동물이 중성화되었는지 아닌지 파악하려 합니다. 중성화된 동물은 `SEX_UPON_INTAKE` 컬럼에 `Neutered` 또는 `Spayed`라는 단어가 들어있습니다.

동물의 아이디와 이름, 중성화 여부를 아이디 순으로 조회하는 SQL문을 작성해주세요. 이때 중성화가 되어있다면 `O`, 아니라면 `X`라고 표시해주세요.

## 예시

예를 들어 `ANIMAL_INS` 테이블이 다음과 같다면

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
|---|---|---|---|---|---|
| A355753 | Dog | 2015-09-10 13:14:00 | Normal | Elijah | Neutered Male |
| A373219 | Cat | 2014-07-29 11:43:00 | Normal | Ella | Spayed Female |
| A382192 | Dog | 2015-03-13 13:14:00 | Normal | Maxwell 2 | Intact Male |

- 중성화한 동물: Elijah, Ella
- 중성화하지 않은 동물: Maxwell 2

따라서 SQL문을 실행하면 다음과 같이 나와야 합니다.

| ANIMAL_ID | NAME | 중성화 |
|---|---|---|
| A355753 | Elijah | O |
| A373219 | Ella | O |
| A382192 | Maxwell 2 | X |

※ 컬럼 이름은 일치하지 않아도 됩니다.

## 풀이

```sql
SELECT 
    ANIMAL_ID, 
    NAME, 
    CASE 
        WHEN SEX_UPON_INTAKE LIKE '%Neutered%'
        OR SEX_UPON_INTAKE LIKE '%Spayed%'
        THEN 'O'
        ELSE 'X'
    END 중성화
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

- `LIKE` vs `IN` 

    | 구분 | LIKE | IN |
    |---|---|---|
    | 비교 방식 | 문자열 일부 포함 | 문자열 전체 일치 |
    | `Neutered Male` | O | O |
    | `Spayed Female` | O | O |
    | `Neutered Female` | O | X |
    | 확장성 | 높음 | 상대적으로 낮음 |

    
    - `LIKE`: 특정 문자열의 포함 여부 확인
    - `IN`: 지정된 값 목록 중 하나와 정확히 일치하는지 여부 확인
    - 위 문제에서는 `Neutered` 또는 `Spayed`라는 단어가 들어있으면 중성화된 동물이라고 했으므로, 문자열 전체가 일치해야 하는 `IN`보다, 특정 단어의 포함 여부를 확인하는 `LIKE`가 문제의 조건에 더 정확하게 부합

## 다른 풀이

```sql
SELECT
    ANIMAL_ID,
    NAME,
    IF(
        SEX_UPON_INTAKE LIKE '%Neutered%'
        OR SEX_UPON_INTAKE LIKE '%Spayed%',
        'O',
        'X'
    ) AS 중성화
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

- `IF(조건, 참일 때 값, 거짓일 때 값)`
    - 위 문제에서는 조건이 `TRUE`이면 `O` 반환, `FALSE`이면 `X` 반환
    - `IF` vs `CASE WHEN`

        | 구분 | IF | CASE WHEN |
        |---|---|---|
        | 표준 SQL | X | O |
        | MySQL 지원 | O | O |
        | 단순 조건 | 간결함 | 상대적으로 김 |
        | 여러 조건 분기 | 중첩 필요 | WHEN 추가 가능 |

        - `CASE WHEN`은 표준 SQL 문법으로, 다양한 DBMS에서 사용 가능