# 변경사항

* 인피니티 스크롤 & 페이지네이션을 위해 List형태로 리턴되는 모든 API 변경됨(limit, offset 설정 가능하도록 변경)

* List로 리턴되는 API(영상, 재생목록 정보 등) 목록을 최신순 혹은 추천순(좋아요순)으로 조회할 수 있도록 변경됨

# 확인사항

아래 모든 API에 대해,

**`{orderBy}`: `newest`(최신순), `like`(좋아요순) 둘 중 하나 선택.**

**`?limit={limit}&offset={offset}`: limit, offset 지정. 생략 가능. 생략할 경우 전체 데이터를 리턴함.(`offset`은 `0`부터 시작)**

> **`limit`: API 리턴값으로 받을 레코드 수**

> **`offset`: 레코드 인덱스(n번째)**


# 변경된 API 목록

## **username별 영상 URL 및 영상 정보 불러오기**

`[GET]/api/video/desc/url/user/{username}/{orderBy}?limit={limit}&offset={offset}`

**"listID", "recommended", "disrecommended", "recCount", "disrecCount", "inVideoList"는 null로 간주**

**"like", "dislike": 해당 영상의 총 좋아요/싫어요 수**


#

ex.`/api/video/desc/url/user/hj/newest` : username이 hj인 사용자가 올린 영상을 최신순으로 **"모두"** 조회

ex.`/api/video/desc/url/user/hj/like?limit=2&offset=0` : username이 hj인 사용자가 올린 영상을 최신순으로 처음(`offset=0`)부터 2행(2개) 조회

ex.`/api/video/desc/url/user/hj/like` : username이 hj인 사용자가 올린 영상을 좋아요순으로 **"모두"** 조회

ex.`/api/video/desc/url/user/hj/like?limit=2&offset=0` : username이 hj인 사용자가 올린 영상을 좋아요순으로 처음(`offset=0`)부터 2행(2개) 조회

#


## **모든 재생목록 표시(_DB에 저장되어 있는 정보[제목, 설명 등]만 표시 및 사용자 좋아요/싫어요 여부 표시_)**

`[GET]/api/video/list/{username}/{orderBy}?limit={limit}&offset={offset}`

**"videoID", "uploadFileName"은 null이라 간주. username은 재생목록 최초 생성자의 username. url은 각 재생목록 썸네일 이미지 url**

_**"like", "dislike": 사용자({username})이 해당 영상({videoID})에 대해 좋아요 / 싫어요 표시를 하였는지 여부**_

> 좋아요 했을 경우 like:1 / dislike:0, 싫어요 했을 경우 like:0 / dislike:-1, 모두 하지 않았을 경우 0

#

ex.`/api/video/list/hj/newest` : username이 hj인 사용자의 재생목록 좋아요/싫어요 여부 및 재생목록 정보를 최신순으로 **"모두"** 조회

ex.`/api/video/list/hj/like?limit=2&offset=0` : username이 hj인 사용자의 재생목록 좋아요/싫어요 여부 및 재생목록 정보를 최신순으로 처음(`offset=0`)부터 2행(2개) 조회

ex.`/api/video/list/hj/like` : username이 hj인 사용자의 재생목록 좋아요/싫어요 여부 및 재생목록 정보를 재생목록 좋아요 순으로 **"모두"** 조회

ex.`/api/video/list/hj/like?limit=2&offset=0` : username이 hj인 사용자의 재생목록 좋아요/싫어요 여부 및 재생목록 정보를 재생목록 좋아요 순으로 처음(`offset=0`)부터 2행(2개) 조회

#

## **username별 재생목록 불러오기(해당 사용자가 생성한 재생목록)**

`[GET]/api/video/list/by/username/{username}/{orderBy}?limit={limit}&offset={offset}`

#

**재생목록 자체의 정보만 불러오므로 "videoID", "uploadFileName"은 null로 간주**

**"like", "dislike"는 해당 재생목록 자체의 전체 좋아요/싫어요 수, "url"은 재생목록 썸네일 이미지 url**


#


## **각 재생목록에 저장되어 있는 "모든" 동영상 접근 URL 목록 및 영상(이름, 설명, 생성날짜 등)**

`[GET]/api/video/list/desc/URL/{listID}/{username}/{orderBy}?limit={limit}&offset={offset}`

listID는 재생목록 ID -> 각 재생목록에 대한 동영상들의 URL을 List 형태로 한 번에 리턴

#

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_

#


## **재생목록 내 동영상 중 좋아요+싫어요 수가 5 "이상"인 동영상 정보 및 URL**

`[GET]/api/video/list/desc/URL/GTEQ/5/{listID}/{username}/{orderBy}?limit={limit}&offset={offset}`

각 재생목록에 대한 동영상들의 URL 및 영상 정보(이름, 생성날짜, 생성자 등)를 List 형태로 한 번에 리턴

#

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_

#


## **재생목록 내 동영상 중 좋아요+싫어요 수가 "0 이상 5 미만"인 동영상 정보 및 URL**

`[GET]/api/video/list/desc/URL/GTEQ/0/LT/5/{listID}/{username}/{orderBy}?limit={limit}&offset={offset}`

각 재생목록에 대한 동영상들의 URL 및 영상 정보(이름, 생성날짜, 생성자 등)를 List 형태로 한 번에 리턴

#

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_

#



## **videoTitle별 검색(모든 영상의 정보가 있는 VIDEO테이블에서 검색. 재생목록에 추가되어 있지 않은 영상들도 검색 가능)**

`[GET]/api/video/search/title/{videoTitle}/listID/{listID}/user/{username}/{orderBy}?limit={limit}&offset={offset}`


### "inVideoList": 해당 영상({videoID})이 현재 재생목록({listID}) 안에 이미 존재한다면 1, 존재하지 않는다면 0

#

ex. 재생목록에 이미 추가되어 있는 영상을 검색할 경우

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

ex. 현재 재생목록({listID})에 추가되어 있지 않지만 웹페이지에 업로드되어 있는 영상을 검색할 경우: 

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


## **재생목록 제목 검색**

`[GET]/api/video/list/search/name/{listName}/{orderBy}?limit={limit}&offset={offset}`

모든 재생목록 이름(제목) 중 사용자가 입력한 검색값을 가지고 있는 재생목록 리턴(재생목록 정보 & 썸네일 url만 리턴)

#

**한글로 검색할 경우 검색값이 한 글자 이상이어야 함**

**"videoID", "uploadFileName"은 null로 간주. url은 재생목록 썸네일 이미지 url.**

**"like", "dislike"는 해당 재생목록(listID)에 대한 좋아요/싫어요 수**

#




* **재생목록 내 영상에 대한 제목 검색**

`[GET]/api/video/list/listID/{listID}/user/{username}/search/title/{videoTitle}/{orderBy}?limit={limit}&offset={offset}`

각 재생목록 내에 있는 영상을 제목으로 검색 후 영상 정보 및 url 리턴

_**"like", "dislike"는 해당 사용자({username})이 영상 자체를 좋아요/싫어요 했는지 알려줌(좋아요 했을 경우 like:1, 싫어요 했을 경우 dislike:-1, 모두 하지 않았을 경우 0)**_

_**"recommended", "disrecommend" -> 사용자({username})이 재생목록 내에 있는 해당 영상(listID 1의 videoID 75)를 추천했는지 여부를 알려줌. 추천했을 경우 recommend: 1, 비추천했을 경우 disrecommend:-1, 모두 하지 않았을 경우 0**_

_**"recCount", "disrecCount" -> 재생목록 내 해당 영상의 추천/비추천 개수 리턴**_
