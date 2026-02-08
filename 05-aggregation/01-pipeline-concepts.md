# Pipeline Concepts

Aggregation Framework는 데이터를 가공하고 분석하기 위한 강력한 도구입니다. UNIX 파이프라인(`|`)과 유사하게, 문서들이 여러 **단계(Stage)**를 거치면서 변형되고 집계됩니다.

## Structure

```javascript
db.collection.aggregate([
  { $stage1: { ... } },
  { $stage2: { ... } },
  { $stage3: { ... } }
])
```

## Common Stages

### 1. `$match`
조건에 맞는 문서만 필터링합니다. SQL의 `WHERE` 절과 유사합니다.
*Best Practice:* 파이프라인의 **가장 앞쪽**에 배치하여 처리할 데이터 양을 줄이세요.

```javascript
{ $match: { status: "active" } }
```

### 2. `$group`
문서들을 특정 키를 기준으로 그룹화하고 집계합니다. SQL의 `GROUP BY`와 유사합니다.

```javascript
{
  $group: {
    _id: "$category", // 그룹화 기준 필드 ($ + 필드명)
    totalQty: { $sum: "$quantity" }, // 집계 연산자
    avgPrice: { $avg: "$price" }
  }
}
```

### 3. `$project`
문서의 구조를 변경합니다. 필드를 선택(Select), 이름 변경(Rename), 계산(Calculate) 또는 제외(Exclude)할 수 있습니다. SQL의 `SELECT`와 유사합니다.

```javascript
{
  $project: {
    _id: 0,
    name: 1,
    fullName: { $concat: ["$firstName", " ", "$lastName"] } // 새로운 계산된 필드
  }
}
```

### 4. `$sort`
문서를 정렬합니다. SQL의 `ORDER BY`와 유사합니다.

```javascript
{ $sort: { totalQty: -1 } }
```

### 5. `$limit` & `$skip`
결과 문서의 수를 제한하거나 건너뜁니다.

## Example Flow

**Goal:** "active" 상태인 주문들의 카테고리별 총 판매액을 계산하고, 상위 5개 카테고리를 조회.

```javascript
db.orders.aggregate([
  // 1. Filter active orders
  { $match: { status: "active" } },

  // 2. Group by category and sum amount
  {
    $group: {
      _id: "$category",
      totalAmount: { $sum: "$amount" }
    }
  },

  // 3. Sort by totalAmount descending
  { $sort: { totalAmount: -1 } },

  // 4. Limit top 5
  { $limit: 5 }
])
```
