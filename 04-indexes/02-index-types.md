# Index Types

MongoDB는 다양한 데이터 타입과 쿼리 패턴을 지원하기 위해 특수한 인덱스 타입들을 제공합니다.

## Multikey Index (Array Index)

배열 필드에 인덱스를 생성하면, MongoDB는 배열의 **각 요소**에 대한 인덱스 키를 생성합니다. 이를 Multikey Index라고 합니다.

```javascript
// tags: ["mongodb", "database", "nosql"]
db.posts.createIndex({ tags: 1 })
```
이제 `db.posts.find({ tags: "mongodb" })` 쿼리는 인덱스를 사용하여 빠르게 검색할 수 있습니다.

**제약사항:** 복합 인덱스에서 두 개 이상의 필드가 배열일 수는 없습니다. (적어도 하나의 필드는 단일 값이어야 함)

## Text Index

문자열 내용에 대한 전체 텍스트 검색(Full-Text Search)을 지원합니다.

```javascript
db.articles.createIndex({ content: "text" })

// 검색 ($text 연산자 사용)
db.articles.find({ $text: { $search: "coffee" } })
```

## Geospatial Index

지리 공간 데이터를 효율적으로 쿼리하기 위한 인덱스입니다.

-   **2dsphere:** 지구와 같은 구형 표면에서의 지리 공간 계산 (GeoJSON 객체 사용).
-   **2d:** 2차원 평면에서의 계산.

```javascript
db.places.createIndex({ location: "2dsphere" })
```

## TTL (Time-To-Live) Index

지정된 시간이 지나면 문서를 자동으로 삭제합니다. 세션 정보나 로그 저장에 유용합니다.

```javascript
// createdAt 필드 시간으로부터 1시간(3600초) 후 삭제
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
```
*주의: TTL 인덱스는 Date 타입 필드에만 적용할 수 있으며, 단일 필드 인덱스여야 합니다.*

## Wildcard Index

MongoDB 4.2+부터 지원합니다. 구조를 예측할 수 없는 문서나, 모든 필드에 대해 쿼리가 가능한 경우 유용합니다.

```javascript
// userMetadata 필드 하위의 모든 필드를 인덱싱
db.users.createIndex({ "userMetadata.$**": 1 })
```

## Hashed Index

필드 값의 해시(Hash) 값을 인덱싱합니다. 주로 **Hashed Sharding**에서 샤드 키(Shard Key)를 데이터를 균등하게 분산시키기 위해 사용됩니다.

```javascript
db.users.createIndex({ _id: "hashed" })
```
