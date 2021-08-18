
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /group/search | 책 제목을 통한 모임 검색 |

![image](https://user-images.githubusercontent.com/37873745/129901912-b760e547-8aad-4331-aca9-2258c0a3abfd.png)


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

```
{base_url}/group/search?title={테스트제목}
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



