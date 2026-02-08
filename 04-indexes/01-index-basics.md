# Index Basics

인덱스(Index)는 데이터베이스 쿼리의 효율성을 높이기 위한 자료 구조입니다. 책의 맨 뒤에 있는 '색인'과 같은 역할을 하여, 모든 데이터를 스캔(Full Collection Scan)하지 않고도 빠르게 원하는 데이터를 찾을 수 있게 해줍니다.

## Single Field Index

가장 기본적인 인덱스 형태로, 하나의 필드에 대해 인덱스를 생성합니다.

```javascript
// name 필드에 오름차순(1) 인덱스 생성
db.users.createIndex({ name: 1 })
```

-   **Sort Order:** 단일 필드 인덱스에서는 정렬 방향(1 또는 -1)이 크게 중요하지 않습니다. MongoDB는 인덱스를 어느 방향으로든 탐색할 수 있기 때문입니다.

## Compound Index

두 개 이상의 필드를 결합하여 생성하는 인덱스입니다. 필드의 순서(Order)가 매우 중요합니다.

```javascript
// age(오름차순), name(내림차순) 순서로 복합 인덱스 생성
db.users.createIndex({ age: 1, name: -1 })
```

### The "Leftmost Prefix" Rule
복합 인덱스는 인덱스 필드의 왼쪽부터 순서대로 매칭되는 쿼리만 지원합니다.
예를 들어 `{ age: 1, name: -1 }` 인덱스가 있을 때:

-   **지원함:**
    -   `find({ age: 25 })`
    -   `find({ age: 25, name: "Alice" })`
-   **지원하지 않음 (비효율적):**
    -   `find({ name: "Alice" })` -> `age` 없이 `name`만으로는 인덱스를 탈 수 없습니다.

## Index Properties

### Unique Index
중복된 값을 허용하지 않습니다. `_id` 필드는 기본적으로 Unique Index가 적용되어 있습니다.

```javascript
db.users.createIndex({ email: 1 }, { unique: true })
```

### Partial Index
조건에 맞는 문서만 인덱싱합니다. 인덱스 크기를 줄이고 성능을 높일 수 있습니다.

```javascript
// age가 20 이상인 문서만 인덱싱
db.users.createIndex(
   { name: 1 },
   { partialFilterExpression: { age: { $gte: 20 } } }
)
```

### Sparse Index
인덱스 필드가 존재하는 문서만 인덱싱합니다. (Partial Index가 더 유연한 기능을 제공하므로 최근에는 Partial Index 사용을 권장합니다.)

## Managing Indexes

```javascript
// 인덱스 목록 확인
db.collection.getIndexes()

// 인덱스 삭제
db.collection.dropIndex("index_name")
```
