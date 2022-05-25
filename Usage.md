# Usage

## Data base

For the moment eventhos works with a mysql database using knex, you should pass your database information in the environment variables.

## Environment variables

First put the following env variables.

| Variable             | Description                            |
| -------------------- | -------------------------------------- |
| `DATA_BASE_NAME`     | Data base name                         |
| `DATA_BASE_HOST`     | Data base host                         |
| `DATA_BASE_PORT`     | Data base port                         |
| `DATA_BASE_USER`     | Data base port                         |
| `DATA_BASE_PASSWORD` | Data base password                     |
| `PORT`               | Application port                       |
| `JWT_SECRET`         | The jwt secret to generate tokens      |
| `CRYPTO_KEY`         | The crypto secret to encrypt           |
| `SWAGGER_EMAIL`      | The email to show in the swagger docs  |
| `SWAGGER_URL`        | A page url to show in the swagger docs |
| `SWAGGER_NAME`       | The name to show in the swagger docs   |
| `LOG_FILE_PATH`      | Use a file for the logs                |
| `LOG_LEVEL`          | Set the logger level                   |

## Usage For Development

First run `npm install`. To start development run `npm run dev`.

## Usage For Production

For production you should build your app `npm run build` will create a dist file. Then run `npm start`.

## Accessing the endpoints

You can look for a complete swagger documentation of every auto generated endpoint for your database going to `/api/docs`.

| Method | Endpoint                  | Description                               |
| ------ | ------------------------- | ----------------------------------------- |
| GET    | `/api/<table_name>`       | Get all table rows                        |
| POST   | `/api/<table_name>`       | Create a new route                        |
| GET    | `/api/<table_name>/:id`   | Get one row from the table given an id    |
| PUT    | `/api/<table_name>/:id`   | Update one row from the table given an id |
| DELETE | `/api/<table_name>/:id`   | Delete one row from the table given an id |
| POST   | `/api/<table_name>/query` | Query the table data                      |

_It is preferable that every table primary key to be named id_

### Video guide

:video_camera: [video](https://drive.google.com/file/d/1e042nj9VJcx-0yAeb-AUfP665r9UQpwL/view?usp=sharing)

## The query endpoint

Using a `POST` method in `/api/<table_name>/query` you will be able your query the table data.

In the body you should send an object:

| Key     | Endpoint                                             | Type       |
| ------- | ---------------------------------------------------- | ---------- |
| filters | An array of filters                                  | `Filter[]` |
| fields  | An array of the columns that you want to be returned | `string[]` |

### The filter object

| Key       | Endpoint                                                      | Type      |
| --------- | ------------------------------------------------------------- | --------- |
| column    | The name of the column to filter by                           | `string`  |
| value     | The column value                                              | `any`     |
| operation | What operation of comparison do you want the where to preform | `string`  |
| negate    | Negate the operation Example: `notWhere`                      | `boolean` |
| operator  | Use `and` or `or` logical operator                            | `string`  |

### Supported operations

The supported operations are: `'<' | '>' | '=' | '<=' | '>=' | '<>' | 'in' | 'between' | 'null'`.

### Pagination

By default the pagination is enabled. To disable it send in the query `/api/<table_name>/query?pagination=false`. You can also send `itemsPerPage` and `pageIndex`.

### Example

You should watch this :video_camera: [video](https://drive.google.com/file/d/1Pcq17LZPCM1mhMhhYXq-D2L432alR5Ga/view?usp=sharing)

## Occulting columns

You can decide to not show some columns of a table using the `tables-settings.json`. For example:

```json
{
  "payment": ["id", "userLastName", "userFullName"]
}
```

This will only show the id, userLastName and userFullName columns of the payment table.
