| FE-ID       | 화면명   | API 명                        | 주소                               | 전송방식 | 작성자 | 작성일 | 버전명 |
| ----------- | -------- | ----------------------------- | ---------------------------------- | -------- | ------ | ------ | ------ |
| API-SEC-001 | 공통     | 로그인                        | /api/v1/auth/login                 | POST     | 손우진 |        |        |
| API-SEC-002 | 공통     | 로그아웃                      | /api/v1/auth/logout                | GET      | 손우진 |        |        |
| API-SEC-003 | 공통     | 토큰 재발급                   | /api/v1/auth/reissue               | POST     | 손우진 |        |        |
| API-USR-01  | 유저     | 회원 등록                     | /api/v1/auth/register              | POST     | 손우진 |        |        |
| API-USR-02  | 유저     | 받은선물 전체조회             | /api/v1/user/gifts/all             | GET      | 손우진 |        |        |
| API-USR-03  | 유저     | 받은선물 단건조회             | /api/v1/user/gifts/{giftid}        | GET      | 손우진 |        |        |
| API-USR-04  | 유저     | 입고 알림 내역조회            | /api/v1/user/alert/all             | GET      | 손우진 |        |        |
| API-USR-05  | 유저     | 약관 동의 여부 변경           | /api/v1/user/terms                 | PUT      | 손우진 |        |        |
| API-UST-06  | 유저     | 이메일 확인 및 중복여부 조회  | /api/v1/user/email/confirm         | POST     | 손우진 |        |        |
| API-USR-07  | 유저     | 닉네임 사용 여부 조회         | /api/v1/user/userNickname/confirm  | POST     | 손우진 |        |        |
| API-USR-08  | 유저     | 아이디 사용 여부 조회         | /api/v1/user/username/confirm      | POST     | 손우진 |        |        |
| API-USR-09  | 유저     | 이메일 사용 여부 확인 요청    | /api/v1/user/email/confirm         | GET      | 손우진 |        |        |
| API-USR-10  | 유저     | 아이디 찾기 요청              | /api/v1/user/find/username/request | GET      | 손우진 |        |        |
| API-USR-11  | 유저     | 아이디 찾기 인증              | /api/v1/user/find/username/confirm | POST     | 손우진 |        |        |
| API-USR-12  | 유저     | 비밀번호 찾기 요청            | /api/v1/user/find/password/request | GET      | 손우진 |        |        |
| API-USR-13  | 유저     | 비밀번호 찾기 인증            | /api/v1/user/find/password/confirm | POST     | 손우진 |        |        |
| API-ADD-01  | 주소     | 배송지 전체전송               | /api/v1/user/address/all           | GET      | 손우진 |        |        |
| API-ADD-02  | 주소     | 대표 배송지 조회              | /api/v1/user/address/default       | GET      | 손우진 |        |        |
| API-ADD-03  | 주소     | 배송지 수정                   | /api/v1/user/address/edit          | PUT      | 손우진 |        |        |
| API-ADD-04  | 주소     | 배송지 추가                   | /api/v1/user/address/add           | POST     | 손우진 |        |        |
| API-ADD-05  | 주소     | 배송지 삭제                   | /api/v1/user/address/delete        | DELETE   | 손우진 |        |        |
| API-PRD-01  | 상품     | 기획전 별 상품 조회           | /api/v1/event/get                  | GET      | 손우진 |        |        |
| API-PRD-02  | 상품     | 현재 활성화 된 기획전 조회    | /api/v1/event/active               | GET      | 손우진 |        |        |
| API-PRD-03  | 상품     | 추천 상품 항목 단건 조회      | /api/v1/recommend/get              | GET      | 손우진 |        |        |
| API-PRD-04  | 상품     | 현재 활성화 된 추천 항목 조회 | /api/v1/recommend/active           | GET      | 손우진 |        |        |
| API-PRD-05  | 상품     | 상품조회                      | /api/v1/product/read               | GET      | 손우진 |        |        |
| API-PRD-06  | 상품     | 상품단건조회                  | /api/v1/product/select             | GET      | 손우진 |        |        |
| API-PRD-07  | 상품     | 입고 알림 등록                | /api/v1/product/alert              | POST     | 손우진 |        |        |
| API-PRD-08  | 상품     | 상품 검색                     | /api/v1/product/search             | GET      | 손우진 |        |        |
| API-PRD-09  | 상품     | 상품 해시태그 검색            | /api/v1/product/hashtag            | GET      | 손우진 |        |        |
| API-PRD-10  | 상품     | 연관 카테고리 검색            | /api/v1/product/search/category    | GET      | 손우진 |        |        |
| API-PRD-11  | 상품     | 연관 카테고리 검색(해시태그)  | /api/v1/product/hashtag/category   | GET      | 손우진 |        |        |
| API-CRT-01  | 장바구니 | 장바구니 상품 등록            | /api/v1/cart/insert                | POST     | 손우진 |        |        |
| API-CRT-02  | 장바구니 | 장바구니 리스트 조회          | /api/v1/cart/get                   | GET      | 손우진 |        |        |
| API-CRT-03  | 장바구니 | 장바구니 상품 업데이트        | /api/v1/cart/update                | POST     | 손우진 |        |        |
| API-CRT-04  | 장바구니 | 장바구니 상품 삭제            | /api/v1/cart/delete                | PUT      | 손우진 |        |        |
| API-PAY-01  | 구매     | 선물하기 요청                 | /api/v1/pay/gift/request           | POST     | 손우진 |        |        |
| API-PAY-02  | 구매     | 결제요청                      | /api/v1/pay/confirm                | POST     | 손우진 |        |        |
| API-PAY-03  | 구매     | 스타벅스 카드 조회            | /api/v1/pay/cards                  | GET      | 손우진 |        |        |
| API-PAY-04  | 구매     | 쿠폰조회                      | /api/v1/pay/coupons                | GET      | 손우진 |        |        |
| API-PAY-05  | 구매     | 유저 결제 내역 기간별 조회    | /api/v1/pay/user/histroy           | GET      | 손우진 |        |        |
| API-PAY-06  | 구매     | 주문/배송현황조회             | /api/v1/pay/users/now              | GET      | 손우진 |        |        |
| API-PAY-07  | 구매     | 주문내역 단건조회             | /api/v1/pay/users/{id}             | GET      | 손우진 |        |        |
| API-ADM-01  | 관리자   | 상품 등록                     | /api/v1/admin/product/insert       | POST     | 손우진 |        |        |
| API-ADM-02  | 관리자   | 상품 삭제                     | /api/v1/admin/product/delete       | DELETE   | 손우진 |        |        |
| API-ADM-03  | 관리자   | 카테고리 등록                 | /api//v1/admin/category/new        | POST     | 손우진 |        |        |
| API-ADM-04  | 관리자   | 해시태그 등록                 | /api/v1/admin/hashtag/new          | POST     | 손우진 |        |        |
| API-ADM-05  | 관리자   | 상품 해시태그 단건등록        | /api/v1/admin/hashtag/addProduct   | POST     | 손우진 |        |        |
| API-ADM-06  | 관리자   | 기획전 등록                   | /api/v1/admin/event/new            | POST     | 손우진 |        |        |
| API-ADM-07  | 관리자   | 기획전 상품 단건 등록         | /api/v1/admin/event/addProduct     | POST     | 손우진 |        |        |
| API-ADM-08  | 관리자   | 시즌(옵션) 등록               | /api/v1/admin/season/new           | POST     | 손우진 |        |        |
| API-ADM-09  | 관리자   | 사이즈(옵션) 등록             | /api/v1/admin/size/new             | POST     | 손우진 |        |        |
| API-ADM-10  | 관리자   | 추천 카테고리 등록            | /api/v1/admin/recommend/new        | POST     | 손우진 |        |        |
| API-ADM-11  | 관리자   | 추천 상품 등록                | /api/v1/admin/recommend/addProduct | POST     | 손우진 |        |        |
| API-ADM-12  | 관리자   | 카드 등록                     | /api/v1/admin/card/create          | POST     | 손우진 |        |        |
| API-ADM-13  | 관리자   | 카드 조회                     | /api/v1/admin/card/getList         | GET      | 손우진 |        |        |
| API-ADM-14  | 관리자   | 쿠폰 등록                     | /api/v1/admin/coupon/insert        | POST     | 손우진 |        |        |
| API-ADM-15  | 관리자   | 쿠폰 조회                     | /api/v1/admin/coupon/getList       | GET      | 손우진 |        |        |
| API-ADM-16  | 관리자   | e-giftcard 등록               | /api/v1/admin/gift/insert          | POST     | 손우진 |        |        |
| API-ADM-17  | 관리자   | e-giftcard 조회               | /api/v1/admin/gift/get             | GET      | 손우진 |        |        |
| API-ADM-18  | 관리자   | e-giftcard 수정               | /api/v1/admin/gift/update          | POST     | 손우진 |        |        |
| API-ADM-19  | 관리자   | e-giftcard 삭제               | /api/v1/admin/gift/delete          | PUT      | 손우진 |        |        |
| API-ADM-20  | 관리자   | 유저가 보유한 쿠폰 등록       | /api/v1/admin/user/coupon/insert   | POST     | 손우진 |        |        |
| API-ADM-21  | 관리자   | 유저가 보유한 쿠폰 조회       | /api/v1/admin/user/coupon/getList  | GET      | 손우진 |        |        |
| API-ADM-22  | 관리자   | 유저가 보유한 쿠폰 수정       | /api/v1/admin/user/coupon/update   | POST     | 손우진 |        |        |
| API-ADM-23  | 관리자   | 유저가 보유한 쿠폰 삭제       | /api/v1/admin/user/coupon/delete   | PUT      | 손우진 |        |        |
