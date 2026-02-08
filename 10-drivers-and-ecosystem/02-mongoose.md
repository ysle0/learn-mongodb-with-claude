# Mongoose (ODM)

Mongoose는 Node.js 환경에서 MongoDB를 위한 가장 대중적인 **ODM (Object Data Modeling)** 라이브러리입니다. 스키마 정의, 유효성 검사, 미들웨어(Hooks) 등의 기능을 제공합니다.

## Installation

```bash
npm install mongoose
```

## Basic Concepts

### 1. Schema
문서의 구조를 정의합니다. (MongoDB는 스키마가 없지만, Mongoose는 애플리케이션 레벨에서 스키마를 강제합니다.)

```javascript
const mongoose = require('mongoose');
const { Schema } = mongoose;

const blogSchema = new Schema({
  title:  String,
  author: String,
  body:   String,
  comments: [{ body: String, date: Date }],
  date: { type: Date, default: Date.now },
  hidden: Boolean,
  meta: {
    votes: Number,
    favs:  Number
  }
});
```

### 2. Model
스키마를 컴파일하여 생성된 생성자 함수입니다. 실제 데이터베이스 작업(CRUD)은 모델을 통해 수행됩니다.

```javascript
const Blog = mongoose.model('Blog', blogSchema);
```

### 3. Usage

```javascript
// Connect
await mongoose.connect('mongodb://localhost:27017/test');

// Create
const post = new Blog({ title: 'Hello Mongo', author: 'Alice' });
await post.save();

// Find
const posts = await Blog.find({ author: 'Alice' });

// Update
await Blog.updateOne({ title: 'Hello Mongo' }, { hidden: true });
```

## Pros & Cons

-   **Pros:**
    -   구조화된 스키마 관리.
    -   강력한 유효성 검사 (Validation).
    -   Middleware (Pre/Post hooks)를 통한 로직 캡슐화.
    -   Populate (Join 유사 기능)의 편리함.
-   **Cons:**
    -   Native Driver에 비해 약간의 오버헤드가 있음.
    -   복잡한 쿼리나 집계 파이프라인 사용 시 Native Driver보다 문법이 까다로울 수 있음.
