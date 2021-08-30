# Authorization

All the methods below need Authorization header. Token is a valid JWT.

### Example

```json
Authorization: Bearer <token>
```

# Status

- `completed`
- `watching`
- `on-hold`
- `dropped`
- `planned`

# Get all movies
### `GET /api/list/movies/all`

Fetch the whole movie list.

### Request Body
| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response
```json
{
  "results": [
    {
      "movie_id": "78691097-d049-15e0-aff2-7d294b7c1914",
      "title": "The Movie",
      "studio": "Studio",
      "director": "Director",
      "writer": "Writer",
      "duration": 120,
      "year": 1995,
      "status": "completed",
      "score": 9,
      "start_date": "2021-08-17T19:00:00.000Z",
      "end_date": "2021-08-17T19:00:00.000Z",
      "created_on": "2021-08-17T22:51:36.000Z"
    },
    [...]
  ]
}
```

### Error Response
Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "movie_list_error",
      "message": "Couldn't find movies"
    }
  ]
}
```

# Get movies by status
### `GET /api/list/movies/<status>`

Fetch all movies with the [status](#status) specified.

### Request Body
| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response
```json
{
  "results": [
    {
      "movie_id": "5415f71f-e7c0-4f00-bdc3-fc415fb11f10",
      "isbn": "1234567891011",
      "title": "The Movie",
      "author": "Movie Author",
      "publisher": "Publisher",
      "pages": 350,
      "year": 1967,
      "status": "<status>",
      "score": 10,
      "start_date": "2021-08-05T21:00:00.000Z",
      "end_date": "2021-08-23T21:00:00.000Z",
      "created_on": "2021-08-27T06:44:56.000Z"
    },
    [...]
  ]
}
```

### Error Response
Notice that this isn't the only possible error.

```json
{
  "errors": [
    {
      "name": "movie_list_error",
      "message": "Couldn't find movies"
    }
  ]
}
```

# Create movie
### `POST /api/list/movies/add`

Creates a new movie.

### Request Body
| Parameter  | Type   | Required | Other                                                   |
| ---------- | ------ | -------- | ------------------------------------------------------- |
| title      | string | `true`   | Max length: 255                                         |
| studio     | string | `true`   | Max length: 255                                         |
| director   | string | `true`   | Max length: 255                                         |
| writer     | string | `true`   | Max length: 255                                         |
| duration   | number | `true`   | Must be larger than 0                                   |
| year       | number | `true`   | Must be larger than 0                                   |
| status     | string | `true`   | See possible [statuses](#status)                        |
| start_date | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| end_date   | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| score      | number | `true`   | Between 0-10                                            |

### Success Response
```json
{
  "results": [
    {
      "name": "movie_added_to_list",
      "message": "Movie added to list"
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
      "name": "movie_list_error",
      "message": "Couldn't create movie"
    }
  ]
}
```

# Update movie
### `POST /api/list/movies/update/<movieId>`

Updates movie.

### Request Body
| Parameter  | Type   | Required | Other                                                   |
| ---------- | ------ | -------- | ------------------------------------------------------- |
| title      | string | `true`   | Max length: 255                                         |
| studio     | string | `true`   | Max length: 255                                         |
| director   | string | `true`   | Max length: 255                                         |
| writer     | string | `true`   | Max length: 255                                         |
| duration   | number | `true`   | Must be larger than 0                                   |
| year       | number | `true`   | Must be larger than 0                                   |
| status     | string | `true`   | See possible [statuses](#status)                        |
| start_date | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| end_date   | date   | `false`  | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date |
| score      | number | `true`   | Between 0-10                                            |

### Success Response
```json
{
  "results": [
    {
      "name": "movie_updated",
      "message": "Movie successfully updated"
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
      "name": "movie_list_error",
      "message": "Couldn't update movie"
    }
  ]
}
```

# Delete movie
### `DELETE /api/list/movies/delete/<movieId>`

Deletes a movie with an ID.

### Request Body
| Parameter | Type | Required | Other |
| --------- | ---- | -------- | ----- |
|           |      |          |       |

### Success Response
```json
{
  "results": [
    {
      "name": "movie_deleted",
      "message": "Movie deleted"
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
      "name": "movie_list_error",
      "message": "Couldn't find movie"
    }
  ]
}
```