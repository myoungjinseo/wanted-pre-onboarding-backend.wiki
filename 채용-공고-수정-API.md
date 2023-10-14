|메서드|URL|
|------|---|
|PATCH|http://localhost:8080/api/employment/{employmentId}|
## 요청
### 본문
|이름|타입|설명|
|------|---|---|
|position|String|채용 포지션|
|compensation|Long|채용 보상금|
|content|String|채용 내용|
|skill|String|사용 기술|
## 응답
### 본문
|이름|타입|설명|
|------|---|---|
|position|String|채용 포지션|
|compensation|Long|채용 보상금|
|content|String|채용 내용|
|skill|String|사용 기술|
## 예제
URL : http://localhost:8080/api/employment/1
### EmploymentUpdateRequest
```json
{

    "position": "백엔드 주니어 개발자",

    "compensation" : 1500000,

    "content" : "원티드랩에서 백엔드 주니어 개발자를 '적극' 채용합니다. 자격요건은..",

    "skill" : "Python"
}
```
### Response - Status : 201 
```
{
    "data": {
        "employmentId": 1,
        "position": "백엔드 주니어 개발자",
        "compensation": 1500000,
        "content": "원티드랩에서 백엔드 주니어 개발자를 '적극' 채용합니다. 자격요건은..",
        "skill": "Python"
    }
}
```
### 에러 : 채용공고 id 값이 존재하지 않음 Status : 404 

```json
{
    "errorCode": "NOT_FOUND_EMPLOYMENT",
    "reason": "해당 채용 공고를 찾을 수 없습니다."
}
```
### 에러 : 변수 형태가 잘못 설정 Status : 400 
```json
{
    "errorCode": "INVALID_VARIABLE",
    "reason": "JSON parse error: Unexpected character (''' (code 39)): expected a valid value (JSON String, Number, Array, Object or token 'null', 'true' or 'false'); nested exception is com.fasterxml.jackson.core.JsonParseException: Unexpected character (''' (code 39)): expected a valid value (JSON String, Number, Array, Object or token 'null', 'true' or 'false')\n at [Source: (org.springframework.util.StreamUtils$NonClosingInputStream); line: 6, column: 23]"
}
```