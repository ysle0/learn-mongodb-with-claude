# CQRS Pattern

**CQRS (Command Query Responsibility Segregation)**는 데이터 저장소에 대한 **쓰기(Command)**와 **읽기(Query)** 모델을 분리하는 패턴입니다.

## Why use CQRS with MongoDB?

MongoDB는 읽기와 쓰기 성능이 모두 뛰어나지만, 특정 요구사항에서는 모델 분리가 필요합니다.
-   **Write Model:** 데이터 무결성과 정규화에 초점.
-   **Read Model:** 복잡한 조인을 미리 수행해둔(Denormalized) 형태, 검색 최적화.

## Implementation Strategy

### 1. Change Streams for Synchronization
MongoDB의 가장 강력한 무기인 **Change Streams**를 사용하여 동기화를 구현합니다.
1.  사용자가 `users` 컬렉션(Write Model)을 업데이트합니다.
2.  Change Stream이 변경 이벤트를 감지합니다.
3.  이벤트 핸들러가 복잡한 집계 로직을 수행하여 `user_profiles` 컬렉션(Read Model)을 갱신합니다.

### 2. Materialized Views (On-Demand)
MongoDB의 `$merge` 스테이지를 사용하여 집계 결과를 다른 컬렉션에 저장합니다.
주기적으로 실행하거나 트리거 기반으로 실행하여 Read Model을 갱신합니다.

```javascript
// Example: 일별 판매 집계 (Read Model) 생성
db.orders.aggregate([
  { $match: { date: today } },
  { $group: { _id: "$productId", total: { $sum: "$amount" } } },
  { $merge: { into: "daily_sales_report", whenMatched: "replace" } }
])
```
