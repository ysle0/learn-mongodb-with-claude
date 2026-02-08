# Query Optimization

쿼리 성능을 최적화하기 위한 방법론과 분석 도구에 대해 알아봅니다.

## 1. The ESR Rule (Equality, Sort, Range)

복합 인덱스(Compound Index)를 설계할 때 가장 중요한 경험적 규칙입니다. 인덱스 필드 순서를 다음 순서로 배치하세요.

1.  **Equality (E):** 정확히 일치하는 조건 (`name = "Alice"`)
2.  **Sort (S):** 정렬 조건 (`sort({ age: -1 })`)
3.  **Range (R):** 범위 조건 (`price > 100`)

**예시:**
쿼리: `db.cars.find({ manufacturer: "Tesla", price: { $gt: 50000 } }).sort({ model: 1 })`
최적 인덱스: `{ manufacturer: 1, model: 1, price: 1 }` (E -> S -> R)

이 순서를 지키면 MongoDB가:
1.  Equality 필드로 대상을 좁히고,
2.  이미 정렬된 인덱스를 타므로 별도의 Sort 단계(In-memory sort)를 건너뛰고,
3.  Range 조건으로 나머지를 필터링합니다.

## 2. Using `explain()`

쿼리가 어떻게 실행되는지 분석하려면 `explain()` 메서드를 사용합니다.

```javascript
db.collection.find(query).explain("executionStats")
```

### Key Metrics to Watch
-   **winningPlan.stage:**
    -   `COLLSCAN`: 전체 컬렉션 스캔 (나쁨)
    -   `IXSCAN`: 인덱스 스캔 (좋음)
-   **executionStats.totalKeysExamined:** 검사한 인덱스 키의 수.
-   **executionStats.totalDocsExamined:** 실제 디스크에서 읽어온 문서의 수.
-   **executionStats.nReturned:** 결과로 반환된 문서의 수.

**Ideal Scenario:**
`totalKeysExamined` ≈ `nReturned` (필요한 만큼만 인덱스를 읽음)
`totalDocsExamined` = 0 (Covered Query) 또는 `nReturned`와 비슷함.

## 3. Covered Queries

쿼리의 조건과 반환할 필드(Projection)가 모두 인덱스에 포함되어 있다면, MongoDB는 실제 문서를 읽지 않고 인덱스만으로 결과를 반환할 수 있습니다. 이를 **Covered Query**라고 하며 성능이 매우 뛰어납니다.

```javascript
// Index: { name: 1, age: 1 }
db.users.find({ name: "Alice" }, { age: 1, _id: 0 })
```
위 쿼리는 `name`으로 찾고 `age`만 반환하므로 인덱스만 읽고 끝납니다. (`_id`는 인덱스에 없으므로 제외해야 Covered Query가 됩니다.)

## 4. Query Selectivity

인덱스는 **선택도(Selectivity)**가 높을수록 효율적입니다.
-   **High Selectivity:** 유니크한 값이 많음 (예: `email`, `_id`) -> 인덱스 효율 좋음.
-   **Low Selectivity:** 중복 값이 많음 (예: `gender`, `status`) -> 인덱스 효율 낮음.

선택도가 낮은 필드는 단독 인덱스로는 큰 효과를 보기 어려우며, 복합 인덱스의 앞부분(Prefix)으로 사용할 때도 주의가 필요합니다.
