Release with v0.4

# Security

## Login

`POST` `/api/v1/security/login`

### Body 

```json
{
    "username": "yupotapov"
}
```

### Response

```json
{
    "expiredAt": "2023-12-18T02:48:47.282349+04:00",
    "name": "Yury"
}
```

## Confirm (code from Telegram)

`POST` `/api/v1/security/code`

### Body

```json
{
    "code": 7759
}
```

### Response 

```json
{
    "username": "yupotapov"
}
```
> And Set Cookie AUTH


## Profile

`GET` `/api/v1/profile`

### Response

```json
{
    "username": "yupotapov"
}
```

## Logout

`POST` `/api/v1/logout`

### Response

```json
{
    "status": "ok"
}
```

# Users

## List

`GET` `/api/v1/users?limit=30&page=1`

### Response

```json
{
    "entries": [
        {
            "ID": 20,
            "ChatID": 3,
            "Username": "yupotapov12",
            "Name": "Yury",
            "TelegramActive": true,
            "JiraActive": false,
            "Role": "user_role"
        },
        {
            "ID": 21,
            "ChatID": 4,
            "Username": "yupotapov12",
            "Name": "Yury",
            "TelegramActive": true,
            "JiraActive": false,
            "Role": "user_role"
        }
    ],
    "total": 40
}
```

## Grant Admin Rule

`POST` `/api/v1/users/grant/:id`

### Response 

```json
{
    "ID": 18,
    "ChatID": 1,
    "Username": "yupotapov12",
    "Name": "Yury",
    "TelegramActive": true,
    "JiraActive": false,
    "Role": "admin_role"
}
```

## Revoke Admin Rule

`POST` `/api/v1/users/revoke/:id`

### Response 

```json
{
    "ID": 18,
    "ChatID": 1,
    "Username": "yupotapov12",
    "Name": "Yury",
    "TelegramActive": true,
    "JiraActive": false,
    "Role": "user_role"
}
```
## Delete User

`DELETE` `/api/v1/users/:id`

### Response 

```json
{
    "ID": 18,
    "ChatID": 1,
    "Username": "yupotapov12",
    "Name": "Yury",
    "TelegramActive": true,
    "JiraActive": false,
    "Role": "user_role"
}
```



