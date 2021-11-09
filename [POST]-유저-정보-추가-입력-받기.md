
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /signup | 유저 정보 추가 입력 받기 |

<br>

![스크린샷 2021-09-19 오후 6 18 11](https://user-images.githubusercontent.com/45676906/133922141-24800b8d-6320-405f-80f9-53399e2ac7d3.png)

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
    "nickname": "규니",
    "gender" : "남자",
    "birth": 1996,
    "socialType": "KAKAO",
    "socialId": "12313123",
    "deviceToken": "Alarm Token"
}
```

- nickname, socialType, socialId, deviceToken 필수 값


#### ㅤ
## Response

### < Success >
```json
{
    "status": 201,
    "data": {
        "signup": {
            "userId": 110,
            "nickname": "규니",
            "profileUrl": "www.profile.url",
            "userGroupNumbers": null,
            "tokens": {
                "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMTAiLCJleHAiOjE2MzgyNzkwNDZ9.VLAn4ues1R9X9vFDUMZFEnbA5FTF6MsXumKNUutPJII",
                "accessTokenExpiredAt": "2021-11-30T13:30:46.000+00:00",
                "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMTAiLCJleHAiOjE2MzkwNzEwNDZ9.XnbRoESQmKAcAtNQtFkSL6x2uRmYIognq-b-DxICJuU",
                "refreshTokenExpiredAt": "2021-12-09T17:30:46.000+00:00"
            }
        }
    }
}
```

- nickname, profileUrl은 null로 응답이 감 => 회원가입이기에 사용자가 입력한 정보를 들고 사용하기!

###
## 서버 에러

```json
{
    "message": "Server Error",
    "status": 500,
    "errors": [],
    "code": "Global004"
}
```
