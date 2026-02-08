# Wrapped Service Layer

비즈니스 로직을 캡슐화하고 트랜잭션 범위 등을 관리하는 서비스 계층 패턴입니다.

## Structure

1.  **Controller (API Layer):** HTTP 요청을 받고 응답을 보냅니다. 비즈니스 로직을 포함하지 않습니다.
2.  **Service Layer:** 비즈니스 규칙을 검증하고 수행합니다. Repository를 호출합니다.
3.  **Repository Layer:** DB와 통신합니다.

## Example

```javascript
// user.service.js
class UserService {
  constructor(userRepository) {
    this.userRepo = userRepository;
  }

  async register(userData) {
    // 1. Validation
    const existing = await this.userRepo.findByEmail(userData.email);
    if (existing) {
      throw new Error('User already exists');
    }

    // 2. Business Logic
    const user = new User(userData);
    user.hashPassword(); // 도메인 로직

    // 3. Persistence
    await this.userRepo.save(user);
    return user;
  }
}
```

## MongoDB Context
MongoDB 트랜잭션을 사용할 때, Service Layer에서 `Session`을 시작하고 커밋/롤백을 제어하는 것이 일반적입니다.

```javascript
async transfer(fromId, toId, amount) {
  const session = this.client.startSession();
  try {
    await session.withTransaction(async () => {
      // Pass session to repository methods
      await this.accountRepo.withdraw(fromId, amount, session);
      await this.accountRepo.deposit(toId, amount, session);
    });
  } finally {
    await session.endSession();
  }
}
```
