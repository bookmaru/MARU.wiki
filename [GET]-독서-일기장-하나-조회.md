
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /diary/{diaryId} | 독서 일기장 하나 조회 |



### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "JWT 토큰"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "diary": {
            "diaryId": 1,
            "diaryTitle": "다이어리 제목",
            "content": "다이어리 내용",
            "createdAt": "2021-07-14",
            "bookTitle": "제목",
            "bookAuthor": "저자",
            "bookImage": "책 표지 image url",
            "nickname": "유저 닉네임",
            "profileImage": "유저 프로필 image url"
        }
    }
}
```



