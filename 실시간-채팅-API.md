# 실시간 채팅

## 채팅 endpoint: `/webSocket`

* **사용자로부터 socket 메세지 받기**

`/chat`

* **클라이언트(채팅방)로 채팅 내용 리턴값 전송**

`/topic/videoID/{videoID}`

각 `{videoID}`에 따른 영상별 채팅방으로 채팅 내용 전송

* **채팅 내용 구성**

   >  username(String): 사용자 닉네임

   > videoChat(String): 채팅 내용

   > date: 채팅을 보낸 시각

