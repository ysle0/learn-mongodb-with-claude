# Serverless Instances

트래픽 패턴을 예측하기 어렵거나 간헐적인 워크로드를 위해 MongoDB Atlas는 **Serverless Instances**를 제공합니다.

## Key Characteristics

### 1. Auto-Scaling
서버리스 인스턴스는 애플리케이션의 수요에 따라 스토리지와 컴퓨팅 리소스를 자동으로 0까지 줄이거나 즉시 확장합니다. 용량 계획(Capacity Planning)이 필요 없습니다.

### 2. Pay-as-you-go Pricing
사용하지 않을 때는 비용이 거의 발생하지 않습니다.
-   **RPUs (Read Processing Units):** 읽기 작업량에 따라 과금.
-   **Storage:** 저장된 데이터 양에 따라 과금.
-   **Data Transfer:** 네트워크 전송량에 따라 과금.

### 3. Limitations (Current)
-   일부 고급 기능(예: 캡드 컬렉션, 타임 시리즈 컬렉션의 일부 기능)이 제한될 수 있습니다.
-   콜드 스타트(Cold Start) 지연이 발생할 수 있습니다 (장시간 미사용 후 접속 시).

## When to use?
-   **개발/테스트 환경:** 항상 켜놓을 필요가 없는 경우.
-   **초기 스타트업:** 트래픽이 적고 예측 불가능한 경우.
-   **배치 작업:** 주기적으로만 실행되는 작업.
