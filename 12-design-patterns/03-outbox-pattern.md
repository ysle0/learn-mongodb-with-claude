# Outbox Pattern

마이크로서비스 환경에서 **데이터베이스 업데이트**와 **메시지 발행(Event Publishing)** 간의 일관성을 보장하기 위한 패턴입니다. "DB에는 저장했는데 메시지 큐에 보내기 전에 실패하면?"이라는 문제를 해결합니다.

## Concept
1.  비즈니스 데이터를 저장할 때, **Outbox**라는 별도 컬렉션(또는 동일 문서 내의 필드)에 "보낼 메시지"를 **같은 트랜잭션**으로 저장합니다.
2.  별도의 프로세스(Message Relay)가 Outbox를 읽어서 메시지 브로커(Kafka, RabbitMQ)로 전송합니다.
3.  전송이 성공하면 Outbox에서 해당 메시지를 삭제하거나 처리 완료 표시를 합니다.

## Implementation with MongoDB

### 1. Using Multi-Document Transaction
가장 확실한 방법입니다.

```javascript
// Inside a transaction
await session.withTransaction(async () => {
  // 1. Business Logic
  await db.collection('orders').insertOne(orderData, { session });

  // 2. Insert into Outbox
  await db.collection('outbox').insertOne({
    topic: 'OrderCreated',
    payload: orderData,
    status: 'PENDING',
    createdAt: new Date()
  }, { session });
});
```

### 2. Using Change Streams (Alternative)
MongoDB의 Change Stream을 Outbox 테이블의 Relay 역할로 사용할 수 있습니다.
-   `outbox` 컬렉션을 `watch()` 하다가 새로운 문서가 들어오면 메시지 큐로 전송합니다.
-   전송 후 `ack`를 처리합니다.

## Why MongoDB?
MongoDB의 **유연한 스키마** 덕분에 다양한 형태의 이벤트 페이로드(Payload)를 Outbox 컬렉션에 JSON 그대로 저장하기 매우 유리합니다. RDBMS처럼 페이로드를 문자열로 직렬화할 필요가 없습니다.
