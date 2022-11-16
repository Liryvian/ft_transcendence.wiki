## DOCKER

    // execute bash in interactive mode in specified container
    docker exec -it <container_ID/name> /bin/bash

    // leave bash in container
    \q

    // Build images in parallel
    docker-compose build --parallel

    // remove older version of image
    docker-compose up --remove-orphans

    // removes all images and containers
    docker system prune -af

    // Update images to reflect newest changes
    docker-compose up -d --build

    // Check if container is running
    docker exec -it <container-ID> /bin/bash

    // Check which containers are running
    docker ps

    // Exit docker
    exit

## POSTGRES

    // Check version of psql
    psql -v

    // start psql and enter specif db as a specific username
    psql -d <name of database> -U <username>

    // display tables
    \dt

    // display table contents
    \d <table name>

    // Show users in a db
    SELECT rolname FROM pg_roles

    // check database is up and running and ready to connect
    // Postgres - testing database connection in bash
    pg_isready -d <dbname> -h <dbhost> -p <port> -U <user>

    // Check if a database is running
    pg_ctl status

## GIT

**Create new repository on the command line**

    git init
    git branch -M main
    git remote add origin git@github.com:Liryvian/ft_transcendence.git
    git push -u origin main

**or push an existing repository from the command line**

    git remote add origin git@github.com:Liryvian/ft_transcendence.git
    git branch -M main
    git push -u origin main


