# Maru Server

## ResponseMessage

- ### 성공일 때

```json
{
    "status": 200,
    "message": "success",
    "data": {
        "MyGroup": [
            {
                "id": 1,
                "description": "책 설명",
                "createdAt": "2020-07-12",
                "expiredAt": "2020-07-12",
            }
        ]
    }
                  
}
```

- 성공일 때 message는 "success"로 모두 통일 

<br>

- ### 실패 일 때

```json
{
    "message": "조건에 해당하는 User 데이터를 찾을 수 없습니다",
    "status": 400,
    "errors": [],
    "code": "U001"
}
```

- 실패인 경우에 json 형태는 위와 같습니다. (message, status 에러에 맞는 메세지, 코드가 응답으로 감)