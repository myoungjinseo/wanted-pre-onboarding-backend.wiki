<img src="https://github.com/myoungjinseo/wanted-pre-onboarding-backend/assets/80959635/bdd0ed62-6e35-4cee-9d1a-925b083ab56a" width="300" height="600"/>

### Table : Company (회사)
```
id (회사 id)
name (회사명)
country (국가)
region (지역)
```
 
### Table : Employment (채용)
```
id (채용공고 id)
compensation (채용 보상금)
content (채용 내용)
position (채용 포지션)
skill (사용 기술)
company_id (회사 id)
```
### Table : Member (사용자)
```
id (사용자 id)
name (사용자 이름)
```
### Table : Member_Employment (지원 내역)
```
id (지원내역 id)
employment_id (채용공고 id)
member_id(사용자 id)
```
