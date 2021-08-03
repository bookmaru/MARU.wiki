
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /group/intro | 모임 참여 전 소개 |

<img width="224" alt="스크린샷 2021-08-02 오후 2 31 13" src="https://user-images.githubusercontent.com/45676906/127808845-62209e6d-46a5-4f71-a3f4-4ddb961765fe.png">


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
        "groups": {
            "discussionGroupId": 48,
            "description": "테스트 토론방22",
            "createdAt": "2021-07-18",
            "remainingDay": -32,
            "title": "테스트제목22",
            "image": "이미지테스트 주소다!",
            "author": "테스트저자22",
            "nickname": "규니",
            "leaderScore": 3,
            "userCount": 2,
            "possibleIntoGroup": true
        }
    }
}
```



