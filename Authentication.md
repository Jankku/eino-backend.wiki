# Authorization

These endpoints don't need `Authorization` header.

# Register

### `POST /api/auth/register`

Registers a new user.

### Request Body

| Parameter | Type   | Required | Other                               |
| --------- | ------ | -------- | ----------------------------------- |
| username  | string | `true`   | Length: 3-255                       |
| password  | string | `true`   | Length: 8-255, passwords must match |
| password2 | string | `true`   | Length: 8-255, passwords must match |

### Success Response (HTTP 200)

```json
{
  "results": [
    {
      "name": "user_registered",
      "message": "<username>"
    }
  ]
}
```

### Error Response

Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "username_exists",
      "message": "Username already exists"
    }
  ]
}
```

# Login

### `POST /api/auth/login`

Login with an existing user.

### Request Body

| Parameter | Type   | Required | Other         |
| --------- | ------ | -------- | ------------- |
| username  | string | `true`   | Length: 3-255 |
| password  | string | `true`   | Length: 8-255 |

### Success Response (HTTP 200)

```json
{
  "accessToken": "<token here>",
  "refreshToken": "<token here>"
}
```

### Error Response

Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "authentication_error",
      "message": "User not found"
    }
  ]
}
```

# Refresh token

### `POST /api/auth/refreshtoken`

Fetch new access token.

### Request Body

| Parameter    | Type   | Required | Other               |
| ------------ | ------ | -------- | ------------------- |
| refreshToken | string | `true`   | Valid refresh token |

### Success Response (HTTP 200)

```json
{
  "accessToken": "<token here>"
}
```

### Error Response

Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "jwt_refresh_error",
      "message": "invalid signature"
    }
  ]
}
```
