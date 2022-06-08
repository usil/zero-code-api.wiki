# Get full table

Gets all of the table info, name, comment, schema and its columns.

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/api/zero-code/raw-query`

**Method** : `POST`

**Auth required** : Yes

| header key    | header value    | description                                |
| ------------- | --------------- | ------------------------------------------ |
| Authorization | BEARER jwtToken | access_token generated using `/auth/token` |

**Permissions required** : `OAUTH2_global:*`

## Request

**type: body**

```json
{
  "dbQuery": "SELECT * FROM ..."
}
```

**Request Fields Description**

| key     | description             |
| ------- | ----------------------- |
| dbQuery | The sql query statement |

## Response

```json
{
  "code": 200000,
  "message": "Raw query executed",
  "content": []
}
```

**Response Fields Description**

| key     | description                                                                     |
| ------- | ------------------------------------------------------------------------------- |
| code    | result code                                                                     |
| message | result message                                                                  |
| content | The result of the query execution, it will vary depending of the executed query |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200000**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 400001 | dbQuery was not send  |
