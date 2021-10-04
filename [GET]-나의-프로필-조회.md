| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/user/profile | 나의 프로필 조회 |

<br>

<img width="363" alt="스크린샷 2021-10-04 오후 5 43 21" src="https://user-images.githubusercontent.com/45676906/135820655-8e939f4c-20a3-43dd-b8eb-3f0300df087d.png">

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
        "userProfile": {
            "nickname": "누누의그림일기",
            "profileUrl": null,
            "leaderScore": 0
        }
    }
}
```

- leaderScore: 방장 평점 (방장 평가 받은 적 없으면 초기 값 0)
- profileUrl: 프로필 업로드 한 적 없으면 null
