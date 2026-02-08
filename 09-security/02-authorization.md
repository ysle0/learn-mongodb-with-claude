# Authorization (RBAC)

인증된 사용자가 어떤 리소스에 접근하고 어떤 작업을 할 수 있는지 제어하는 **RBAC (Role-Based Access Control)** 시스템입니다.

## Built-in Roles

MongoDB는 자주 사용되는 권한 패턴을 미리 정의해 두었습니다.

### Database User Roles
-   `read`: 지정된 DB의 데이터 읽기 가능.
-   `readWrite`: 지정된 DB의 데이터 읽기 및 쓰기 가능.

### Database Administration Roles
-   `dbAdmin`: 인덱스 생성, 스키마 관리 등 DB 관리 작업.
-   `userAdmin`: 해당 DB의 사용자 및 권한 관리.

### Cluster Administration Roles (Admin DB Only)
-   `clusterMonitor`: 모니터링 도구(Prometheus 등)를 위한 읽기 전용 권한.
-   `clusterAdmin`: 샤딩, 복제 설정 등 클러스터 전체 관리 권한.

### Superuser Roles (Admin DB Only)
-   `root`: 모든 리소스에 대한 모든 권한.

## Custom Roles

필요한 권한만 정밀하게 조합하여 새로운 역할을 만들 수 있습니다.

```javascript
use admin

db.createRole({
  role: "executeFunctions",
  privileges: [
    { resource: { db: "myApp", collection: "" }, actions: [ "find", "insert" ] },
    { resource: { db: "myApp", collection: "system.js" }, actions: [ "find" ] }
  ],
  roles: []
})
```

## Principle of Least Privilege (최소 권한의 원칙)

사용자에게는 업무 수행에 **딱 필요한 만큼의 권한**만 부여해야 합니다.
예를 들어, 백업 작업을 수행하는 사용자에게는 `readWrite` 대신 `backup` 역할을 부여해야 합니다.
