
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /group/new/category/{category} | 특정 카테고리 별 새로나온 모임 조회 |

<img width="334" alt="스크린샷 2021-08-02 오후 2 22 52" src="https://user-images.githubusercontent.com/45676906/127808157-e52ab2e8-c33f-48e4-a6b6-3f15456b21c7.png">


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "JWT 토큰"
}
```

<br> <br>

###
## QueryString 설명

| Parameter | 설명                           | 값                                   |
| --------- | ------------------------------ | ------------------------------------ |
| currentGroupCount     | 한번에 모든 카테고리의 데이터를 받아와 카테고리 별로 나누어 주다보니, 카테고리마다 데이터 수가 일정하지 않습니다.
그렇기에 특정 카테고리의 모임만 데이터를 더 받아오고 싶은 경우, 어디서 부터 받아올지 계산하지 못하는데요. 이때 현재까지 해당 카테고리에 받은 모임 데이터 개수를 offset으로 사용하면, 지금까지 받아온 데이터와 겹치지 않게 새로운 데이터를 받아올 수 있습니다. 그렇기에 count를 받아오게 설계하였습니다        | ex): 1                            |

```
{base_url}/group/new/catagory/순수과학?currentGroupCount=1
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "groupsByCategory": [
            {
                "discussionGroupId": 39,
                "description": "421412fdsafdfsf이거말야 이거거",
                "createdAt": "2020-05-01",
                "remainingDay": 2,
                "title": "제목",
                "image": "이미지주소",
                "author": "저자",
                "nickname": "규니니"
            }
        ]
    }
}
```



