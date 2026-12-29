# Lv 2. 가격대 별 상품 개수 구하기 (No. 131530)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/131530)

## 문제 설명

다음은 어느 의류 쇼핑몰에서 판매 중인 상품들의 정보를 담은 `PRODUCT` 테이블입니다. `PRODUCT` 테이블은 아래와 같은 구조로 되어있으며, `PRODUCT_ID`, `PRODUCT_CODE`, `PRICE`는 각각 상품 ID, 상품코드, 판매가를 나타냅니다.

| COLUMN NAME | TYPE | NULLABLE |
|---|---|---|
| PRODUCT_ID | INTEGER | FALSE |
| PRODUCT_CODE | VARCHAR (8) | FALSE |
| PRICE | INTEGER | FALSE |

상품 별로 중복되지 않는 8자리 상품코드 값을 가지며 앞 2자리는 카테고리 코드를 나타냅니다.

## 문제

`PRODUCT` 테이블에서 만원 단위의 가격대 별로 상품 개수를 출력하는 SQL문을 작성해주세요. 이때 컬럼명은 각각 `PRICE_GROUP`, `PRODUCTS`로 지정해주시고, 가격대 정보는 각 구간의 최소금액(10,000원 이상 ~ 20,000원 미만인 구간인 경우 10,000)으로 표시해주세요. 결과는 가격대를 기준으로 오름차순 정렬해주세요.

## 예시

예를 들어 `PRODUCT` 테이블이 다음과 같다면

| PRODUCT_ID | PRODUCT_CODE | PRICE |
|---|---|---|
| 1 | A1000011 | 10000 |
| 2 | A1000045 | 9000 |
| 3 | C3000002 | 22000 |
| 4 | C3000006 | 15000 |
| 5 | C3000010 | 30000 |
| 6 | K1000023 | 17000 |

만원 단위의 가격대 별로 상품을 나누면

- 가격대가 0원 ~ 1만원 미만인 상품은 PRODUCT_ID 가 2인 상품 1개,
- 가격대가 1만원 이상 ~ 2만원 미만인 상품들은 PRODUCT_ID 가 1, 4, 6인 상품 3개,
- 가격대가 2만원 이상 ~ 3만원 미만인 상품은 PRODUCT_ID 가 3인 상품 1개,
- 가격대가 3만원 이상 ~ 4만원 미만인 상품은 PRODUCT_ID 가 5인 상품 1개,

에 각각 해당하므로 다음과 같이 결과가 나와야 합니다.

| PRICE_GROUP | PRODUCTS |
|---|---|
| 0 | 1 |
| 10000 | 3 |
| 20000 | 1 |
| 30000 | 1 |

## 풀이

```sql
SELECT 
    FLOOR(PRICE / 10000) * 10000 PRICE_GROUP, 
    COUNT(*) PRODUCTS
FROM PRODUCT
GROUP BY FLOOR(PRICE/10000) * 10000
ORDER BY PRICE_GROUP;
```

- `FLOOR(PRICE / 10000) * 10000`
    1. `PRICE / 10000`: 가격을 10,000으로 나눔
    2. `FLOOR()`: 소수점 이하를 버리고 정수로 내림
    3. `* 10000`: 만원 단위의 가격대 최솟값으로 변환
- `FLOOR()` vs `TRUNCATE()`
    | 구분 | FLOOR() | TRUNCATE() |
    |---|---|---|
    | 계산 방식 | 나누기 → 내림 → 곱하기 | 지정 자릿수 이하 버림 |
    | 가독성 | 계산 과정이 명확함 | 코드가 간결함 |
    | 결과 | 동일 | 동일 |
    | 특징 | 가격 구간 계산에 활용하기 좋음 | 특정 자릿수 이하를 버릴 때 편리함 |

## 다른 풀이

```sql
SELECT 
    TRUNCATE(PRICE, -4) AS PRICE_GROUP, 
    COUNT(*) AS PRODUCTS
FROM PRODUCT
GROUP BY TRUNCATE(PRICE, -4)
ORDER BY PRICE_GROUP ASC;
```

- `TRUNCATE(PRICE, -4)`
    - `TRUNCATE(숫자, 자릿수)`: 지정한 자릿수 아래를 버리는 함수
        - `-4`: 만원 단위 미만의 자릿수를 버림

- 소수점 처리 함수 비교
    | 구분 | FLOOR() | CEIL() / CEILING() | ROUND() | TRUNCATE() |
    |---|---|---|---|---|
    | 기능 | 내림 | 올림 | 반올림 | 지정 자릿수 이하 버림 |
    | 처리 기준 | 현재 값 이하의 가장 큰 정수 | 현재 값 이상의 가장 작은 정수 | 가장 가까운 값으로 반올림 | 지정 자릿수 이후 제거 |
    | 기본 문법 | `FLOOR(숫자)` | `CEIL(숫자)` | `ROUND(숫자, 자릿수)` | `TRUNCATE(숫자, 자릿수)` |
    | 양수 예시 | `FLOOR(1.7)` | `CEIL(1.7)` | `ROUND(1.7)` | `TRUNCATE(1.7, 0)` |
    | 양수 결과 | 1 | 2 | 2 | 1 |
    | 음수 예시 | `FLOOR(-1.7)` | `CEIL(-1.7)` | `ROUND(-1.7)` | `TRUNCATE(-1.7, 0)` |
    | 음수 결과 | -2 | -1 | -2 | -1 |
    | 소수점 자릿수 지정 | 불가능 | 불가능 | 가능 | 가능 |
    | 주요 활용 | 가격 구간 분류 | 올림 계산 | 평균 및 금액 반올림 | 특정 자릿수 이하 제거 |

```sql
SELECT
    (PRICE DIV 10000) * 10000 AS PRICE_GROUP,
    COUNT(*) AS PRODUCTS
FROM PRODUCT
GROUP BY (PRICE DIV 10000) * 10000
ORDER BY PRICE_GROUP ASC;
```

```sql
SELECT
    PRICE - MOD(PRICE, 10000) AS PRICE_GROUP,
    COUNT(*) AS PRODUCTS
FROM PRODUCT
GROUP BY PRICE - MOD(PRICE, 10000)
ORDER BY PRICE_GROUP ASC;
```

## 풀이별 차이

| 구분 | FLOOR() | TRUNCATE() | DIV | MOD() |
|---|---|---|---|---|
| 계산 방식 | 나누기 → 내림 → 곱하기 | 지정 자릿수 이하 버림 | 정수 몫 → 곱하기 | 나머지 계산 → 빼기 |
| 핵심 표현 | `FLOOR(PRICE / 10000) * 10000` | `TRUNCATE(PRICE, -4)` | `(PRICE DIV 10000) * 10000` | `PRICE - MOD(PRICE, 10000)` |
| 주요 기능 | 소수점 이하 내림 | 지정 자릿수 이하 버림 | 정수 나눗셈의 몫 계산 | 나눗셈의 나머지 계산 |
| 결과 | 동일 | 동일 | 동일 | 동일 |
| 특징 | 가격 구간 계산에 적합 | 자릿수 기준 데이터 처리에 적합 | 정수 단위 그룹화에 적합 | 배수 단위 그룹화에 적합 |
| 추천 상황 | 가격대별 그룹화 | 특정 자릿수 이하 제거 | 정수 몫을 활용한 그룹화 | 나머지를 활용한 구간 계산 |