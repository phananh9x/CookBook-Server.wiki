# Get image (:imageId)
GET : https://cookbook-server.herokuapp.com/image/5ae6883e81fa6000144a5e0b
```
{
    "success": true,
    "results": {
        "_id": "5ae6883e81fa6000144a5e0b",
        "fieldname": "file",
        "originalname": "Untitled1.png",
        "encoding": "7bit",
        "destination": "public/images/uploads",
        "filename": "file-1525057597659-Untitled1.png",
        "path": "images/uploads/file-1525057597659-Untitled1.png",
        "size": 118479,
        "__v": 0
    }
}
```
URL PATH REAL :https://cookbook-server.herokuapp.com/images/uploads/file-1525057597659-Untitled1.png


POST : https://cookbook-server.herokuapp.com/image/
```
{file : gitlab-stacked_wm_no_bg-300x300.png}
```
Result  ==>>

```
{
    "success": true,
    "results": {
        "_id": "5ae6883e81fa6000144a5e0b",
        "fieldname": "file",
        "originalname": "Untitled1.png",
        "encoding": "7bit",
        "destination": "public/images/uploads",
        "filename": "file-1525057597659-Untitled1.png",
        "path": "images/uploads/file-1525057597659-Untitled1.png",
        "size": 118479,
        "__v": 0
    }
}
```

URL PATH REAL :https://cookbook-server.herokuapp.com/images/uploads/file-1525057597659-Untitled1.png