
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
            "discussionGroupId": 404,
            "description": "해리포터 벌써 20주년 호그와트 입학초대장 아직도 기다리는중",
            "createdAt": "2022-01-10",
            "remainingDay": 4,
            "title": "해리포터와 마법사의 돌",
            "image": "",
            "author": "조앤 K. 롤링 지음;김혜원 옮김",
            "classes": null,
            "nickname": "김호세넥스트레벨",
            "leaderScore": 0,
            "userCount": 2,
            "isFailedGroupQuiz": false,
            "canJoinGroup": true,
            "isParticipated": false
        }
    }
}
```

- classes: 사용되지 않는 컬럼
- isFailedGroupQuiz: 퀴즈 실패한 적이 있으면 true, 실패한 적이 없으면 false
- canJoinGroup: 방에 5명 미만이라 참여 가능하면 true, 참여 못하면 false 
- 즉, isFailedGroupQuiz: false, canJoinGroup: true 여야 방에 입장 가능합니다!