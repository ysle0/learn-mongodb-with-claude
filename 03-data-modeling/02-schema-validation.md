# Schema Validation

MongoDB는 스키마가 유연하지만(Schema-less), 데이터 무결성을 위해 **Schema Validation** 기능을 제공합니다. 이를 통해 컬렉션에 저장되는 문서가 특정 규칙을 따르도록 강제할 수 있습니다.

## JSON Schema Validation

MongoDB 3.6부터 JSON Schema 표준을 지원합니다. 컬렉션 생성 시 또는 수정 시 `validator` 옵션을 사용합니다.

### Example: Creating a Collection with Validation

```javascript
db.createCollection("students", {
   validator: {
      $jsonSchema: {
         bsonType: "object",
         required: [ "name", "year", "major", "address" ],
         properties: {
            name: {
               bsonType: "string",
               description: "must be a string and is required"
            },
            year: {
               bsonType: "int",
               minimum: 2017,
               maximum: 3017,
               description: "must be an integer in [ 2017, 3017 ] and is required"
            },
            major: {
               enum: [ "Math", "English", "Computer Science", "History", null ],
               description: "can only be one of the enum values and is required"
            },
            address: {
               bsonType: "object",
               required: [ "city" ],
               properties: {
                  street: { bsonType: "string" },
                  city: { bsonType: "string" }
               }
            }
         }
      }
   }
})
```

## Validation Action & Level

-   **validationLevel:** 검사 대상을 설정합니다.
    -   `strict` (기본값): 모든 Insert 및 Update에 대해 검사합니다.
    -   `moderate`: 기존에 이미 유효하지 않은 문서는 무시하고, 새로 삽입/수정되는 유효한 문서에 대해서만 검사합니다.
-   **validationAction:** 유효성 검사 실패 시 동작을 설정합니다.
    -   `error` (기본값): 요청을 거부하고 에러를 반환합니다.
    -   `warn`: 요청을 허용하되, 로그에 경고를 남깁니다.

## Modifying Validation

기존 컬렉션에 검증 규칙을 추가하거나 수정하려면 `collMod` 명령어를 사용합니다.

```javascript
db.runCommand( {
   collMod: "students",
   validator: {
      $jsonSchema: {
         bsonType: "object",
         required: [ "name", "year", "major", "address", "gpa" ], // gpa 추가
         properties: {
            // ... 기존 규칙 ...
            gpa: {
               bsonType: [ "double" ],
               description: "must be a double if the field exists"
            }
         }
      }
   },
   validationLevel: "moderate"
} )
```

## Best Practices

1.  **Start Simple:** 처음부터 너무 엄격한 규칙을 적용하기보다, 필수 필드(`required`)와 데이터 타입(`bsonType`) 위주로 시작하세요.
2.  **Application Logic:** 복잡한 비즈니스 로직 검증은 애플리케이션 코드에서 처리하고, 데이터베이스 레벨에서는 데이터 타입과 구조적 무결성을 보장하는 데 집중하세요.
3.  **Migration:** 기존 데이터가 있는 상태에서 규칙을 적용할 때는 `validationLevel: "moderate"`를 사용하여 기존 데이터와의 충돌을 방지하세요.
