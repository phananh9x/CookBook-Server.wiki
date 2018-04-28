# Get image (:imageId)
GET : https://cookbook-server.herokuapp.com/image/5ae41291f5a15030b8c530bc
```
{
    "success": true,
    "results": {
        "_id": "5ae41291f5a15030b8c530bc",
        "fieldname": "file",
        "originalname": "gitlab-stacked_wm_no_bg-300x300.png",
        "encoding": "7bit",
        "destination": "public/images/uploads",
        "filename": "file-1524896401110",
        "path": "images/uploads/file-1524896401110",
        "size": 15765,
        "__v": 0
    }
}
```
URL PATH REAL :https://cookbook-server.herokuapp.com/images/uploads/file-1524896401110


CREATE : https://cookbook-server.herokuapp.com/image/
```
{file : gitlab-stacked_wm_no_bg-300x300.png}
```
Result  ==>>

```
{
    "success": true,
    "results": {
        "_id": "5ae41291f5a15030b8c530bc",
        "fieldname": "file",
        "originalname": "gitlab-stacked_wm_no_bg-300x300.png",
        "encoding": "7bit",
        "destination": "public/images/uploads",
        "filename": "file-1524896401110",
        "path": "images/uploads/file-1524896401110",
        "size": 15765,
        "__v": 0
    }
}
```

URL PATH REAL :https://cookbook-server.herokuapp.com/images/uploads/file-1524896401110