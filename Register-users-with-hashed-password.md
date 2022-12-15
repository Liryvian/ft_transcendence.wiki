## Create a module auth

`nest g module auth`
`nest g controller auth`

You can delete again the spec file.

In **auth.controller.ts** you type this:

    import { Body, Controller, Post } from '@nestjs/common';

    @Controller()
    export class AuthController {

        @Post('register')
        async register(@Body() body) {
            return body;
        }
    }

Now you can check in Postmen if you can do a post request (don't forget to have your server running with docker-compose up):

Note: on all the pics port 8000 is called. Later I changed it to 8080 because of conflicts on my laptop.

<img width="750" alt="Schermafbeelding 2022-11-12 om 14 16 37" src="https://user-images.githubusercontent.com/74706108/201475810-b7326484-3c79-4e55-88a2-abb2a94c144e.png">

### Global prefix
The prefix of all the end points should become 'api'. So your post request will go to http://localhost:8080/api/register You can do that by creating a global prefix in the **main.ts**

    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module';

    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
      app.setGlobalPrefix('api');    // add this line
      await app.listen(3000);
    }

    bootstrap();

Now we can send some data in a post request:

<img width="701" alt="Schermafbeelding 2022-11-12 om 14 35 56" src="https://user-images.githubusercontent.com/74706108/201476616-f7445627-97cf-46a3-971a-a644edd1337c.png">

Add a method to the user.service.ts

    async create(data): Promise<User> {
         return this.userRepository.save(data);
    }

Change the file **auth.controller.ts** to:

    import { Body, Controller, Post } from '@nestjs/common';
    import {UserService} from "../user/user.service";

    @Controller()
    export class AuthController {

        constructor(private userService: UserService) {
        }

        @Post('register')
        async register(@Body() body) {
            return this.userService.create(body);
        }
    }

Change the **auth.module.ts** into:

    import { Module } from '@nestjs/common';
    import { AuthController } from './auth.controller';
    import {UserModule} from "../user/user.module";

    @Module({
      imports: [
          UserModule
      ],
      controllers: [AuthController]
    })
    export class AuthModule {}

Change the user.module.ts to

    import { Module } from '@nestjs/common';
    import { UserController } from './user.controller';
    import { TypeOrmModule } from "@nestjs/typeorm";
    import {User} from './models/user.entity'
    import { UserService } from './user.service';

    @Module({
      imports: [
          TypeOrmModule.forFeature([User])
      ],
      controllers: [UserController],
      providers: [UserService],
      exports: [UserService]
    })
    export class UserModule {}

You can now register a user in Postman:

<img width="703" alt="Schermafbeelding 2022-11-12 om 14 58 47" src="https://user-images.githubusercontent.com/74706108/201477524-d8e0440f-7a80-4ce3-8eae-2def226f8d54.png">

And when you do a GET request you will see the user data:

<img width="707" alt="Schermafbeelding 2022-11-12 om 15 02 43" src="https://user-images.githubusercontent.com/74706108/201477731-dbffbf79-c494-4562-92ff-0e62a2432a26.png">

### Hashing passwords (encrypt)
To be able to hash passwords you need to install a package called bcrypt:
`npm i bcrypt`
`npm i -D @types/bcrypt`
`npm install bcryptjs --save`
`npm install @types/bcryptjs --save`

Adjust the file controller.auth.ts to:

    import { Body, Controller, Post } from '@nestjs/common';
    import {UserService} from "../user/user.service";
    import * as bcrypt from 'bcryptjs';

    @Controller()
    export class AuthController {

        constructor(private userService: UserService) {
        }

        @Post('register')
        async register(@Body() body) {
            const hashed = await bcrypt.hash(body.password, 12);
            return this.userService.create({
                first_name: body.first_name,
                last_name: body.last_name,
                email: body.email,
                password: hashed,
            });
        }
    }
