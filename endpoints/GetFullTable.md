# Get full table

Gets all of the table info, name, comment, schema and its columns.

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/api/table/:tableName`

**Method** : `GET`

**Auth required** : Yes

| header key    | header value    | description                                |
| ------------- | --------------- | ------------------------------------------ |
| Authorization | BEARER jwtToken | access_token generated using `/auth/token` |

**Permissions required** : `api:select`

## Request

**type: url params**

```json
{
  "tableName": "someTable"
}
```

**Request Fields Description**

| key       | description                                    |
| --------- | ---------------------------------------------- |
| tableName | The name of the table that we need the info of |

## Response

```json
{
  "code": 200000,
  "message": "Table selected",
  "content": {
    "table_name": "string",
    "table_comment": "string",
    "table_schema": "string",
    "columns": [
      {
        "column_name": "string",
        "column_default": "string",
        "is_nullable": "string",
        "data_type": "string",
        "column_type": "string",
        "extra": "string",
        "column_comment": "string",
        "column_key": "string"
      }
    ]
  }
}
```

**Response Fields Description**

| key     | description           |
| ------- | --------------------- |
| code    | result code           |
| message | result message        |
| content | The full table result |

**Response codes**

- If response is success, http **status** will be **200** and **code** in body will be **200000**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
