# MongoDB vs RDBMS

## Comparison Table

| Feature | MongoDB | RDBMS (MySQL, PostgreSQL) |
| :--- | :--- | :--- |
| **Data Model** | Document (BSON) | Table (Row & Column) |
| **Schema** | Dynamic (Schema-less) | Strict (Schema-on-Write) |
| **Relations** | Embedding & Referencing | JOINs |
| **Scalability** | Horizontal (Sharding) | Vertical (Cluster is complex) |
| **Query Language** | MQL (JSON-based) | SQL |
| **Transactions** | Multi-document ACID (v4.0+) | Robust ACID support |

## Key Differences

### 1. Embedding vs. JOINs
RDBMS는 데이터를 정규화하여 여러 테이블에 쪼개고 JOIN으로 조합합니다. MongoDB는 관련 데이터를 하나의 문서에 **Embedding**하여 JOIN을 줄이고 읽기 성능을 높이는 것을 선호합니다.

### 2. Flexible Schema
RDBMS는 컬럼을 추가하려면 `ALTER TABLE`을 수행해야 하고, 이는 대용량 테이블에서 부담이 됩니다. MongoDB는 필드를 자유롭게 추가할 수 있어 **애자일 개발**과 **요구사항 변경**에 유연하게 대처할 수 있습니다.

### 3. Scaling
RDBMS는 주로 고사양 서버로 업그레이드하는 **Scale-Up** 방식에 의존합니다. MongoDB는 처음부터 범용 서버 여러 대를 연결하는 **Scale-Out (Sharding)**을 염두에 두고 설계되었습니다.

## When to use which?

-   **Use MongoDB when:**
    -   데이터 구조가 유연하거나 자주 변경될 때.
    -   대용량 트래픽 처리를 위해 수평적 확장이 필요할 때.
    -   개발 속도와 생산성이 중요할 때 (객체 지향 코드와 데이터 구조 일치).
-   **Use RDBMS when:**
    -   데이터 구조가 매우 정형화되어 있고 변경될 가능성이 낮을 때.
    -   복잡한 JOIN 연산이 빈번하게 필요할 때.
    -   가장 엄격한 수준의 트랜잭션 무결성이 요구될 때 (예: 전통적인 은행 시스템).
