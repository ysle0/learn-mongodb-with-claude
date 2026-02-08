# Repository Pattern

데이터 접근 로직을 비즈니스 로직과 분리하여 추상화하는 패턴입니다. 데이터베이스 구현체가 바뀌더라도 비즈니스 로직에 영향을 주지 않도록 합니다.

## Implementation Example (Node.js)

### 1. Repository Interface (Conceptual)
JavaScript는 인터페이스가 없지만, 구조적으로 다음과 같은 메서드들을 구현합니다.
-   `findById(id)`
-   `save(entity)`
-   `delete(id)`
-   `findAll(criteria)`

### 2. Concrete Implementation

```javascript
class UserRepository {
  constructor(db) {
    this.collection = db.collection('users');
  }

  async findById(id) {
    const doc = await this.collection.findOne({ _id: id });
    return doc ? this.toDomain(doc) : null;
  }

  async save(user) {
    const doc = this.toDocument(user);
    await this.collection.updateOne(
      { _id: user.id },
      { $set: doc },
      { upsert: true }
    );
  }

  // Mapper: MongoDB Document <-> Domain Entity
  toDomain(doc) {
    return new User(doc._id, doc.name, doc.email);
  }

  toDocument(user) {
    return { _id: user.id, name: user.name, email: user.email };
  }
}
```

## Benefits with MongoDB
-   **Testability:** DB 없이 In-Memory Repository로 교체하여 단위 테스트가 쉬워집니다.
-   **Separation of Concerns:** Mongoose나 Native Driver 의존성을 Repository 계층에 가둘 수 있습니다.
