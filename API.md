### 유저 API

1. 닉네임 중복 검사

   ```HTTP
   HTTP method : get
   URL : "/members/duplicated/{email}/checked-nickname"

   중복 검사 통과(사용 가능 닉네임) : false
   중복 검사 실패(이미 사용중) : true
   ```

2. 이메일 중복 검사

   ```HTTP
   HTTP method : get
   URL : "/members/duplicated/{email}/checked-email"

   중복 검사 통과(사용 가능 닉네임) : false
   중복 검사 실패(이미 사용중) : true
   ```

3. 회원가입

   ```HTTP
   HTTP method : post
   URL : "/members"

   email : String
   password : String
   nickname : String
   phone : String

   RequestBody Exam
   {
   	"email" : "rlgur405@gmail.com",
   	"password" : "test1234",
   	"nickname" : "testnickname",
   	"phone" : "01012345678"
   }
   ```

4. 로그인

   ```HTTP
   HTTP method : post
   URL : "/members/login"

   email : String
   password : String

   RequestBody Exam
   {
   	"email" : "rlgur405@gmail.com",
   	"password" : "test1234"
   }

   아이디 또는 비밀번호 불일치시 404 + 예외 메시지
   ```

5. 로그아웃

   ```HTTP
   HTTP method : delete
   URL : "/members/logout"

   비로그인 상태에서 해당 URL 요청시 401 + 예외메시지
   입력값 없음
   ```

6. 회원 정보 수정(닉네임 업데이트)

   ```HTTP
   HTTP method : patch
   URL : "/members"

   nickname : String

   RequestBody Exam
   {
   	"nickname" : "kimmoonsub"
   }

   닉네임 중복 검사 실패시 409 + 예외 메시지
   ```

7. 회원 탈퇴

   ```HTTP
   HTTP method : delete
   URL : "/members"

   password : String

   RequestBody Exam
   {
   	"password" : "test1234"
   }

   비밀번호 불일치시 회원 탈퇴 실패 401 + 예외 메시지
   ```

8. 공통사항

   ```HTTP
   Admin 권한에 Default 회원 접근시 401 + 예외메시지
   로그인이 반드시 필요한 URL에 비회원으로 접근시 401 + 예외메시지
   ```

### 상품판매 API

- 상태 코드는 모두 200 OK로 통일

1. 개별 상품 조회

```
http method : Get
uri : "/products/{id}"
request uri example : http://localhost:8080/products/1
response example :
{    "id": 1,
    "title": null,
    "price": "10000",
    "characterType": "무지",
    "thumbnailImageUrl": null,
    "soldCount": 100,
    "detailPageImageUrls": []
}
```

2. 전체 상품 조회 (+조건별 검색별 조회)

```
http method : Get
uri : "/products?sort=정렬조건&characterType=캐릭터"
request uri example :
http://localhost:8080/products
http://localhost:8080/products?sort=price,desc
http://localhost:8080/products?characterType=무지
http://localhost:8080/products?sort=price,desc&characterType=무지

response example :
{    "id": 1,
    "title": null,
    "price": "10000",
    "characterType": "무지",
    "thumbnailImageUrl": null,
    "soldCount": 100,
    "detailPageImageUrls": []
}

기타 사항:
- sort는
sellCount,desc
price,desc
price,asc 이렇게 세종류있고,
- sort랑 characterType은 optinal입니다.
- 검색도 어차피 캐릭터 타입 검색만 가능하면 된다고 하셔서 검색 키워드를 characterType으로 넣어주시면 될거같습니다.

```

3. 장바구니에 상품 추가

```
http method : Post
uri : "/carts/{id}"
request uri example : http://localhost:8080/carts/1
request body example :
{
"amount": 3
}

기타 사항
-1번 상품을 카트에 3개 추가 이런 식입니다. 사실 이게 rest 규약에는 안맞는 uri인데 귀찮아서 이렇게 했습니다.....
-2번 사용하면 장바구니의 상품수량은 6으로 누적됩니다.
```

4. 장바구니에 담긴 상품 수량 변경

```
http method : Patch
uri : "/carts/{id}"
request uri example : http://localhost:8080/carts/1
request body example :
{
"amount": 1
}

기타 사항 - 장바구니에 3개 담겨있던 1번 상품이 1개로 변경됩니다.
```

5. 장바구니에 상품 삭제

```
http method : Delete
uri : "/carts/{id}"
request uri example : http://localhost:8080/carts/1

기타 사항
- 장바구니에 담겨있던 1번 상품이 삭제됩니다.
```

6. 장바구니 조회

```
http method : Get
uri : "/carts"
request uri example : http://localhost:8080/carts
response example :
[ {
"id": 1,
"product": {
"id": 1,
"title": null,
"price": "10000",
"characterType": "무지",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
},
"amount": 3
},
{
"id": 2,
"product": {
"id": 2,
"title": null,
"price": "10000",
"characterType": "어피치",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
},
"amount": 4
}
]
```

7. 주문 내역 조회

```
http method : Get
uri : "/orders"
request uri example : http://localhost:8080/orders
response example :
[ {
"id": 1,
"orderItemList": [
{
"id": 1,
"amount": 13,
"product": {
"id": 1,
"title": null,
"price": "10000",
"characterType": "무지",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
}
},
{
"id": 2,
"amount": 22,
"product": {
"id": 2,
"title": null,
"price": "10000",
"characterType": "어피치",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
}
}
]
},
{
"id": 2,
"orderItemList": [
{
"id": 3,
"amount": 13,
"product": {
"id": 1,
"title": null,
"price": "10000",
"characterType": "무지",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
}
},
{
"id": 4,
"amount": 22,
"product": {
"id": 2,
"title": null,
"price": "10000",
"characterType": "어피치",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
}
}
]
}
]
기타 사항
- 주문 내역 전체 조회입니다. 정렬은 default인 주문 id 오름차순이라 최신순으로 보시려면 거꾸로 띄워주시면 될거같아요.
- 이 것도 상품 조회처럼 페이징은 없습니다.
```

8. 개별 주문 내역 조회

```
http method : Get
uri : "/orders/{id}"
request uri example : http://localhost:8080/orders/{id}
response example :
{ "id": 1,
"orderItemList": [
{
"id": 1,
"amount": 13,
"product": {
"id": 1,
"title": null,
"price": "10000",
"characterType": "무지",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
}
},
{
"id": 2,
"amount": 22,
"product": {
"id": 2,
"title": null,
"price": "10000",
"characterType": "어피치",
"thumbnailImageUrl": null,
"soldCount": 100,
"detailPageImageUrls": []
}
}
]
}
```

9. 주문하기

```
http method : Post
uri : "/orders"
request uri example : http://localhost:8080/orders
request body example :
{ "orderItemDtoList": [
{
"amount": 13,
"productId": 1
},
{
"amount": 22,
"productId": 2
}
]
}

- 기타 사항
1번 상품 13개, 2번 상품 22개 주문하기입니다.
```

10. 상품 리뷰

![이미지3](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fcf61bf84-92c8-4e91-b75c-36f0734df0b2%2FUntitled.png?table=block&id=77b4a4d1-0a0e-418f-9aa8-248bec29596b&width=3840&userId=df25b076-7959-443b-a122-57a0541e55fc&cache=v2)

`/reviews`

- GET
  - uri에 product id를 보내면 해당 product에 해당하는 review를 전체 조회함.
  - ex) `/reviews/1` id가 1인 product의 reivew 전체 조회
- POST
  - review 생성
  - 위 이미지 변수이름 맞춰서 body에 보내야함
  - id가 비어있어야함
- PUT
  - review업데이트
  - 위 이미지 변수이름 맞춰서 body에 보내야함
  - id가 있어야함
  - 좋아요 개수 변경, rating 변경도 해당 review id값과 likeCount, rating 수정해서 보내면 됨.
- DELETE
  - id를 uri에 같이 보내야함
  - ex) `/reviews/1`
  - 해당 id값 review가 삭제됨

### POST API

`/posts`

- GET

  - ![이미지1](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fbee0db29-63f4-42e3-881f-efdbe8092752%2FUntitled.png?table=block&id=4a1579a6-f9cb-4b6f-9b2f-12041c55b58f&spaceId=de6524cf-8b18-42bb-bafd-9a0decf9e63e&width=860&userId=df25b076-7959-443b-a122-57a0541e55fc&cache=v2)
  - post 전체 조회
  - `/posts/{id}`
    - ex) `/posts/1`
    - post id별로 조회
  - `/posts/{characterType}`
    - ex) `/posts/라이언`
    - post 캐릭터 타입별 조회

- POST

  - ![이미지2](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fb18ad367-ab24-4c6b-bbfd-7c9a83373ca8%2FUntitled.png?table=block&id=a6c19e9c-0f3b-4ad7-bd0e-930f0a89a2bc&width=3840&userId=df25b076-7959-443b-a122-57a0541e55fc&cache=v2)
  - post 생성
  - 위 이미지에있는대로 body에 변수이름을 맞춰야함. List는 배열, Long은 number임
  - id는 비어있어야함

- PUT

  - post 업데이트
  - 생성할 때 처럼 body에 변수이름 맞춰서 보내면 됨
  - id가 있어야함.
  - id만 필수, 나머지는 수정된 부분만 보내면됨(전체 보내도됨)

- DELETE
  - id를 uri에 같이 보내야함
  - ex) `/posts/1`
  - 해당 id값 post와 post에 달린 comment가 삭제됨

## COMMENT

![이미지2](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F4b0215a3-0234-4696-b12b-b17390008cc1%2FUntitled.png?table=block&id=ef96abe6-f8d5-4705-92ea-bf04c8ecf03b&width=3840&userId=df25b076-7959-443b-a122-57a0541e55fc&cache=v2)

`/comments`

- GET
  - `/comments/{postId}/posts`
    - uri에 post id를 보내면 해당 post에 해당하는 comment를 전체 조회함.
    - ex) `/comments/1/posts` post id가 1인 포스트 comment 전체 조회
  - `/comments/{memberId}/members`
    - 위와 똑같이 member id를 보내면 해당 member의 comment를 전체 조회함
    - ex) `/comments/1/members` member id가 1인 member의 comment 전체조회
- POST
  - comment 생성
  - 위 이미지 변수이름 맞춰서 body에 보내야함
  - id가 비어있어야함
- PUT
  - comment 업데이트
  - 위 이미지 변수이름 맞춰서 body에 보내야함
  - id가 있어야함
  - 좋아요 개수 변경도 해당 comment id값과 likeCount 개수 수정해서 보내면 됨.
- DELETE
  - id를 uri에 같이 보내야함
  - ex) `/comments/1`
  - 해당 id값 comment가 삭제됨
