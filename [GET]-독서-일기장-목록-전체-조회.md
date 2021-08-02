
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
                "id": 41,
                "title": "수정"
            },
            {
                "id": 43,
                "title": "제목입니당"
            },
            {
                "id": 44,
                "title": "제목입니당"
            }
        ]
    }
}
```
ㅤ

