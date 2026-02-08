# Advanced Stages

더 복잡한 데이터 처리를 위한 고급 스테이지들입니다.

## `$lookup` (Left Outer Join)

다른 컬렉션의 문서를 현재 문서에 조인(Join)합니다. SQL의 `LEFT OUTER JOIN`과 유사합니다.

```javascript
{
  $lookup: {
    from: "orders",       // 조인할 대상 컬렉션
    localField: "_id",    // 현재 컬렉션의 매칭 필드
    foreignField: "userId", // 대상 컬렉션의 매칭 필드
    as: "orderHistory"    // 결과를 저장할 배열 필드 이름
  }
}
```
**결과:** `orderHistory` 필드에 매칭된 `orders` 문서들이 **배열** 형태로 들어갑니다.

## `$unwind`

배열 필드를 풀어서 여러 개의 문서로 만듭니다. 배열의 길이만큼 문서 수가 늘어납니다. 주로 `$lookup` 결과나 태그 배열 등을 처리할 때 사용합니다.

```javascript
// Before: { _id: 1, tags: ["A", "B"] }
{ $unwind: "$tags" }
// After:
// { _id: 1, tags: "A" }
// { _id: 1, tags: "B" }
```

## `$bucket`

데이터를 지정된 범위(Bucket)별로 그룹화합니다. 히스토그램 등을 만들 때 유용합니다.

```javascript
{
  $bucket: {
    groupBy: "$price",
    boundaries: [ 0, 50, 100, 200 ], // 0-49, 50-99, 100-199
    default: "Other", // 범위 밖의 값 처리
    output: {
      count: { $sum: 1 },
      items: { $push: "$name" }
    }
  }
}
```

## `$facet`

하나의 입력 스트림에 대해 **여러 개의 병렬 파이프라인**을 실행합니다. 한 번의 쿼리로 여러 통계 데이터를 동시에 얻을 수 있습니다.

```javascript
{
  $facet: {
    "priceStats": [
      { $match: { price: { $exists: true } } },
      { $bucket: { groupBy: "$price", boundaries: [0, 100, 200] } }
    ],
    "categoryStats": [
      { $sortByCount: "$category" }
    ]
  }
}
```
**결과:** `{ "priceStats": [...], "categoryStats": [...] }` 형태의 단일 문서가 반환됩니다.
