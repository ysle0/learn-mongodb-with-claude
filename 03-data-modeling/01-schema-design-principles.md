# Schema Design Principles

MongoDB 스키마 디자인은 RDBMS와 근본적으로 다릅니다. 애플리케이션의 데이터 접근 패턴에 맞춰 스키마를 설계해야 합니다.

## Key Principles

### 1. "Together" Principle (함께 조회되면 함께 저장하라)
애플리케이션이 데이터를 조회할 때 자주 함께 사용하는 정보라면, 같은 문서(Document) 안에 저장하는 것이 좋습니다. 이를 통해 JOIN 비용을 없애고 읽기 성능을 극대화할 수 있습니다.

### 2. Schema-on-Read vs. Schema-on-Write
-   **RDBMS (Schema-on-Write):** 데이터 저장 시점에 스키마를 엄격히 검사합니다.
-   **MongoDB (Schema-on-Read):** 데이터는 유연하게 저장하고, 읽을 때 애플리케이션 로직으로 해석합니다. (물론 Schema Validation으로 어느 정도 강제할 수 있습니다.)

### 3. Duplication is Okay (중복은 허용된다)
RDBMS에서는 정규화(Normalization)를 통해 중복을 제거하지만, MongoDB에서는 읽기 성능을 위해 의도적인 **비정규화(Denormalization)**와 데이터 중복을 허용하는 경우가 많습니다.
-   장점: JOIN 없이 한 번의 쿼리로 필요한 모든 데이터를 가져올 수 있음.
-   단점: 데이터 업데이트 시 중복된 모든 데이터를 수정해야 함.

## Modeling Patterns

### Model One-to-One
-   **Embedding:** 대부분의 경우 내장 문서(Embedded Document)로 저장합니다.
    ```json
    {
      "name": "Alice",
      "address": { "city": "Seoul", "zip": "12345" } // Embedded
    }
    ```

### Model One-to-Many
-   **Embedding:** "Many" 쪽의 데이터가 많지 않다면 배열로 내장합니다. (예: 게시글의 태그, 댓글)
-   **Referencing:** "Many" 쪽의 데이터가 매우 많거나(Unbounded), 독립적으로 자주 접근된다면 별도 컬렉션으로 분리하고 참조(`ObjectId`)를 저장합니다. (예: 로그 데이터, 주문 내역)

### Model Many-to-Many
-   **Referencing:** 양쪽 컬렉션에 서로의 `ObjectId` 배열을 저장하거나, 한쪽에만 저장합니다.

## General Rules (The "Rules of Thumb")

1.  **Embedding을 우선 고려하라:** 조인 비용을 줄이고 원자적 업데이트가 가능합니다.
2.  **배열이 너무 커지면 안 된다:** 문서 최대 크기(16MB) 제한이 있고, 배열이 계속 커지면 성능 문제가 발생할 수 있습니다. 이런 경우 Referencing으로 전환해야 합니다.
3.  **애플리케이션의 읽기/쓰기 비율을 고려하라:** 읽기가 압도적으로 많다면 비정규화(Embedding)가 유리하고, 쓰기가 빈번하다면 정규화(Referencing)가 유리할 수 있습니다.
