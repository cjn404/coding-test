# Lv 2. 자동차 종류 별 특정 옵션이 포함된 자동차 수 구하기 (No. 151137)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/151137)

## 문제 설명

다음은 어느 자동차 대여 회사에서 대여중인 자동차들의 정보를 담은 `CAR_RENTAL_COMPANY_CAR` 테이블입니다. `CAR_RENTAL_COMPANY_CAR` 테이블은 아래와 같은 구조로 되어있으며, `CAR_ID`, `CAR_TYPE`, `DAILY_FEE`, `OPTIONS` 는 각각 자동차 ID, 자동차 종류, 일일 대여 요금 (원), 자동차 옵션 리스트를 나타냅니다.

| Column name | Type | Nullable |
|---|---|---|
| CAR_ID | INTEGER | FALSE |
| CAR_TYPE | VARCHAR (255) | FALSE |
| DAILY_FEE | INTEGER | FALSE |
| OPTIONS | VARCHAR (255) | FALSE |

자동차 종류는 '세단', 'SUV', '승합차', '트럭', '리무진' 이 있습니다. 자동차 옵션 리스트는 콤마 (',')로 구분된 키워드 리스트 (옵션 리스트 값 예시: '열선시트', '스마트키', '주차감지센서')로 되어있으며, 키워드 종류는 '주차감지센서', '스마트키', '네비게이션', '통풍시트', '열선시트', '후방카메라', '가죽시트' 가 있습니다.

## 문제

`CAR_RENTAL_COMPANY_CAR` 테이블에서 '통풍시트', '열선시트', '가죽시트' 중 하나 이상의 옵션이 포함된 자동차가 자동차 종류 별로 몇 대인지 출력하는 SQL문을 작성해주세요. 이때 자동차 수에 대한 컬럼명은 `CARS` 로 지정하고, 결과는 자동차 종류를 기준으로 오름차순 정렬해주세요.

## 예시

예를 들어 `CAR_RENTAL_COMPANY_CAR` 테이블이 다음과 같다면

| CAR_ID | CAR_TYPE | DAILY_FEE | OPTIONS |
|---|---|---|---|
| 1 | 세단 | 16000 | 가죽시트,열선시트,후방카메라 |
| 2 | SUV | 14000 | 스마트키,네비게이션,열선시트 |
| 3 | SUV | 22000 | 주차감지센서,후방카메라 |
| 4 | 트럭 | 35000 | 주차감지센서,네비게이션,열선시트 |
| 5 | SUV | 16000 | 가죽시트,네비게이션,열선시트,후방카메라,주차감지센서 |

'통풍시트', '열선시트', '가죽시트' 중 하나 이상의 옵션이 포함된 자동차는 자동차 ID가 1, 2, 4, 5인 자동차이고, 자동차 종류 별로 몇 대인지 구하고 자동차 종류를 기준으로 오름차순 정렬하면 다음과 같은 결과가 나와야 합니다.

| CAR_TYPE | CARS |
|---|---|
| SUV | 2 |
| 세단 | 1 |
| 트럭 | 1 |

## 풀이

```sql
SELECT CAR_TYPE, COUNT(*) CARS
FROM CAR_RENTAL_COMPANY_CAR
WHERE OPTIONS LIKE '%통풍시트%' 
    OR OPTIONS LIKE '%열선시트%' 
    OR OPTIONS LIKE '%가죽시트%'
GROUP BY CAR_TYPE
ORDER BY CAR_TYPE;
```

## 다른 풀이

```sql
SELECT CAR_TYPE, COUNT(*) CARS
FROM CAR_RENTAL_COMPANY_CAR
WHERE OPTIONS REGEXP '통풍시트|열선시트|가죽시트'
GROUP BY CAR_TYPE
ORDER BY CAR_TYPE;
```
- `REGEXP`: 정규식 패턴과 일치하는 부분이 있는지 검사(MySQL). `|`가 `OR` 역할을 하며 `%` 없이도 부분 일치를 찾음
    - 주의: `|` 전후로 공백이 있으면 해당 공백까지 패턴에 포함됨

## 오답 풀이

| 조건 | 의미 | 1번 자동차 결과 |
|---|---|---|
| `OPTIONS = '열선시트'` | 전체 값이 정확히 `열선시트`인가? | X |
| `OPTIONS LIKE '열선시트'` | `%`가 없어 사실상 `=`과 동일 | X |
| `OPTIONS IN ('통풍시트', '열선시트', '가죽시트')` | 전체 값이 목록 중 하나와 일치하는가?, `= '통풍시트' OR = '열선시트' OR = '가죽시트'`의 축약형 | X |
| `OPTIONS LIKE '%열선시트%'` | `열선시트`가 문자열 안에 들어 있는가? | O |
- 위 문제에서 `OPTIONS`는 한 셀에 여러 옵션이 콤마로 이어진 문자열 하나로 저장되어 있음 
- `OPTIONS = '열선시트'`, `OPTIONS LIKE '열선시트'`, `OPTIONS IN ('통풍시트', '열선시트', '가죽시트')`은 모두 셀 전체 값의 일치 여부를 비교함. 따라서 옵션이 하나만 있는 자동차만 찾으므로 오답
