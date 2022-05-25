# Security

To secure endpoints and generate users, clients and their respective credentials we use the [oauth2-starter library](https://github.com/usil/nodeboot-oauth2-starter/wiki). This library will create a `credentials.txt` file with the admin credentials. Take a look at that library to know the authentication endpoints.

Eventhos will create the authentication database in the same database that you passed for eventhos. In the environment variables you will also need to pass a jwt secret and a crypto secret.

Use the client id, secret and access token to manage the access of a system to certain events.

## Creating a new client to access the data of a table

Lets say that you just want to create a client that can only query a table name `persons`, if the table exist at the start of zero code it will be created automatically else you will need to create an application resource (all of this is in the node oauth2-starter library wiki). This application resource should be named exactly equal to the table name in this case `persons`.

The second step is to create a role that can use the `persons` application resource, (it is recommended to use the [UI](https://github.com/usil/zero-code-ui/wiki/CreateRoleGuide)) select the desired access options.

Finally create a client with the role that we just created, you will need to send the access_token to use the `person` table REST endpoint.
