
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/group/book | 특정 책의 모임 조회 |


<img width="388" alt="스크린샷 2021-08-02 오후 1 52 45" src="https://user-images.githubusercontent.com/45676906/127805935-6bc3557d-b44e-46b2-944d-2dc5871c20fd.png">

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "JWT 토큰"
}
```

<br> <br>

###
## QueryString 설명

| Parameter | 설명                           | 값                                   |
| --------- | ------------------------------ | ------------------------------------ |
| isbn     | 책 고유 번호        | ex): 12345                            |
| page  | 페이지네이션 값 | ex): 0, 10, 20 ...                                |

```
{base_url}/group/book?isbn=12345&page=10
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
                "discussionGroupId": 47,
                "description": "테스트 토론방11",
                "createdAt": "2021-07-18",
                "remainingDay": 20,
                "title": "테스트제목",
                "image": "테스트 책 이미지 주소",
                "author": "테스트저자",
                "nickname": "규니니"
            }
        ]
    }
}
```



