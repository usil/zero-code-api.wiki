# zero-code-api 0.0.1-pre-alpha

Zero Code Api is low code platform to expose mysql database as a Restful Api wih endpoints ready to use. This is an alternative to these tools `strapi, nocodb, xmysql, dreamfactory, deployd`.

## Technologies used

- [expressjs](https://expressjs.com/)
- [knex](https://knexjs.org/)
- [swagger](https://swagger.io/)
- [mysql](https://www.mysql.com/)
- [oauth2-starter](https://github.com/usil/nodeboot-oauth2-starter/wiki)

## Features

- Ready to use restful CRUD operations
- Swagger portal to play with endpoints
- Automatic creation of authentication control data base

## Requirements

- nodejs >= 14

## How does it works?

Zero code will read your mysql database tables using knex then expose your data using endpoints and create an swagger documentation page. To se cure the application and create users, clients and generate tokens we use the [oauth2-starter](https://github.com/usil/nodeboot-oauth2-starter/wiki) library. Exposing diverse endpoints like `/auth/token` to generate your access token.

## Road map

- Nested relationships
- Improve swagger data types
- Blue and green for maintenance

## Contributors

<table>
  <tbody>
    <td>
      <img src="https://i.ibb.co/88Tp6n5/Recurso-7.png" width="100px;"/>
      <br />
      <label><a href="https://github.com/TacEtarip">Luis Huertas</a></label>
      <br />
    </td>
    <td>
      <img src="https://avatars0.githubusercontent.com/u/3322836?s=460&v=4" width="100px;"/>
      <br />
      <label><a href="http://jrichardsz.github.io/">JRichardsz</a></label>
      <br />
    </td>
  </tbody>
</table>
