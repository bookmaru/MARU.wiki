
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /group/doing | 참여 중인 모임 조회 |

<img width="330" alt="스크린샷 2021-08-02 오후 2 36 50" src="https://user-images.githubusercontent.com/45676906/127809278-7e78f04a-10dd-4b0d-9574-33cb2abb91f3.png">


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
        "groups": [
            {
                "discussionGroupId": 371,
                "description": "토론방이다~!!",
                "createdAt": "2021-10-10",
                "remainingDay": 1,
                "title": "정균",
                "image": "http://image.yes24.com/goods/85578606/XL",
                "author": "규니",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            },
            {
                "discussionGroupId": 372,
                "description": "토론방이다~!!",
                "createdAt": "2021-10-10",
                "remainingDay": 1,
                "title": "정균",
                "image": "http://image.yes24.com/goods/85578606/XL",
                "author": "규니",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            },
            {
                "discussionGroupId": 378,
                "description": "토론방임",
                "createdAt": "2021-10-10",
                "remainingDay": 1,
                "title": "타이틀",
                "image": "www.naver.com!!",
                "author": "정균이",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            },
            {
                "discussionGroupId": 379,
                "description": "토론방임",
                "createdAt": "2021-10-10",
                "remainingDay": 1,
                "title": "타이틀",
                "image": "www.naver.com!!",
                "author": "정균이",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            },
            {
                "discussionGroupId": 381,
                "description": "토론방이다~!!",
                "createdAt": "2021-10-10",
                "remainingDay": 1,
                "title": "정균",
                "image": "http://image.yes24.com/goods/85578606/XL",
                "author": "규니",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            },
            {
                "discussionGroupId": 382,
                "description": "토론방이다~!!",
                "createdAt": "2021-10-10",
                "remainingDay": 1,
                "title": "정균",
                "image": "http://image.yes24.com/goods/85578606/XL",
                "author": "규니",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            },
            {
                "discussionGroupId": 383,
                "description": "토론방이다~!!",
                "createdAt": "2021-10-10",
                "remainingDay": 1,
                "title": "정균",
                "image": "http://image.yes24.com/goods/85578606/XL",
                "author": "규니",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            },
            {
                "discussionGroupId": 386,
                "description": "토론방이다~!!",
                "createdAt": "2021-10-27",
                "remainingDay": 18,
                "title": "정균",
                "image": "http://image.yes24.com/goods/85578606/XL",
                "author": "규니",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "isFailedGroupQuiz": false,
                "canJoinGroup": false
            }
        ]
    }
}
```

- nickname, userCount, leaderScore, `isFailedGroupQuiz`, `isFailedGroupQuiz`은 현재 API에서는 사용되지 않는 값 



