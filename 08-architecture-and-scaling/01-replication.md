# Replication (Replica Sets)

복제(Replication)는 데이터의 고가용성(High Availability)과 안정성을 보장하기 위한 핵심 메커니즘입니다. MongoDB에서는 **Replica Set**이라는 단위로 관리됩니다.

## Architecture

Replica Set은 동일한 데이터를 유지하는 `mongod` 인스턴스들의 그룹입니다.

### 1. Primary Node (1개)
-   모든 **쓰기(Write)** 작업을 처리합니다.
-   기본적으로 모든 읽기(Read) 작업도 처리합니다.
-   작업 내용을 **Oplog (Operations Log)**에 기록합니다.

### 2. Secondary Nodes (N개)
-   Primary의 Oplog를 비동기적으로 복제하여 자신의 데이터셋에 적용합니다.
-   Primary가 장애 발생 시 새로운 Primary로 선출될 수 있습니다.
-   읽기 분산(Read Scaling)을 위해 읽기 작업을 처리하도록 설정할 수 있습니다.

### 3. Arbiter (Optional)
-   데이터를 저장하지 않고, **선출(Election)** 과정에서 투표권만 행사하는 노드입니다.
-   비용 절감을 위해 홀수 개의 투표 멤버를 맞출 때 사용합니다.

## Election Process

Primary가 통신 불능 상태가 되면(기본 10초), Secondary 중 하나가 새로운 Primary가 되기 위해 선거를 시작합니다.
-   과반수(Majority)의 동의를 얻은 Secondary가 새로운 Primary로 승격됩니다.
-   따라서 Replica Set 멤버 수는 **홀수**로 유지하는 것이 좋습니다. (3, 5, 7...)

## Write Concern

쓰기 작업의 내구성(Durability) 수준을 설정합니다.

```javascript
// w: "majority" -> 과반수 노드에 기록이 완료되어야 성공으로 간주
db.collection.insertOne(
  { name: "Alice" },
  { writeConcern: { w: "majority", wtimeout: 5000 } }
)
```
-   `w: 1` (Default): Primary 메모리에 기록되면 성공.
-   `w: "majority"`: 과반수 노드의 디스크(저널)에 기록될 때까지 대기. 데이터 유실 방지에 필수적입니다.

## Read Preference

읽기 작업을 어느 노드에서 처리할지 결정합니다.

-   `primary` (Default): 항상 Primary에서 읽음. (일관성 보장)
-   `primaryPreferred`: 가능하면 Primary, 없으면 Secondary.
-   `secondary`: 항상 Secondary에서 읽음. (일관성 낮을 수 있음, 읽기 부하 분산)
-   `secondaryPreferred`: 가능하면 Secondary, 없으면 Primary.
-   `nearest`: 네트워크 지연이 가장 낮은 노드에서 읽음.
