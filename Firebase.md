## ⚙️ Firebase - Firestore
### 사용자 정보 저장 
- `UserInfo` 라는 Entity 를 이용해 `UserInfoRepository` 객체를 만들었습니다. 
### 기프티콘 정보 저장 
- `Gifticon` 라는 Entity 를 이용해 `GifticonRepository` 객체를 만들었습니다. 

### 채팅 구현 
- 메세지 모델을 어떻어떻게 설계 했습니다.

## ⚙️ Firebase - FirebaseAuth

### 회원가입
- FirebaseAuth 서비스를 이용했습니다
- 이용자 회원가입 flow를 통해 정보를 수집하고 이를 `UserInfo` 에 저장했습니다.

### 전화번호 인증
- 사용자간 거래에 신뢰성을 보장하기 위해 도입한 가입절차 입니다. 
- 전화번호를 입력해 문자인증을 하도록 구현했습니다. 

## ⚙️ Firebase - Firestorage

### 사진 URL 생성
- 기기의 앨범에서 가져온 사진을 원격서버에 올려 URL 을 생성하고, 이 URL 을 Gifticon Entity 의 imageURL 로 할당했습니다.

