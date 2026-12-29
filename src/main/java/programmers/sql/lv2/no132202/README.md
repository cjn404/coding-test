# Lv 2. 진료과별 총 예약 횟수 출력하기 (No. 132202)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/132202)

## 문제 설명

다음은 종합병원의 진료 예약정보를 담은 `APPOINTMENT` 테이블입니다. `APPOINTMENT` 테이블은 다음과 같으며, `APNT_YMD`, `APNT_NO`, `PT_NO`, `MCDP_CD`, `MDDR_ID`, `APNT_CNCL_YN`, `APNT_CNCL_YMD`는 각각 진료예약일시, 진료예약번호, 환자번호, 진료과코드, 의사ID, 예약취소여부, 예약취소날짜를 나타냅니다.

| COLUMN NAME | TYPE | NULLABLE |
|---|---|---|
| APNT_YMD | TIMESTAMP | FALSE |
| APNT_NO | NUMBER (5) | FALSE |
| PT_NO | VARCHAR (10) | FALSE |
| MCDP_CD | VARCHAR (6) | FALSE |
| MDDR_ID | VARCHAR (10) | FALSE |
| APNT_CNCL_YN | VARCHAR (1) | TRUE |
| APNT_CNCL_YMD | DATE | TRUE |

## 문제

`APPOINTMENT` 테이블에서 2022년 5월에 예약한 환자 수를 진료과코드 별로 조회하는 SQL문을 작성해주세요. 이때, 컬럼명은 '진료과 코드', '5월예약건수'로 지정해주시고 결과는 진료과별 예약한 환자 수를 기준으로 오름차순 정렬하고, 예약한 환자 수가 같다면 진료과 코드를 기준으로 오름차순 정렬해주세요.

## 예시

`APPOINTMENT` 테이블이 다음과 같을 때

| APNT_YMD | APNT_NO | PT_NO | MCDP_CD | MDDR_ID | APNT_CNCL_YN | APNT_CNCL_YMD |
|---|---|---|---|---|---|---|
| 2022-04-14 09:30:00.000000 | 47 | PT22000064 | GS | DR20170123 | N | NULL |
| 2022-04-15 10:30:00.000000 | 48 | PT22000065 | OB | DR20100231 | N | NULL |
| 2022-05-15 17:30:00.000000 | 49 | PT22000086 | OB | DR20100231 | N | NULL |
| 2022-05-18 10:30:00.000000 | 52 | PT22000019 | GS | DR20100039 | N | NULL |
| 2022-05-19 12:00:00.000000 | 53 | PT22000020 | FM | DR20010112 | N | NULL |
| 2022-05-22 08:30:00.000000 | 54 | PT22000021 | GS | DR20100039 | N | NULL |
| 2022-05-04 10:30:00.000000 | 56 | PT22000023 | FM | DR20090112 | N | NULL |
| 2022-05-14 15:30:00.000000 | 57 | PT22000074 | CS | DR20200012 | N | NULL |
| 2022-05-24 15:30:00.000000 | 58 | PT22000085 | CS | DR20200012 | N | NULL |
| 2022-05-28 10:00:00.000000 | 60 | PT22000092 | OS | DR20100031 | N | NULL |

SQL을 실행하면 다음과 같이 출력되어야 합니다.

| 진료과코드 | 5월예약건수 |
|---|---|
| OB | 1 |
| OS | 1 |
| CS | 2 |
| FM | 2 |
| GS | 2 |

## 풀이

```sql
SELECT MCDP_CD 진료과코드, 
       COUNT(*) 5월예약건수
FROM APPOINTMENT
WHERE APNT_YMD >= '2022-05-01' 
  AND APNT_YMD < '2022-06-01'
GROUP BY MCDP_CD
ORDER BY COUNT(*), MCDP_CD; 
```
- 주의:
    - `COUNT(*)` vs `COUNT(MCDP_CD)`: 
        - `MCDP_CD`는 NULLABLE이 FALSE라 `NULL`이 없으므로, 두 결과는 동일
        - 그러나 행 수 = 예약 건수를 세려면 `COUNT(*)`가 의도 명확함
        - `COUNT(컬럼명)`은 `NULL`을 배제하고 셀 때 사용하므로, NULLABLE TRUE 시 `COUNT(*)`보다 결괏값이 적을 수 있음
    - `>=` vs `BETWEEN`: 
        - `APNT_YMD`는 `TIMESTAMP`라 시간도 포함하므로, `BETWEEN` 사용 시 `'2022-05-31'`은 `'2022-05-31 00:00:00'`으로 해석되어 5월 31일 자정(00:00) 이후의 예약(예: 2022-05-31 13:00)은 누락 
        - 따라서 안전하게 조회하려면 아래와 같은 방법이 있음
            ```sql
            -- 방법 1: 다음 달 1일 '미만'(권장, 시간 정밀도와 무관)
            WHERE APNT_YMD >= '2022-05-01' AND APNT_YMD < '2022-06-01'

            -- 방법 2: BETWEEN을 쓰려면 끝 시간까지 명시
            WHERE APNT_YMD BETWEEN '2022-05-01 00:00:00' AND '2022-05-31 23:59:59'
            ``` 
            방법 2는 23:59:59.500 같은 소수점 초가 있으면 누락 가능하므로, 날짜/시간 범위는 `>=`와 `<`(범위 끝의 다음 시점, 예: 다음 달 1일 0시)로 잡는 것이 정석
    - 참고: `TIMESTAMP(n)`, `DATETIME(n)`에서 `n`으로 소수점 몇 자리까지 저장할지 정함
        | 선언 | MySQL | Oracle |
        |---|---|---|
        | `TIMESTAMP` | 초까지만 저장(= `TIMESTAMP(0)`), 소수점 초 X | 마이크로초까지 저장(= `TIMESTAMP(6)`) |
        | `TIMESTAMP(0)` | 초까지만 저장, 소수점 초 X | 초까지만 저장, 소수점 초 X |
        | `TIMESTAMP(6)` | 마이크로초까지 저장 | 마이크로초까지 저장 |
        | `n` 범위 | 0~6 | 0~9 |
        - 마이크로초 예: `.000000` (소수점 6자리)

        → 같은 `TIMESTAMP`라도 DBMS마다 기본 정밀도가 다르므로, 컬럼 정밀도와 무관한 방법 1이 가장 안전

## 다른 풀이

```sql
SELECT MCDP_CD AS 진료과코드, 
       COUNT(*) AS 5월예약건수
FROM APPOINTMENT
WHERE APNT_YMD BETWEEN '2022-05-01 00:00:00' AND '2022-05-31 23:59:59'
GROUP BY MCDP_CD
ORDER BY COUNT(*) ASC, MCDP_CD ASC; 
```

```sql
SELECT MCDP_CD AS 진료과코드, 
       COUNT(*) AS 5월예약건수
FROM APPOINTMENT
WHERE DATE_FORMAT(APNT_YMD, '%Y-%m') = '2022-05'
GROUP BY MCDP_CD
ORDER BY COUNT(*) ASC, MCDP_CD ASC; 
```
- `DATE_FORMAT`의 단점: 컬럼에 함수를 씌우면 `>=`나 `BETWEEN`과 달리 인덱스 활용하지 못하므로, 모든 행을 하나씩 변환해 비교하는 Full Scan이 됨
    - 참고: 인덱스를 탈 수 있는 조건을 SARGable(Search ARGument-able)이라고 함
- 결론
    | 순위 | 조건 | 정확성 | 인덱스 활용 |
    |---|---|---|---|
    | 1 | `>= '2022-05-01' AND < '2022-06-01'` | 항상 정확 | O, Range Scan |
    | 2 | `BETWEEN '2022-05-01 00:00:00' AND '2022-05-31 23:59:59'` | 소수점 초가 있으면 누락 | O, Range Scan |
    | 3 | `DATE_FORMAT(APNT_YMD, '%Y-%m') = '2022-05'` | 항상 정확 | X, Full Scan |