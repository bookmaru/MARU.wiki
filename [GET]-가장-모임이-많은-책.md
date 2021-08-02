__
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/book/group/most | 가장 모임이 많은 책 |

<br>

<img width="269" alt="스크린샷 2021-08-02 오후 1 12 35" src="https://user-images.githubusercontent.com/45676906/127803373-7fa617d9-e5cb-45f5-b144-5e8581327dd2.png">


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "JWT Token"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "books": [
            {
                "isbn": 1123,
                "title": "1야호",
                "author": "저자",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "기술과학"
            },
            {
                "isbn": 3123,
                "title": "제목1",
                "author": "1저자",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "그 외"
            },
            {
                "isbn": 7123,
                "title": "제목4",
                "author": "저5",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "사회과학"
            },
            {
                "isbn": 2123,
                "title": "2야호",
                "author": "저자",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "그 외"
            },
            {
                "isbn": 4123,
                "title": "제목2",
                "author": "저자3",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "철학/심리학/윤리학"
            },
            {
                "isbn": 12344,
                "title": "제목",
                "author": "저자",
                "imageUrl": "이미지주소",
                "category": "순수과학"
            },
            {
                "isbn": 4551235,
                "title": "제목",
                "author": "저자",
                "imageUrl": "이미지주소",
                "category": "예술"
            },
            {
                "isbn": 5123,
                "title": "오호라",
                "author": "저자2",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "종교"
            },
            {
                "isbn": 6123,
                "title": "제목3",
                "author": "저자4",
                "imageUrl": "http://image.yes24.com/momo/TopCate753/MidCate008/75277681.jpg",
                "category": "순수과학"
            },
            {
                "isbn": 111231231312333,
                "title": "제목2",
                "author": "하이",
                "imageUrl": "https://www.naver.com!!",
                "category": "기술과학"
            }
        ]
    }
}
```
