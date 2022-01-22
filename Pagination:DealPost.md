# dealPost
## dealPost 검색 상세
- userId
  - 가능한 연산 : eq(생략가능)
  - ex) GET : [domain]/api/v1/deal-posts/page?userId=1
  - ex) GET : [domain]/api/v1/deal-posts/page?userId=eq:1
- category
  - 가능한 연산 : eq
  - ex) GET : [domain]/api/v1/deal-posts/page?category=A
- dealState
  - 가능한 연산 : eq
  - ex) GET : [domain]/api/v1/deal-posts/page?dealState=ONGOING
- title
  - 가능한 연산 : eq, ct
  - ex) GET : [domain]/api/v1/deal-posts/page?title=재밌는 글 제목
  - ex) GET : [domain]/api/v1/deal-posts/page?title=ct:재밌는 글
- content
  - 가능한 연산 : eq, ct
  - ex) GET : [domain]/api/v1/deal-posts/page?content=재밌는 글 내용
  - ex) GET : [domain]/api/v1/deal-posts/page?content=ct:재밌는 글
- price
  - 가능한 연산 : eq, gt, goe, lt, loe
  - GET : [domain]/api/v1/deal-posts/page?price=goe:100
  - GET : [domain]/api/v1/deal-posts/page?price=goe:100,loe:500
- createdDate
  - 가능한 연산 : eq, gt, goe, lt, loe
  - 시간은 ISO_LOCAL_DATE_TIME 형식을 사용 (yyyy-MM-dd'T'HH:mm:ss. SSSXXX)
  - ex) GET : [domain]/api/v1/deal-posts/page?createdDate=lt:2022-01-20T13:42:40.8348897
  - ss는 생략가능
  - ex) GET : [domain]/api/v1/deal-posts/page?createdDate=lt:2022-01-20T13:42
- modifiedDate
  - 가능한 연산 : eq, gt, goe, lt, loe
  - 시간은 ISO_LOCAL_DATE_TIME 형식을 사용 (yyyy-MM-dd'T'HH:mm:ss. SSSXXX)
  - ex) GET : [domain]/api/v1/deal-posts/page?modifiedDate=lt:2022-01-20T13:42:40.8348897
  - ss는 생략가능
  - ex) GET : [domain]/api/v1/deal-posts/page?modifiedDate=lt:2022-01-20T13:42
---
## 정렬
- property를 활용하여 정렬가능
- default는 id, asc
### 사용 가능한 property
기본적으로 순서가 있는 속성들만 가능
- price
- createdDate
- modifiedDate
- ex) GET : [domain]/api/v1/deal-posts/page?sort=price:asc,createdDate:desc