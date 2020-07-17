# USER

* **회원가입**

`[POST]/api/register/local`

`
{
   "userID":"test",
   "username":"test1,"
   "password":"pwd"
}
`

과 같이 아이디, 닉네임(username), 비밀번호 입력. userID는 user테이블의 primary key
# 

* **로그인**

`[POST]/api/authenticate`

`
{
   "userID":"test",
   "password":"pwd"
}
`
과 같이 userID, password만 입력 후 jwt 토큰 발급
# 
* **사용자 아이디(userID) 중복확인**

`[POST]/api/register/idCheck`

`
{
   "userID":"test",
   "username":"test1,"
   "password":"pwd"
}
`

회원가입 시 위와 같이 userID, username, password 정보를 POST -> 같은 이름의 userID가 DB에 존재하는지 확인

_(존재하면 TRY AGAIN, 존재하지 않으면 OK String으로 리턴)_
# 
* **사용자 닉네임(username) 중복확인**

`[POST]/api/register/usernameCheck`

`
{
   "userID":"test",
   "username":"test1,"
   "password":"pwd"
}
`

회원가입 시 위와 같이 userID, username, password 정보를 POST -> 같은 이름의 username이 DB에 존재하는지 확인

_(존재하면 TRY AGAIN, 존재하지 않으면 OK String으로 리턴)_
#
* **현재 로그인한 사용자 ID(userID) 리턴**

`[GET]/api/auth/myID`

로그인 시 발급받은 jwt 토큰을 헤더에 실어 보내면 현재 로그인한 사용자의 userID 리턴

arc/postman으로 API 호출 결과 보고자 할 때 토큰 실어 보내는 방법 -> Header name:authorization / Header Value: Bearer {발급받은 토큰}

#
* **현재 로그인한 사용자 닉네임(별명, username) 리턴**

`[GET]/api/auth/myName`

로그인 시 발급받은 jwt 토큰을 헤더에 실어 보내면 현재 로그인한 사용자의 username 리턴

arc/postman으로 API 호출 결과 보고자 할 때 토큰 실어 보내는 방법 -> Header name:authorization / Header Value: Bearer {발급받은 토큰}


# REPORT(신고)

* **재생목록 신고**

`[POST]/api/report/videolist`

현재 로그인한 사용자의 userID, 사용자가 선택한 재생목록의 listID를 받아 신고 정보 DB에 입력

**(listID,userID)는 HATE 테이블의 unique index이므로 같은 내용의 (listID,userID)는 DB에 삽입 불가능**

arc/postman으로 API 결과 확인할 경우 -> **body content type: application/x-www-form-urlencoded**




