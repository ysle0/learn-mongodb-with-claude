# Node.js Driver

Node.js는 MongoDB와 가장 널리 함께 사용되는 런타임입니다. 공식 드라이버인 `mongodb` 패키지를 사용합니다.

## Installation

```bash
npm install mongodb
```

## Basic Usage

### Connection

```javascript
const { MongoClient } = require('mongodb');

// Connection URL
const url = 'mongodb://localhost:27017';
const client = new MongoClient(url);

// Database Name
const dbName = 'myProject';

async function main() {
  await client.connect();
  console.log('Connected successfully to server');
  const db = client.db(dbName);
  const collection = db.collection('documents');

  return 'done.';
}

main()
  .then(console.log)
  .catch(console.error)
  .finally(() => client.close());
```

## Connection Pooling
`MongoClient` 인스턴스는 내부적으로 **Connection Pool**을 관리합니다.
-   **Best Practice:** 애플리케이션 수명 주기 동안 하나의 `MongoClient` 인스턴스(싱글톤)를 생성하여 재사용해야 합니다.
-   요청마다 `connect()`와 `close()`를 반복하지 마세요.

## Async/Await
Node.js 드라이버의 모든 비동기 메서드는 Promise를 반환하므로 `async/await` 문법을 사용하는 것이 가독성에 좋습니다.

```javascript
const result = await collection.insertOne({ a: 1 });
const docs = await collection.find({ a: 1 }).toArray();
```
