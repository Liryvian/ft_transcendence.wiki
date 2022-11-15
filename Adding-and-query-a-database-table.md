Earlier you made a module and a controller named User. Add a folder to the folder 'user' named 'models'. In this folder you create the file: **user.entity.ts**. By doing so you create a table with the given columns to your database.

    import {Column, Entity, PrimaryGeneratedColumn} from 'typeorm';

    @Entity('users')
    export class User {
        @PrimaryGeneratedColumn()
        id: number;

        @Column()
        first_name: string;

        @Column()
        last_name: string;

        @Column({unique: true})
        email: string;

        @Column()
        password: string;
    }

After that, open the file **user.module.ts** and change the code to this:

    import { Module } from '@nestjs/common';
    import { UserController } from './user.controller';
    import { TypeOrmModule } from "@nestjs/typeorm";
    import {User} from './models/user.entity'


    @Module({
      imports: [
          TypeOrmModule.forFeature([User])
      ],
      controllers: [UserController]
    })
    export class UserModule {}

If you now update the database you see the table users is added to the database

<img width="460" alt="Schermafbeelding 2022-11-11 om 13 57 26" src="https://user-images.githubusercontent.com/74706108/201345275-aa9012c5-1998-494f-b4e6-7151554623ba.png">

## Query a table

In able to query the database you use a service. Generate a nest service by typing `nest g service user`
The file **user.service.ts** is created (you can remove the spec file). Fill this file with the following code:

    import { Injectable } from '@nestjs/common';
    import { InjectRepository } from "@nestjs/typeorm";
    import { User } from "./models/user.entity";
    import { Repository } from 'typeorm';

    @Injectable()
    export class UserService {
        constructor (
            @InjectRepository(User) private readonly userRepository: Repository<User>
        ){
        }

        async all(): Promise<User []> {
            return this.userRepository.find();
        }
    }

Now we have to inject it the same way to the file **user.controller.ts**.

    import { Controller, Get } from '@nestjs/common';
    import { UserService} from "./user.service";
    import { User} from "./models/user.entity";

    @Controller('users')
    export class UserController {

        constructor(private userService: UserService) {
        }
    
        @Get()
        async all(): Promise<User[]> {
            return this.userService.all();
        }
    }
