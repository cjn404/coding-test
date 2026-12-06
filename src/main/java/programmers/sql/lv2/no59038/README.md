# Lv 2. 최솟값 구하기 (No. 59038)

[🔗 문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/59038)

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

동물 보호소에 가장 먼저 들어온 동물은 언제 들어왔는지 조회하는 SQL 문을 작성해주세요.

## 예시

예를 들어 `ANIMAL_INS` 테이블이 다음과 같다면

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
|---|---|---|---|---|---|
| A399552 | Dog | 2013-10-14 15:38:00 | Normal | Jack | Neutered Male |
| A379998 | Dog | 2013-10-23 11:42:00 | Normal | Disciple | Intact Male |
| A370852 | Dog | 2013-11-03 15:04:00 | Normal | Katie | Spayed Female |
| A403564 | Dog | 2013-11-18 17:03:00 | Normal | Anna | Spayed Female |

가장 먼저 들어온 동물은 Jack이고, Jack은 2013-10-14 15:38:00에 들어왔습니다. 따라서 SQL문을 실행하면 다음과 같이 나와야 합니다.

| 시간 |
|---|
| 2013-10-14 15:38:00 |

※ 컬럼 이름 (위 예제에서는 "시간")은 일치하지 않아도 됩니다.

## 풀이

```sql
SELECT MIN(DATETIME) 시간
FROM ANIMAL_INS;
```

- 집계 함수

    | 함수 | 설명 | 사용 예시 | 결과 |
    |---|---|---|---|
    | `MIN()` | 최솟값 반환 | `MIN(DATETIME)` | 가장 오래된 날짜 |
    | `MAX()` | 최댓값 반환 | `MAX(DATETIME)` | 가장 최신 날짜 |
    | `COUNT(*)` | **`NULL` 여부와 관계없이** 전체 행 개수 반환 | `COUNT(*)` | 전체 동물 수 |
    | `COUNT(컬럼명/표현식)` | 해당 컬럼에서 **`NULL`을 제외한** 값의 개수 반환 | `COUNT(NAME)` | 이름이 등록된 동물 수 |
    | `COUNT(DISTINCT 컬럼명/표현식)` | `NULL`과 중복을 제외한 값의 개수 반환 | `COUNT(DISTINCT ANIMAL_TYPE)` | 서로 다른 동물 종류 수 |
    | `SUM()` | 숫자 합계 계산 | `SUM(PRICE)` | 전체 가격 합계 |
    | `AVG()` | 숫자 평균 계산 | `AVG(PRICE)` | 평균 가격 |

- SQL 컬럼명 및 별칭 지정 기호 정리(표준 SQL 기준)

    | 표기 | 기호 명칭 | 의미 및 용도 | 권장 여부 |
    |---|---|---|---|
    | AS 컬럼명 | 기호 없음 | 일반적인 컬럼 별칭 지정 | ◎ |
    | AS "컬럼명" | 큰따옴표 (Double Quote) | 표준 SQL의 식별자 구분 기호. 공백·특수문자·대소문자 보존이 필요할 때 사용 | ○ |
    | AS '컬럼명' | 작은따옴표 (Single Quote) | 문자열 리터럴을 나타내며 표준 SQL에서는 별칭 지정에 사용하지 않음. 단, MySQL에서는 허용 | X |
    | AS `컬럼명` | 백틱 (Backtick) | MySQL 등 일부 DBMS에서 식별자 지정에 사용 | X, 표준 SQL 아님 |
    | \ | 역슬래시 (Backslash) | 표준 SQL의 식별자 구분 기호가 아님 | X, 사용 불가 |
    
    - 결론: 기호 없이 작성하는 것 권장됨


## 다른 풀이

```sql
SELECT DATETIME 시간
FROM ANIMAL_INS
ORDER BY DATETIME 
LIMIT 1;
```
1. `DATETIME`(날짜)를 `ASC`(오래된 순, 오름차순)으부터 `ORDER BY`(정렬)하여, 
2. 정렬된 결과에서 `LIMIT 1`(첫 번째 행)만 반환