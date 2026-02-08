# Atlas Search & Vector Search

MongoDB Atlas는 데이터베이스 내에 강력한 검색 엔진(Apache Lucene 기반)을 내장하고 있습니다. 별도의 Elasticsearch 클러스터를 운영하고 데이터를 동기화(ETL)할 필요가 없습니다.

## 1. Atlas Search (Full-Text Search)

### Features
-   **Fuzzy Search:** 오타가 있어도 유사한 단어를 찾아줍니다.
-   **Autocomplete:** 검색어 자동 완성 기능을 제공합니다.
-   **Highlighting:** 검색 결과에서 매칭된 부분을 강조합니다.
-   **Analyzers:** 다양한 언어(한국어 포함)의 형태소 분석기를 지원합니다.

### Example Query (`$search`)

```javascript
db.movies.aggregate([
  {
    $search: {
      index: "default", // 미리 생성한 Search Index
      text: {
        query: "star wars",
        path: "title",
        fuzzy: { maxEdits: 1 } // 오타 1글자 허용
      }
    }
  },
  { $limit: 5 }
])
```

## 2. Atlas Vector Search (AI & Semantic Search)

텍스트, 이미지 등의 데이터를 **벡터(Vector)**로 변환하여 저장하고, 의미적 유사성(Semantic Similarity)을 기반으로 검색하는 기능입니다. RAG(Retrieval-Augmented Generation) 아키텍처 구현에 필수적입니다.

### How it works
1.  **Embedding:** OpenAI, HuggingFace 등의 모델을 사용해 데이터를 벡터(숫자 배열)로 변환합니다.
2.  **Indexing:** Atlas에 벡터 데이터를 저장하고 Vector Index를 생성합니다 (k-NN, HNSW 알고리즘).
3.  **Search:** 사용자의 질문을 벡터로 변환한 뒤, 가장 유사한 벡터를 가진 문서를 찾습니다.

### Example Query (`$vectorSearch`)

```javascript
db.products.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding_field",
      queryVector: [0.1, -0.5, ...], // 질문의 벡터값
      numCandidates: 100,
      limit: 5
    }
  }
])
```
