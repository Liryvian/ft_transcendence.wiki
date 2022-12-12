## Node.js
Node.js® is an open-source, cross-platform JavaScript runtime environment. Node.js is designed to build scalable network applications.
* Check if node.js is already on your machine with: `node -v`
* If it's there and the version is 18.12.1 or higher you're ok
* If it's not:
  * If Homebrew isn't installed on your machine, install it with: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
  * Install node js: `brew install node`

### npm
Together with the installation of node.js, npm is installed. Npm is a package manager for Node.js with hundreds of thousands of packages. The main goal is automated dependency and package management. This means that you can [specify all of your project's dependencies](https://docs.npmjs.com/files/package.json#dependencies) inside your package.json file, then any time you (or anyone else) needs to get started with your project they can just run npm install and immediately have all of the dependencies installed. On top of this, it is also possible to specify what versions your project depends upon to prevent updates from breaking your project.

To build the whole docker image now call<br />
`docker-compose up --build`

## nestjs
Nest (NestJS) is a framework for building efficient, scalable server-side applications. It uses progressive JavaScript, is built with and fully supports TypeScript yet still enables developers to code in pure JavaScript and combines elements of OOP (Object Oriented Programming), FP (Functional Programming), and FRP (Functional Reactive Programming).

**Install nestjs**
* `npm i -g @nestjs/cli` (if you get errors you can put sudo in front of it to force it)
* `nest new [project-name]` (in our case transcendence)

To start the server: `npm run start:dev`
Go to a browser en type in localhost:3000. If you see 'Hello World' it is running.

## Docker
Docker is used to connect with the database. On docker.com/products/docker-desktop docker can be downloaded and installed. Make sure docker runs (blue whale icon is in the top menu of your computer).
Now create 2 files in the root of your project directory:
* Dockerfile
* docker-compose.yml

In the **Dockerfile** you write:

    FROM node:19.0.1

    WORKDIR /app
    COPY package.json .
    RUN npm install
    COPY . .

    CMD npm run start:dev

In the **docker-compose.yml** file you write:

    version: '3.9'
    services:
      backend:
        build: .
        ports:
          - 8080:3000
        volumes:
          - .:/app
        depends_on:
          - db

      db:
        image: postgres:14
        restart: always
        env_file:
          - database.env
        ports:
          - 5432:5432
        volumes:
          - dbtrans:/var/lib/postgresql/data

    volumes:
      dbtrans:

Notes:
* In the Udemy course they use a mysql database, in our project we must use PostgreSQL. 
  Install by: `npm install pg --save`
* We put our database credentials in an .env file for security reasons. Don't forget to add this file to the git ignore
* For the image I use postgres:14, after getting errors with latest (version 15)

In the root create a file **database.env**:

    POSTGRES_USER: admin
    POSTGRES_PASSWORD: admin
    POSTGRES_DB: dbtrans


