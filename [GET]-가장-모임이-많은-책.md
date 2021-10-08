| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/book/group/most | 가장 모임이 많은 책 |

<br>

<img width="269" alt="스크린샷 2021-08-02 오후 1 12 35" src="https://user-images.githubusercontent.com/45676906/127803373-7fa617d9-e5cb-45f5-b144-5e8581327dd2.png">


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken" : "JWT Token"
}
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
                "isbn": 9292929,
                "title": null,
                "author": "누굴까용용용99",
                "imageUrl": "http://image.yes24.com/goods/102360203/XL",
                "category": "역사/지리/관광",
                "hasMyBookcase": false
            },
            {
                "isbn": 19101,
                "title": null,
                "author": "김보배배배배99",
                "imageUrl": "http://image.yes24.com/goods/102360203/XL",
                "category": "문학",
                "hasMyBookcase": false
            },
            {
                "isbn": 123429999,
                "title": null,
                "author": "김보배배배배2",
                "imageUrl": "http://image.yes24.com/goods/103288393/XL",
                "category": "철학/심리학/윤리학",
                "hasMyBookcase": false
            },
            {
                "isbn": 901,
                "title": null,
                "author": "김보배배배배7",
                "imageUrl": "http://image.yes24.com/goods/102360203/XL",
                "category": "예술",
                "hasMyBookcase": false
            },
            {
                "isbn": 412342999,
                "title": null,
                "author": "김보배배배배4",
                "imageUrl": "http://image.yes24.com/goods/103288393/XL",
                "category": "사회과학",
                "hasMyBookcase": false
            },
            {
                "isbn": 612342999,
                "title": null,
                "author": "김보배배배배5",
                "imageUrl": "http://image.yes24.com/goods/103288393/XL",
                "category": "순수과학",
                "hasMyBookcase": false
            },
            {
                "isbn": 12349999,
                "title": null,
                "author": "김보배배배배",
                "imageUrl": "http://image.yes24.com/goods/103288393/XL",
                "category": "그 외",
                "hasMyBookcase": false
            },
            {
                "isbn": 512342999,
                "title": null,
                "author": "김보배배배배3",
                "imageUrl": "http://image.yes24.com/goods/103288393/XL",
                "category": "종교",
                "hasMyBookcase": false
            },
            {
                "isbn": 9101,
                "title": null,
                "author": "김보배배배배8",
                "imageUrl": "http://image.yes24.com/goods/102360203/XL",
                "category": "어학",
                "hasMyBookcase": false
            },
            {
                "isbn": 90,
                "title": null,
                "author": "김보배배배배6",
                "imageUrl": "http://image.yes24.com/goods/102360203/XL",
                "category": "기술과학",
                "hasMyBookcase": false
            }
        ]
    }
}
```
