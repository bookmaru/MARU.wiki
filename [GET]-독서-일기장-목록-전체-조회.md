
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/diary | 독서 일기장 전체 조회 |

<br>

<img width="270" alt="스크린샷 2021-08-02 오후 12 58 43" src="https://user-images.githubusercontent.com/45676906/127802575-fb7935ce-20e0-403b-a8a3-423fdfbbbe07.png">


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "발급받은 JWT TOKEN"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "diaries": [
            {
                "diaryId": 1,
                "diaryTitle": "다이어리 제목1",
                "createdAt": "2021-07-14",
                "bookTitle": "책 제목",
                "bookAuthor": "책 저자",
                "bookImage": "image url"
            },
            {
                "diaryId": 2,
                "diaryTitle": "다이어리 제목2",
                "createdAt": "2021-07-14",
                "bookTitle": "책 제목",
                "bookAuthor": "책 저자",
                "bookImage": "image url"
            },
            {
                "diaryId": 3,
                "diaryTitle": "다이어리 제목3",
                "createdAt": "2021-07-14",
                "bookTitle": "책 제목",
                "bookAuthor": "책 저자",
                "bookImage": "image url"
            }
        ]
    }
}
```


