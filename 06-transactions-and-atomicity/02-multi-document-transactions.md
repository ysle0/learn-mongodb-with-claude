# Multi-Document Transactions

MongoDB 4.0부터 Replica Set에서, 4.2부터 Sharded Cluster에서 다중 문서 ACID 트랜잭션을 지원합니다.

## ACID Properties
-   **Atomicity (원자성):** 트랜잭션 내의 모든 작업이 성공하거나, 실패 시 모두 롤백됩니다.
-   **Consistency (일관성):** 트랜잭션이 성공하면 데이터베이스는 일관된 상태를 유지합니다.
-   **Isolation (격리성):** 트랜잭션 수행 중 다른 트랜잭션이 중간 결과를 볼 수 없습니다. (Snapshot Isolation)
-   **Durability (지속성):** 커밋된 트랜잭션은 영구적으로 저장됩니다. (Write Concern 설정에 따름)

## Usage Example (Node.js Driver)

```javascript
const session = client.startSession();

try {
  await session.withTransaction(async () => {
    const coll1 = client.db('mydb').collection('foo');
    const coll2 = client.db('mydb').collection('bar');

    // Important: Pass the session to each operation
    await coll1.insertOne({ abc: 1 }, { session });
    await coll2.insertOne({ xyz: 999 }, { session });
  });
  // Automatically committed if closure returns successfully
  console.log('Transaction committed.');
} catch (e) {
  console.log('Transaction aborted due to an error: ' + e);
} finally {
  await session.endSession();
}
```

## Limitations & Best Practices

1.  **Replica Set Required:** 트랜잭션은 Standalone 인스턴스에서는 작동하지 않습니다. Replica Set이 구성되어 있어야 합니다.
2.  **Performance Cost:** 트랜잭션은 일반적인 쓰기 작업보다 비용이 큽니다.
    -   가능하면 데이터 모델링(Embedding)을 통해 단일 문서 원자성을 활용하세요.
    -   꼭 필요한 경우에만 트랜잭션을 사용하세요.
3.  **Transaction Lifetime:** 트랜잭션은 기본적으로 60초 내에 완료되어야 합니다. 너무 오래 걸리는 트랜잭션은 만료되어 롤백됩니다.
4.  **Modification Limit:** 단일 트랜잭션 내에서 수정하는 문서 수는 1,000개 미만을 권장합니다.
5.  **DDL Operations:** 트랜잭션 내에서 컬렉션이나 인덱스를 생성하는 작업은 제한적입니다. 미리 생성해두는 것이 좋습니다.

## When to Use?
-   금융 거래 (송금)
-   재고 관리 (주문 생성 및 재고 차감)
-   상호 참조가 많은 정규화된 데이터 모델의 일관성 유지
