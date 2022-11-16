## CLI Cheatsheet


DOCKER:
// execute bash in interactive mode in specified container
docker exec -it <container_ID/name> /bin/bash

// remove older version of image### 
docker-compose up --remove-orphans

// removes all images and containers
docker system prune -af

// Update images to reflect newest changes
docker-compose up -d --build


POSTGRES:
// start psql and enter specific db and a specific username
psql -d <name of database> -U <username>

// display tables
\dt

// display table contents
\d <table name>

// Show users in a db
SELECT rolname FROM pg_roles

// check database is up and running and ready to connect
// [Postgres - testing database connection in bash](https://stackoverflow.com/questions/26911508/postgres-testing-database-connection-in-bash/44496546#44496546)
pg_isready -d <dbname> -h <dbhost> -p <port> -U <user>


NESTJS

// install cli tools globaly
npm i -g @nestjs/cli

// Create new project
nest new [Project name]
// then choose package manager “npm”

// Run scripts found in package.json
npm run [script-name]

// Run project in dev mode, refreshes after every save
npm run start:dev

// Create a new module, service and controller (directory)
// A module can be seen as a new section
// ex. Petstore API would have a module for cats, dogs, birds, etc
nest generate (g) module users
nest generate (g) service users
nest generate (g) controller users
// automatically adds imports to app.module.ts

// Short version for the above:
nest g resource

// install pipeValidator used in main.ts
npm i class-validator class-transformer
// add validators to the dto