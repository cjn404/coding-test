# Lv 2. DATETIME에서 DATE로 형 변환 (No. 59414)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/59414)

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

`ANIMAL_INS` 테이블에 등록된 모든 레코드에 대해, 각 동물의 아이디와 이름, 들어온 날짜[^1]를 조회하는 SQL문을 작성해주세요. 이때 결과는 아이디 순으로 조회해야 합니다.

## 예시

예를 들어, `ANIMAL_INS` 테이블이 다음과 같다면

**ANIMAL_INS**

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
|---|---|---|---|---|---|
| A349996 | Cat | 2018-01-22 14:32:00 | Normal | Sugar | Neutered Male |
| A350276 | Cat | 2017-08-13 13:50:00 | Normal | Jewel | Spayed Female |
| A350375 | Cat | 2017-03-06 15:01:00 | Normal | Meo | Neutered Male |
| A352555 | Dog | 2014-08-08 04:20:00 | Normal | Harley | Spayed Female |
| A352713 | Cat | 2017-04-13 16:29:00 | Normal | Gia | Spayed Female |

SQL문을 실행하면 다음과 같이 나와야 합니다.

| ANIMAL_ID | NAME | 날짜 |
|---|---|---|
| A349996 | Sugar | 2018-01-22 |
| A350276 | Jewel | 2017-08-13 |
| A350375 | Meo | 2017-03-06 |
| A352555 | Harley | 2014-08-08 |
| A352713 | Gia | 2017-04-13 |

[^1]: 시각 (시-분-초)을 제외한 날짜 (년-월-일)만 보여주세요.

## 풀이

```sql
SELECT 
    ANIMAL_ID, 
    NAME, 
    DATE_FORMAT(DATETIME, '%Y-%m-%d') 날짜
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

- `DATE_FORMAT(날짜값, '출력형식')`: 날짜 데이터를 원하는 형식의 문자열로 변환하는 MySQL 함수
    - 종류
        
        | 형식 | 의미 | 예시 |
        |---|---|---|
        | %Y | 연도 4자리 | 2026 |
        | %y | 연도 2자리 | 26 |
        | %m | 월 2자리 | 01 |
        | %d | 일 2자리 | 01 |
        | %H | 시 (00~23) | 13 |
        | %i | 분 (00~59) | 01 |
        | %s | 초 (00~59) | 01 |

    - 예시
        ```sql
        DATE_FORMAT('2018-01-22 14:32:00', '%Y-%m-%d')
        -- 결과: '2018-01-22'
        ```

## 다른 풀이

```sql
SELECT 
    ANIMAL_ID, 
    NAME, 
    DATE(DATETIME) AS 날짜
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```
- `DATE(날짜값)`: 날짜와 시간 중 날짜 부분만 추출
- 날짜 및 시간 추출 함수

    | 함수 | 설명 | 반환 예시 | 반환 타입 |
    |---|---|---|
    | `DATE(날짜값)` | 날짜 부분만 추출 | 2026-12-17 | `DATE` |
    | `TIME(날짜값)` | 시간 부분만 추출 | 17:37:38 | `TIME` |
    | `YEAR(날짜값)` | 연도만 추출 | 2026 | `INT` |
    | `MONTH(날짜값)` | 월만 추출 | 12 | `INT` |
    | `DAY(날짜값)` | 일만 추출 | 17 | `INT` |
    | `HOUR(날짜값)` | 시만 추출 | 17 | `INT` |
    | `MINUTE(날짜값)` | 분만 추출 | 38 | `INT` |
    | `SECOND(날짜값)` | 초만 추출 | 52 | `INT` |

    - `DATE_FORMAT(날짜값, '출력형식')`과의 차이
        - 날짜 및 시간 추출 함수
            - 날짜에서 특정 부분을 추출
            - 함수에 따라 날짜(`DATE`, `TIME`) 또는 정수(`INT`) 타입으로 반환
        - `DATE_FORMAT(날짜값, '출력형식')`
            - 날짜를 원하는 형식의 문자열로 변환
            - 출력 형식을 자유롭게 지정 가능
        - 예시
            ```sql
            MONTH('2026-01-01')
            -- 결과: 1

            DATE_FORMAT('2026-01-01', '%m')
            -- 결과: '01'
            ```