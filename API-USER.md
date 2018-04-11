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