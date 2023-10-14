|메서드|URL|
|------|---|
|GET|http://localhost:8080/findAll|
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
## 예제
GET : http://localhost:8080/findAll
### 현재 DB 데이터
![image](https://github.com/myoungjinseo/wanted-pre-onboarding-backend/assets/80959635/856bdfdc-3f0c-4559-828b-c3ef99644df1)

### Response - Status : 200 
```
{
    "data": [
        {
            "employmentId": 3,
            "companyName": "원티드",
            "country": "한국",
            "region": "서울",
            "position": "백엔드 주니어 개발자",
            "compensation": 1300000,
            "skill": "Django"
        },
        {
            "employmentId": 2,
            "companyName": "네이버",
            "country": "한국",
            "region": "판교",
            "position": "백엔드 주니어 개발자",
            "compensation": 1000000,
            "skill": "Django"
        },
        {
            "employmentId": 1,
            "companyName": "원티드",
            "country": "한국",
            "region": "서울",
            "position": "백엔드 주니어 개발자",
            "compensation": 1500000,
            "skill": "Python"
        }
    ]
}
```
