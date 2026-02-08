# Relationships

데이터 간의 관계를 모델링하는 상세 전략입니다.

## 1. One-to-One (1:1)

한 엔티티가 다른 엔티티와 정확히 하나의 관계만 갖는 경우입니다.

-   **패턴:** Embedded Document
-   **예시:** 사용자(User)와 사용자 설정(Preferences)

```json
{
  "_id": "user1",
  "name": "Alice",
  "preferences": { // Embedded
    "theme": "dark",
    "notifications": true
  }
}
```
**예외:** 문서 크기가 매우 크거나 접근 빈도가 극단적으로 다른 경우 분리(Reference)를 고려합니다.

## 2. One-to-Many (1:N)

가장 흔한 관계입니다. "Many" 쪽의 크기에 따라 전략이 나뉩니다.

### 2.1 One-to-Few (N이 작을 때)
-   **패턴:** Embedding (Array of Documents)
-   **예시:** 게시글과 댓글 (댓글 수가 수십 개 정도일 때)

```json
{
  "_id": "post1",
  "title": "MongoDB Tips",
  "comments": [ // Embedded Array
    { "user": "Bob", "text": "Good post!" },
    { "user": "Charlie", "text": "Thanks." }
  ]
}
```

### 2.2 One-to-Many (N이 수백~수천 개일 때)
-   **패턴:** Referencing (Child references Parent)
-   **예시:** 로그, 주문 내역

**Parent (Customer):**
```json
{ "_id": "cust1", "name": "Alice" }
```

**Child (Order):**
```json
{ "_id": "order1", "customer_id": "cust1", "total": 50 }
{ "_id": "order2", "customer_id": "cust1", "total": 100 }
```
자식 문서에 부모의 ID를 저장합니다. 조회가 필요하면 `$lookup` (Aggregation)을 사용하거나 애플리케이션 레벨에서 두 번 쿼리합니다.

## 3. Many-to-Many (N:M)

-   **패턴:** Referencing (Array of ObjectIds)
-   **예시:** 학생과 수업

**Student:**
```json
{
  "_id": "student1",
  "name": "Alice",
  "classes": [ "math101", "eng202" ] // References
}
```

**Class:**
```json
{
  "_id": "math101",
  "title": "Mathematics",
  "students": [ "student1", "student2" ] // References (Optional: 양방향 참조 시)
}
```

## Choosing the Right Strategy

| 관계 | 데이터 양 ("Many" 쪽) | 추천 전략 | 이유 |
| :--- | :--- | :--- | :--- |
| 1:1 | - | Embedding | 조회 성능 최적화 |
| 1:N | Few (< 100) | Embedding | 한 번의 쿼리로 조회 가능 |
| 1:N | Many (> 100) | Child Referencing | 문서 크기 제한(16MB) 회피, 페이지네이션 용이 |
| N:M | - | Referencing | 데이터 중복 최소화 |
