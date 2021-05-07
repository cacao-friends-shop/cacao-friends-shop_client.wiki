### 유저 API

1. 닉네임 중복 검사

   ```HTTP
   HTTP method : get
   URL : "/member/duplicated/{nickname}"

   exam
   "/members/duplicated/kimmoonsub"

   중복 검사 통과(사용 가능 닉네임) : false
   중복 검사 실패(이미 사용중) : true
   ```

2. 이메일 중복 검사

   ```HTTP
   HTTP method : get
   URL : "/member/duplicated/{email}"

   exam
   "/members/duplicated/rlgur405@gmail.com"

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
