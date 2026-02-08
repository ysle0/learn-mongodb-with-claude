# 기본 개념

## 데이터 계층 구조 (Data Hierarchy)

| 구성 요소 | 설명 | RDBMS 대응 |
| :--- | :--- | :--- |
| **데이터베이스 (Database)** | 컬렉션들의 컨테이너입니다. | Database |
| **컬렉션 (Collection)** | 도큐먼트들의 그룹입니다. | Table |
| **도큐먼트 (Document)** | 데이터의 기본 단위입니다 (BSON). | Row |
| **필드 (Field)** | 도큐먼트 내의 키-값 쌍입니다. | Column |

## JSON 대 BSON

MongoDB는 도큐먼트를 다룰 때 **JSON (JavaScript Object Notation)** 형식을 사용합니다. 하지만 내부적으로는 데이터를 **BSON (Binary JSON)** 형식으로 저장합니다.

### 왜 BSON인가?
1.  **효율성:** BSON은 공간 효율성과 스캔 속도를 고려하여 설계되었습니다.
2.  **더 많은 타입:** JSON은 String, Number, Boolean, Array, Object, Null만 지원하지만, BSON은 다음과 같은 타입을 추가로 지원합니다:
    -   `Date`
    -   `ObjectId`
    -   `Binary Data`
    -   `Regular Expression`
    -   `Code`

## `_id` 필드

MongoDB 컬렉션의 모든 도큐먼트는 **기본 키(Primary Key)** 역할을 하는 고유한 `_id` 필드를 가져야 합니다.

-   **자동 생성:** `_id` 필드를 명시적으로 지정하지 않으면, MongoDB가 자동으로 `ObjectId`를 생성하여 할당합니다.
-   **고유성:** `_id` 필드는 컬렉션 내에서 유일해야 합니다.
-   **불변성:** 도큐먼트가 생성된 후에는 `_id` 값을 변경할 수 없습니다.
-   **인덱스:** MongoDB는 `_id` 필드에 대해 자동으로 고유 인덱스(Unique Index)를 생성합니다.

### ObjectId 구조
`ObjectId`는 12바이트 식별자입니다:
-   4바이트: 타임스탬프 (epoch 이후 초)
-   5바이트: 랜덤 값
-   3바이트: 증가하는 카운터

## 유연한 스키마 (Schema-less)

관계형 데이터베이스에서는 데이터를 삽입하기 전에 테이블의 스키마(컬럼과 타입)를 정의해야 합니다. 반면 MongoDB에서는:

-   컬렉션은 기본적으로 고정된 구조를 강제하지 않습니다.
-   같은 컬렉션 내의 도큐먼트들이 서로 다른 필드를 가질 수 있습니다.
-   컬렉션 내 도큐먼트들의 공통 필드가 서로 다른 데이터 타입을 가질 수도 있습니다.

**예제:**
*도큐먼트 1:*
```json
{
  "_id": ObjectId("..."),
  "username": "alice",
  "age": 25
}
```

*도큐먼트 2 (같은 컬렉션):*
```json
{
  "_id": ObjectId("..."),
  "username": "bob",
  "email": "bob@example.com",
  "preferences": { "theme": "dark" }
}
```