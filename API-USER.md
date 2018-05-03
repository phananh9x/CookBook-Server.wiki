# Get info
GET: https://cookbook-server.herokuapp.com/users/:userId/info
==>>
```
{
    "success": true,
    "results": [
        {
            "created": "2018-03-15T09:48:05.877Z",
            "_id": "5aaa4155b38b8720c8015c50",
            "email": "phananh123qqq@gmail.com",
            "fullName": "Nhat Anh",
            "gender": true,
            "phone": "0989888888",
            "bithday": "2018-03-15T09:48:05.877Z",
            "address": "97 Man thien quan 9 tp Ho Chi Minh",
            "__v": 0,
            "birthday": "1996-12-12T00:00:00.000Z",
            "image": "https://s1.bloganchoi.com/wp-content/uploads/2017/05/10.jpg"
        }
    ]
}
```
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
    "success": true,
    "results": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InBoYW5hbmgxMjNxcXFAZ21haWwuY29tIiwiZnVsbE5hbWUiOiJOaGF0IEFuaCIsIl9pZCI6IjVhYWE0MTU1YjM4Yjg3MjBjODAxNWM1MCIsInBob25lIjoiMDk4OTg4ODg4OCIsImFkZHJlc3MiOiI5NyBNYW4gdGhpZW4gcXVhbiA5IHRwIEhvIENoaSBNaW5oIiwiZ2VuZGVyIjp0cnVlLCJiaXJ0aGRheSI6IjE5OTYtMTItMTJUMDA6MDA6MDAuMDAwWiIsImlhdCI6MTUyNTI3NDUxOH0.SWxNngIwIhIOlb-XncrwQwfUrLOT0ijc8zFqoa3W2y4",
        "fullName": "Nhat Anh",
        "_id": "5aaa4155b38b8720c8015c50",
        "email": "phananh123qqq@gmail.com",
        "phone": "0989888888",
        "address": "97 Man thien quan 9 tp Ho Chi Minh",
        "gender": true,
        "birthday": "1996-12-12T00:00:00.000Z",
        "image": "https://s1.bloganchoi.com/wp-content/uploads/2017/05/10.jpg"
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
    "success": true,
    "results": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImNyZWF0ZWQiOiIyMDE4LTA1LTAzVDAzOjMxOjM3LjA5MFoiLCJfaWQiOiI1YWVhODI5OTllNjViZTJmYTgzMGU4OWUiLCJlbWFpbCI6IjFAZ21haWwuY29tIiwiZnVsbE5hbWUiOiJwaGFuIGFuaCIsImltYWdlIjoiaHR0cHM6Ly9lbmNyeXB0ZWQtdGJuMC5nc3RhdGljLmNvbS9pbWFnZXM_cT10Ym46QU5kOUdjUnUtcjBtZi1QckhqZXE5dzFHSDFNTjZKdTFHTThaYkJsWFZaSVplM0dQMHE2RXVZcHYiLCJoYXNoX3Bhc3N3b3JkIjoiJDJhJDEwJFFaQm1sR3V3U3BZNTFsWXdIeThSZS5jbERuQUxFOUUvNGVoVzB3QlRIaEtDbTBCVmF0eTN5IiwiX192IjowfSwiaWF0IjoxNTI1MzE4MzIxfQ.ckxYiHhBrh1X-poOMa1mi-il-2MnfBQsZT5G63FHuaM",
        "fullName": "Phan Anh",
        "_id": "5aea82999e65be2fa830e89e",
        "email": "phananh123qqq@gmail.com",
        "image": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRu-r0mf-PrHjeq9w1GH1MN6Ju1GM8ZbBlXVZIZe3GP0q6EuYpv"
    }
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
        "fullName": "phan anh2"
       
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