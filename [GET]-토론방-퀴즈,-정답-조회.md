| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/group/{groupId}/quiz | 토로방 퀴즈, 정답 조회 |

<br>

<img width="339" alt="스크린샷 2021-08-02 오후 1 39 49" src="https://user-images.githubusercontent.com/45676906/127805071-d120fc4d-be46-4b11-8e2f-278667947c92.png">



### ㅤ
## Request Header

```json
{
    "status": 200,
    "data": {
        "getQuiz": [
            {
                "content": "quiz1",
                "answer": "O"
            },
            {
                "content": "quiz2",
                "answer": "O"
            },
            {
                "content": "quiz3",
                "answer": "O"
            },
            {
                "content": "quiz4",
                "answer": "X"
            },
            {
                "content": "quiz5",
                "answer": "X"
            }
        ]
    }
}
```
