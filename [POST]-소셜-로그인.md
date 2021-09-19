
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


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "token": {
            "tokenResponseDto": {
                "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI0NyIsImV4cCI6MTYzMzA3NTU0NH0.mI2VO1Hf-DQ1MLdmkipvUomrSePh2Hk72TelOznVvY4",
                "accessTokenExpiredAt": "2021-10-01T08:05:44.000+00:00",
                "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI0NyIsImV4cCI6MTYzMzg2NzU0NH0.k57BUJ3Opyc3DsYk6sg49FXez5RP96GIKO3Cc0TAq_c",
                "refreshTokenExpiredAt": "2021-10-10T12:05:44.000+00:00"
            },
            "userId" : 42,
            "nickname": "규니",
            "profileUrl": "www.gyunny.com"
        }
    }
}
```