
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /group/new/specific-category | 특정 카테고리 별 새로나온 모임 조회 |

<img width="334" alt="스크린샷 2021-08-02 오후 2 22 52" src="https://user-images.githubusercontent.com/45676906/127808157-e52ab2e8-c33f-48e4-a6b6-3f15456b21c7.png">

<br> <br>

###
## QueryString 설명

| Parameter | 설명                           | 값                                   |
| --------- | ------------------------------ | ------------------------------------ |
| category     | 카테고리        | ex): 그 외, 문학, 기술과학 등                              |
| currentGroupCount     | 특정 카테고리의 현재까지의 데이터(모임) 개수 (paging 처리를 위해 필요)       | ex): 1, 2, 3 ...  |

```
{base_url}/group/new/specific-category?category={Category string}&currentGroupCount={countOfGroupData}
```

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
| currentGroupCount     | [참고](https://github.com/bookmaru/MARU-SERVER/pull/119#discussion_r680305795)       | ex): 1                            |

```
{base_url}/group/new/specific-category/순수과학?currentGroupCount=1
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



