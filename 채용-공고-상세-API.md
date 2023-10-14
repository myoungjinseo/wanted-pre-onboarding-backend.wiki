|메서드|URL|
|------|---|
|GET|http://localhost:8080/some/detail/{employmentId}|
## 응답
### 본문
|이름|타입|설명|
|------|---|---|
|employmentId|Long|채용 공고 id|
|companyName|String|회사명|
|country|String|국가|
|region|String|지역|
|position|String|채용 포지션|
|compensation|Long|채용 보상금|
|skill|String|사용 기술|
|content|String|채용 내용|
|orderId|Long[]|회사가 올린 다른 채용공고|
## 예제
GET : http://localhost:8080/some/detail/1
### 현재 DB 데이터
![image](https://github.com/myoungjinseo/wanted-pre-onboarding-backend/assets/80959635/856bdfdc-3f0c-4559-828b-c3ef99644df1)

### Response - Status : 200
```
{
    "data": {
        "employmentId": 1,
        "companyName": "원티드",
        "country": "한국",
        "region": "서울",
        "position": "백엔드 주니어 개발자",
        "compensation": 1500000,
        "skill": "Python",
        "content": "원티드랩에서 백엔드 주니어 개발자를 채용합니다. 자격요건은..",
        "orderId": [
            3
        ]
    }
}
```

### 에러 : 채용 공고 id를 찾을 수 없음 Status : 404
```json
{
    "errorCode": "NOT_FOUND_EMPLOYMENT",
    "reason": "해당 채용 공고를 찾을 수 없습니다."
}
```
