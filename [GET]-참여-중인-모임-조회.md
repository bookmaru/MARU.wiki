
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
                "discussionGroupId": 1,
                "description": "이것은 이런 책이에요! 1",
                "createdAt": "2020-04-29",
                "remainingDay": 10,
                "title": "1야호",
                "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "author": "저자",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 15,
                "description": "이것은 이런 책이에요! 11",
                "createdAt": "2020-05-01",
                "remainingDay": 10,
                "title": "제목4",
                "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "author": "저5",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 39,
                "description": "421412fdsafdfsf이거말야 이거거",
                "createdAt": "2020-05-01",
                "remainingDay": 2,
                "title": "제목",
                "image": "이미지주소",
                "author": "저자",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 40,
                "description": "421412fdsafdfsf이거말야 이거거",
                "createdAt": "2020-05-29",
                "remainingDay": 2,
                "title": "제목",
                "image": "이미지주소",
                "author": "저자",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 42,
                "description": "설명1111",
                "createdAt": "2021-07-14",
                "remainingDay": 0,
                "title": "제목2",
                "image": "https://www.naver.com!!",
                "author": "하이",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 2,
                "description": "이것은 이런 책이에요! 2",
                "createdAt": "2020-04-30",
                "remainingDay": 10,
                "title": "1야호",
                "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "author": "저자",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 45,
                "description": "설명1111",
                "createdAt": "2021-07-18",
                "remainingDay": 12,
                "title": "1야호",
                "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "author": "저자",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 46,
                "description": "설명1111",
                "createdAt": "2021-07-18",
                "remainingDay": 22,
                "title": "2야호",
                "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "author": "저자",
                "nickname": "규니니"
            },
            {
                "discussionGroupId": 4,
                "description": "이것은 이런 책이에요! 4",
                "createdAt": "2020-05-02",
                "remainingDay": 10,
                "title": "1야호",
                "image": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "author": "저자",
                "nickname": "규니니"
            }
        ]
    }
}
```



