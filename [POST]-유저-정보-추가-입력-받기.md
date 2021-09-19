
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /social/login/{socialType}| 소셜 로그인 |

- socialType: kakao, apple

![스크린샷 2021-09-10 오후 9 09 11](https://user-images.githubusercontent.com/45676906/132851223-e9cfc12b-56a4-43e6-b3bc-4bb44e495cc2.png)


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "Third Party Token"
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