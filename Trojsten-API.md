# Account API

## Current account info
**Url**: https://login.trojsten.sk/api/me

**Method**: GET

### Request format: 
None

### Response format:

```js
{
    "id": user_id,
    "username": username,
    "email": user_email
}
```

# Submit API

## External submit

**Url**: https://www.ksp.sk/odovzdavanie/ajax/externy_submit/

**Method**: POST

### Request format:

```
{
  "token": token,
  "user": user_id,
  "points": points
}
```

_token_: string, must be registered in: https://www.ksp.sk/admin/old_submit/externalsubmittoken/add/

_user_id_: int, the ID of the user in DB

_points_: float

### Response format:
None

