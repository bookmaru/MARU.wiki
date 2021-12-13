| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/user/groups | 내가 만든 그룹 조회 |


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "JWT Token"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "myGroups": [
            {
                "discussionGroupId": 395,
                "description": "ㅁㅁㅁ",
                "createdAt": "2021-12-07",
                "isbn": 1134141512414124
            },
            {
                "discussionGroupId": 396,
                "description": "토론방이다~!!",
                "createdAt": "2021-12-13",
                "isbn": 1134141512414124
            }
        ]
    }
}
```
