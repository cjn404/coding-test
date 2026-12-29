# Lv 2. 가격이 제일 비싼 식품의 정보 출력하기 (No. 131115)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/131115)

## 문제 설명

`FOOD_PRODUCT` 테이블은 식품의 정보를 담은 테이블입니다. `FOOD_PRODUCT` 테이블 구조는 다음과 같으며, `PRODUCT_ID`, `PRODUCT_NAME`, `PRODUCT_CD`, `CATEGORY`, `PRICE`는 각각 식품 ID, 식품 이름, 식품 코드, 식품분류, 식품 가격을 의미합니다.

| COLUMN NAME | TYPE | NULLABLE |
|---|---|---|
| PRODUCT_ID | VARCHAR (10) | FALSE |
| PRODUCT_NAME | VARCHAR (50) | FALSE |
| PRODUCT_CD | VARCHAR (10) | TRUE |
| CATEGORY | VARCHAR (10) | TRUE |
| PRICE | NUMBER | TRUE |

## 문제

`FOOD_PRODUCT` 테이블에서 가격이 제일 비싼 식품의 식품 ID, 식품 이름, 식품 코드, 식품분류, 식품 가격을 조회하는 SQL문을 작성해주세요.

## 예시

예를 들어 `FOOD_PRODUCT` 테이블이 다음과 같을 때

| PRODUCT_ID | PRODUCT_NAME | PRODUCT_CD | CATEGORY | PRICE |
|---|---|---|---|---|
| P0018 | 맛있는고추기름 | CD_OL00008 | 식용유 | 6100 |
| P0019 | 맛있는카놀라유 | CD_OL00009 | 식용유 | 5100 |
| P0020 | 맛있는산초유 | CD_OL00010 | 식용유 | 6500 |
| P0021 | 맛있는케첩 | CD_OL00001 | 소스 | 4500 |
| P0022 | 맛있는마요네즈 | CD_OL00002 | 소스 | 4700 |

SQL을 실행하면 다음과 같이 출력되어야 합니다.

| PRODUCT_ID | PRODUCT_NAME | PRODUCT_CD | CATEGORY | PRICE |
|---|---|---|---|---|
| P0020 | 맛있는산초유 | CD_OL00010 | 식용유 | 6500 |

## 풀이

```sql
SELECT
    PRODUCT_ID,
    PRODUCT_NAME,
    PRODUCT_CD,
    CATEGORY,
    PRICE
FROM FOOD_PRODUCT
WHERE PRICE = (
    SELECT MAX(PRICE)
    FROM FOOD_PRODUCT
);
```
1. `SELECT MAX(PRICE) FROM FOOD_PRODUCT`: 서브쿼리를 사용하여 최고가 조회
2. `WHERE PRICE = (...)`: 서브쿼리에서 구한 최고가와 일치하는 행 조회
3. `SELECT`: 해당 식품의 ID, 이름, 코드, 분류, 가격 출력
- 결론: 서브쿼리로 최고가를 구한 후, WHERE 조건으로 해당 가격을 가진 행 전체를 조회 
- 풀이별 차이
    | 구분 | MAX() + 서브쿼리 | ORDER BY + LIMIT |
    |---|---|---|
    | 조회 방식 | 최댓값과 일치하는 행 조회 | 내림차순 정렬 후 첫 행 조회 |
    | 최고가인 식품이 1개 | 1행 반환 | 1행 반환 |
    | 최고가인 식품인 여러 개 | 모든 행 반환 | 1행만 반환 |
    | 특징 | 최고 가격인 모든 식품 조회 가능 | 가장 비싼 식품 1개만 조회 |

## 오답 풀이

```sql
SELECT
    PRODUCT_ID,
    PRODUCT_NAME,
    PRODUCT_CD,
    CATEGORY,
    MAX(PRICE) AS PRICE
FROM FOOD_PRODUCT;
```
- `MAX(컬럼명)`: 컬럼에서 최댓값만 반환하는 집계 함수
    - `MAX(컬럼명)`는 최댓값을 구할 뿐, 해당 최댓값을 가진 행 전체를 조회 X
    - 따라서 위 풀이에서 `PRICE`를 제외한 나머지 컬럼(`PRODUCT_ID`, `PRODUCT_NAME`, `PRODUCT_CD`, `CATEGORY`)은 집계 함수가 적용되지 않은 일반 컬럼으로, `MAX(PRICE)`로 구한 최고가와 나머지 컬럼의 값이 동일한 행에서 가져온다는 보장 X

## 다른 풀이

```sql
SELECT
    PRODUCT_ID,
    PRODUCT_NAME,
    PRODUCT_CD,
    CATEGORY,
    PRICE
FROM FOOD_PRODUCT
ORDER BY PRICE DESC
LIMIT 1;
```
- 가격을 내림차순으로 정렬(`ORDER BY PRICE DESC`)한 후, 첫 번째 행만(`LIMIT 1`) 반환