# Get 
https://cookbook-server.herokuapp.com/comment/:foodId
```
{
    "success": true,
    "results": [
        {
            "created": "2018-05-02T15:54:21.300Z",
            "_id": "5ae9df2d6e75ca001488943d",
            "content": "hay nha",
            "username": "phananh123qqq@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "image": "https://s1.bloganchoi.com/wp-content/uploads/2017/05/10.jpg",
            "__v": 0
        },
        {
            "created": "2018-05-02T15:57:35.994Z",
            "_id": "5ae9dfef6e75ca001488943e",
            "content": "đẹp nha",
            "username": "phananh123qqq@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "image": "https://s1.bloganchoi.com/wp-content/uploads/2017/05/10.jpg",
            "__v": 0
        },
        {
            "created": "2018-05-02T16:05:17.055Z",
            "_id": "5ae9e1bd6e75ca001488943f",
            "content": "món này dễ làm!",
            "username": "phananh123qqq1@gmail.com",
            "foodId": "5aad4ab4eebf249328b4a48a",
            "image": "https://i1.wp.com/www.winhelponline.com/blog/wp-content/uploads/2017/12/user.png?resize=256%2C256&quality=100",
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
        "_id": "5ae9e6447ce410321c4a674a",
        "content": "hay nha!!!",
        "foodId": "5aad4ab4eebf249328b4a48a",
        "username": "phananh123qqq@gmail.com",
        "image": "https://s1.bloganchoi.com/wp-content/uploads/2017/05/10.jpg",
        "created": "2018-05-02T16:24:36.003Z",
        "__v": 0
    }
}
```
