# Get all tables

Gets the database tables.

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/api/table`

**Method** : `GET`

**Auth required** : Yes

| header key    | header value    | description                                |
| ------------- | --------------- | ------------------------------------------ |
| Authorization | BEARER jwtToken | access_token generated using `/auth/token` |

**Permissions required** : `api:select`

## Response

```json
{
  "code": 200000,
  "message": "Tables selected",
  "content": [
    {
      "table_name": "string",
      "table_schema": "string",
      "table_comment": "string"
    }
  ]
}
```

**Response Fields Description**

| key     | description     |
| ------- | --------------- |
| code    | result code     |
| message | result message  |
| content | The tables list |

**Response codes**

- If response is success, http **status** will be **200** and **code** in body will be **200000**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
