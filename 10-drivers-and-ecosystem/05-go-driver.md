# Go Driver

Go 언어를 위한 공식 MongoDB 드라이버입니다. Go의 철학에 맞춰 명시적인 에러 처리와 Context 지원이 특징입니다.

## Installation

```bash
go get go.mongodb.org/mongo-driver/mongo
```

## Basic Usage

### 1. Model Definition
Struct 태그를 사용하여 BSON 매핑을 정의합니다.

```go
import "go.mongodb.org/mongo-driver/bson/primitive"

type User struct {
    ID    primitive.ObjectID `bson:"_id,omitempty"`
    Name  string             `bson:"name"`
    Age   int                `bson:"age"`
}
```

### 2. Connection & CRUD

```go
import (
    "context"
    "fmt"
    "go.mongodb.org/mongo-driver/bson"
    "go.mongodb.org/mongo-driver/mongo"
    "go.mongodb.org/mongo-driver/mongo/options"
)

func main() {
    ctx := context.TODO()
    client, _ := mongo.Connect(ctx, options.Client().ApplyURI("mongodb://localhost:27017"))
    collection := client.Database("test").Collection("users")

    // Insert
    user := User{Name: "Alice", Age: 30}
    res, _ := collection.InsertOne(ctx, user)
    fmt.Println("Inserted ID:", res.InsertedID)

    // Find
    var result User
    filter := bson.D{{"name", "Alice"}}
    collection.FindOne(ctx, filter).Decode(&result)
    fmt.Printf("Found: %+v
", result)

    // Update
    update := bson.D{{"$set", bson.D{{"age", 31}}}}
    collection.UpdateOne(ctx, filter, update)

    // Delete
    collection.DeleteOne(ctx, filter)
}
```

## Features
-   **Context Support:** 모든 작업에 `context.Context`를 전달하여 타임아웃과 취소를 제어합니다.
-   **BSON Primitives:** `bson.D` (순서 있는 문서), `bson.M` (Map), `bson.A` (배열) 등을 사용하여 쿼리를 작성합니다.
