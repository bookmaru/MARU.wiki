
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/diary/{diaryId} | 독서 일기장 하나 조회 |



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
            "id": 41,
            "title": "수정",
            "content": "수정한 글입니당!!!",
            "createdAt": "2021-07-14T16:36:12"
        }
    }
}
```



