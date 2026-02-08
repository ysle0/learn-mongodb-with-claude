# Encryption

데이터를 보호하기 위한 암호화 계층입니다.

## 1. Encryption in Transit (전송 중 암호화)

클라이언트와 서버 간, 또는 서버 간의 네트워크 통신을 암호화합니다.
-   **TLS/SSL:** MongoDB는 TLS 1.1+를 지원합니다. (TLS 1.3 권장)
-   모든 통신 패킷이 암호화되므로 도청(Sniffing)을 방지할 수 있습니다.
-   `net.tls.mode: requireTLS` 설정을 통해 암호화되지 않은 접속을 차단할 수 있습니다.

## 2. Encryption at Rest (저장 데이터 암호화)

디스크에 저장된 데이터 파일을 암호화합니다.
-   **WiredTiger Encryption:** (Enterprise Edition) 스토리지 엔진 레벨에서 투명하게 암호화합니다.
-   물리적 디스크를 도난당하거나, 파일 시스템에 접근하더라도 복호화 키 없이는 데이터를 읽을 수 없습니다.
-   키 관리 시스템(KMIP)과 연동하여 마스터 키를 안전하게 관리해야 합니다.

## 3. Client-Side Field Level Encryption (CSFLE)

가장 강력한 보안 기능 중 하나입니다. 데이터가 **데이터베이스에 전송되기 전에** 클라이언트 애플리케이션에서 암호화됩니다.

-   **특징:**
    -   서버(DB 관리자, 클라우드 제공자)조차도 데이터 내용을 볼 수 없습니다.
    -   특정 민감 필드(주민등록번호, 카드번호 등)만 선택적으로 암호화할 수 있습니다.
    -   암호화된 상태에서도 동등성 비교(`$eq`)와 같은 일부 쿼리가 가능합니다(Queryable Encryption).

### How it works
1.  애플리케이션이 데이터를 암호화합니다. (Data Encryption Key 사용)
2.  암호화된 바이너리 데이터(Ciphertext)가 MongoDB에 저장됩니다.
3.  애플리케이션이 데이터를 읽으면 자동 복호화되어 평문으로 보여집니다.

```javascript
// 클라이언트 설정 예시 (개념적)
const client = new MongoClient(uri, {
  autoEncryption: {
    keyVaultNamespace: 'encryption.__keyVault',
    kmsProviders: { ... }
  }
});
```
