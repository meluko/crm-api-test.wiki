
# crm-api-test  
## The Agile Monkeys CRM API Test
- [Brief description](#brief-description) 
- [Development bootstrapping](#development-bootstrapping) 
  * [Generate self-signed certificates](#generate-self-signed-certificates)
  * [Build nodemon image](#build-nodemon-image)
  * [Run composed container](#run-composed-container)
  * [Run migrations and seeds](#run-migrations-and-seeds)
- [Initial admin user](#initial-admin-user)
- [Testing](#testing)
- [API endpoints](#api-endpoints)
  * [Customer](#customer)
  * [User](#user)
  * [Image/Photo upload](#imagephoto-upload)
  
## Brief description

Implementation of a customer management API. 

(This document will be incrementally grow along with the project itself.)

## Development bootstrapping
This project contains some files to help you start developing. Feel
free to contribute!

You can launch the whole solution (api + db) using docker-compose. 
Internally, nodemon module will look for changes in your code and 
reload the server as needed. However, you can modify config files
to use another database and launch the api using node installed in
your host machine. 
Follow next steps to setup the server using docker compose

#### Generate self-signed certificates
First, you will need keys to serve your api using http. This script
 will create them if needed and place it in **keys** directory
```shell script
  dev/scripts/generate-keys.sh
```

#### Build nodemon image
In this step we build a docker image that runs nodemon. By default
It starts index.js at project's root directory.

```shell script
  dev/scripts/build-docker-image.sh
```

#### Run composed container
After your docker image is built, you can launch your api using docker-compose
**Note** it will take a while the first time as it installs all needed npm dependencies
```shell script
    docker-compose -f dev/docker/docker-compose.yml up
```

#### Run migrations and seeds 
Once server and database are ready, a database schema is needed, as well
as a first Admin user. 
The next script creates all database schema and seeds your first user.
Provide your github's account username as an environment variable to do so. 

```shell script
  GITHUB_USER=<your-user> dev/scripts/setup-database.sh
``` 

### Api endpoints

(See a well formatted and detailed api endpoints at doc/api-specs.yaml)

#### Customer
- **GET /api​/v1​/customer​/{customerId}** Returns information of a stored customer by its id
- **PUT ​/api​/v1​/customer​/{customerId}** Updates existing customer
- **DELETE /api​/v1​/customer​/{customerId}** Deletes existing customer
- **GET /api​/v1​/customer** Get a list of stored customers
- **POST /api​/v1​/customer** Create a new customer

#### User
- **GET[​/api​/v1​/user​/{userId}** Returns information of a stored user by its userId
- **PUT[​/api​/v1​/user​/{userId}** Update existing user by its userId.
- **DELETE[​/api​/v1​/user​/{userId}** Deletes existing user
- **GET[​/api​/v1​/user** Get a list of stored users
- **POST[​/api​/v1​/user** Create a new user

#### Image/Photo upload
- **GET[/api/v1/image/imageId]** returns an uploaded image
- **POST[/api/v1/image]** Uploads an image. Returns its metadata (id and path)
