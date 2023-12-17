Release with v0.4

# Login

`POST` `/api/v1/security/login`

## Body 

```json
{
    "username": "yupotapov"
}
```

## Response

```json
{
    "expiredAt": "2023-12-18T02:48:47.282349+04:00",
    "name": "Yury"
}
```

# Confirm (code from Telegram)

`POST` `/api/v1/security/code`

## Body

```json
{
    "code": 7759
}
```

## Response 

```json
{
    "username": "yupotapov"
}
```
> And Set Cookie AUTH


# Profile

`GET` `/api/v1/profile`

## Response

```json
{
    "username": "yupotapov"
}
```

# Logout

`POST` `/api/v1/logout`

## Response

```json
{
    "status": "ok"
}
```


