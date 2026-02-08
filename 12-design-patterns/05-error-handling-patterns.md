# Error Handling Patterns

MongoDB 애플리케이션에서 발생할 수 있는 주요 에러 유형과 처리 전략입니다.

## 1. Duplicate Key Error (E11000)
Unique Index 제약 조건을 위반했을 때 발생합니다.

-   **Handling:**
    -   사용자에게 "이미 존재하는 값입니다"라고 알림.
    -   (경우에 따라) `upsert: true`를 사용하여 덮어쓰기 시도.

## 2. Transient Transaction Errors
네트워크 문제나 프라이머리 선출 등으로 인해 트랜잭션이 일시적으로 실패할 수 있습니다. MongoDB 드라이버는 이를 위해 **Retryable Writes** 기능을 제공하지만, 트랜잭션 내에서는 명시적인 재시도 로직이 필요할 수 있습니다.

-   **Handling:**
    -   에러 라벨 `TransientTransactionError` 확인.
    -   전체 트랜잭션을 처음부터 다시 시도(Retry).

## 3. Write Concern Errors
설정된 Write Concern(예: `w: "majority"`)을 만족하지 못했을 때 발생합니다. 데이터는 저장되었을 수도, 아닐 수도 있습니다.

-   **Handling:**
    -   애플리케이션 로직에 따라 재시도하거나, 관리자에게 알림.

## 4. Idempotency (멱등성) 패턴
네트워크 타임아웃으로 인해 요청이 성공했는지 실패했는지 알 수 없는 경우, 재시도(Retry)가 중복 처리를 유발할 수 있습니다. 이를 방지하기 위해 **멱등성**을 보장해야 합니다.

-   **Strategy:** 모든 요청에 고유한 `requestId`를 포함시킵니다.
-   **Implementation:** 처리된 `requestId`를 별도 컬렉션(또는 필드)에 저장하고, 중복된 ID가 들어오면 무시합니다.

```javascript
// 멱등성 보장을 위한 의사 코드
async function processOrder(orderId, data) {
  const existing = await db.collection('processed_requests').findOne({ _id: orderId });
  if (existing) return existing.result;

  const result = await doBusinessLogic(data);
  
  await db.collection('processed_requests').insertOne({ _id: orderId, result });
  return result;
}
```
