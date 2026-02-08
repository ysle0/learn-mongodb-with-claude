# MongoDB vs Other NoSQL

## MongoDB vs Redis

| Feature | MongoDB | Redis |
| :--- | :--- | :--- |
| **Type** | Document Store (Disk-based) | Key-Value Store (In-Memory) |
| **Performance** | High (Indexed queries) | Extremely High (Microseconds) |
| **Data Structure** | JSON-like Documents | Strings, Lists, Sets, Hashes |
| **Persistence** | Permanent Storage | Optional (Snapshot/AOF), Volatile |
| **Use Case** | General Purpose DB | Caching, Session, Pub/Sub, Leaderboard |

**Summary:** Redis는 주로 **캐시(Cache)** 용도로 사용되며, MongoDB는 **메인 데이터베이스**로 사용됩니다. 두 기술은 경쟁 관계보다는 상호 보완적인 관계(Polyglot Persistence)로 자주 함께 사용됩니다.

## MongoDB vs Cassandra

| Feature | MongoDB | Cassandra |
| :--- | :--- | :--- |
| **Type** | Document Store | Wide-Column Store |
| **Architecture** | Master-Slave (Replica Set) | Masterless (Peer-to-Peer) |
| **Consistency** | Strong Consistency (CP) | Eventual Consistency (AP) |
| **Querying** | Rich Query (Aggregation, Join) | Limited (Primary Key based) |
| **Write Scaling** | High (Sharding) | Extremely High (Linear) |

**Summary:**
-   **MongoDB:** 다양한 쿼리 패턴과 유연성이 필요한 범용 애플리케이션에 적합합니다. 일관성(Consistency)을 중시합니다.
-   **Cassandra:** 쓰기 작업이 압도적으로 많고, 데이터 간의 관계가 단순하며, 가용성(Availability)이 최우선인 경우(예: 센서 로그 수집)에 적합합니다.

## MongoDB vs Elasticsearch

| Feature | MongoDB | Elasticsearch |
| :--- | :--- | :--- |
| **Primary Role** | Operational Database (OLTP) | Search Engine & Analytics |
| **Search** | Atlas Search (Lucene-based) | Full-text Search Specialist |
| **Write Speed** | Fast | Slower (due to heavy indexing) |
| **Reliability** | High (ACID Transaction) | Lower (Data loss possible) |

**Summary:** Elasticsearch는 강력한 **검색 엔진**입니다. MongoDB에도 검색 기능(Atlas Search)이 추가되었지만, 전문적인 로그 분석이나 복잡한 자연어 검색에는 Elasticsearch가 여전히 강점을 가집니다. 보통 MongoDB를 원본 저장소로 쓰고, 검색용 데이터를 Elasticsearch로 동기화하여 사용합니다.

## MongoDB vs ClickHouse

| Feature | MongoDB | ClickHouse |
| :--- | :--- | :--- |
| **Type** | Document Store (OLTP/Mixed) | Columnar Store (OLAP) |
| **Data Model** | JSON-like Documents | Columns (Tables) |
| **Primary Use Case** | Transactional Apps, Flexible Data | Real-time Analytics, Logs, Data Warehousing |
| **Query Performance** | Fast for single records & ranges | Extremely Fast for aggregations over billions of rows |
| **Update/Delete** | Efficient (In-place updates) | Expensive (Batch updates/deletes preferred) |

**Summary:**
-   **MongoDB:** 애플리케이션의 **운영 데이터베이스(OLTP)**로 적합합니다. 개별 사용자의 프로필 조회, 주문 생성 등의 작업에 최적화되어 있습니다.
-   **ClickHouse:** 대용량 로그, 이벤트 데이터의 **실시간 분석(OLAP)**에 적합합니다. 수십억 건의 데이터에서 통계를 집계하는 속도가 MongoDB보다 월등히 빠릅니다. 자주 변경되지 않는 데이터를 대량으로 적재하고 분석할 때 사용합니다.
