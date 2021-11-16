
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
            "discussionGroupId": 1,
            "description": "이것은 이런 책이에요! 1",
            "createdAt": "2020-04-29",
            "remainingDay": -46,
            "title": "1야호",
            "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
            "author": "저자",
            "classes": null,
            "nickname": "규니",
            "leaderScore": 3,
            "userCount": 7,
            "isFailedGroupQuiz": false,
            "canJoinGroup": true
        }
    }
}
```

- classes: 사용되지 않는 컬럼
- isFailedGroupQuiz: 퀴즈 실패한 적이 있으면 true, 실패한 적이 없으면 false
- canJoinGroup: 방에 5명 미만이라 참여 가능하면 true, 참여 못하면 false 
- 즉, isFailedGroupQuiz: false, canJoinGroup: true 여야 방에 입장 가능합니다!