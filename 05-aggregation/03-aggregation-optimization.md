# Aggregation Optimization

Aggregation Pipeline의 성능을 극대화하기 위한 전략입니다.

## 1. Filter Early (`$match` First)

가장 중요한 규칙입니다. `$match` 스테이지를 파이프라인의 **맨 처음**에 배치하세요.
-   **Index Usage:** 파이프라인 초기의 `$match`는 인덱스를 사용할 수 있습니다.
-   **Data Reduction:** 이후 스테이지(`$group`, `$project`, `$lookup` 등)로 넘어가는 문서의 수를 줄여 메모리와 CPU 사용량을 획기적으로 낮춥니다.

## 2. Using Indexes in Pipelines

다음 스테이지들은 인덱스를 활용할 수 있습니다.
-   `$match` (파이프라인 시작 부분)
-   `$sort` (파이프라인 시작 부분)
-   `$limit` (`$sort` 바로 뒤에 올 때 최적화됨)
-   `$lookup` (`foreignField`에 인덱스가 있어야 함)

## 3. Projection Optimization

`$project`를 사용하여 필요한 필드만 다음 스테이지로 넘기세요.
-   **Network:** 데이터 전송량 감소.
-   **Memory:** 인메모리 처리 용량 확보 (특히 `$group` 전에 불필요한 필드 제거).

## 4. Pipeline Sequence Optimization

MongoDB 옵티마이저는 자동으로 파이프라인 순서를 최적화하려고 시도합니다.
-   `$project` + `$match` -> `$match`가 `$project` 앞으로 이동 (가능한 경우).
-   `$sort` + `$match` -> `$match`가 `$sort` 앞으로 이동.

하지만 옵티마이저에 의존하기보다, 처음부터 최적화된 순서로 작성하는 것이 좋습니다.

## 5. Memory Limits & `allowDiskUse`

기본적으로 각 집계 스테이지는 **100MB**의 RAM 제한이 있습니다. 이 제한을 초과하면 오류가 발생합니다.
대용량 데이터를 정렬하거나 그룹화할 때는 `allowDiskUse: true` 옵션을 사용하여 임시 디스크 공간을 활용하도록 설정해야 합니다.

```javascript
db.orders.aggregate(
  [ ... ],
  { allowDiskUse: true }
)
```
*주의: 디스크를 사용하면 인메모리 처리보다 속도가 느려집니다.*

## 6. Avoiding `$unwind` + `$group` Anti-pattern

배열의 요소를 필터링하거나 가공하기 위해 무조건 `$unwind` 후 다시 `$group`으로 합치는 것은 비효율적입니다.
대신 `$filter`, `$map`, `$reduce`와 같은 **Array Operators**를 `$project` 내에서 사용하는 것이 훨씬 빠릅니다.
