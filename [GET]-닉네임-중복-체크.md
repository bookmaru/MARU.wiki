
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /nickname/check/{nickname} | 닉네임 중복 체크 |

<br>

![스크린샷 2021-09-19 오후 6 18 11](https://user-images.githubusercontent.com/45676906/133922141-24800b8d-6320-405f-80f9-53399e2ac7d3.png)



### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200
}
```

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



