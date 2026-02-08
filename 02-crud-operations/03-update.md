# Update Operations

데이터를 수정(Update)하는 메서드와 연산자들을 다룹니다.

## Methods

### `updateOne()`
조건에 매칭되는 가장 첫 번째 문서 하나를 수정합니다.

```javascript
db.collection.updateOne(filter, update, options)
```

### `updateMany()`
조건에 매칭되는 모든 문서를 수정합니다.

```javascript
db.collection.updateMany(filter, update, options)
```

### `replaceOne()`
조건에 매칭되는 문서를 새로운 문서로 완전히 교체합니다. (`_id` 제외)

```javascript
db.collection.replaceOne(filter, replacement, options)
```

## Update Operators

MongoDB는 문서의 일부만 수정할 수 있는 강력한 연산자들을 제공합니다.

### Field Update Operators
-   `$set`: 필드 값을 설정합니다. (없으면 생성)
-   `$unset`: 필드를 삭제합니다.
-   `$inc`: 숫자 필드 값을 증가/감소시킵니다.
-   `$mul`: 숫자 필드 값을 곱합니다.
-   `$rename`: 필드 이름을 변경합니다.
-   `$min` / `$max`: 값이 지정된 값보다 작거나/클 때만 업데이트합니다.
-   `$currentDate`: 필드 값을 현재 날짜/시간으로 설정합니다.

**예제:**
```javascript
// 이름이 "Alice"인 사용자의 나이를 29로 변경하고, status를 "active"로 설정
db.users.updateOne(
  { name: "Alice" },
  { $set: { age: 29, status: "active" } }
)

// 모든 제품의 가격을 10% 인상
db.products.updateMany(
  {},
  { $mul: { price: 1.1 } }
)

// 조회수 1 증가
db.articles.updateOne(
    { _id: 123 },
    { $inc: { views: 1 } }
)
```

### Array Update Operators
-   `$push`: 배열에 요소를 추가합니다.
-   `$pop`: 배열의 첫 번째나 마지막 요소를 제거합니다.
-   `$pull`: 조건에 맞는 요소를 배열에서 제거합니다.
-   `$addToSet`: 배열에 값이 없을 때만 추가합니다. (중복 방지)

**예제:**
```javascript
// tags 배열에 "mongodb" 추가
db.posts.updateOne(
  { _id: 1 },
  { $push: { tags: "mongodb" } }
)

// comments 배열에서 "spam"이라는 내용을 가진 댓글 삭제
db.posts.updateMany(
  {},
  { $pull: { comments: { content: "spam" } } }
)
```

## Options

### `upsert: true`
필터 조건에 맞는 문서가 없으면 새로운 문서를 생성(Insert)하고, 있으면 수정(Update)합니다. "Update or Insert"의 줄임말입니다.

```javascript
db.users.updateOne(
  { name: "Bob" },
  { $set: { age: 30 } },
  { upsert: true }
)
```

## Best Practices

1.  **Atomic Operations:** 단일 문서에 대한 업데이트 작업은 원자성(Atomic)을 보장합니다.
2.  **Use Operators:** 문서를 애플리케이션으로 가져와서 수정한 뒤 다시 저장하는 것보다, `$set`, `$inc` 등의 연산자를 사용하여 데이터베이스 내에서 직접 수정하는 것이 효율적이고 동시성 문제(Race Condition)를 줄여줍니다.
3.  **Multi-document Transactions:** 여러 문서에 걸친 변경이 원자적으로 이루어져야 한다면 트랜잭션(Transaction)을 사용하세요.
