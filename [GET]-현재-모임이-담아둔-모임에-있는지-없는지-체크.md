| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/group/{groupId}/keep | 현재 모임이 담아둔 모임에 있는지 없는지 체크 |

<br>

![스크린샷 2021-10-12 오전 12 43 45](https://user-images.githubusercontent.com/45676906/137176213-f3a8b76d-08f2-4ef3-80fd-e70b2e099dfd.png)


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
