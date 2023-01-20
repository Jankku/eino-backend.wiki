# Authorization

All endpoints below need Authorization header. Token is a valid JWT.

## Example

```json
Authorization: Bearer <token>
```

# Get profile

### `GET /api/profile`

Fetch your own profile.

### Request Body

| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response (HTTP 200)

```json
{
  "user_id": "62d11ae1-2a51-40c8-b2a7-f253a526eb24",
  "username": "testuser",
  "registration_date": "2022-03-02T12:10:07.000Z",
  "stats": {
    "book": {
      "count": 10,
      "pages_read": 0,
      "score_average": 0.6,
      "score_distribution": [
        {
          "score": 0,
          "count": 9
        },
        {
          "score": 1,
          "count": 0
        },
        {
          "score": 2,
          "count": 0
        },
        {...}
      ]
    },
    "movie": {
      "count": 3,
      "watch_time": 0,
      "score_average": 1.3,
      "score_distribution": [
        {
          "score": 0,
          "count": 2
        },
        {
          "score": 1,
          "count": 0
        },
        {
          "score": 2,
          "count": 0
        },
        {...}
      ]
    }
  }
}
```

### Error Response

Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "profile_error",
      "message": "Error fetching user data"
    }
  ]
}
```

# Delete account

### `GET /api/profile/deleteaccount`

Removes the user account and all user generated content.

### Request Body

| Parameter | Type   | Required | Other           |
| --------- | ------ | -------- | --------------- |
| password  | string | `true`   | User's password |

### Success Response (HTTP 200)

```json
{
  "results": [
    {
      "name": "account_deleted",
      "message": "Account successfully deleted"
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
      "name": "profile_error",
      "message": "Incorrect password"
    }
  ]
}
```

# Generate share

### `GET /api/profile/share`

Generates a share ID for your profile.

### Request Body

| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response (HTTP 200)

```json
{
  "results": [
    {
      "share_id": "3486eb4e"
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
      "name": "profile_error",
      "message": "Couldn't share profile"
    }
  ]
}
```