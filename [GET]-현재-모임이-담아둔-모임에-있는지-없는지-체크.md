| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/group/{groupId}/keep | 현재 모임이 담아둔 모임에 있는지 없는지 체크 |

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
        "hasGroup": false
    }
}
```

- hasGroup : true (담아둔 모임에 있음), false (담아둔 모임에 없음)
