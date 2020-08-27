# Gradation Rest API  

## index  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| GET | / | 메인 화면 |  
| GET | /v1/login | 로그인 정보와 사용자의 채널 목록 반환 |  
### GET  /  
#### Request Data
```
    //nothing
```  
#### Response Data
```  
    //nothing
```  
### GET  /v1/login  
#### Request Data
```
    //nothing
```  
#### Response Data
```  
{  
    "userId" : 로그인한 사용자 ID,
    "userName" : "로그인한 사용자 닉네임",
    "userPicture" : "로그인한 사용자 이미지"
    "channelList" : [
                        {
                            "id" : "채널 id",  
                            "firstSchool" : "등록한 첫번째 학교 이름",  
                            "secondSchool" : "등록한 두번째 학교 이름",  
                            "description" : "채널 설명",  
                            "category" : "채널 분류",  
                            "firstPicture" : "첫번째 학교 사진",  
                            "secondPicture" : "두번째 학교 사진",  
                            "owner" : "채널을 등록한 사람 id",  
                        },
                        {
                            //List 형식 : 상단과 동일
                        }
                    ]
}  
```  
## login  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| GET | /oauth/authorization/naver | 네이버 로그인 |
| GET | /oauth/authorization/google | 구글 로그인 |    

## channel  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| POST | /api/v1/channel | 채널 생성 |
| GET | /api/v1/channel | 사용자가 등록한 채널 조회 |
| PUT | /api/v1/channel/{channelId} | 채널 수정 |
| DEL | /api/v1/channel/{channelId} | 채널 삭제 |  
| POST | /api/v1/channel/{channelCode} | 다른 채널에 가입 |  
  
### POST  /api/v1/channel  
#### Request Data
```
form-data
    "firstSchool" : "첫번째 학교 이름",  
    "secondSchool" : "두번째 학교 이름",  
    "description" : "채널 설명",  
    "category" : "채널 분류",  
    "firstPicture" : "첫번째 학교 사진",  
    "secondPicture" : "두번째 학교 사진"  
```  
#### Response Data
```  
생성된 채널 ID
```  
### GET  /api/v1/channel1  
#### Request Data
```
    //nothing  
```  
#### Response Data
```
[
    {
        "id" : 채널 ID,
        "firstSchool" : "등록한 첫번째 학교 이름",  
        "secondSchool" : "등록한 두번째 학교 이름",  
        "description" : "채널 설명",  
        "category" : "채널 분류",  
        "firstPicture" : "첫번째 학교 사진의 CDN 주소",  
        "secondPicture" : "두번째 학교 사진의 CDN 주소",  
        "owner" : 채널을 생성한 사용자 ID  
    },
    {
        //List 형식 : 상단과 동일
    }
]  
```  
### PUT  /api/v1/channel/{channelId}  
channelId : 수정하려는 채널 ID  
#### Request Data
```
form-data
    "firstSchool" : "첫번째 학교 이름",  
    "secondSchool" : "두번째 학교 이름",  
    "description" : "채널 설명",  
    "category" : "채널 분류",  
    "firstPicture" : "첫번째 학교 사진",  
    "secondPicture" : "두번째 학교 사진"  
```  
#### Response Data
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 수정 권한이 없는 채널에 접근
```  
### DELETE  /api/v1/channel/{channelId}  
channelId : 삭제하려는 채널 ID
#### Request Data
```
    //nothing    
```  
#### Response Data
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 삭제 권한이 없는 채널에 접근
```  
### POST  /api/v1/channel/{channelCode}  
channelCode : 가입하려는 채널의 가입 코드  
#### Request Data
```
    //nothing
```  
#### Response Data
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 채널 가입 코드가 존재하지 않음
```  
## post  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| POST | /api/v1/post | 게시글 생성 |
| GET | /api/v1/post/{channelId} | 채널에 등록된 게시글 조회 |
| PUT | /api/v1/post/{postId}| 게시글 수정 |
| DEL | /api/v1/post/{postId} | 게시글 삭제 |  
  
### POST  /api/v1/post
#### Request Data
```
form-data
    "picture" : "게시글 사진",  
    "content" : "게시글 내용",  
    "channelId" : "채널 ID"  
```  
#### Response Data  
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 게시글 생성 권한이 없는 채널에 접근  
```  
### GET  /api/v1/post/{channelId}  
channelId : 게시글을 조회하려는 채널 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
[
    {
        "id" : 게시글 ID,
        "picture" : "게시글 사진의 CDN",  
        "content" : "게시글 내용",  
        "userId" : 게시글을 등록한 사용자 ID
        "userName" : "게시글을 등록한 사용자 이름",
        "userPicture" : "게시글 등록한 사용자 사진 CDN",  
        "likesId" : [
                        { 
                            "userId" : 게시글 좋아요를 누른 사용자 ID,  
                        },
                        { 
                            //List 형식 : 상단과 동일  
                        }  
                    ]  
        "comments" : [
                         {
                             "commentId" : 댓글 ID,  
                             "userId" : 댓글을 작성한 사용자 ID,
                             "userName" : "댓글을 작성한 사용자 이름"  
                             "comment" : "댓글 내용"  
                         },
                         {
                             //List 형식 : 상단과 동일
                         }
                     ]
    },
    {
        //List 형식 : 상단과 동일
    }
]  
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 조회 권한이 없는 게시글에 접근  
```  
### PUT  /api/v1/post/{postId}  
postId : 수정하려는 게시글 ID  
#### Request Data
```
form-data
    "picture" : "게시글 사진",  
    "content" : "게시글 내용"  
```  
#### Response Data
```
Response 200 : 성공  
```    
```  
Response 204 : 요청한 게시글 ID가 존재하지 않음
```  
```  
Response 403 : 수정 권한이 없는 게시글에 접근  
```  
### DELETE  /api/v1/post/{postId}  
postId : 삭제하려는 게시글 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```
Response 200 : 성공  
```    
```  
Response 204 : 요청한 게시글 ID가 존재하지 않음
```  
```  
Response 403 : 삭제 권한이 없는 게시글에 접근  
```  
## postlikes  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| POST | /api/v1/post/likes/{postId} | 게시글에 좋아요 추가 |
| GET | /api/v1/post/likes/{postId} | 게시글에 등록된 좋아요 조회 |  
| DEL | /api/v1/post/likes/{likesId} | 게시글에 등록한 좋아요 삭제 |  
  
### POST  /api/v1/post/likes/{postId}
postId : 좋아요를 등록할 게시글 ID  
#### Request Data
```
    //nothing
```  
#### Response Data  
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 게시글 ID가 존재하지 않음
```  
```  
Response 403 : 좋아요 생성 권한이 없는 게시글에 접근  
```  
### GET  /api/v1/post/likes/{postId} 
postId : 좋아요를 조회하려는 게시글 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
[
    {
        "id" : 게시글 좋아요 ID,
        "userId" : 좋아요를 등록한 사용자 ID,
    },
    {
        //List 형식 : 상단과 동일
    }
]  
```  
```  
Response 204 : 요청한 게시글 ID가 존재하지 않음
```  
```  
Response 403 : 조회 권한이 없는 게시글에 접근  
```  
### DELETE  /api/v1/post/likes/{likesId}  
likesId : 삭제할 좋아요 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
```  
```  
Response 204 : 요청한 게시글 좋아요 ID가 존재하지 않음
```  
```  
Response 403 : 삭제 권한이 없는 게시글 좋아요에 접근  
```  
## postcomment  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| POST | /api/v1/post/comment/{postId} | 게시글 댓글 생성 |
| GET | /api/v1/post/comment/{postId} | 게시글 댓글 조회 |  
| DEL | /api/v1/post/comment/{postCommentId} | 게시글 삭제 |  
  
### POST  /api/v1/post/comment/{postId}
postId : 댓글을 생성할 게시글 ID  
#### Request Data
```
{
    "comment" : "댓글 내용"
}
```  
#### Response Data  
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 게시글 ID가 존재하지 않음
```  
```  
Response 403 : 댓글 생성 권한이 없는 게시글에 접근  
```  
### GET  /api/v1/post/comment/{postId}
postId : 댓글을 조회할 게시글 ID 
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
[
    {
        "commentId" : 댓글 ID,
        "userId" : "댓글 작성자 ID",
        "userName" : "댓글 작성자 이름",
        "comment" : "댓글 내용"
    },
    {
        //List 형식 : 상단과 동일
    }
]  
```  
```  
Response 204 : 요청한 게시글 ID가 존재하지 않음
```  
```  
Response 403 : 조회 권한이 없는 게시글에 접근  
```  
### DELETE  /api/v1/post/comment/{postCommentId}  
postCommentId : 삭제할 게시글 댓글 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
```  
```  
Response 204 : 요청한 게시글 댓글 ID가 존재하지 않음
```  
```  
Response 403 : 삭제 권한이 없는 게시글 댓글에 접근  
```  
## dailymission  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| POST | /api/v1/dailymission | 일일 미션 생성 |
| GET | /api/v1/dailymission/{channelId} | 채널에 등록된 일일 미션 조회 |
| PUT | /api/v1/dailymission/{channelId}| 일일 미션 수정 |
| DEL | /api/v1/dailymission/{dailyMissionId} | 일일 미션 삭제 |  
  
### POST  /api/v1/dailymission  
#### Request Data
```
form-data
    "picture" : "일일 미션 사진",  
    "content" : "일일 미션 내용",  
    "channelId" : "일일 미션을 등록할 채널 ID"  
```  
#### Response Data
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 일일 미션 생성 권한이 없는 채널에 접근  
```  
### GET  /api/v1/dailymission/{channelId}  
channelId : 일일 미션이 속한 채널의 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공
[
    {
        "id" : dailyMission ID,
        "picture" : "일일 미션 사진 CDN",
        "content" : "일일 미션 내용"
    },
    {
        //List 형식 : 상단과 동일
    }
]
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 조회 권한이 없는 채널에 접근  
```  
### PUT  /api/v1/dailyMission/{dailyMissionId}  
dailyMissionId : 일일 미션 ID  
#### Request Data
```
form-data
    "picture" : "일일 미션 사진",  
    "content" : "일일 미션 내용",  
```  
#### Response Data
```  
Response 200 : 성공  
```  
```  
Response 204 : 요청한 일일 미션 ID가 존재하지 않음
```  
```  
Response 403 : 수정 권한이 없는 일일 미션에 접근  
```   
### DELETE  /api/v1/dailymission/{dailyMissionId}  
dailyMissionId : 삭제하려는 일일 미션 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
```  
```  
Response 204 : 요청한 일일 미션 ID가 존재하지 않음  
```  
```  
Response 403 : 삭제 권한이 없는 일일 미션에 접근  
```  
## weeklytopic  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| POST | /api/v1/weeklytopic/{channelId} | 주간 화제 생성 |
| GET | /api/v1/weeklytopic/{channelId} | 채널에 등록된 주간 화제 조회 |
| PUT | /api/v1/weeklytopic/{weeklyTopicId}| 주간 화제 수정 |
| DEL | /api/v1/weeklytopic/{weeklyTopicId} | 주간 화제 삭제 |  
  
### POST  /api/v1/weeklytopic{channelId}  
#### Request Data
```
{  
    "title" : "주간 화제 제목",  
    "category" : "주간 화제 분류",  
    "content" : "주간 화제 내용",  
}  
```  
#### Response Data
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 주간 화제 생성 권한이 없는 채널에 접근  
```  
### GET  /api/v1/weeklytopic/{channelId}  
channelId : 주간 화제가 속한 채널의 ID
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
[
    {
        "id" : 주간 화제 ID,
        "title" : "주간 화제 제목",  
        "category" : "주간 화제 분류",  
        "content" : "주간 화제 내용",  
        "weeklyTopicComments" : [
                                    {
                                        "userId" : 사용자 ID,
                                        "userName" : "사용자 이름",
                                        "commentId" : 일일 화제 댓글 ID,
                                        "comment" : "일일 화제 댓글 내용",
                                        
                                    },
                                    {
                                        //List 형식 : 상단과 동일
                                    }
                                ]
    },
    {
        //List 형식 : 상단과 동일
    }
]
```  
```  
Response 204 : 요청한 채널 ID가 존재하지 않음
```  
```  
Response 403 : 조회 권한이 없는 채널에 접근  
```  
### PUT  /api/v1/weeklytopic/{weeklyTopicId}  
weeklyTopicId : 주간 화제 ID  
#### Request Data  
```
{  
    "title" : "주간 화제 제목",  
    "category" : "주간 화제 분류",  
    "content" : "주간 화제 내용"  
}  
```  
#### Response Data
```  
Response 200 : 성공  
```  
```  
Response 204 : 요청한 주간 화제 ID가 존재하지 않음
```  
```  
Response 403 : 수정 권한이 없는 주간 화제에 접근  
```   
### DELETE  /api/v1/weeklytopic/{weeklyTopicId}  
weeklyTopicId : 삭제하려는 주간 화제 ID  
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
```  
```  
Response 204 : 요청한 주간 화제 ID가 존재하지 않음  
```  
```  
Response 403 : 삭제 권한이 없는 주간 화제에 접근  
```  
## weeklytopiccomment  
| 프로토콜 | URI | 내용 |
| :-------- | :-------- | :-------- |
| POST | /api/v1/weeklytopic/comment/{weeklyTopicId} | 주간 화제 댓글 생성 |
| GET | /api/v1/weeklytopic/comment/{weeklyTopicId} | 주간 화제에 등록된 댓글 조회 |  
| DEL | /api/v1/weeklytopic/comment/{weeklyTopicCommentId} | 주간 화제 댓글 삭제 |  
  
### POST  /api/v1/weeklytopic/comment/{weeklyTopicId}  
weeklyTopicId : 댓글을 등록할 주간 화제 ID  
#### Request Data
```
{  
    "comment" : "댓글 내용"  
}  
```  
#### Response Data
```  
Response 200 : 성공
```  
```  
Response 204 : 요청한 주간 화제 ID가 존재하지 않음
```  
```  
Response 403 : 댓글 생성 권한이 없는 주간 화제에 접근  
```  
### GET  /api/v1/weeklytopic/comment/{weeklyTopicId}  
weeklyTopicId : 댓글을 조회할 주간 화제 ID  
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
[
    {
        "userId" : 댓글을 작성한 사용자 ID,
        "userName" : "댓글을 작성한 사용자 이름",
        "commentId" : "댓글 ID",  
        "comment" : "댓글 내용"
    },
    {
        //List 형식 : 상단과 동일
    }
]
```  
```  
Response 204 : 요청한 주간 화제 ID가 존재하지 않음
```  
```  
Response 403 : 조회 권한이 없는 주간 화제에 접근  
```  

### DELETE  /api/v1/weeklytopic/comment/{weeklyTopicCommentId}  
weeklyTopicCommentId : 주간 화제 댓글 ID  
#### Request Data
```
    //nothing  
```  
#### Response Data
```  
Response 200 : 성공  
```  
```  
Response 204 : 요청한 주간 화제 댓글 ID가 존재하지 않음  
```  
```  
Response 403 : 삭제 권한이 없는 주간 화제 댓글에 접근  
```  