|메서드|URL|
|------|---|
|DELETE|http://localhost:8080/api/employment/{employmentId}|
## 예제
DELETE : http://localhost:8080/api/employment/1
### Response - Status : 204 
```

```
### 에러 : 이미 삭제되었거나 존재하지 않은 값을 삭제 Status : 400 

```json
{
    "errorCode": "NON_EXISTENT_DATA",
    "reason": "No class com.wanted.api.domain.employment.entity.Employment entity with id 1 exists!"
}
```
