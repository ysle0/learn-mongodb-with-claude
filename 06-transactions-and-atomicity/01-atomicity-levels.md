# Atomicity Levels

## Single Document Atomicity

MongoDB에서 **단일 문서(Single Document)**에 대한 쓰기 작업(insert, update, delete)은 기본적으로 **원자적(Atomic)**입니다.

-   **의미:** 문서 내의 여러 필드를 동시에 수정하더라도, 이 작업은 "전부 반영되거나" 아니면 "전부 반영되지 않음"을 보장합니다.
-   **동시성:** 다른 클라이언트는 수정 중인 문서의 중간 상태를 볼 수 없습니다.
-   **Embedded Document:** 내장 문서(Embedded Document) 구조를 사용하면, 관련된 데이터를 하나의 문서에 모을 수 있으므로 단일 문서 원자성만으로도 데이터 무결성을 유지할 수 있는 경우가 많습니다.

## Example
```javascript
// 사용자의 잔액을 차감하고, 거래 내역을 배열에 추가하는 작업
db.accounts.updateOne(
  { _id: "user123" },
  {
    $inc: { balance: -100 },
    $push: { transactions: { type: "withdraw", amount: 100 } }
  }
)
```
위 작업은 단일 `updateOne` 명령이므로 원자성이 보장됩니다. 잔액만 줄어들고 거래 내역은 추가되지 않는 상황은 발생하지 않습니다.

## Why Multi-document Transactions?

정규화된 데이터 모델(Normalized Data Model)을 사용하거나, 서로 다른 컬렉션 간의 데이터 일관성을 맞춰야 할 때 단일 문서 원자성만으로는 부족합니다. 이때 다중 문서 트랜잭션이 필요합니다.
