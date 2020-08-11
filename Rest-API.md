# Gradation Rest API  

## index  
| 프로토콜 | URI | 내용 |
| :-------- | :--------: | --------: |
| GET | / | 메인 화면 |  
### GET  /  
#### Request Data
```
{  
    //nothing
}  
```  
#### Response Data
```  
// 사용자가 OAuth 로그인 한 경우
{  
    "userName" : "로그인한 사용자 아이디",
    "userPicture" : "로그인한 사용자 이미지"
}  
```  
```  
// else  
{
    //nothing
}  
```  
## login  
| 프로토콜 | URI | 내용 |
| :-------- | :--------: | --------: |
| GET | /oauth/authorization/naver | 네이버 로그인 |
| GET | /oauth/authorization/google | 구글 로그인 |    

## channel  
| 프로토콜 | URI | 내용 |
| :-------- | :--------: | --------: |
| POST | /api/v1/channel | 채널 생성 |
| GET | /api/v1/channel | 사용자가 등록한 채널 조회 |
| PUT | /api/v1/channel/{channel_id} | 채널 수정 |
| DEL | /api/v1/channel/{channel_id} | 채널 삭제 |  
  
### POST  /api/v1/channel  
#### Request Data
```
{  
    "title" : "channel 제목",   
    "category" : "channel 분류",
    "picture" : "channel 사진"  
}  
```  
#### Response Data
```
{  
    //nothing 
}  
```  
### GET  /api/v1/channel/  
#### Request Data
```
{  
    //nothing  
}  
```  
#### Response Data
```
{  
    // 접속중인 user의 채널 목록  
}  
```  
### PUT  /api/v1/channel/{id}  
id : update하고자 하는 채널의 id  
#### Request Data
```
{  
    "title" : "channel의 수정 제목",   
    "category" : "channel의 수정 분류",
    "picture" : "channel의 수정 사진"  
}  
```  
#### Response Data
```
{  
    //nothing 
}  
```  
### DELETE  /api/v1/channel/{id}  
id : 삭제하고 하는 채널의 id
#### Request Data
```
{  
    //nothing    
}  
```  
#### Response Data
```
{  
    //nothing 
}  
```