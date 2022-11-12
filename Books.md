# Authorization

All endpoints below need Authorization header. Token is a valid JWT.

## Example

```json
Authorization: Bearer <token>
```

# Status

- `completed`
- `reading`
- `on-hold`
- `dropped`
- `planned`

# Get all books
### `GET /api/list/books/all`

Fetch the whole book list.

### Request Body
| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response (HTTP 200)
```json
{
  "results": [
    {
      "book_id": "5415f71f-e7c0-4f00-bdc3-fc415fb11f10",
      "isbn": "1234567891011",
      "title": "The Book",
      "author": "Book Author",
      "publisher": "Publisher",
      "pages": 350,
      "year": 1967,
      "status": "completed",
      "score": 10,
      "start_date": "2021-08-05T21:00:00.000Z",
      "end_date": "2021-08-23T21:00:00.000Z",
      "created_on": "2021-08-27T06:44:56.000Z"
    },
    {...}
  ]
}
```

### Error Response
Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "book_list_error",
      "message": "Couldn't find books"
    }
  ]
}
```

# Get books by status
### `GET /api/list/books/<status>`

Fetch all books with the [status](#status) specified.

### Request Body
| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response (HTTP 200)
```json
{
  "results": [
    {
      "book_id": "5415f71f-e7c0-4f00-bdc3-fc415fb11f10",
      "isbn": "1234567891011",
      "title": "The Book",
      "author": "Book Author",
      "publisher": "Publisher",
      "pages": 350,
      "year": 1967,
      "status": "<status>",
      "score": 10,
      "start_date": "2021-08-05T21:00:00.000Z",
      "end_date": "2021-08-23T21:00:00.000Z",
      "created_on": "2021-08-27T06:44:56.000Z"
    },
    {...}
  ]
}
```

### Error Response
Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "book_list_error",
      "message": "Couldn't find books"
    }
  ]
}
```

# Search
### `GET /api/list/books/search?query=<query>`

Searches books with query.

### Request Body
| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response (HTTP 200)
```json
{
  "results": [
    {
      "book_id": "5415f71f-e7c0-4f00-bdc3-fc415fb11f10",
      "title": "The Book",
      "author": "Book Author",
      "publisher": "Publisher",
      "score": 10
    },
    {...}
  ]
}
```

### Error Response

There aren't errors. If no books are found the return value is an empty array.

```json
{
  "results": []
}
```

# Create book
### `POST /api/list/books/add`

Creates a new book.

### Request Body
| Parameter  | Type   | Required | Other                                                   |
| ---------- | ------ | -------- | ------------------------------------------------------- |
| isbn       | string | `true`   | Max length: 255                                         |
| title      | string | `true`   | Max length: 255                                         |
| author     | string | `true`   | Max length: 255                                         |
| publisher  | string | `true`   | Max length: 255                                         |
| pages      | number | `true`   | Must be larger than 0                                   |
| year       | number | `true`   | Must be larger than 0                                   |
| status     | string | `true`   | See possible [statuses](#status)                        |
| start_date | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| end_date   | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| score      | number | `true`   | Between 0-10                                            |

### Success Response (HTTP 200)
```json
{
  "results": [
    {
      "name": "book_added_to_list",
      "message": "Book added to list"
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
      "name": "book_list_error",
      "message": "Couldn't create book"
    }
  ]
}
```

# Update book
### `POST /api/list/books/update/<bookId>`

Updates book.

### Request Body
| Parameter  | Type   | Required | Other                                                   |
| ---------- | ------ | -------- | ------------------------------------------------------- |
| isbn       | string | `true`   | Max length: 255                                         |
| title      | string | `true`   | Max length: 255                                         |
| author     | string | `true`   | Max length: 255                                         |
| publisher  | string | `true`   | Max length: 255                                         |
| pages      | number | `true`   | Must be larger than 0                                   |
| year       | number | `true`   | Must be larger than 0                                   |
| status     | string | `true`   | See possible [statuses](#status)                        |
| start_date | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| end_date   | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| score      | number | `true`   | Between 0-10                                            |

### Success Response (HTTP 200)
```json
{
  "results": [
    {
      "book_id": "5415f71f-e7c0-4f00-bdc3-fc415fb11f10",
      "isbn": "1234567891011",
      "title": "The Book",
      "author": "Book Author",
      "publisher": "Publisher",
      "pages": 350,
      "year": 1967,
      "status": "<status>",
      "score": 10,
      "start_date": "2021-08-05T21:00:00.000Z",
      "end_date": "2021-08-23T21:00:00.000Z",
      "created_on": "2021-08-27T06:44:56.000Z"
    }
  ]
}
```

### Error Response (HTTP 403|422|500)
Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "book_list_error",
      "message": "Couldn't update book"
    }
  ]
}
```

# Delete book
### `DELETE /api/list/books/delete/<bookId>`

Deletes a book.

### Request Body
| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response (HTTP 200)
```json
{
  "results": [
    {
      "name": "book_deleted",
      "message": "Book deleted"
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
      "name": "book_list_error",
      "message": "Couldn't find book"
    }
  ]
}
```