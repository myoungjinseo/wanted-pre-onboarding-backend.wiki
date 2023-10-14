|메서드|URL|
|------|---|
|POST|http://localhost:8080/api/employment|
## 요청
### 본문
|이름|타입|설명|
|------|---|---|
|companyId|Long|회사 id|
|position|String|채용 포지션|
|compensation|Long|채용 보상금|
|content|String|채용 내용|
|skill|String|사용 기술|
## 응답
### 본문
|이름|타입|설명|
|------|---|---|
|employmentId|Long|채용공고 id|
|companyId|Long|회사 id|
|position|String|채용 포지션|
|compensation|Long|채용 보상금|
|content|String|채용 내용|
|skill|String|사용 기술|
## 예제
### EmploymentCreateRequest
```json
{
    "companyId" : 1,

    "position": "백엔드 주니어 개발자",

    "compensation" : 1000000,

    "content" : "원티드랩에서 백엔드 주니어 개발자를 채용합니다. 자격요건은..",

    "skill" : "Python"
}
```
### Response - Status : 201 
```
{
    "data": {
        "employmentId": 1,
        "companyId": 1,
        "position": "2",
        "compensation": 1,
        "content": "원티드랩에서 백엔드 주니어 개발자를 채용합니다. 자격요건은..",
        "skill": "1"
    }
}
```
### 회사 id 값이 존재하지 않을 때 에러 코드 Status : 404 

```json
{
    "errorCode": "NOT_FOUND_COMPANY",
    "reason": "채용 공고에 작성된 회사를 찾을 수 없습니다."
}
```
### 변수 형태가 잘못 설정되었을 때 Status : 400 
```json
{
    "errorCode": "INVALID_VARIABLE",
    "reason": "JSON parse error: Unexpected character (''' (code 39)): expected a valid value (JSON String, Number, Array, Object or token 'null', 'true' or 'false'); nested exception is com.fasterxml.jackson.core.JsonParseException: Unexpected character (''' (code 39)): expected a valid value (JSON String, Number, Array, Object or token 'null', 'true' or 'false')\n at [Source: (org.springframework.util.StreamUtils$NonClosingInputStream); line: 6, column: 23]"
}
```