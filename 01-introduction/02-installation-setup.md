# 설치 및 설정

## macOS (Homebrew)

macOS에서 MongoDB를 설치하는 가장 권장되는 방법은 Homebrew를 사용하는 것입니다.

### 1. MongoDB Formulae 추가
```bash
brew tap mongodb/brew
```

### 2. MongoDB Community Edition 설치
최신 버전(예: 7.0)을 설치합니다:
```bash
brew install mongodb-community@7.0
```

### 3. MongoDB 서비스 시작
MongoDB를 백그라운드 서비스로 실행합니다:
```bash
brew services start mongodb-community@7.0
```
서비스를 중지하려면:
```bash
brew services stop mongodb-community@7.0
```

### 4. 설치 확인
실행 중인 서비스를 확인합니다:
```bash
brew services list
```
`mongodb-community`의 상태가 `started`로 표시되어야 합니다.

## MongoDB 연결하기

### MongoDB 쉘 (mongosh)
`mongosh` 도구는 데이터베이스와 상호작용하는 가장 빠른 방법입니다. 보통 Community Edition과 함께 설치됩니다.

연결하기:
```bash
mongosh
```
기본적으로 `mongodb://localhost:27017`에 연결합니다.

### MongoDB Compass (GUI)
MongoDB Compass는 MongoDB를 위한 공식 GUI 도구입니다. 데이터를 시각화하고, Ad-hoc 쿼리를 실행하고, 도큐먼트 스키마를 분석할 수 있습니다.

1.  [MongoDB 다운로드 센터](https://www.mongodb.com/try/download/compass)에서 다운로드합니다.
2.  애플리케이션을 설치합니다.
3.  Compass를 열고 `mongodb://localhost:27017`에 연결합니다.

## Docker (대안)
호스트 머신에 직접 설치하는 것을 원하지 않는 경우 Docker를 사용할 수 있습니다:

```bash
docker run -d -p 27017:27017 --name mongo-guide mongo:latest
```

## 디렉토리 경로 (macOS 기본값)
- **Config:** `/opt/homebrew/etc/mongod.conf`
- **Log:** `/opt/homebrew/var/log/mongodb`
- **Data:** `/opt/homebrew/var/mongodb`