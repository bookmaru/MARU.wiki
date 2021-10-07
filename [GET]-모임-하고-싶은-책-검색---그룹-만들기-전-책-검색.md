
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /book/search/library | 모임 하고 싶은 책 검색 && 그룹 만들기 전 책 검색 |


<div>
<img width="508" alt="스크린샷 2021-08-02 오후 3 14 49" src="https://user-images.githubusercontent.com/45676906/127812639-e3428934-e5e5-4401-989b-6ed2aabcdd75.png">
<img width="480" alt="스크린샷 2021-08-02 오후 3 15 13" src="https://user-images.githubusercontent.com/45676906/127812669-6bdf268a-0bff-40b4-affc-08a6719e6963.png">
 
</div>

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "JWT"
}
```


<br> <br>

###
## QueryString 설명

| Parameter | 설명                           | 값                                   |
| --------- | ------------------------------ | ------------------------------------ |
| title     | 책 제목        | ex): 테스트 제목                              |
| page     | 페이지 (default: 1)        | ex): 1, 2, 3                              |

```
{base_url}/book/search/library?title={테스트제목}&page={page number}
```

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "data": {
        "books": [
            {
                "isbn": 9788980997275,
                "title": "(각종 영어시험에 필요한) 이펙티브어휘사전",
                "author": "실용영어 연구팀 지음",
                "imageUrl": "http://seoji.nl.go.kr/fu/ecip/dbfiles/CIP_FILES_TBL/2020/09/17/9788980997275.jpg",
                "category": "어학",
                "hasMyBookcase": false
            },
            {
                "isbn": 9788956743998,
                "title": "모어 이펙티브 C++",
                "author": "스캇 마이어스 저 ;곽용재 편역",
                "imageUrl": "",
                "category": "그 외",
                "hasMyBookcase": false
            },
            {
                "isbn": 9791162248638,
                "title": "모어 이펙티브 C#",
                "author": "저자 : 빌 와그너;역자 : 김완섭;",
                "imageUrl": "",
                "category": "그 외",
                "hasMyBookcase": false
            },
            {
                "isbn": 9791162240892,
                "title": "모어 이펙티브 C#",
                "author": "빌 와그너 지음 ;김완섭 옮김",
                "imageUrl": "",
                "category": "그 외",
                "hasMyBookcase": false
            },
            {
                "isbn": 9788945072078,
                "title": "이펙티브 C++",
                "author": "스콧 마이어스 지음;곽용재 옮김",
                "imageUrl": "",
                "category": "기술과학",
                "hasMyBookcase": false
            },
            {
                "isbn": 9791195444946,
                "title": "이펙티브 C++",
                "author": "곽용재",
                "imageUrl": "",
                "category": "기술과학",
                "hasMyBookcase": false
            },
            {
                "isbn": 9791162240038,
                "title": "이펙티브 C#",
                "author": "저지은이: 빌 와그너 ;옮긴이: 김명신",
                "imageUrl": "",
                "category": "그 외",
                "hasMyBookcase": false
            },
            {
                "isbn": 9791162249888,
                "title": "이펙티브 C#(3판)",
                "author": "저자 : 빌 와그너;역자 : 김명신;",
                "imageUrl": "",
                "category": "그 외",
                "hasMyBookcase": false
            },
            {
                "isbn": 8956743118,
                "title": "이펙티브 STL",
                "author": "Scott Meyers 저;곽용재 편역",
                "imageUrl": "",
                "category": "그 외",
                "hasMyBookcase": true
            },
            {
                "isbn": 8980544596,
                "title": "이펙티브 STL(Effective STL)",
                "author": "곽용재 편역",
                "imageUrl": "",
                "category": "그 외",
                "hasMyBookcase": false
            }
        ]
    }
}
```

- hasMyBookcase: 나의 서재에 등록되어 있으면 true


