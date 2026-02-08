# MongoDB Atlas Basics

MongoDB Atlas는 MongoDB 개발사가 직접 운영하는 완전 관리형(Fully Managed) 클라우드 데이터베이스 서비스입니다.

## Features

### 1. Multi-Cloud & Global
AWS, Google Cloud, Azure 중 원하는 클라우드 제공자를 선택하여 배포할 수 있으며, 여러 리전(Region)에 걸친 글로벌 클러스터 구성도 가능합니다.

### 2. Automated Ops
-   **Backups:** 시점 복구(Point-in-Time Recovery)를 지원하는 자동 백업.
-   **Upgrades:** 다운타임 없는 버전 업그레이드 및 패치.
-   **Scaling:** 클릭 몇 번으로 스케일 업(수직) 및 스케일 아웃(수평) 가능. 오토 스케일링도 지원합니다.

### 3. Cluster Tiers
-   **M0 (Free Tier):** 512MB 스토리지, 공유 RAM. 학습용으로 평생 무료.
-   **M2/M5 (Shared):** 저렴한 공유 인스턴스.
-   **M10+ (Dedicated):** 전용 리소스가 할당되는 프로덕션용 인스턴스.

## Security
-   **Network Access:** IP 화이트리스트(IP Access List) 또는 VPC Peering으로 접근 제어.
-   **Database Users:** Atlas 콘솔에서 DB 사용자 계정 및 권한 관리.
-   **Encryption:** 저장 데이터(At Rest) 및 전송 데이터(In Transit) 자동 암호화.
