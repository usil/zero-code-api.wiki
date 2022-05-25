# Refresh endpoints

Refresh the database CRUD endpoints.

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/api/zero-code/refresh`

**Method** : `POST`

**Auth required** : Yes

| header key    | header value    | description                                |
| ------------- | --------------- | ------------------------------------------ |
| Authorization | BEARER jwtToken | access_token generated using `/auth/token` |

**Permissions required** : `OAUTH2_global:*`

## Response

```json
{
  "code": 200000,
  "message": "Endpoints refreshed"
}
```

**Response Fields Description**

| key     | description    |
| ------- | -------------- |
| code    | result code    |
| message | result message |

**Response codes**

- If response is success, http **status** will be **200** and **code** in body will be **200000**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
