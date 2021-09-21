
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /nickname/check/{nickname} | 닉네임 중복 체크 |

<br>

<img width="270" alt="스크린샷 2021-08-02 오후 12 58 43" src="https://user-images.githubusercontent.com/45676906/127802575-fb7935ce-20e0-403b-a8a3-423fdfbbbe07.png">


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
```



