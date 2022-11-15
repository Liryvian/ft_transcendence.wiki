Install validation package
`npm install class-validator --save`
`npm install class-transformer --save`

Create a dir **models** in the directory **auth**. Inside models you create a file register.dto.ts. (dto = data transfer object)

Inside **register.dto.ts** you write the following code:

    import {IsEmail, IsNotEmpty} from "class-validator";

    export class RegisterDto {
        @IsNotEmpty()
        first_name: string;

        @IsNotEmpty()
        last_name: string;

        @IsNotEmpty()
        @IsEmail()
        email: string;

        @IsNotEmpty()
        password: string;

        @IsNotEmpty()
        password_confirm: string;
    }

Then change the code of your **auth.controller.ts**

    import {BadRequestException, Body, Controller, Post} from '@nestjs/common';
    import {UserService} from "../user/user.service";
    import * as bcrypt from 'bcryptjs';
    import {RegisterDto} from "./models/register.dto";

    @Controller()
    export class AuthController {

        constructor(private userService: UserService) {
        }

        @Post('register')
        async register(@Body() body: RegisterDto) {
            if (body.password !== body.password_confirm) {
                throw new BadRequestException('Passwords do not match!');
            }
            const hashed = await bcrypt.hash(body.password, 12);
            return this.userService.create({
                first_name: body.first_name,
                last_name: body.last_name,
                email: body.email,
                password: hashed,
            });
        }
    }

Add the following line to main.ts:

       app.useGlobalPipes(new ValidationPipe());