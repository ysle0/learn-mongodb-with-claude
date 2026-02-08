# Time Series Collections

MongoDB 5.0부터 도입된 시계열 데이터(Time Series Data) 전용 컬렉션입니다. 시간 흐름에 따라 발생하는 센서 데이터, 주식 가격, 모니터링 지표 등을 저장하고 조회하는 데 최적화되어 있습니다.

## Key Features

### 1. Optimized Storage
비슷한 시간대의 데이터를 내부적으로 묶어서(Bucket) 저장합니다. 이를 통해 압축률을 높이고 I/O 효율을 극대화합니다.

### 2. Specialized Querying
시간 기반의 쿼리와 집계(Aggregation)에 최적화된 실행 계획을 사용합니다.

### 3. Creating a Time Series Collection

```javascript
db.createCollection("weather", {
  timeseries: {
    timeField: "timestamp", // 시간 필드 (필수)
    metaField: "metadata",  // 메타데이터 필드 (기기 ID, 센서 ID 등)
    granularity: "seconds"  // 데이터 생성 주기 (seconds, minutes, hours)
  }
})
```

## Window Functions
시계열 데이터 분석에 필수적인 윈도우 함수를 Aggregation Framework (`$setWindowFields`)에서 지원합니다.
-   이동 평균 (Moving Average)
-   누적 합계 (Cumulative Sum)
-   이전/다음 값 참조 (Lead/Lag)

```javascript
// 이동 평균 계산 예제
db.weather.aggregate([
  {
    $setWindowFields: {
      partitionBy: "$metadata.sensorId",
      sortBy: { timestamp: 1 },
      output: {
        avgTemp: {
          $avg: "$temperature",
          window: { documents: [-2, 0] } // 현재 문서 포함 최근 3개 평균
        }
      }
    }
  }
])
```

## Limitations
-   트랜잭션(Transactions) 내에서 Time Series 컬렉션에 **쓰기(Write)** 작업을 할 수 없습니다.
-   컬렉션 생성 후 타입을 변경할 수 없습니다. (일반 컬렉션 <-> Time Series 컬렉션 변환 불가)
