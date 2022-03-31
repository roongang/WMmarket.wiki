# Notification
## Notification 검색 상세
- userId
  - 가능한 연산 : eq
  - ex) GET : [domain]/api/v1/notification/page?userId=shininghyunho
- userNickname
  - 가능한 연산 : eq
  - ex) GET : [domain]/api/v1/notification/page?userNickname=test_nickname
- type
  - 가능한 연산 : eq
  - ex) GET : [domain]/api/v1/notification/page?type=ACTIVITY
- isRead
  - 가능한 연산 : eq
  - ex) GET : [domain]/api/v1/notification/page?isRead=true
- content
  - 가능한 연산 : eq, ct
  - ex) GET : [domain]/api/v1/notification/page?content=eq:특가세일
  - ex) GET : [domain]/api/v1/notification/page?content=ct:세일
- createdDate
  - 가능한 연산 : eq, gt, goe, lt, loe
  - 시간은 ISO_LOCAL_DATE_TIME 형식을 사용 (yyyy-MM-dd'T'HH:mm:ss. SSSXXX)
  - ex) GET : [domain]/api/v1/notification/page?createdDate=lt:2022-01-20T13:42:40.8348897
  - ss는 생략가능
  - ex) GET : [domain]/api/v1/notification/page?createdDate=lt:2022-01-20T13:42
---
## 정렬
### 사용가능한 property
- createdDate
-  ex) GET : [domain]/api/v1/notification/page?sort=createdDate:desc