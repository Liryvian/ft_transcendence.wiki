## Update info and update password user
In the file user.controller.ts we add the following 2 methods:

    @Put('info')
    async updateInfo(
        @Req() request: Request,
        @Body() body:UserUpdateDto
    ) {
        const id = await this.authService.userId(request);
        await this.userService.update(id, body);
        return this.userService.findOne({id});
    }

    @Put('password')
    async updatePassword(
        @Req() request: Request,
        @Body('password') password: string,
        @Body('password_confirm') password_confirm: string
    ) {
        if (password !== password_confirm) {
            throw new BadRequestException('Passwords do not match!');
        }
        const id = await this.authService.userId(request);

        const hashed = await bcrypt.hash(password, 12)
        await this.userService.update(id, {
            password: hashed
        });
        return this.userService.findOne({id});
    }

Because we need the authenticated user for these 2 methods, we have to get this user from the auth controller. In order to do so we have to generate a new service file for the auth: **auth.service.ts** (remove the spec):
`nest g service auth`

    import { Injectable } from '@nestjs/common';
    import {JwtService} from "@nestjs/jwt";
    import {Request} from "express";

    @Injectable()
    export class AuthService {

        constructor(private jwtService: JwtService) {
        }

        async userId(request: Request): Promise<number> {
            const cookie = request.cookies['jwt'];

            const data = await this.jwtService.verifyAsync(cookie);

            return  data['id'];
        }
    }

In the file **auth.controller.ts** we change the following code:

In the constructor we add:         

    private authService: AuthService

and we change the method for user:

    @UseGuards(AuthGuard)
    @Get('user')
    async user(@Req() request: Request) {
        const id = await this.authService.userId(request)

        return this.userService.findOne({id});
    }

In the user controller we also add the auth service to the constructor.

## Circular dependencies
Now we get an error because there is a circular dependency between modules: in the auth module we import the user module and vice versa. In order to solve this we need to use forwardRef on the Usermodule in the auth module.

In the file **auth.module.ts** we change this code:

    import { forwardRef, Module } from '@nestjs/common';
    import { AuthController } from './auth.controller';
    import {UserModule} from "../user/user.module";
    import {CommonModule} from "../common/common.module";
    import { AuthService } from './auth.service';

    @Module({
       imports: [
          forwardRef(() => UserModule),
          CommonModule
      ],
      controllers: [AuthController],
      providers: [AuthService],
        exports: [AuthService]
    })
    export class AuthModule {}

In the file **user.module.ts** we import the AuthModule

    imports: [
          TypeOrmModule.forFeature([User]),
           CommonModule,
          AuthModule
    ],


