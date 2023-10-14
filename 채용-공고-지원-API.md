|메서드|URL|
|------|---|
|GET|http://localhost:8080/some/detail/{employmentId}/apply|
## 요청
### 본문
|이름|타입|설명|
|------|---|---|
|memberId|Long|사용자 id|
|name|String|사용자 이름|

## 응답
### 본문
|이름|타입|설명|
|------|---|---|
|applyId|Long|지원 내역 id|
|memberId|Long|사용자 id|
|employmentId|Long|채용 공고 id|

## 예제
GET : http://localhost:8080/some/detail/3/apply
### 현재 DB 데이터
![image](https://github.com/myoungjinseo/wanted-pre-onboarding-backend/assets/80959635/856bdfdc-3f0c-4559-828b-c3ef99644df1)
### memberApplyRequest
```json
{
    "memberId" : 1,
    "name" : "서명진"
}
```
### Response - Status : 200
```
{
    "applyId": 1,
    "employmentId": 1,
    "memberId": 3
}
```

### 에러 : 사용자 id를 찾을 수 없음 Status : 404
```json
{
    "errorCode": "NOT_FOUND_MEMBER",
    "reason": "사용자가 존재하지 않습니다."
}
```

### 에러 : 채용 공고 id를 찾을 수 없음 Status : 404
```json
{
    "errorCode": "NOT_FOUND_EMPLOYMENT",
    "reason": "해당 채용 공고를 찾을 수 없습니다."
}
```

### 에러 : 변수 형태 잘못 Status : 400
```
{
    "errorCode": "INVALID_VARIABLE",
    "reason": "JSON parse error: Cannot deserialize value of type `java.lang.Long` from String \"서명진\": not a valid `java.lang.Long` value; nested exception is com.fasterxml.jackson.databind.exc.InvalidFormatException: Cannot deserialize value of type `java.lang.Long` from String \"서명진\": not a valid `java.lang.Long` value\n at [Source: (org.springframework.util.StreamUtils$NonClosingInputStream); line: 2, column: 18] (through reference chain: com.wanted.api.web.member.dto.MemberApplyRequest[\"memberId\"])"
}
```
