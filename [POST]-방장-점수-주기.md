
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /api/v2/group/{groupId}/leader/{leaderId}?score=4| 방장 점수 주기 |

<br>

<img width="279" alt="스크린샷 2021-10-20 오후 10 20 44" src="https://user-images.githubusercontent.com/45676906/138100902-c1c106c2-a588-40e1-9f68-962e119b1968.png">


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "accessToken"
}
```

<br> <br>

###
## QueryString 설명

| Parameter | 설명                           | 값                                   |
| --------- | ------------------------------ | ------------------------------------ |
| score     | 방장 점수       | ex):  1 ~ 5                          |

```
{base_url}/group/1/leader/1?score=4
```

<br> <br>

###
## 로그인일 때

### < Success >
```json
{
    "status": 201
}
```
