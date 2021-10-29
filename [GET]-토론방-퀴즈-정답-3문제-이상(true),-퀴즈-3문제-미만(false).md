| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/group/{groupId}/quiz/{isEnterGroup} | 퀴즈 3문제 이상 맞았는지 유무 |

- isEnterGroup: boolean

<br>

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken": "JWT"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "isEnterGroup": true
    }
}
```

- checkQuiz : true (퀴즈 입장 가능), false (퀴즈 입장 불가능)
