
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
    "socialId": "12313123"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 201,
    "data": {
        "token": {
            "tokenResponseDto": {
                "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI2OCIsImV4cCI6MTYzMzg0MjM4NH0.32z2Rt3O4MbX_Y7wU4I8zNrn72JgjLckofC63e6PWAM",
                "accessTokenExpiredAt": "2021-10-10T05:06:24.000+00:00",
                "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI2OCIsImV4cCI6MTYzNDYzNDM4NH0.P6q-LJXpKU-SJo3Apep2jCeLlnmWMMfqB48bpyRN8bE",
                "refreshTokenExpiredAt": "2021-10-19T09:06:24.000+00:00"
            },
            "userId": 68,
            "nickname": null,
            "profileUrl": null
        }
    }
}
```

- nickname, profileUrl은 null로 응답이 감 => 회원가입이기에 사용자가 입력한 정보를 들고 사용하기!

###
## 닉네임 중복

```json
{
    "message": "중복된 Nickname 입니다",
    "status": 400,
    "errors": [],
    "code": "U004"
}
```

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
```