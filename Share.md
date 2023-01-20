# Authorization

Not required.

# Get share image

### `GET /api/share/<id>`

### Request Body

| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response (HTTP 200)

The image with `Content-Type` header set as `image/png`.

### Error Response

Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "share_error",
      "message": "Couldn't find share"
    }
  ]
}
```