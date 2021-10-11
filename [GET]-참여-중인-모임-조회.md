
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
                "discussionGroupId": 46,
                "description": "설명1111",
                "createdAt": "2021-07-18",
                "remainingDay": 6,
                "title": "2야호",
                "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "author": "저자",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "possibleIntoGroup": false
            },
            {
                "discussionGroupId": 47,
                "description": "테스트 토론방11",
                "createdAt": "2021-07-18",
                "remainingDay": 3,
                "title": "테스트제목",
                "image": "http://image.yes24.com/goods/85578606/XL",
                "author": "테스트저자",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "possibleIntoGroup": false
            },
            {
                "discussionGroupId": 49,
                "description": "설명1111",
                "createdAt": "2021-07-30",
                "remainingDay": 10,
                "title": "제목",
                "image": "http://image.yes24.com/goods/93251092/XL",
                "author": "저자",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "possibleIntoGroup": false
            },
            {
                "discussionGroupId": 50,
                "description": "설명1111",
                "createdAt": "2021-07-30",
                "remainingDay": 10,
                "title": "제목",
                "image": "http://image.yes24.com/goods/93251092/XL",
                "author": "저자",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "possibleIntoGroup": false
            },
            {
                "discussionGroupId": 51,
                "description": "프로그래밍에 관하여",
                "createdAt": "2021-08-17",
                "remainingDay": 28,
                "title": "프로그래밍 잘하고 싶어요",
                "image": "http://image.yes24.com/goods/103288393/XL",
                "author": "김보배배배배",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "possibleIntoGroup": false
            },
            {
                "discussionGroupId": 52,
                "description": "프로그래밍에 관하여",
                "createdAt": "2021-08-17",
                "remainingDay": 28,
                "title": "프로그래밍 잘하고 싶어요",
                "image": "http://image.yes24.com/goods/103288393/XL",
                "author": "김보배배배배",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "possibleIntoGroup": false
            },
            {
                "discussionGroupId": 53,
                "description": "프로그래밍에 관하여",
                "createdAt": "2021-08-17",
                "remainingDay": 28,
                "title": "프로그래밍 잘하고 싶어요",
                "image": "http://image.yes24.com/goods/103288393/XL",
                "author": "김보배배배배",
                "classes": "LEADER",
                "nickname": "규니니",
                "leaderScore": 0,
                "userCount": 0,
                "possibleIntoGroup": false
            }
        ]
    }
}
```

- nickname, userCount, leaderScore, possibleIntroGroup은 현재 API에서는 사용되지 않는 값 



