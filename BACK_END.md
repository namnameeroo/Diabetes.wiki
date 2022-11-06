## API 기능 명세

기능| 상세 | method | URI | authority | 구현 상태
:--: | -- | -- | -- | -- | --
사용자 | 로그인 요청 | GET | {{base_url}}/oauth2/authorization/{authProviderType}?redirect_uri={{redirect_uri}} | all |  
사용자 | 사용자 정보 | GET | {{base_url}}/api/v1/users/me | user |  
사용자 | 로그아웃 | GET | {{base_url}}/api/v1/signout | user | X
식품 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | 유저별 등록 식품 리스트 확인 | GET | {{base_url}}/api/v1/foods | user |  
식품 | 식품 영양 정보 상세 확인 | GET | {{base_url}}/api/v1/foods/{foodId} | user |  
식품 | 식품 영양 정보 등록 | POST | {{base_url}}/api/v1/foods | user |  
식품 | 식품 영양 정보 수정 | PUT | {{base_url}}/api/v1/foods/{foodId} | user |  
식품 | 식품 영양 정보 삭제 | DELETE | {{base_url}}/api/v1/foods/{foodId} | user |  
어드민 | 유저, 유저별 등록건수 조회 | GET | {{base_url}}/api/v1/admin/users | admin | 🔺
어드민 | 유저의 입력 내역 조회 | GET | {{base_url}}/api/v1/admin/foods?userId={userId} | admin |  
어드민 | 영양 정보 수정 | PUT | {{base_url}}/api/v1/admin/foods/{foodId} | admin |  
어드민 | 영양 정보 등록 | POST | {{base_url}}/api/v1/admin/foods/{foodId} | admin |  
어드민 | 영양 정보 삭제 | DELETE | {{base_url}}/api/v1/admin/foods/{foodId} | admin |  

## ERD
![image](https://user-images.githubusercontent.com/62924471/200166400-5167fec0-f935-44c7-8e75-1a33f29e35ca.png)



