# Change Streams

Change Streams는 컬렉션, 데이터베이스, 또는 전체 배포(Deployment)에서 발생하는 데이터 변경 사항을 애플리케이션이 실시간으로 감지할 수 있게 해주는 기능입니다.

## How it Works
MongoDB의 복제 로그(Oplog)를 기반으로 작동하며, 애플리케이션은 변경 이벤트를 스트림 형태로 구독합니다.

## Usage Example (Node.js)

```javascript
const collection = db.collection('inventory');
const changeStream = collection.watch();

changeStream.on('change', (next) => {
  // next: 변경 이벤트 문서 (Change Event Document)
  console.log(next);
});
```

### Filtering Changes
특정 조건에 맞는 변경 사항만 구독할 수 있습니다. (Aggregation Pipeline 문법 사용)

```javascript
const pipeline = [
  { $match: { 'fullDocument.username': 'alice' } }
];
const changeStream = collection.watch(pipeline);
```

## Resume Tokens
Change Stream은 연결이 끊기더라도 중단된 지점부터 다시 데이터를 받을 수 있는 **Resume Token**을 제공합니다.
각 변경 이벤트에는 `_id` 필드에 토큰이 포함되어 있으며, `resumeAfter` 옵션에 이 토큰을 전달하여 스트림을 재개할 수 있습니다.

## Use Cases
-   **실시간 알림:** 사용자가 글을 쓰면 팔로워들에게 알림 전송.
-   **데이터 동기화:** MongoDB의 변경 사항을 Elasticsearch나 Redis 같은 다른 데이터 저장소로 동기화 (ETL).
-   **감사 로그 (Audit Log):** 데이터 변경 이력을 별도로 기록.
