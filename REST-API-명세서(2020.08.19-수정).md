# 수정/추가된 API

#
* `[DELETE]/api/video/list/delete/video/{username}/{listID}/{videoID}`: 재생목록 생성자가 재생목록에 포함된 동영상 삭제

## 2020.08.09 기준, ctrl+F로 명세서 내에서 검색하면 자세한 설명 확인 가능

* `[GET]/api/video/list/by/username/{username}`: username별 재생목록 불러오기

* `[PUT]/api/video/list/update/{listID}` :재생목록 내용(이름, 제목 등) 수정

* `[DELETE]/api/video/list/delete/{listID}`: 재생목록 삭제

* `[GET]/api/liked/video/byUsername/{username}`: username이 좋아요한 영상 목록

* `[GET]/api/disliked/video/byUsername/{username}`: username이 싫어요한 영상 목록

* `[GET]/api/liked/list/byUser/{username}`: username이 좋아요한 재생목록 목록

* `[GET]/api/disliked/list/byUser/{username}`: username이 싫어요한 재생목록 목록

* `[GET]/api/video/list/recommended/byUser/{username}`: username이 추천한 재생목록 내 영상 목록(해당 재생목록 정보 포함)

* `[GET]/api/video/desc/url/user/{username}`: username별 영상 URL 및 영상 정보 불러오기


#

* `[POST]/api/register/local`: 프로필 사진 포함한 회원가입

* `[GET]/api/user/profile/picture/{username}`: 사용자 프로필 사진 url 불러오기

* `[GET]/api/user/info/{username}`: 사용자 정보 불러오기

* `[PUT]/api/user/update/info/{userID}`: 사용자 정보 수정

* `[DELETE]/api/user/delete/{username}`: 사용자 정보 삭제

#

* `[POST]/api/profile/upload/{profilepic}`: 버킷에 프로필 사진만 업로드

* `[GET]/api/profile/get/{profilepic}`: 프로필 사진 파일 이름으로 버킷에서 이미지 불러오기


# API목록

* [사용자](https://github.com/Sooktube/Sooktube/wiki/REST-API-%EB%AA%85%EC%84%B8%EC%84%9C(2020.08.19-%EC%88%98%EC%A0%95)#user)

* [동영상](https://github.com/Sooktube/Sooktube/wiki/REST-API-%EB%AA%85%EC%84%B8%EC%84%9C(2020.08.19-%EC%88%98%EC%A0%95)#video)

* [재생목록](https://github.com/Sooktube/Sooktube/wiki/REST-API-%EB%AA%85%EC%84%B8%EC%84%9C(2020.08.19-%EC%88%98%EC%A0%95)#videolist재생목록)

* [검색](https://github.com/Sooktube/Sooktube/wiki/REST-API-%EB%AA%85%EC%84%B8%EC%84%9C(2020.08.19-%EC%88%98%EC%A0%95)#search검색)

* [좋아요/싫어요](https://github.com/Sooktube/Sooktube/wiki/REST-API-%EB%AA%85%EC%84%B8%EC%84%9C(2020.08.19-%EC%88%98%EC%A0%95)#좋아요싫어요)

* [댓글](https://github.com/Sooktube/Sooktube/wiki/REST-API-%EB%AA%85%EC%84%B8%EC%84%9C(2020.08.19-%EC%88%98%EC%A0%95)#comments)


# USER

* **회원가입**

`[POST]/api/register/local`

아이디, 닉네임(username), 비밀번호, 프로필 사진 파일 이름(입력하지 않으면 자동으로 기본 이미지 삽입) 입력. userID는 user테이블의 primary key

> 기본 프로필 이미지

> <img src="https://cdn.pixabay.com/photo/2015/10/05/22/37/blank-profile-picture-973460_1280.png" width="100" height="100">

결과:

_ex. 사용자가 자신만의 프로필 사진을 선택했을 경우 -> "profilepic"에 사용자가 선택한 파일 이름 POST_

```json
{
   "userID":"profile",
   "username":"profileHJ",
   "password":"pwd",
   "profilepic":"PROFILEcat134115536345"
}
```

**"profilepic"은 문자열 `"PROFILE" + 사용자가 선택한 파일 이름 + 사용자 접속 시간`의 형태로 POST해 주어야 함**

결과:

```json
{
    "username": "profileHJ",
    "userID": "profile",
    "profilepic": "PROFILEcat134115536345",
    "picpath": "https://storage.googleapis.com/soktube.appspot.com/profileHJcatPROFILE?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=soktube%40appspot.gserviceaccount.com%2F20200809%2Fauto%2Fstorage%2Fgoog4_request&X-Goog-Date=20200809T135053Z&X-Goog-Expires=900&X-Goog-SignedHeaders=content-type%3Bhost&X-Goog-Signature=83408b415f327ee7e0a8380fd4455d07c5e95c6eac4c54b512fda3c4b80662366a43bfd5585891e7d8bb5c97a3e2c3c282a25361eef6e53a789f5b55e1d3d3b2b345d289cc2695d68d5b5e2f73f3d836c07e31ac3a8d6d8597e2acc03968f7318624add192b76eae2b4b3fdd0350da964cec9f1106365d3fef8604158e810a1edfa83cf87776e31830c3c1a2ba95e7e5a8c2a4d554c523bc33f39c294a0ec81e63f488453555b105819b276b8f4c9947b17ca20a803b08e8c0bb5f13040c08ee19b17920a67038b19a9c17690960a47560305c2aa66d22ed6b3057dd81b8276d42d749498100bdc6ce2058ee17de3d8acc10828c80e24b63a972cc26e7869cc5"
}
```

**"picpath"에서 GCS 버킷에 접근 가능한 url 리턴(!!!!프로필 이미지는 이미 버킷에 올라가 있으므로 무시!!!!)** 


_ex. 사용자가 프로필 사진을 선택하지 않았을 경우 -> "profilepic"에 "defaultProfile.jpeg" POST_

> 사용자가 기본 프로필 사진을 선택하여 profilepic에 다른 파일 이름을 입력하지 않았더라도 서버에 보내는 POST 요청에는 "profilepic":"defaultProfile.jpeg"이 포함되어 있어야 함.(profilepic 없이 POST 요청 X) 

```json
{
   "userID":"noprofile",
   "username":"noprofile",
   "password":"pwd",
   "profilepic":"defaultProfile.jpeg"
}
```

결과:

```json
{
    "username": "noprofile",
    "userID": "noprofile",
    "profilepic": "defaultProfile.jpeg",
    "picpath": "https://storage.googleapis.com/soktube.appspot.com/defaultProfile.jpeg?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=soktube%40appspot.gserviceaccount.com%2F20200809%2Fauto%2Fstorage%2Fgoog4_request&X-Goog-Date=20200809T135645Z&X-Goog-Expires=900&X-Goog-SignedHeaders=host&X-Goog-Signature=0688aa915f15ae4b9c7247b9452ee323ba5895812056e437e827361d4ced7ec7f9c419770bce95b0a88729f46b1035f4ce11c0d6d1e81bbb30ad421bcd9e13e5b54b031c4204636de8f23cda7867aedb2917129649fdf56b8343865884f5d6be5d20f6ccf3e897d680fa90f7d827e1086d61d5b94f1b3fe0e3e027b41eca11902793be8d49cca3119474ed639eadf26df4f69d942b95eb0c0b2a15295e653b2a76863edc5678562a3b0904248aca570aa90daf2b4bd0fd7e1feb54b5c55c20dc93ca990e7fb40acc35925990bfb50434b6df9db1cadc6da51afb0f263db4cbeac43f39ee7b35002d75880966dec9270f063fa313e485d865752e539fd6d8a6b7"
}
```

**"picpath"에 주소가 반환되지만 기본 프로필 사진은 이미 버킷에 업로드되어 있으므로 사용할 필요 없음(!!!이미 버킷에 이미지가 올라가 있으므로 무시!!!)**

#


* **프로필 사진 GCS 버킷에 업로드**

`[POST]/api/profile/upload/{profilepic}`

**{profilepic}은 문자열 `"PROFILE" + 사용자가 선택한 파일 이름 + 사용자 접속 시간`의 형태로 POST해 주어야 함**

GCS 버킷 접속 url String 형태로 리턴

> `[PUT]{/api/profile/upload/{profilepic}에서 받은 url}`

> postman에서 확인할 경우: [PUT] 및 URL 입력 후 body -> binary 선택 및 원하는 동영상 파일 선택 -> send

> response status가 200OK이면 버킷에 업로드 완료

이후 위와 같이 버킷에 프로필 사진 업로드

#

* **버킷에 업로드한 프로필 사진 불러오기**

`[GET]/api/profile/get/{profilepic}`

`[POST]/api/profile/upload/{profilepic}`에서 POST한 프로필 사진 이름으로 버킷에서 이미지 불러옴

이미지 접근 url을 String 형태로 리턴


* **로그인**

`[POST]/api/authenticate`

```json
{
   "userID":"test",
   "password":"pwd"
}
```

과 같이 userID, password만 입력 후 jwt 토큰 발급
# 
* **사용자 아이디(userID) 중복확인**

`[POST]/api/register/idCheck`

```json
{
   "userID":"test",
   "username":"test1",
   "password":"pwd"
}
```

회원가입 시 위와 같이 userID, username, password 정보를 POST -> 같은 이름의 userID가 DB에 존재하는지 확인

_(존재하면 TRY AGAIN, 존재하지 않으면 OK String으로 리턴)_

# 

* **사용자 닉네임(username) 중복확인**

`[POST]/api/register/usernameCheck`

```json
{
   "userID":"test",
   "username":"test1",
   "password":"pwd"
}
```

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

#

* **사용자 프로필 사진 url 불러오기**

`[GET]/api/user/profile/picture/{username}`

{username}에 따라 사용자 프로필 사진 링크 String으로 리턴

#

* **사용자 정보 불러오기**

`[GET]/api/user/info/{username}`

{username}에 따라 사용자 정보 리턴

ex. `/api/user/info/noprofile`

```json
{
    "username": "noprofile",
    "password": "$2a$10$jAFKKaAXZafhKH1/LKhruuCqIoWRLUpNUuDDSTSryzTKZdjVaRz4C",
    "userID": "noprofile",
    "profilepic": "defaultProfile.jpeg",
    "picpath": "https://storage.googleapis.com/soktube.appspot.com/defaultProfile.jpeg..."
}
```

**"picpath": 사용자 프로필 이미지 url**

# 

* **사용자 정보 수정**

`[PUT]/api/user/update/info/{userID}`

사용자 정보(username, 비밀번호, 프로필 사진) 수정 가능. **userID는 수정 불가**

{userID}별 수정할 정보 PUT

ex. `/api/user/update/info/profile`

```json
{
    "username":"updated1",
    "password":"password",
    "profilepic":"defaultProfile.jpeg" 
}
```

결과: 

```json
{
    "username": "updated1",
    "password": "$2a$10$k/poqlYNMrrSUNxeN1eU2ePSFDxFRYKqtJk5BKGAD9U/RO6M7gZGm",
    "userID": "profile",
    "profilepic": "defaultProfile.jpeg",
    "picpath": "https://storage.googleapis.com/soktube.appspot.com/defaultProfile.jpeg?X-..."
}
```

**"picpath"에서 GCS 버킷에 접근 가능한 url 리턴**

> `[PUT]{/api/video/createURL에서 받은 URL}`

> postman에서 확인할 경우: [PUT] 및 URL 입력 후 body -> binary 선택 및 원하는 동영상 파일 선택 -> send

> response status가 200OK이면 버킷에 업로드 완료

**사용자가 기본 프로필 사진을 새로운 프로필 사진으로 수정했을 경우, "profilepic":"defaultProfile.jpeg"으로 `PUT` 요청, 리턴값의 "picpath"는 무시**

#

* **사용자 정보 삭제**

`[DELETE]/api/user/delete/{username}`

username에 따라 사용자 정보 삭제

삭제 완료 후 String "deleted" 리턴


# 



# VIDEO

* **비디오 업로드를 위한 사용자별 URL 만들기**

`[POST]/api/video/createURL`

```json
{
  "bucketName": "soktube.appspot.com",
  "uploadFileName": "vTest1.mp4",
  "username": "hj"
}
```

과 같이 버킷 이름, 업로드할 파일 이름, 현재 로그인한 사용자 이름(username)을 POST 

_**-> String 배열(res[2])로 리턴: res[0]: 버킷에 저장된 파일 이름, res[1]: 버킷 접근 URL**_

**버킷에 저장된 파일 이름은 "username+업로드한 시간+사용자가 선택한 파일 이름(uploadFileName).mp4"으로 저장됨**

`[POST]/api/video/createURL` 후 생성한 URL(ex. https://storage.googleapis.com/soktube.appspot.com/~)로 버킷에 비디오 업로드 가능(URL은 15분간 유효)

#

* **Google Cloud Storage 버킷에 비디오 업로드**

`[PUT]{/api/video/createURL에서 받은 URL}`

postman에서 확인할 경우: [PUT] 및 URL 입력 후 body -> binary 선택 및 원하는 동영상 파일 선택 -> send

response status가 200OK이면 버킷에 업로드 완료

#

* **Google Cloud Storage에 저장되어 있는 영상 링크 생성**

`[POST]/api/bucket/url`

```json
{
  "bucketName": "soktube.appspot.com",
  "uploadFileName": " hj1595568648138vTest2.mp4"
}
```

과 같이 버킷 이름, 가져올 파일명(버킷에 저장되어 있는 파일 이름)을 POST요청

**가져올 파일명(uplaodFileName)은 `[POST]/api/video/createURL`에서 리턴된 String 배열 중 첫번째 값**

결과: https://storage.googleapis.com/soktube.appspot.com/~과 같은 url 생성 -> 해당 url로 업로드되어 있는 객체(동영상) 접근 가능

#

* **영상 세부정보(영상 제목, 설명, 날짜, 업로더) DB에 저장**

`[POST]/api/video/upload`

```json
{
  "videoTitle":"test",
  "videoDesc":"this is a test",
  "username":"hj",
  "uploadFileName":"fileName"
}
```

와 같이 DB에 저장할 정보 POST요청

**uploadFileName은 `[POST]/api/video/createURL`에서 리턴된 String 배열 중 첫번째 값**

#

* **VideoID별 영상 URL 및 정보 불러오기(사용자가 해당 영상을 좋아요/싫어요 했는지 여부 포함)**

`[GET]/api/video/desc/url/ID/{videoID}/{username}`

ex. `/api/video/desc/url/ID/86/hj` -> videoID가 86인 영상 URL 및 정보 리턴

```json
{
    "videoID": 86,
    "videoTitle": "물",
    "videoDesc": "물물",
    "videoDate": "2020-08-06T04:16:28.000+0000",
    "username": "test123",
    "uploadFileName": "test1231596687379064",
    "videoPath": "https://storage.googleapis.com/soktube.appspot.com...",
    "listID": 0,
    "like": 1,
    "dislike": 0,
    "recommended": 0,
    "disrecommended": 0,
    "recCount": 0,
    "disrecCount": 0,
    "inVideoList": 0
}
```

영상 접근 URL은 videoPath로 리턴

_**"like", "dislike": 사용자({username})이 해당 영상({videoID})에 대해 좋아요 / 싫어요 표시를 하였는지 여부**_

> 좋아요 했을 경우 like:1 / dislike:0, 싫어요 했을 경우 like:0 / dislike:-1, 모두 하지 않았을 경우 0

_"listID", "recommended", "disrecommended", "recCount", "disrecCount"는 null으로 생각_

#

* **username별 영상 URL 및 영상 정보 불러오기**

`[GET]/api/video/desc/url/user/{username}`

각 username에 대한 영상 접근 URL 및 영상 정보를 리턴

ex. `/api/video/getVideobyUser/test123` -> username이 test123인 사용자가 업로드한 모든 영상정보 및 URL 리턴(URL은 videoPath 형태로 리턴)

```json
[
    {
        "videoID": 86,
        "videoTitle": "물",
        "videoDesc": "물물",
        "videoDate": "2020-08-06T04:16:28.000+0000",
        "username": "test123",
        "uploadFileName": "test1231596687379064",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com/...",
        "listID": 0,
        "like": 2,
        "dislike": 1,
        "recommended": 0,
        "disrecommended": 0,
        "recCount": 0,
        "disrecCount": 0,
        "inVideoList": 0
    },
...
]
```

**"listID", "recommended", "disrecommended", "recCount", "disrecCount", "inVideoList"는 null로 간주**

**"like", "dislike": 해당 영상의 총 좋아요/싫어요 수**


#

* **uploadFileName별 영상 URL 및 정보 불러오기**

`[GET]/api/video/desc/url/filename/{uploadFileName}`

uploadFileName별 영상 접근 URL 및 영상 정보 리턴

#

* **videoID별 영상 세부정보 수정**

`[PUT]api/video/update/{videoID}`

각 videoID별 영상 세부정보 수정 -> videoTitle(제목), videoDesc(내용)만 수정 가능(videoDate는 db에서 자동으로 수정됨)

#

* **버킷에 올라가 있는 영상 자체를 수정할 경우**

_DB의 VIDEO테이블의 uploadFileName컬럼에 저장되어 있는 파일 이름으로 새로운 영상 업로드 URL 생성(`[POST]/api/video/createURL`) 및 영상 업로드(`[PUT]{/api/video/createURL에서 받은 URL}`)를 수행하면 자동으로 새로운 영상 파일로 버킷에 업로드됨_

**ex. 사용자 hj가 test.mp4라는 파일을 버킷에 올릴 경우, 버킷에 올라간 파일 이름은 hj3248281738.mp4이며, VIDEO테이블의 uploadFileName 컬럼에는 hj3248281738.mp4가 저장됨. 그 후, 사용자 hj가 영상을 수정하며 test.mp4 파일이 아닌 testvideo.mp4파일을 올릴 경우, 버킷에 올릴 파일 이름을 hj3248281738.mp4로 재지정 후 업로드하면 자동으로 영상 수정 가능**

#

* **videoID별 영상 삭제**

`[DELETE]/api/video/deletebyID/{videoID}`

DB에 저장되어 있는 videoID에 대한 영상 세부정보 삭제 및 버킷에 저장되어 있는 해당 영상 삭제

삭제에 성공했을 경우: "deleted" 리턴

삭제에 실패했을 경우: "cannot delete file from bucket." 리턴

#

* **uploadFileName별 영상 삭제**

`[DELETE]/api/video/delete/fileName/{uploadFileName}`

DB에 저장되어 있는 uploadFileName에 대한 영상 세부정보 삭제 및 버킷에 저장되어 있는 해당 영상 삭제

삭제에 성공했을 경우: "deleted" 리턴

삭제에 실패했을 경우: "cannot delete file from bucket." 리턴

# VIDEOLIST(재생목록)

* **모든 재생목록 표시(_DB에 저장되어 있는 정보[제목, 설명 등]만 표시 및 사용자 좋아요/싫어요 여부 표시_)**

`[GET]/api/video/list/{username}`

```json
[
    {
        "listID": 1,
        "videoID": 0,
        "listName": "test",
        "listDesc": "test",
        "username": "test123",
        "isPublic": 0,
        "thumbnail": "test1231596522745278",
        "like": 1,
        "dislike": 0,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "uploadFileName": null
    },
...
,
    {
        "listID": 11,
        "videoID": 0,
        "listName": "Gogh",
        "listDesc": "wowwowwow",
        "username": "hye",
        "isPublic": 1,
        "thumbnail": "hye1596775438014",
        "like": 0,
        "dislike": -1,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "uploadFileName": null
    }
]
```

**"videoID", "uploadFileName"은 null이라 간주. username은 재생목록 최초 생성자의 username. url은 각 재생목록 썸네일 이미지 url**

_**"like", "dislike": 사용자({username})이 해당 영상({videoID})에 대해 좋아요 / 싫어요 표시를 하였는지 여부**_

> 좋아요 했을 경우 like:1 / dislike:0, 싫어요 했을 경우 like:0 / dislike:-1, 모두 하지 않았을 경우 0
 

#

* **DB에 저장되어 있는 재생목록 정보**

`[GET]/api/videolist/desc/thumbnail/{listID}/{username}`

ex. `/api/videolist/desc/thumbnail/11/hj`

```json
[
    {
        "listID": 11,
        "videoID": 0,
        "listName": "Gogh",
        "listDesc": "wowwowwow",
        "username": "hye",
        "isPublic": 1,
        "thumbnail": "hye1596775438014",
        "like": 0,
        "dislike": -1,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "uploadFileName": null
    }
]
```

**"videoID", "uploadFileName"은 null이라 간주. username은 재생목록 최초 생성자의 username. url은 각 재생목록 썸네일 이미지 url**

DB에 저장되어 있는 재생목록 내 영상의 모든 정보(제목, 생성자 등) 리턴

_**"like", "dislike": 사용자({username})이 해당 영상({videoID})에 대해 좋아요 / 싫어요 표시를 하였는지 여부**_

> 좋아요 했을 경우 like:1 / dislike:0, 싫어요 했을 경우 like:0 / dislike:-1, 모두 하지 않았을 경우 0


#

* **username별 재생목록 불러오기(해당 사용자가 생성한 재생목록)**

`[GET]/api/video/list/by/username/{username}`

```json
[
    {
        "listID": 1,
        "videoID": 0,
        "listName": "test",
        "listDesc": "test",
        "username": "test123",
        "isPublic": 0,
        "thumbnail": "test1231596522745278",
        "like": 3,
        "dislike": 0,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "uploadFileName": null
    },
```

**재생목록 자체의 정보만 불러오므로 "videoID", "uploadFileName"은 null로 간주**

**"like", "dislike"는 해당 재생목록 자체의 전체 좋아요/싫어요 수, "url"은 재생목록 썸네일 이미지 url**

#


* **각 재생목록에 저장되어 있는 "모든" 동영상 접근 URL 목록 및 영상(이름, 설명, 생성날짜 등)**

`[GET]/api/video/list/desc/URL/{listID}/{username}`

listID는 재생목록 ID -> 각 재생목록에 대한 동영상들의 URL을 List 형태로 한 번에 리턴

ex. `/api/video/list/desc/URL/1/hj`

재생목록ID 1에 대한 모든 영상의 url, 1번 재생목록에 존재하는 영상에 대한 정보 리턴

```json
[ [
    {
        "videoID": 78,
        "videoTitle": "안녕하세요",
        "videoDesc": "안녕하세요안",
        "videoDate": "2020-08-06T04:55:08.000+0000",
        "username": "test123",
        "uploadFileName": "test1231596520310958",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com/...",
        "listID": 1,
        "like": 1,
        "dislike": 0,
        "recommended": 0,
        "disrecommended": 0,
        "recCount": 7,
        "disrecCount": -1
    },]
```

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_

#

* **재생목록 내 동영상 중 좋아요+싫어요 수가 5 "이상"인 동영상 정보 및 URL**

`[GET]/api/video/list/desc/URL/GTEQ/5/{listID}/{username}`

각 재생목록에 대한 동영상들의 URL 및 영상 정보(이름, 생성날짜, 생성자 등)를 List 형태로 한 번에 리턴

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_

#

* **재생목록 내 동영상 중 좋아요+싫어요 수가 "0 이상 5 미만"인 동영상 정보 및 URL**

`[GET]/api/video/list/desc/URL/GTEQ/0/LT/5/{listID}/{username}`

각 재생목록에 대한 동영상들의 URL 및 영상 정보(이름, 생성날짜, 생성자 등)를 List 형태로 한 번에 리턴

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_

#

* **재생목록 만들기(2가지 API 사용)**

`[POST]/api/video/list/newList`

```json
{
    "listID": 1,
    "videoID": 2,
    "username": "hj"
}
```

```json
{
    "listID": 1,
    "videoID": 3,
    "username": "hj"
}
```

와 같이 각 videoID에 대해 같은 listID를 가진 열을 DB에 insert

videoList 테이블(listID, videoID, username)에 재생목록 생성(_listID-videoID가 videoList 테이블의 PRIMARY KEY_) -> **재생목록 ID 테이블과 재생목록 정보(이름, 설명) 테이블이 분리되어 있음**

`[POST]/api/video/list/newList/info`

listInfo 테이블(listID, listName, listDesc, isPublic)에 각 재생목록에 대한 정보 입력(listID가 PRIMARY KEY & AUTO_INCREMENT)

```json
{
   "listName": "test",
   "listDesc": "this is a test",
   "isPublic": 1,
   "thumbnail":"hj39392910",
   "username":"hj"
}
```

와 같이 각 listID에 대한 정보 한 번만 POST

#

* **재생목록 썸네일 업로드**

`[POST]api/videolist/add/thumbnail`

```json
{
  "bucketName": "soktube.appspot.com",
  "uploadFileName": "vTest1.jpg",
  "username": "hj"
}
```

#

* **Google Cloud Storage에 저장되어 있는 썸네일 링크 생성**

`[POST]/api/bucket/url`

```json
{
  "bucketName": "soktube.appspot.com",
  "uploadFileName": " hj1595568648138vTest2.mp4"
}
```

과 같이 버킷 이름, 가져올 파일명(버킷에 저장되어 있는 파일 이름)을 POST요청

**가져올 파일명(uplaodFileName)은 `[POST]api/videolist/add/thumbnail`에서 리턴된 String 배열 중 첫번째 값**

결과: https://storage.googleapis.com/soktube.appspot.com/~과 같은 url 생성 -> 해당 url로 업로드되어 있는 객체(썸네일) 접근 가능


파일 정보 POST 후 버킷에 업로드된 파일 이름과 업로드 URL 리턴 -> 파일 업로드 방법은 영상 업로드 방법과 같음(PUT~)


#

* **재생목록 내용(이름, 제목 등) 수정**

`[PUT]/api/video/list/update/{listID}`

재생목록 최초 생성자만 수정 가능

**postman/arc에서 PUT 호출 시 수정할 데이터의 content type: application/x-www-form-urlencoded**

ex. /api/video/list/update/6

```json
listName:수정수정
listDesc:수정수정
thumbnail:test1231596522745278
isPublic:0
```

**listName, listDesc, thumbnail, isPublic값은 PUT 요청 시 모두 보내야함**

[
    {
        "listID": 6,
        "videoID": 0,
        "listName": "수정수정",
        "listDesc": "수정수정",
        "username": "hj",
        "isPublic": 0,
        "thumbnail": "test1231596522745278",
        "like": 0,
        "dislike": 0,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "uploadFileName": null
    }
]

수정된 결과 리턴. "url"은 수정된 썸네일 파일의 이미지 url

#


* **재생목록 삭제(재생목록 전체 삭제)**

`[DELETE]/api/video/list/delete/{listID}`

삭제 완료 시 String 타입의 "deleted" 리턴

#

* **재생목록 내 동영상 삭제(재생목록 생성자만 가능)**

`[DELETE]/api/video/list/delete/video/{username}/{listID}/{videoID}`

재생목록 생성자의 username 확인 후 재생목록 내 동영상(`videoID`) 삭제. 실제 영상은 삭제되지 않고 해당 재생목록에서만 영상이 제외됨.

삭제 후 현재 남아있는 재생목록 내 영상 정보를 `[GET]/api/video/list/desc/URL/{listID}/{username}` 의 결과와 같이 리턴

#







# SEARCH(검색)

* **videoTitle별 검색(모든 영상의 정보가 있는 VIDEO테이블에서 검색. 재생목록에 추가되어 있지 않은 영상들도 검색 가능)**

`[GET]/api/video/search/title/{videoTitle}/listID/{listID}/user/{username}`

모든 영상 제목 중 사용자가 입력한 검색값을 가지고 있는 영상 정보 및 추천/비추천 정보(재생목록에 이미 추가되어 있는 영상일 경우에만) 모두 리턴


### "inVideoList": 해당 영상({videoID})이 현재 재생목록({listID}) 안에 이미 존재한다면 1, 존재하지 않는다면 0

#

ex. 재생목록에 이미 추가되어 있는 영상을 검색할 경우: `/api/video/search/title/물/listID/1/user/hj`

```json
[
    {
        "videoID": 86,
        "videoTitle": "물",
        "videoDesc": "물물",
        "videoDate": "2020-08-06T04:16:28.000+0000",
        "username": "test123",
        "uploadFileName": "test1231596687379064",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com/...",
        "listID": 1,
        "like": 2,
        "dislike": 1,
        "recommended": 1,
        "disrecommended": 0,
        "recCount": 2,
        "disrecCount": -3,
        "inVideoList": 1
    }
]
```

"username": 영상 업로더, "videoPath": 영상 url

_**"listID": "inVideoList"가 1이므로 현재 검색하고 있는 화면에서의 listID = 검색된 영상이 이미 추가되어 있는 재생목록의 listID**_

_**"like", "dislike": 해당 영상의 전체 like, dislike 개수**_

_**"recommended", "disrecommended": 검색한 현재 사용자({username})가 재생목록({listID=1}) 내에 있는 해당 영상({videoID=86})을 이미 추천했는지 비추천했는지 여부. 추천했다면 "recommended":1, "disrecommended":0 / 비추천했다면 "recommended":0, "disrecommended":-1 / 추천 or 비추천 하지 않았다면 모두 0**_

_**"recCount", "disrecCount": 해당 영상의 전체 추천, 비추천 개수**_

_**"inVideoList**: 이미 재생목록에 추가되어 있는 영상을 검색하였으므로 1 리턴_

#

ex. 현재 재생목록({listID})에 추가되어 있지 않지만 웹페이지에 업로드되어 있는 영상을 검색할 경우: `/api/video/search/title/eiffel/listID/1/user/hj`

```json
[
    {
        "videoID": 79,
        "videoTitle": "Eiffel Tower in Paris",
        "videoDesc": "love paris",
        "videoDate": "2020-08-04T05:52:29.000+0000",
        "username": "hye",
        "uploadFileName": "hye1596520328116",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com/...",
        "listID": 0,
        "like": 1,
        "dislike": 0,
        "recommended": 0,
        "disrecommended": 0,
        "recCount": 0,
        "disrecCount": 0,
        "inVideoList": 0
    }
]
```

"username": 영상 업로더, "videoPath": 영상 url

_**"listID": 현재 화면의 재생목록({listID})에 추가되어 있지 않은 영상이므로 0 리턴**_

_**"like", "dislike": 해당 영상의 전체 like, dislike 개수**_

_**"recommended", "disrecommended", "recCount", "disrecCount": 현재 재생목록에 추가되어 있지 않은 영상이므로 모두 0 리턴**_

_**"inVideoList: 현재 재생목록에 추가되어 있지 않은 영상이므로 0 리턴**_


> "inVideoList" 값이 0: 해당 영상을 재생목록에 새로 "추가" 하여야 하므로 `[POST]/api/video/list/newList` API 사용

> "inVideoList" 값이 1: 이미 재생목록에 존재하는 영상이므로 재생목록에 새롭게 추가 불가능. 따라서 해당 영상을 재생목록에서 새롭게 "추천" 하여야 하므로 `[POST]/api/video/list/like/{listID}/{videoID}/{username}` API 사용


#

* **재생목록 제목 검색**

`[GET]/api/video/list/search/name/{listName}`

모든 재생목록 이름(제목) 중 사용자가 입력한 검색값을 가지고 있는 재생목록 리턴(재생목록 정보 & 썸네일 url만 리턴)

**한글로 검색할 경우 검색값이 한 글자 이상이어야 함**

ex. `/api/video/list/search/name/test`

-> 재생목록 제목 중 "test"가 들어가는 재생목록 모두 리턴

```json
[
    {
        "listID": 1,
        "videoID": 0,
        "listName": "test",
        "listDesc": "test",
        "username": "test123",
        "isPublic": 0,
        "thumbnail": "test1231596522745278",
        "like": 3,
        "dislike": 0,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "uploadFileName": null
    },...
]
```

**"videoID", "uploadFileName"은 null로 간주. url은 재생목록 썸네일 이미지 url.**

**"like", "dislike"는 해당 재생목록(listID)에 대한 좋아요/싫어요 수**

#

* **재생목록 내 영상에 대한 제목 검색**

`[GET]/api/video/list/listID/{listID}/user/{username}/search/title/{videoTitle}`

각 재생목록 내에 있는 영상을 제목으로 검색 후 영상 정보 및 url 리턴

ex. /api/video/list/listID/1/user/hj/search/title/안녕

```json
[
    {
        "videoID": 78,
        "videoTitle": "안녕하세요",
        "videoDesc": "안녕하세요안",
        "videoDate": "2020-08-06T04:55:08.000+0000",
        "username": "test123",
        "uploadFileName": "test1231596520310958",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com/...",
        "listID": 1,
        "like": 1,
        "dislike": 0,
        "recommended": 0,
        "disrecommended": 0,
        "recCount": 7,
        "disrecCount": -1
    },...
]
```

_재생목록 ID가 1인 재생목록 내에 있는 영상 중 제목에 "안녕"이 포함되는 동영상들의 정보 및 url 리턴._

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_

# 좋아요/싫어요

* **재생목록 내 영상에 대한 추천/비추천 기능**

**<추천>**

`[POST]/api/video/list/like/{listID}/{videoID}/{username}`

선택한 영상에 대한 현재 추천수와 비추천수를 배열로 리턴

username이 재생목록 생성자의 username과 같을 경우, 추천수 5 이상으로 set

ex. /api/video/list/like/1/75/hj

만약 좋아요 수가 3이고 싫어요 수가 -1이면, 

```json
[
    3,
    -1
]
```

리턴

#

**<추천 취소>**

`[DELETE]/api/video/list/revert/like/{listID}/{videoID}/{username}`

선택한 영상에 대한 현재 추천수와 비추천수를 배열로 리턴

#

**<비추천>**

`[POST]/api/video/list/dislike/{listID}/{videoID}/{username}`

선택한 영상에 대한 현재 추천수와 비추천수를 배열로 리턴

만약 추천수가 4이고 비추천수가 -5이면, 

```json
[
    4,
    -5
]
``` 

리턴

#

**<비추천 취소>**

`[DELETE]/api/video/list/revert/dislike/{listID}/{videoID}/{username}`

선택한 영상에 대한 현재 추천 수와 비추천 수를 배열로 리턴

#

* **동영상 자체에 대한 좋아요/싫어요 기능**

**<좋아요>**

`[POST]/api/like/video/{videoID}/{username}`

각 사용자별 동영상 좋아요 기능

해당 동영상을 이미 dislike한 이력이 있을 경우, dislike를 취소하고 like하도록 함

해당 동영상의 총 좋아요, 싫어요 수 리턴

ex.`/api/like/video/78/noprofile`

```
[
    3,
    0
]
```

**<좋아요 취소>**

`[DELETE]/api/like/video/revert/{videoID}/{username}`

각 사용자별 동영상 좋아요 취소

올바르게 취소된다면 해당 동영상의 총 좋아요, 싫어요 수 리턴

**<싫어요>**

`[POST]/api/dislike/video/{videoID}/{username}`

각 사용자별 동영상 싫어요 기능

해당 동영상을 이미 like한 이력이 있을 경우, like를 취소하고 dislike 하도록 함

해당 동영상의 총 좋아요, 싫어요 수 리턴

**<싫어요 취소>**

`[DELETE]/api/dislike/video/revert/{videoID}/{username}`

각 사용자별 동영상 싫어요 취소

올바르게 취소된다면 해당 동영상의 총 좋아요, 싫어요 수 리턴

#

* **각 재생목록에 대한 좋아요/싫어요 기능**

**<좋아요>**

`[POST]/api/video/list/likeList/{listID}/{username}`

해당 재생목록을 이미 dislike한 이력이 있을 경우, dislike를 취소하고 like하도록 함

해당 재생목록의 총 좋아요, 싫어요 수 리턴

* **<좋아요 취소>**

`[DELETE]/api/video/list/revert/like/{listID}/{username}`

올바르게 취소되면 해당 재생목록의 총 좋아요, 싫어요 수 리턴

* **<싫어요>**

`[POST]/api/video/list/dislikeList/{listID}/{username}`

해당 재생목록을 이미 like한 이력이 있을 경우, like를 취소하고 dislike하도록 함

해당 재생목록의 총 좋아요, 싫어요 수 리턴

* **<싫어요 취소>**

`[DELETE]/api/video/list/revert/dislike/{listID}/{username}`

올바르게 취소되면 해당 재생목록의 총 좋아요, 싫어요 수 리턴

#

* **영상에 대한 좋아요, 싫어요 값(개수) 가져오기**

`[GET]/api/like/dislike/count/videoID/{videoID}`

해당 videoID에 대한 좋아요, 싫어요 개수를 배열로 리턴

ex. `/api/like/dislike/count/videoID/78`

-> videoID 78번 영상을 username이 "hj, hye, test123"인 사용자 3명이 좋아요 표시, 다른 사용자 2명이 싫어요 표시한 경우 -> 
`[
    3,
    2
]` 리턴(리턴 배열 count[2]에서 count[0]은 like 개수, count[1]은 dislike 개수)

#

* **재생목록에 대한 좋아요, 싫어요 값(개수) 가져오기**

`[GET]/api/like/dislike/count/listID/{listID}`

해당 listID에 대한 좋아요, 싫어요 개수를 배열로 리턴

리턴 배열(int[2])에서 index 0은 like 개수, index 1은 dislike 개수

#

* **username이 좋아요한 영상 목록**

`[GET]/api/liked/video/byUsername/{username}`

{username}이 좋아요한 영상의 정보 리턴

ex. `/api/liked/video/byUsername/hj`

```json
[
    {
        "videoID": 78,
        "videoTitle": "rrrrrtest",
        "videoDesc": "this is a test",
        "videoDate": "2020-08-06T07:05:39.000+0000",
        "username": "test123",
        "uploadFileName": "test1231596687350921",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.co...",
        "listID": 0,
        "like": 3,
        "dislike": 0,
        "recommended": 0,
        "disrecommended": 0,
        "recCount": 0,
        "disrecCount": 0,
        "inVideoList": 0
    },
    {
        "videoID": 79,
        "videoTitle": "Eiffel Tower in Paris",
        "videoDesc": "love paris",
        "videoDate": "2020-08-04T05:52:29.000+0000",
        "username": "hye",
        "uploadFileName": "hye1596520328116",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com/...",
        "listID": 0,
        "like": 1,
        "dislike": 0,
        "recommended": 0,
        "disrecommended": 0,
        "recCount": 0,
        "disrecCount": 0,
        "inVideoList": 0
    },...
]
```

_**"listID", "recommended", "disrecommended", "recCount", "disrecCount", "inVideoList"는 null로 간주**_

> "like", "dislike"는 해당 영상의 총 좋아요/싫어요 개수

> "videoPath"는 해당 영상의 링크

> "username"은 영상 업로더의 username

#

* **username이 싫어요한 영상 목록**

`[GET]/api/disliked/video/byUsername/{username}`

{username}이 싫어요한 영상의 정보 리턴

_**"listID", "recommended", "disrecommended", "recCount", "disrecCount", "inVideoList"는 null로 간주**_

> "like", "dislike"는 해당 영상의 총 좋아요/싫어요 개수

> "videoPath"는 해당 영상의 링크

> "username"은 영상 업로더의 username

#


* username이 좋아요한 재생목록 목록

`[GET]/api/liked/list/byUser/{username}`

{username}이 좋아요를 누른 재생목록의 정보 리턴

ex. `/api/liked/list/byUser/test123`

```json
[
    {
        "listID": 1,
        "videoID": 0,
        "listName": "test",
        "listDesc": "test",
        "username": "test123",
        "isPublic": 0,
        "thumbnail": "test1231596522745278",
        "like": 3,
        "dislike": 0,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "uploadFileName": null
    },
    {
        "listID": 3,
        "videoID": 0,
        "listName": "test",
        "listDesc": "test",
        "username": "hj",
        "isPublic": 0,
        "thumbnail": "test1231596522970645",
        "like": 2,
        "dislike": 2,
        "url": "https://storage.googleapis.com/soktube.appspot.com...",
        "uploadFileName": null
    }
]
```

_**"videoID", "uploadFileName"은 null로 간주**_

> "like", "dislike"는 해당 재생목록의 총 좋아요/싫어요 개수

> "url"는 해당 재생목록 썸네일 이미지 링크

> "username"은 해당 재생목록 최초 생성자

#


* **username이 싫어요한 재생목록 목록**

`[GET]/api/disliked/list/byUser/{username}`

_**"videoID", "uploadFileName"은 null로 간주**_

> "like", "dislike"는 해당 재생목록의 총 좋아요/싫어요 개수

> "url"는 해당 재생목록 썸네일 이미지 링크

> "username"은 해당 재생목록 최초 생성자



* **username이 추천한 재생목록 내 영상 목록(해당 재생목록 정보 포함)**

`[GET]/api/video/list/recommended/byUser/{username}`

{username}이 "추천"한 재생목록 내 영상 목록

ex. `/api/video/list/recommended/byUser/test123`

username test123이 추천한 영상 목록(각 재생목록에 대한 정보 포함)

```json
[
    {
        "listID": 1,
        "listName": "test",
        "listDesc": "test",
        "listUsername": "test123",
        "isPublic": 0,
        "thumbnail": "test1231596522745278",
        "listLike": 3,
        "listDislike": 0,
        "url": "https://storage.googleapis.com/soktube.appspot.com/...",
        "videoID": 78,
        "videoTitle": "rrrrrtest",
        "videoDesc": "this is a test",
        "videoDate": "2020-08-06T07:05:39.000+0000",
        "videoUsername": "test123",
        "uploadFileName": "test1231596687350921",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com/...",
        "videoLike": 3,
        "videoDislike": 0,
        "recCount": 10,
        "disrecCount": 0
    },...
]
```

### 리턴값 중 "listID" ~ "url"은 재생목록에 대한 정보

_**"listUsername": 해당 재생목록 최초 생성자의 username**_

_**"listLike", "listDislike": 해당 재생목록의 전체 좋아요/싫어요 수, "url": 해당 재생목록 썸네일 이미지**_

### 리턴값 중 "videoID" ~ "disrecCount"는 영상에 대한 정보

_**"videoUsername": 해당 영상 업로더의 username**_

_**"videoLike", "videoDislike": 해당 영상의 전체 좋아요/싫어요 수(**_**추천/비추천과 다름**_**)**_

_**"videoPath": 해당 영상의 링크**_

_**"recCount", "disrecCount": 해당 재생목록(listID) 안에 있는 영상(videoID)의 총 추천/비추천 수. recCount는 양수, disrecCount는 음수로 표현되어 있음.**_


# COMMENTS

### 영상 자체에 대한 댓글

* **영상 댓글 입력**

`[POST]/api/video/comment`

```json
videoID:86
username:hye
userComment:testComment
```

POST 전송 시 `content type: application/x-www-form-urlencoded`

입력한 댓글 내용 리턴(commentID는 auto_increment이므로 POST 요청에서 보낼 필요 없음)


```json
{
    "commentID": 4,
    "videoID": 86,
    "userComment": "testComment",
    "username": "hye",
    "commentDate": null
}
```

commentDate는 DB에는 제대로 저장되어 있음.(조회 시 올바른 시간 값 조회)

#

* **영상 댓글 수정**

`[PUT]/api/video/comment/update/{commentID}/{videoID}/{username}`

댓글 내용("userComment")만 수정 가능. 댓글 수정 날짜는 백엔드에서 삽입.

ex. `/api/video/comment/update/3/86/hj`

```json
userComment:댓글수정했음2
```

PUT 전송 시 `content type: application/x-www-form-urlencoded`

수정된 댓글 내용 리턴

```json
{
    "commentID": 3,
    "videoID": 86,
    "userComment": "댓글수정했음2",
    "username": "hj",
    "commentDate": "2020-08-07T04:27:06.000+0000"
}
```

#

* **영상 댓글 삭제**

`[DELETE]/api/video/comment/delete/{commentID}/{videoID}/{username}`

삭제가 완료되면 String 타입의 "deleted" 리턴

#

* **영상별(videoID별) 댓글 조회**

`[GET]/api/video/comment/videoID/{videoID}`

각 videoID별 댓글을 commentID순으로 조회(**사용자가 댓글 수정 시 작성 시간이 수정되므로 시간순은 아닐 수도 있음**)

ex. `/api/video/comment/videoID/86`

videoID가 86인 영상에 있는 댓글을 모두 조회(사용자 프로필 사진 url 포함)

```json
[
    {
        "commentID": 3,
        "videoID": 86,
        "userComment": "댓글댓글댓글대댓글 ",
        "username": "hj",
        "commentDate": "2020-08-07T04:27:06.000+0000",
        "profileUrl": "https://storage.googleapis.com/soktube.appspot.com/.."
    },
    {
        "commentID": 4,
        "videoID": 86,
        "userComment": "testComment",
        "username": "hye",
        "commentDate": "2020-08-07T04:47:19.000+0000",
        "profileUrl": "https://storage.googleapis.com/soktube.appspot.com/.."
    }
]
```

"profileUrl": 사용자의 프로필 사진 이미지 url

#

### 재생목록에 대한 댓글

* **재생목록 댓글 입력**

`[POST]/api/list/comment`

```json
listID:2
username:hj
userComment:재생목록 댓글 댓글 댓글
```

POST 전송 시 `content type: application/x-www-form-urlencoded`

입력한 댓글 내용 리턴(commentID는 auto_increment이므로 POST 요청에서 보낼 필요 없음)

```json
{
    "commentID": 6,
    "listID": 2,
    "userComment": "재생목록 댓글 댓글 댓글",
    "username": "hj",
    "commentDate": null
}
```

commentDate는 DB에는 제대로 저장되어 있음.(조회 시 올바른 시간 값 조회)

#

* **재생목록 댓글 수정**

`[PUT]/api/list/comment/update/{commentID}/{listID}/{username}`

댓글 내용("userComment")만 수정 가능. 댓글 수정 날짜는 백엔드에서 삽입.

ex. `/api/list/comment/update/6/2/hj`

```json
userComment:수정수정수정수정
```

PUT 전송 시 `content type: application/x-www-form-urlencoded`

수정된 댓글 내용 리턴(commentID는 auto_increment이므로 POST 요청에서 보낼 필요 없음)

```json
{
    "commentID": 3,
    "videoID": 86,
    "userComment": "댓글수정했음2",
    "username": "hj",
    "commentDate": "2020-08-07T04:27:06.000+0000"
}
```
#

* **재생목록 댓글 삭제**

`[DELETE]/api/list/comment/delete/{commentID}/{listID}/{username}`

삭제가 완료되면 String 타입의 "deleted" 리턴

#

* **각 재생목록에 대한 댓글 조회**

`[GET]/api/list/comment/listID/{listID}`

각 videoID별 댓글을 commentID순으로 조회(**사용자가 댓글 수정 시 작성 시간이 수정되므로 시간순은 아닐 수도 있음**)

ex. `/api/list/comment/listID/2`

listID가 2인 재생목록에 있는 댓글을 모두 조회(사용자의 프로필 사진 url 포함)

```json
[
    {
        "commentID": 3,
        "listID": 2,
        "userComment": "댓글댓글",
        "username": "hj",
        "commentDate": "2020-08-07T06:49:15.000+0000",
        "profileUrl": "https://storage.googleapis.com/soktube.appspot.com/.."
    },
    {
        "commentID": 4,
        "listID": 2,
        "userComment": "재생목록 댓글 댓글 댓글",
        "username": "hj",
        "commentDate": "2020-08-07T06:50:58.000+0000",
        "profileUrl": "https://storage.googleapis.com/soktube.appspot.com/..."
    },
```

"profileUrl": 사용자의 프로필 사진 이미지 url










