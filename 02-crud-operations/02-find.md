# Find (Read) Operations

데이터를 조회(Read)하는 `find` 메서드와 다양한 쿼리 연산자에 대해 알아봅니다.

## `find()`

```javascript
db.collection.find(query, projection)
```

-   **query:** 필터 조건 문서입니다.
-   **projection:** 반환할 필드를 지정합니다.

**예제:**
```javascript
// status가 "active"인 모든 사용자 조회
db.users.find({ status: "active" })

// 이름과 이메일만 조회 (_id는 기본 포함)
db.users.find({ status: "active" }, { name: 1, email: 1 })
```

## `findOne()`

조건에 맞는 첫 번째 문서 하나만 반환합니다.

```javascript
db.users.findOne({ name: "Alice" })
```

## Query Operators

### Comparison Operators
-   `$eq`: 같음 (`=`)
-   `$gt`: 큼 (`>`)
-   `$gte`: 크거나 같음 (`>=`)
-   `$lt`: 작음 (`<`)
-   `$lte`: 작거나 같음 (`<=`)
-   `$ne`: 같이 않음 (`!=`)
-   `$in`: 배열 내의 값 중 하나와 일치 (`IN`)
-   `$nin`: 배열 내의 값과 일치하지 않음

**예제:**
```javascript
// 나이가 25세 이상인 사용자
db.users.find({ age: { $gte: 25 } })

// status가 "A" 또는 "B"인 사용자
db.users.find({ status: { $in: ["A", "B"] } })
```

### Logical Operators
-   `$or`: 하나라도 참이면 선택
-   `$and`: 모두 참이어야 선택
-   `$not`: 조건의 반대
-   `$nor`: 모두 거짓이어야 선택

**예제:**
```javascript
// 나이가 20보다 작거나, 50보다 큰 사용자
db.users.find({ $or: [ { age: { $lt: 20 } }, { age: { $gt: 50 } } ] })
```

### Element Operators
-   `$exists`: 필드 존재 여부 확인
-   `$type`: 필드의 BSON 데이터 타입 확인

## Cursor Methods

`find()`는 커서(Cursor)를 반환합니다. 커서 메서드를 연결(chaining)하여 결과를 제어할 수 있습니다.

-   `.sort({ field: 1 })`: 정렬 (1: 오름차순, -1: 내림차순)
-   `.limit(n)`: 결과 개수 제한
-   `.skip(n)`: 앞의 n개 건너뛰기 (페이지네이션)
-   `.count()`: 결과 개수 반환

**예제:**
```javascript
// 나이 내림차순으로 정렬하여 상위 5명 조회
db.users.find().sort({ age: -1 }).limit(5)
```

## Best Practices

1.  **Indexing:** 쿼리에 자주 사용되는 필드는 반드시 인덱스를 생성해야 합니다. 인덱스가 없으면 컬렉션 전체를 스캔(Collection Scan)하게 되어 성능이 저하됩니다.
2.  **Projection:** 필요한 필드만 조회(`projection`)하여 네트워크 사용량과 메모리 사용량을 줄이세요.
3.  **Covered Queries:** 쿼리 조건과 반환 필드가 모두 인덱스에 포함된다면, 실제 문서를 읽지 않고 인덱스만으로 결과를 반환할 수 있어 매우 빠릅니다.
