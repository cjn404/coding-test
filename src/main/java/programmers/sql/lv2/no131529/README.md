# Lv 2. 카테고리 별 상품 개수 구하기 (No. 131529)

🔗 [문제 바로가기](https://school.programmers.co.kr/learn/courses/30/lessons/131529)

## 문제 설명

다음은 어느 의류 쇼핑몰에서 판매 중인 상품들의 정보를 담은 `PRODUCT` 테이블입니다. `PRODUCT` 테이블은 아래와 같은 구조로 되어있으며, `PRODUCT_ID`, `PRODUCT_CODE`, `PRICE`는 각각 상품 ID, 상품코드, 판매가를 나타냅니다.

| COLUMN NAME | TYPE | NULLABLE |
|---|---|---|
| PRODUCT_ID | INTEGER | FALSE |
| PRODUCT_CODE | VARCHAR (8) | FALSE |
| PRICE | INTEGER | FALSE |

상품 별로 중복되지 않는 8자리 상품코드 값을 가지며, 앞의 2자리는 카테고리 코드를 의미합니다.

## 문제

`PRODUCT` 테이블에서 상품 카테고리 코드(`PRODUCT_CODE` 앞 2자리) 별 상품 개수를 출력하는 SQL문을 작성해주세요. 결과는 상품 카테고리 코드를 기준으로 오름차순 정렬해주세요.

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

상품 카테고리 코드 별 상품은 아래와 같으므로,

- `A1`: `PRODUCT_ID`가 1, 2 인 상품
- `C3`: `PRODUCT_ID`가 3, 4, 5 인 상품
- `K1`: `PRODUCT_ID`가 6 인 상품

다음과 같은 결과가 나와야 합니다.

| CATEGORY | PRODUCTS |
|---|---|
| A1 | 2 |
| C3 | 3 |
| K1 | 1 |

## 풀이

```sql
SELECT LEFT(PRODUCT_CODE, 2) CATEGORY,
       COUNT(*) PRODUCTS
FROM PRODUCT
GROUP BY LEFT(PRODUCT_CODE, 2)
ORDER BY CATEGORY;
```

- 문자열 자르기 함수
    - 예시 문자열 = `'A1000011'`. SQL은 위치를 **1부터** 셈
        ```sql
        문자열:   A  1  0  0  0  0  1  1
        위치:     1  2  3  4  5  6  7  8

        LEFT(문자열, 2)   →  [A  1] 0  0  0  0  1  1    →  'A1'
                            ← 앞에서 2글자

        RIGHT(문자열, 3)  →  A  1  0  0  0 [0  1  1]    →  '011'
                                       뒤에서 3글자 →
        ```

    | 함수 | 형식 | 의미 | 예시 | 결과 |
    |---|---|---|---|---|
    | `LEFT` | `LEFT(문자열, n)` | 앞(좌측)에서 n글자 | `LEFT('A1000011', 2)` | `A1` |
    | `RIGHT` | `RIGHT(문자열, n)` | 뒤(우측)에서 n글자 | `RIGHT('A1000011', 3)` | `011` |
    | `SUBSTR` | `SUBSTR(문자열, 시작위치, 길이)` | 시작위치부터 길이만큼 | `SUBSTR('A1000011', 3, 4)` | `0000` |
    | `SUBSTRING` | `SUBSTRING(문자열, 시작위치, 길이)` | 시작위치부터 길이만큼 | `SUBSTRING('A1000011', 1, 2)` | `A1` |
    - `LEFT`, `RIGHT`는 시작 위치를 정하지 않고 몇 글자를 가져올지만 정함. 중간을 자르려면 `SUBSTR`, `SUBSTRING`을 써야 함    

    - 주의: DB에 따라 지원하는 함수 상이
        | DB | LEFT | SUBSTR | SUBSTRING |
        |---|---|---|---|
        | MySQL | O | O | O |
        | Oracle | X | O | X |
        | SQL Server | O | X | O (길이 생략 불가) |

- SQL 실행 순서: `FROM (+ JOIN)` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`
    - 별칭 사용: 별칭은 `SELECT`에서 만들어지므로, `ORDER BY`는 항상 사용 가능. `GROUP BY`는 순서상 사용할 수 없어야 하지만, MySQL에서 예외적으로 허용
        | 순서 | 구문 | 하는 일 |
        |---|---|---|
        | 1 | `FROM` / `JOIN` | 데이터를 가져올 테이블을 정하고 합침 |
        | 2 | `WHERE` | 행 단위로 거름(집계 함수는 쓸 수 없음) |
        | 3 | `GROUP BY` | 행을 그룹으로 묶음 |
        | 4 | `HAVING` | 묶은 그룹을 거름(`COUNT(*) > 1` 같은 조건) |
        | 5 | `SELECT` | 출력할 칼럼을 고르고 별칭(`AS`)을 정함 |
        | 6 | `ORDER BY` | 결과를 정렬 |
        | 7 | `LIMIT` | 출력할 행 수를 제한 |

- `COUNT(*)` vs `COUNT(칼럼)`
    - `COUNT(*)`: 행 개수를 셈 (`NULL`이 있는 행 포함)
    - `COUNT(칼럼)`: 해당 칼럼이 `NULL`이 아닌 행만 셈
    - 이 문제는 모든 칼럼이 NULL을 허용하지 않으므로 결과가 같음
    - 주의: `COUNT (*)`처럼 함수 이름과 괄호 사이를 띄우면 MySQL에서 오류. 항상 붙여 쓸 것

## 다른 풀이

```sql
SELECT SUBSTR(PRODUCT_CODE, 1, 2) AS CATEGORY, 
       COUNT(*) AS PRODUCTS
FROM PRODUCT
GROUP BY SUBSTR(PRODUCT_CODE, 1, 2)
ORDER BY CATEGORY ASC;
```

```sql
SELECT SUBSTRING(PRODUCT_CODE, 1, 2) AS CATEGORY,
       COUNT(*) AS PRODUCTS
FROM PRODUCT
GROUP BY SUBSTRING(PRODUCT_CODE, 1, 2)
ORDER BY CATEGORY ASC;
```