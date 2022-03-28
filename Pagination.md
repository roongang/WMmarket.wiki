# 검색기능
리소스를 URL Query String을 통해 검색할 수 있습니다.
# 목차
## 1. [사용법](#사용법)
## 2. 검색 가능한 리소스
- [dealPost](https://github.com/roongang/WMmarket/wiki/Pagination:DealPost)
- [user](https://github.com/roongang/WMmarket/wiki/Pagination:User)
- [notification](https://github.com/roongang/WMmarket/wiki/Pagination:Notification)
# 사용법
## 범위 검색
숫자 형으로 저장된 데이터는 범위로 검색이 가능합니다.
- eq(equal, 동등, 생략가능)
- gt(greater than, 초과)
- goe(grearter or equal, 이상)
- lt(less than, 미만)
- loe(less or equal, 이하)
## 문자열 검색
- ct(contain, 포함여부)
### 사용 방식
- property=function:value 형식으로 검색이 가능합니다.
```
// 가격이 100원 이하인 거래 글 검색
ex) GET : [domain]/api/v1/deal-posts/page?price=goe:100
//  글 생성 날짜가 2022-01-20T13:42 이하인 글 검색
ex) GET : [domain]/api/v1/deal-posts/page?createdDate=lt:2022-01-20T13:42
//  제목에 hello가 들어간 글 검색
ex) GET : [domain]/api/v1/deal-posts/page?title=ct:hello
```
- ,& 를 통해 여러개 조건을 같이 사용이 가능합니다.
```
// 가격이 100원 이상 200원 미만인 글 검색
ex) GET : [domain]/api/v1/deal-posts/page?price=goe:100,lt:200
// 페이지번호와 크기도 같은 비교 대상이 다른 조건은 & 사용
ex) GET : [domain]/api/v1/deal-posts/page?price=goe:100,lt:200&size=3&page=0
```
---
## 정렬
- property를 활용하여 정렬가능
- default는 id:asc
### 사용 방식
- sort=property:direction 형식으로 사용
- ex) sort=price:asc
- ,를 사용하여 정렬기준 여러개 설정가능(앞서 나온 기준으로 먼저 정렬함)
- ex) sort=price:asc,createdDate:desc