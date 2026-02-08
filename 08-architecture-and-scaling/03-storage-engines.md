# Storage Engines

스토리지 엔진은 데이터를 디스크에 저장하고 읽어오는 방식을 담당하는 컴포넌트입니다. MongoDB는 플러그형 스토리지 엔진 아키텍처를 지원합니다.

## WiredTiger (Default)

MongoDB 3.2부터 기본 스토리지 엔진입니다.

### Features
1.  **Document-Level Concurrency:** 동시에 여러 스레드가 쓰기 작업을 수행할 때, 문서 단위로 락(Lock)을 걸어 동시성을 극대화합니다.
2.  **Compression:** 기본적으로 데이터와 인덱스를 압축하여 저장합니다.
    -   `Snappy` (기본값): 압축률과 CPU 사용량의 균형이 좋음.
    -   `zlib`: 압축률이 높지만 CPU를 더 많이 사용.
    -   `zstd`: Facebook이 개발한 알고리즘으로 높은 압축률과 성능 제공.
3.  **Checkpoints:** 주기적으로(기본 60초) 메모리의 변경 사항을 디스크에 일관된 상태로 기록합니다.

## In-Memory Storage Engine

데이터를 디스크가 아닌 메모리에만 저장합니다. (Enterprise Edition 전용)

-   **Pros:** 디스크 I/O가 없으므로 매우 빠릅니다.
-   **Cons:** 프로세스가 종료되면 데이터가 사라집니다. (일시적인 캐시나 세션 저장소로 적합)

## Encrypted Storage Engine

WiredTiger 기반 위에 **Encryption at Rest** 기능을 추가한 엔진입니다. (Enterprise Edition 전용)
디스크에 쓰기 전에 데이터를 암호화하고, 읽을 때 복호화합니다.
