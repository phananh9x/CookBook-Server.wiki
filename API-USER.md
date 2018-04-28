# Login
POST : https://cookbook-server.herokuapp.com/users/sign_in
```
{
"email" : "phananh123qqq@gmail.com",
"password" : "123123qqq"
}
```
result=>>
```
{
    "statusCode": 200,
    "result": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InBoYW5hbmgxMjNxcXFAZ21haWwuY29tIiwiZnVsbE5hbWUiOiJQaGFuIGFuaCIsIl9pZCI6IjVhYWE0MTU1YjM4Yjg3MjBjODAxNWM1MCIsImlhdCI6MTUyMzQ2MjMwNX0.opgP3SjcAYe5WKu7q1N_kENJrYtR-mcq2I5D6gZXIQc",
        "fullName": "Phan anh",
        "_id": "5aaa4155b38b8720c8015c50",
        "email": "phananh123qqq@gmail.com"
    }
}
```
# SignUp
POST : https://cookbook-server.herokuapp.com/users/register
```
{
"email" : "phananh123qqq@gmail.com",
"password" : "123123qqq"
"fullName" : "Phan Anh"
}
```
result=>>
```
{
    "_id": "5aaa4223b38b8720c8015c51",
    "email": "123",
    "fullName": "Phan anh",
    "created": "2018-03-15T09:51:31.117Z",
    "__v": 0
}
```

# Update
POST : https://cookbook-server.herokuapp.com/users/:userId/update

```
email:12
password:12
fullName:phan anh2
```

==>> sesult 
```
{
    "success": true,
    "results": {
        "created": "2018-04-28T05:46:53.300Z",
        "_id": "5ae40acdc169df1de4c8170c",
        "email": "12",
        "fullName": "phan anh2",
        "hash_password": "$2a$10$2cMcPpVw9VIqiDh6CWedx.SIfiy3DJZ7W.csvI1GRNsT9flc0Ruqm",
        "__v": 0
    }
}
```
# Delete
POST : https://cookbook-server.herokuapp.com/users/:userId/delete

```
{
    "success": true,
    "results": {
        "created": "2018-04-15T06:41:53.675Z",
        "_id": "5ad2f431352333001429eec0",
        "email": "123@gmail.com",
        "fullName": "phan anh",
        "hash_password": "$2a$10$r.18cYBRDKp4AwnA8yDrV.NUmYVzGfDUrPAbdsNk7GiVzKRNS0GSq",
        "__v": 0
    }
}
```