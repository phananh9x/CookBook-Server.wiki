# GET

Get: https://cookbook-server.herokuapp.com/category/
```
[
    {
        "created": "2018-03-15T17:02:32.243Z",
        "_id": "5aaaa1c58e73fd260c77e894",
        "name": "Ăn Sáng",
        "image": "https://www.cooky.vn/Content/img/cate/recipe19711-636283930080207292.jpg"
    },
    {
        "created": "2018-03-15T17:00:23.044Z",
        "_id": "5aaaa6a709dfdc2734c19e0e",
        "name": "Ăn Vặt",
        "image": "https://www.cooky.vn/Content/img/cate/recipe20259-636322627940948264.jpg",
        "__v": 0
    },
    {
        "created": "2018-03-15T17:00:56.324Z",
        "_id": "5aaaa6c809dfdc2734c19e0f",
        "name": "Khai vị",
        "image": "https://www.cooky.vn/Content/img/cate/recipe19494-636274205695226444.jpg",
        "__v": 0
    },
    {
        "created": "2018-03-15T17:01:21.421Z",
        "_id": "5aaaa6e109dfdc2734c19e10",
        "name": "Món chay",
        "image": "https://www.cooky.vn/Content/img/cate/recipe19009-636231824356818385.jpg",
        "__v": 0
    },
    {
        "created": "2018-03-15T17:02:07.405Z",
        "_id": "5aaaa70f09dfdc2734c19e11",
        "name": "Món chính",
        "image": "https://www.cooky.vn/Content/img/cate/recipe19886-636296080044257040.jpg",
        "__v": 0
    }
]
```
# Create
POST: https://cookbook-server.herokuapp.com/category/create
```
{
    "name": "Món chính",
    "image": "https://www.cooky.vn/Content/img/cate/recipe19886-636296080044257040.jpg"
}
```
Result =>>

```
{
    "_id": "5aaaa70f09dfdc2734c19e11",
    "name": "Món chính",
    "image": "https://www.cooky.vn/Content/img/cate/recipe19886-636296080044257040.jpg",
    "created": "2018-03-15T17:02:07.405Z",
    "__v": 0
}
```

# Update
POST: https://cookbook-server.herokuapp.com/category/:categoryId/update
```
{
    "name": "trà sửa1",
    "image": "https://www.cooky.vn/Content/img/cate/recipe19886-636296080044257040.jpg"
}
```
Result =>>

```
{
    "success": true,
    "results": {
        "created": "2018-04-28T05:55:45.845Z",
        "_id": "5ae40ce111b1e21e6c388203",
        "name": "trà sửa1",
        "image": "https://www.cooky.vn/Content/img/cate/recipe19886-636296080044257040.jpg",
        "__v": 0
    }
}
```


# Delete
POST: https://cookbook-server.herokuapp.com/category/:categoryId/delete
Result =>>

```
{
    "success": true,
    "results": {
        "created": "2018-04-28T05:55:45.845Z",
        "_id": "5ae40ce111b1e21e6c388203",
        "name": "trà sửa1",
        "image": "https://www.cooky.vn/Content/img/cate/recipe19886-636296080044257040.jpg",
        "__v": 0
    }
}
```