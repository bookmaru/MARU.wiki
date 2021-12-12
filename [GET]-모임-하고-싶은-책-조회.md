
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /bookcase | 모임 하고 싶은 책 조회 |

<img width="396" alt="스크린샷 2021-08-02 오후 2 46 22" src="https://user-images.githubusercontent.com/45676906/127810148-cfaae6d4-97fd-40f4-b0bd-1e1904dc1f10.png">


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
        "bookcase": [
            {
                "bookcaseId": 4,
                "isbn": "4123",
                "title": "제목2",
                "author": "저자3",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "문학",
                "canMakeGroup": true
            },
            {
                "bookcaseId": 5,
                "isbn": "5123",
                "title": "오호라",
                "author": "저자2",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "문학",
                "canMakeGroup": true
            },
            {
                "bookcaseId": 6,
                "isbn": "6123",
                "title": "제목3",
                "author": "저자4",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "문학",
                "canMakeGroup": true
            },
            {
                "bookcaseId": 7,
                "isbn": "7123",
                "title": "제목4",
                "author": "저5",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "문학",
                "canMakeGroup": true
            },
            {
                "bookcaseId": 26,
                "isbn": "9791165341053",
                "title": "달러구트 꿈 백화점",
                "author": "저자 : 이미예",
                "imageUrl": "http://seoji.nl.go.kr/fu/ecip/dbfiles/CIP_FILES_TBL/2020/04/16/9791165341053.jpg",
                "category": "문학",
                "canMakeGroup": true
            }
        ]
    }
}
```



