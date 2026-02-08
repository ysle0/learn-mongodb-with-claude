# Capped Collections

크기(Size)가 고정된 컬렉션입니다. 할당된 공간이 가득 차면, 가장 오래된 문서부터 덮어쓰는(FIFO: First-In-First-Out) 방식으로 동작합니다.

## Characteristics
-   **Fixed Size:** 생성 시 최대 크기(바이트)를 지정해야 합니다.
-   **Insertion Order:** 문서가 삽입된 순서대로 저장되며, 별도의 정렬 없이도 삽입 순서대로 조회할 수 있어 매우 빠릅니다.
-   **No Delete:** 문서를 개별적으로 삭제할 수 없습니다. (`drop()`으로 컬렉션 전체 삭제는 가능)
-   **No Size Update:** 문서의 크기가 커지는 업데이트(Update increasing size)는 실패할 수 있습니다.

## Creating a Capped Collection

```javascript
db.createCollection("logs", {
   capped: true,
   size: 5242880, // 최대 5MB
   max: 5000      // (옵션) 최대 5000개 문서
})
```

## Tailable Cursors
Capped Collection은 **Tailable Cursor**를 지원합니다. `tail -f` 명령어처럼, 커서가 닫히지 않고 계속 대기하면서 새로운 데이터가 들어오면 즉시 반환합니다.

## Use Cases
-   **Logging:** 로그 데이터 저장 (오래된 로그 자동 삭제).
-   **Caching:** 최근 N개의 데이터만 유지하는 캐시.
