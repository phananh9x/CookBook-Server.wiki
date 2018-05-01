# Get 
https://cookbook-server.herokuapp.com/comment/:foodId
```
{
    "success": true,
    "results": [
        {
            "created": "2018-04-30T16:49:30.245Z",
            "_id": "5ae7491a7ade20001487372a",
            "username": "phananh123qqq@gmail.com",
            "content": "Món này quá ngon 1 !!!!",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0
        },
        {
            "created": "2018-04-30T16:49:33.709Z",
            "_id": "5ae7491d7ade20001487372b",
            "username": "phananh123qqq@gmail.com",
            "content": "Món này quá ngon 1 !!!!",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0
        },
        {
            "created": "2018-04-30T16:49:28.344Z",
            "_id": "5ae749187ade200014873729",
            "username": "phananh123qqq@gmail.com",
            "content": "Cảm ơn công thức của bạn nha. Mình thích ớt chuông và nấm nên cho thêm vào nữa nè. Ngon lắm ạ",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0,
            "image": "http://via.placeholder.com/150x150"
        },
        {
            "created": "2018-05-01T08:39:12.034Z",
            "_id": "5ae827b03c7c8d00146d7dc6",
            "content": "hay quá",
            "username": "phananh123qqq@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0
        },
        {
            "created": "2018-05-01T08:39:19.606Z",
            "_id": "5ae827b73c7c8d00146d7dc7",
            "content": "hay quá hihihi",
            "username": "phananh123qqq@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0
        },
        {
            "created": "2018-05-01T08:45:42.951Z",
            "_id": "5ae829363c7c8d00146d7dc8",
            "content": "haha",
            "username": "phananh123qqq@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0
        },
        {
            "created": "2018-05-01T08:45:51.666Z",
            "_id": "5ae8293f3c7c8d00146d7dc9",
            "content": "haha",
            "username": "phananh123qqq@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0
        },
        {
            "created": "2018-05-01T08:46:12.518Z",
            "_id": "5ae829543c7c8d00146d7dca",
            "content": "hhihi",
            "username": "phananh123qqq@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "__v": 0
        }
    ]
}
```

# POST 
https://cookbook-server.herokuapp.com/comment/:foodId/create
```
content:Món này dễ làm
```
==>>
```
{
    "success": true,
    "results": {
        "_id": "5ae864ab4df4e51da8e0f043",
        "content": "Món này dễ làm",
        "foodId": "5aad4ab4eebf249328b4a48a",
        "username": "phananh123qqq@gmail.com",
        "created": "2018-05-01T12:59:23.297Z",
        "__v": 0
    }
}
```
