# Insert Operations

MongoDB는 데이터를 생성(Create)하기 위해 다양한 메서드를 제공합니다.

## `insertOne()`

단일 문서를 컬렉션에 삽입합니다.

```javascript
db.collection.insertOne(
   <document>,
   {
      writeConcern: <document>
   }
)
```

**예제:**
```javascript
db.users.insertOne({
  name: "Alice",
  age: 28,
  status: "active"
})
```

**반환값:**
`InsertOneResult` 객체를 반환하며, 여기에는 삽입된 문서의 `_id`가 포함됩니다.

## `insertMany()`

여러 문서를 한 번에 삽입합니다.

```javascript
db.collection.insertMany(
   [ <document 1>, <document 2>, ... ],
   {
      writeConcern: <document>,
      ordered: <boolean>
   }
)
```

-   **ordered (기본값: true):** 순차적으로 삽입을 시도합니다. 오류 발생 시 중단됩니다.
-   **ordered: false:** 병렬로 처리를 시도하며, 일부 실패하더라도 나머지는 계속 삽입합니다.

**예제:**
```javascript
db.users.insertMany([
  { name: "Bob", age: 30 },
  { name: "Charlie", age: 25 },
  { name: "David", age: 35 }
])
```

## Best Practices

1.  **Batch Inserts:** 대량의 데이터를 넣을 때는 반복문에서 `insertOne`을 호출하는 것보다 `insertMany`를 사용하는 것이 네트워크 오버헤드를 줄여 훨씬 효율적입니다.
2.  **Write Concern:** 데이터의 중요도에 따라 Write Concern(`w: 1`, `w: "majority"`)을 설정하여 데이터 내구성을 보장받을 수 있습니다.
3.  **Automatic _id:** `_id` 필드를 명시하지 않으면 드라이버나 서버가 자동으로 생성합니다. 클라이언트 측에서 생성하는 것이 샤딩 등 특정 시나리오에서 유리할 수 있습니다.
