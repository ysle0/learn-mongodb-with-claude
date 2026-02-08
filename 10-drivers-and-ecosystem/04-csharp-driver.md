# C# Driver

.NET 애플리케이션을 위한 MongoDB 공식 드라이버입니다. 강력한 타입 안정성(Type Safety)과 LINQ 지원이 특징입니다.

## Installation

```bash
dotnet add package MongoDB.Driver
```

## Basic Usage

### 1. Model Definition
POCO(Plain Old CLR Object) 클래스를 정의하고 Bson Attributes로 매핑합니다.

```csharp
using MongoDB.Bson;
using MongoDB.Bson.Serialization.Attributes;

public class User
{
    [BsonId] // _id 필드 매핑
    [BsonRepresentation(BsonType.ObjectId)] // ObjectId를 string으로 자동 변환
    public string Id { get; set; }

    [BsonElement("name")] // MongoDB 필드명 지정
    public string Name { get; set; }

    public int Age { get; set; }
}
```

### 2. Connection & CRUD

```csharp
using MongoDB.Driver;

var client = new MongoClient("mongodb://localhost:27017");
var database = client.GetDatabase("test");
var collection = database.GetCollection<User>("users");

// Insert
await collection.InsertOneAsync(new User { Name = "Alice", Age = 30 });

// Find (Using LINQ)
var user = await collection.Find(x => x.Name == "Alice").FirstOrDefaultAsync();

// Update
var update = Builders<User>.Update.Set(x => x.Age, 31);
await collection.UpdateOneAsync(x => x.Name == "Alice", update);

// Delete
await collection.DeleteOneAsync(x => x.Name == "Alice");
```

## Features
-   **LINQ Support:** `collection.AsQueryable().Where(x => x.Age > 20)` 처럼 익숙한 LINQ 문법으로 쿼리가 가능합니다.
-   **Async/Await:** 모든 I/O 작업은 비동기를 지원합니다.
