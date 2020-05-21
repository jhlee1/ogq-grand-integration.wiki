https://github.com/jhlee1/what-should-i-eat-telegram-bot

# 인증관련
- 로그인 후 받은 토큰을 헤더에 추가하면됩니다.
ex) `Authorization: Bearer asdfasdadas`

## 회원가입
- Request:

```
POST /auth/signup

{
	"email" : "joolee@ogqcorp.com",
	"password": "password"	
}
```

- Response:
```
{
  "message" : "텔레그램에서 인증하세요"
}
```

## 로그인
- Request:

```
POST /auth/login
{
	"email" : "joolee@ogqcorp.com",
	"password": "password"
}
```

- Response:


```
{
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb29sZWVAb2dxY29ycC5jb20iLCJyb2xlcyI6WyJST0xFX1VTRVIiXSwidXNlcklkIjoiNWVjNGU2YjgwMTkyMjkwNTNhMGVkYTY4IiwiaXNzIjoiYW5qYWpycWh0IiwiaWF0IjoxNTkwMDI1MjE3LCJleHAiOjE1OTAwMjg4MTd9.oSEMWJ9s1mmYyEn8hGlIn7enKl2l9f_yWYU3jqAVm8A"
}
```

# 법카

## 법카리스트
- Request:
```
GET /corporateCards

```
- Response:
```
[
    {
        "cardNum": 1,
        "name": "이주한",
        "borrowed": false
    },
    {
        "cardNum": 2,
        "name": "이주한",
        "borrowed": true
    }
]
```

## 법카사용
- Request:

```
PUT /corporateCards/use
{ "cardNum" : 2}
```

- Response:
```
{
    "borrowed": true
}
```

## 법카반납
- Request

```
PUT /corporateCards/putBack
{"cardNum" : 2}
```

- Response:
```
{
    "returned": true
}
```


