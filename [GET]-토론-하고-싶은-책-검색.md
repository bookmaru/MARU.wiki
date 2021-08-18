
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /group/search | 토론 하고 싶은 책 검색 |

<img width="516" alt="스크린샷 2021-08-02 오후 3 01 21" src="https://user-images.githubusercontent.com/45676906/127811460-b2562293-8e42-4460-a8c8-30629719e46c.png">

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

<br> <br>

###
## QueryString 설명

| Parameter | 설명                           | 값                                   |
| --------- | ------------------------------ | ------------------------------------ |
| title     | 책 제목        | ex): 테스트 제목                              |
| page     | 페이지 (default: 1)        | ex): 1, 2, 3                              |

```
{base_url}/group/search?title={테스트제목}&page={page number}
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
                "nickname": "규니"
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
                "discussionGroupId": 4,
                "description": "이것은 이런 책이에요! 4",
                "createdAt": "2020-05-02",
                "remainingDay": 10,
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
            }
        ]
    }
}
```



