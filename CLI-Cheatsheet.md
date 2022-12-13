
## DOCKER:
### Execute bash in interactive mode in specified container
`docker exec -it <container_ID/name> /bin/bash`

### Leave bash in container
`\q`

### Remove older version of image 
`docker-compose up --remove-orphans`

### Removes all images and containers
`docker system prune -af`

###  Build initial image(s)
`docker-compose up --build`

###  Update images to reflect newest changes
`docker-compose up -d --build`

###  Build up to five images at the same time
`docker-compose build --parallel`

###  Check if container is running
`docker exec -it <container-ID> /bin/bash`

###  Check which containers are running
`docker ps`

###  Exit docker
`exit`

### Run a specific image
`docker run -dp 3000:3000 <image-id>`


## POSTGRES:
###  start psql and enter specific db and a specific username
`psql -d <name of database> -U <username>`

### display tables
`\dt`

### display table contents
`\d <table name>`

### Show users in a db
`SELECT rolname FROM pg_roles`

###  check database is up and running and ready to connect
###  [Postgres - testing database connection in bash](https://stackoverflow.com/questions/26911508/postgres-testing-database-connection-in-bash/44496546#44496546)
`pg_isready -d <dbname> -h <dbhost> -p <port> -U <user`>


## NESTJS

###  install cli tools globaly
`npm i -g @nestjs/cli`

### Create new project
`nest new [Project name]`
### then choose package manager “npm”

### Run scripts found in package.json
`npm run [script-name]`

### Run project in dev mode, refreshes after every save
`npm run start:dev`

### Create a new module, service and controller (directory)
A module can be seen as a new section
ex. Petstore API would have a module for cats, dogs, birds, etc
`nest generate (g) module user`<br>
`nest generate (g) service user`<br>
`nest generate (g) controller user`<br>
automatically adds imports to app.module.ts

###  Short version for performing the above together:
`nest g resource user`