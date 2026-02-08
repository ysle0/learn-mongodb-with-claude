# Other Cloud Providers

AWS, Azure 등 주요 클라우드 벤더들도 MongoDB 호환 데이터베이스 서비스를 제공합니다. 하지만 이들은 MongoDB의 오픈 소스 버전을 기반으로 하거나 에뮬레이션하는 방식이므로, 100% 호환성을 보장하지는 않습니다.

## AWS Amazon DocumentDB (with MongoDB compatibility)

### Pros
-   **Native Integration:** AWS 생태계(IAM, CloudWatch 등)와 완벽하게 통합됩니다.
-   **Scalability:** 컴퓨팅과 스토리지가 분리된 아키텍처로, 스토리지가 자동으로 확장됩니다(최대 64TB).

### Cons & Compatibility Issues
-   **Emulation:** 실제 MongoDB 엔진이 아닌, PostgreSQL 기반 위에 MongoDB API를 구현한 것으로 알려져 있습니다.
-   **Lagging Features:** 최신 MongoDB 기능(버전 5.0+의 기능들, 예: Time Series, Atlas Search 등)을 지원하지 않거나 지원이 늦습니다.
-   **Limitations:** Change Stream, Transaction 등 일부 기능에 제약이 있거나 동작 방식이 미묘하게 다를 수 있습니다.

## Azure Cosmos DB (API for MongoDB)

### Pros
-   **Multi-Model:** 문서뿐만 아니라 Key-Value, Graph 등 다양한 모델을 지원하는 글로벌 분산 데이터베이스입니다.
-   **SLA:** 매우 높은 가용성과 낮은 지연 시간을 SLA로 보장합니다.

### Cons
-   **Vendor Lock-in:** Cosmos DB 고유의 기능과 과금 모델에 종속될 수 있습니다.
-   **Compatibility:** DocumentDB와 마찬가지로 최신 MongoDB 기능 지원에 시차가 발생합니다.

## Conclusion
-   **최신 기능과 100% 호환성**이 중요하다면 **MongoDB Atlas**가 가장 좋은 선택입니다.
-   **인프라 통합**이나 **특정 클라우드 벤더의 계약**이 중요하다면 해당 벤더의 서비스를 고려할 수 있지만, 호환성 제약을 반드시 검토해야 합니다.
