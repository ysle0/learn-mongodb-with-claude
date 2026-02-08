# Sharding

샤딩(Sharding)은 데이터를 여러 서버에 분산 저장하여 **수평적 확장(Horizontal Scaling)**을 가능하게 하는 기술입니다. 단일 서버의 저장 용량이나 I/O 성능 한계를 극복할 때 사용합니다.

## Architecture

### 1. Shard (Data Node)
-   실제 데이터의 부분집합(Chunk)을 저장하는 Replica Set입니다.
-   각 샤드는 전체 데이터의 일부를 담당합니다.

### 2. Config Server
-   클러스터의 메타데이터(어떤 데이터가 어떤 샤드에 있는지)와 설정 정보를 저장합니다.
-   3개의 Replica Set으로 구성해야 합니다.

### 3. Mongos (Query Router)
-   클라이언트 애플리케이션과 샤드 클러스터 사이의 인터페이스입니다.
-   클라이언트의 쿼리를 분석하여 적절한 샤드로 라우팅하고, 결과를 병합하여 반환합니다.

## Shard Key

데이터를 나누는 기준이 되는 필드입니다. 샤드 키의 선택은 성능에 결정적인 영향을 미칩니다.

### Good Shard Key Selection
1.  **High Cardinality:** 가능한 값의 종류가 많아야 데이터를 잘게 쪼갤 수 있습니다. (예: `user_id`는 좋음, `gender`는 나쁨)
2.  **Even Distribution:** 데이터가 특정 값에 몰리지 않고 고르게 분포되어야 합니다.
3.  **Targeted Read:** 쿼리 시 샤드 키를 포함하면 `mongos`가 특정 샤드로만 요청을 보내 효율적입니다. (Scatter-Gather 방지)

### Sharding Strategies
-   **Ranged Sharding:** 샤드 키 값의 범위를 기준으로 분할. 범위 쿼리에 유리하지만, 데이터가 한쪽으로 쏠릴 수 있습니다(Monotonically Increasing Key 문제).
-   **Hashed Sharding:** 샤드 키의 해시값을 기준으로 분할. 데이터가 균등하게 분산되지만, 범위 쿼리는 비효율적입니다.

## Balancer

Config Server에서 실행되는 백그라운드 프로세스로, 샤드 간의 데이터(Chunk) 불균형을 감지하고 자동으로 데이터를 이동(Migration)시켜 균형을 맞춥니다.
