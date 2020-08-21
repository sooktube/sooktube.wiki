# 08.20 추가된 기능 API 목록

# 영상 추천

* **동영상이 어떤 재생목록에 추가되어 있을 경우**

`[GET]/api/video/inlist/{videoID}`

동영상이 재생목록에 추가되어 있는 영상임과 동시에 추천+비추천 수가 5 이상인 영상이라면 해당 재생목록의 다른 영상(추천+비추천 수가 5 이상인 영상) 리턴, 어떠한 재생목록에도 추가되어 있지 않은 영상이거나 재생목록에 추가되어 있지만 충분한 추천수를 받지 못해 가영상 상태로 남아 있는 영상이라면 null 리턴

```json
[
    {
        "videoID": 88,
        "videoTitle": "Cute Puppy",
        "videoDesc": "Bichon Frise.. i love dog..",
        "videoDate": "2020-08-07T22:38:19.000+0000",
        "username": "hye",
        "uploadFileName": "hye1596839378134",
        "videoPath": "https://storage.googleapis.com/soktube.appspot.com...",
        "listID": 14,
        "listName": "Harry Potter",
        "listDesc": "love harry potter .. wanna go to hogwarts"
    },
    {
        "videoID": 89,
        "videoTitle": "Brown Poodle",
        "videoDesc": "give me some food..",
        "videoDate": "2020-08-07T22:40:08.000+0000",
        "username": "hye",
        "uploadFileName": "hye1596839933439",
        "videoPath": "https://storage.googleapis.com/soktube.appspot....",
        "listID": 14,
        "listName": "Harry Potter",
        "listDesc": "love harry potter .. wanna go to hogwarts"
    }
]
```

> **`{videoID}` 79인 영상이 여러 개의 재생목록에 들어가 있을 경우를 대비해(위의 경우, `{videoID}`가 79인 영상은 `{listID}`가 1, 3인 재생목록에 중복으로 들어가 있음) `"listID"`와 `"listName"`으로 재생목록 구분 필요**

`"videoPath"`: 해당 영상의 url

#

* **해당 영상의 업로더가 올린 다른 영상 추천**

`[GET]/api/video/recommend/byUploader/{videoID}`

```json
[
    {
        "videoID": 87,
        "videoTitle": "Park in Paris",
        "videoDesc": "talking people..",
        "videoDate": "2020-08-07T22:18:13.000+0000",
        "username": "hye",
        "uploadFileName": "hye1596838521301",
        "videoPath": "https://storage.googleapis.com/..."
    },
    {
        "videoID": 88,
        "videoTitle": "Cute Puppy",
        "videoDesc": "Bichon Frise.. i love dog..",
        "videoDate": "2020-08-07T22:38:19.000+0000",
        "username": "hye",
        "uploadFileName": "hye1596839378134",
        "videoPath": "https://storage.googleapis.com/..."
    },
...
]
```

`"username"`: 사용자가 현재 시청하고 있는 영상의 업로더(`{videoID}`의 업로더)

`"videoPath"`: 해당 영상의 url