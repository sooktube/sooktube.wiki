# DB설계

* 사용 Database: AWS RDS(MySQL)


***

## TABLE

- **user**(사용자 테이블):
   * userID(**PK**): 사용자 이메일(아이디) `varchar(50)`
   * username: 사용자 닉네임(별명) `varchar(20) not null`
   * password: 비밀번호 `text not null` 
   

- **VIDEO**(영상 정보 테이블):
   * videoID(**PK**): 영상 아이디 `int auto_increment`
   * videoTitle: 영상 제목 `varchar(20) Not null`
   * videoDesc: 비디오에 대한 짧은 설명 `text not null`
   * videoDate: 비디오 생성 날짜(시스템 현재 날짜 자동 삽입) `date not null`
   * videoPath: 영상 저장 경로 `text not null`
   * username: 업로더(**FK**) `references user(username)`

- **videoLike**(영상 좋아요 테이블):
   * videoID: 비디오 아이디(**FK**) `references VIDEO(videoID)`(**PK**)
   * username: 좋아요를 누른 사용자이름(**FK**) `references user(username)`(**PK**)

- **videoDisike**(영상 싫어요 테이블):
   * videoID: 비디오 아이디(**FK**) `references VIDEO(videoID)`(**PK**)
   * username: 싫어요를 누른 사용자이름(**FK**) `references user(username)`(**PK**)

- **videoList**(재생목록 내 영상 정보 테이블):
   * listID(**PK**): 재생목록 아이디 `int auto_increment`
   * videoID: 비디오 아이디(**FK**) `references VIDEO(videoID)`
   * username: 재생목록 생성자 이름(**FK**) `references user(username)`
   * like: 재생목록 내 영상 좋아요
   * dislike: 재생목록 내 영상 싫어요

- **listInfo**(재생목록 정보 테이블)
   * listID(**PK**): 재생목록 아이디 `int auto_increment`
   * listName: 재생목록 이름 `varchar(50) not null`
   * listDesc: 재생목록 설명 `text`
   * isPublic: 다른 사람의 수정 여부 기능 결정. 0이면 수정 불가(최초 생성 후 수정 불가), 1이면 다른 사용자들이 수정 가능 `booblean default 0`
   * thumbnail: 썸네일 파일 이름
   * username: 재생목록 최초 생성자 username 
   * copied: 재생목록 복사 여부(해당 재생목록이 복사된 재생목록이면 1, 원본 재생목록이면 0)

- **listLike**(재생목록 좋아요 테이블):
   * listID: 재생목록 아이디(**FK**) `references videoList(listID)`(**PK**)
   * username: 좋아요를 누른 사용자 아이디(**FK**) `references user(userID)`(**PK**)

- **listDislike**(재생목록 싫어요 테이블):
   * listID: 재생목록 아이디(**FK**) `references videoList(listID)`(**PK**)
   * username: 싫어요를 누른 사용자 아이디(**FK**) `references user(userID)`(**PK**)

- **recommendVideo_list**(재생목록 내 영상 추천 테이블):
   * listID: 재생목록 아이디(**PK**)
   * videoID: 영상 아이디(**PK**)
   * username: 재생목록 내에 영상이 있어도 좋다고 추천한 사용자 이름(**PK**)

- **disrecommendVideo_list**(재생목록 내 영상 비추천 테이블):
   * listID: 재생목록 아이디(**PK**)
   * videoID: 영상 아이디(**PK**)
   * username: 재생목록 내에 영상을 비추천한 사용자 이름(**PK**)

- **HATE**(재생목록 신고 테이블):
   * hateID(**PK**): 신고 테이블 아이디 `int auto_increment`
   * listID: 재생목록 아이디(**FK**) `references videoList(listID)`
   * username: 신고자 아이디(**FK**) `references user(username)`
   * **(listID,userID)는 HATE 테이블의 unique index이므로 같은 내용의 (listID,userID)는 DB에 삽입 불가능**

- **videoComments**(영상 댓글 테이블):
   * commentID(**PK**): 댓글 아이디 `int auto_increment`
   * userComment: 댓글 내용 `text`
   * videoID: 비디오 아이디(**FK**) `references VIDEO(videoID)`
   * username: 댓글 작성자 username(**FK**) `references user(username)`
   * commentDate: 댓글 작성 날짜

- **listComments**(재생목록 댓글 테이블)
   * commentID(**PK**): 댓글 아이디 `int auto_increment`
   * userComment: 댓글 내용 `text`
   * listID: 재생목록 아이디(**FK**) `references listInfo(listID)`
   * username: 댓글 작성자 username(**FK**) `references user(username)`
   * commentDate: 댓글 작성 날짜


   

 



