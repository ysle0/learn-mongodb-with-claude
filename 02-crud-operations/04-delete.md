# Delete Operations

데이터를 삭제(Delete)하는 메서드와 주의사항을 알아봅니다.

## Methods

### `deleteOne()`

조건에 매칭되는 **첫 번째** 문서 하나만 삭제합니다.

```javascript
db.collection.deleteOne(filter)
```

**예제:**
```javascript
// status가 "reject"인 사용자 중 하나 삭제
db.users.deleteOne({ status: "reject" })
```

### `deleteMany()`

조건에 매칭되는 **모든** 문서를 삭제합니다.

```javascript
db.collection.deleteMany(filter)
```

**예제:**
```javascript
// status가 "reject"인 모든 사용자 삭제
db.users.deleteMany({ status: "reject" })
```

## `findOneAndDelete()`

문서를 찾아 삭제하고, 삭제된 문서를 반환합니다. 원자적(Atomic)으로 동작하므로 큐(Queue) 처리 등에 유용합니다.

```javascript
db.collection.findOneAndDelete(
    filter,
    {
        sort: { ... },
        projection: { ... }
    }
)
```

## Dropping Collections

컬렉션 내의 모든 데이터를 삭제하고 인덱스까지 제거하려면 `drop()`을 사용하는 것이 훨씬 빠릅니다.

```javascript
// users 컬렉션 전체 삭제 (데이터 + 인덱스)
db.users.drop()
```

## Best Practices

1.  **Safety First:** `deleteMany`는 매우 강력하므로, 실행하기 전에 반드시 `find` 쿼리로 삭제 대상 데이터를 먼저 확인(Preview)하세요.
2.  **Soft Delete:** 실제 데이터를 삭제하는 대신 `deleted: true` 또는 `deletedAt: ISODate(...)` 필드를 업데이트하여 "논리적 삭제(Soft Delete)"를 구현하는 것이 안전한 경우가 많습니다. 실수로 삭제된 데이터를 복구할 수 있고, 이력 관리에도 유리합니다.
3.  **TTL Indexes:** 특정 시간이 지나면 자동으로 문서를 삭제하고 싶다면, 직접 `delete` 명령어를 스케줄링하는 것보다 **TTL(Time-To-Live) Index**를 사용하는 것이 효율적입니다.
4.  **Write Concern:** 삭제 작업이 중요할 경우 Write Concern을 설정하여 데이터가 디스크에 영구적으로 반영되었는지 확인할 수 있습니다.
