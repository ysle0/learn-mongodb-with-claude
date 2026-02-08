# Authentication

MongoDB에 접속하는 클라이언트의 신원을 확인하는 절차입니다.

## Authentication Mechanisms

### 1. SCRAM (Salted Challenge Response Authentication Mechanism)
기본적인 사용자 이름/비밀번호 방식입니다.
-   `SCRAM-SHA-256` (기본값)
-   `SCRAM-SHA-1`

### 2. x.509 Certificate Authentication
TLS/SSL 인증서를 사용하여 클라이언트를 인증합니다. 비밀번호를 전송하지 않으므로 더 안전합니다. 주로 서버 간 통신(Member Authentication)이나 높은 보안이 요구되는 환경에서 사용합니다.

### 3. LDAP / Active Directory (Enterprise Only)
중앙화된 사용자 관리 시스템(LDAP/AD)을 통해 인증을 위임합니다.

### 4. OIDC (OpenID Connect) (Enterprise Only)
OAuth 2.0 기반의 인증을 지원합니다. (MongoDB 7.0+)

## Creating a User

```javascript
use admin

db.createUser({
  user: "myUser",
  pwd: passwordPrompt(), // 또는 "myPassword"
  roles: [
    { role: "readWrite", db: "myDatabase" },
    { role: "clusterMonitor", db: "admin" }
  ]
})
```

## Security Best Practices
-   **Enable Access Control:** 기본적으로 MongoDB는 인증 없이 접속 가능하므로, 반드시 설정(`security.authorization: enabled`)을 켜야 합니다.
-   **Separate Users:** 애플리케이션별, 역할별로 사용자를 분리하고 최소 권한만 부여하세요.
