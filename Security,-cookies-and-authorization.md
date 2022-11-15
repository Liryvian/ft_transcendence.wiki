## JWT and HttpOnly Cookies
We need to install JWT packages for this functionality: <br>
`npm install --save @nestjs/jwt passport-jwt` <br>
`npm install --save-dev @types/passport-jwt`

Add a new module after the module 'UserModule' to the file **auth.module.ts**:

    @Module({
      imports: [
          UserModule,
          JwtModule.register({
              secret: 'secret',
              signOptions: { expiresIn: '1d'},
          }),

And change the file **auth.controller.ts**:

    @Post('login')
        async login(
            @Body('email') email: string,
            @Body('password') password: string,
            @Res({passthrough: true}) response: Response
        ) {
            const user = await this.userService.findOneBy({email});

            if (!user) {
                throw new NotFoundException('User not found');
            }

            if (!await bcrypt.compare(password, user.password)) {
                throw new BadRequestException('Invalid credentials');
            }

            const jwt = await this.jwtService.signAsync({id: user.id});

            response.cookie('jwt', jwt, {httpOnly: true});

            return user;
        }

Now you can check in Postman that you indeed create a cookie when you login

## Use the cookie
First you need to install the following packages: <br>
`npm i cookie-parser` <br>
`npm i -D @types/cookie-parser`

Then you change **main.ts** to this:

    import { AppModule } from './app.module';
    import {ValidationPipe} from "@nestjs/common";
    import * as cookieParser from "cookie-parser";

    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
      app.setGlobalPrefix('api');
      app.useGlobalPipes(new ValidationPipe());
      app.use(cookieParser());
      app.enableCors( {
        origin: 'http://localhost:8080',
        credentials: true
      })
      await app.listen(3000);
    }
    bootstrap();

Note: the enableCors will make sure that the cookie is used for every request.

To get the user by the cookie you create a new function in **auth.controller.ts**

    @Get('user')
    async user(@Req() request: Request) {
        const cookie = request.cookies['jwt'];

        const data = await this.jwtService.verifyAsync(cookie);

        return this.userService.findOneBy({id: data['id']});
    }

And you add Request to the import on top from 'express'

    import {Request, Response} from 'express';


The problem is now that also the password is returned, which shouldn't be the case. In order to prevent that you change this in the **user.etity.ts**:

    @Column()
        @Exclude()
        password: string;

To make this work you have to add an inceptor in **auth.controller.ts**, above the controllers:

    @UseInterceptors(ClassSerializerInterceptor)

## Logout
In able to logout we add a function to the **auth.controller.ts**:

    @Post('logout')
        async logout (@Res({passthrough: true}) response: Response) {
            response.clearCookie('jwt');

            return {
            message: 'Success'
            }
        }

## Authorization (guards)
A guard has the responsibilty to determine whether a given request will be handled or not, depending on certain conditions (like permissions, roles etc.) called authorization.

First create the auth guard by typing in: <br>
`nest g guard auth` (you can remove the spec file)

In the **auth.guards.ts** file you type:

    import { CanActivate, ExecutionContext, Injectable } from '@nestjs/common';
    import { JwtService } from '@nestjs/jwt';

    @Injectable()
    export class AuthGuard implements CanActivate {
      constructor(private jwtService: JwtService) {
      }

      canActivate(context: ExecutionContext) {
        const request = context.switchToHttp().getRequest();
        try {
          const jwt = request.cookies['jwt'];
          return this.jwtService.verify(jwt);
        } catch (e) {
          return false;
        }
      }
    }

In the file **auth.controller.ts** you add the following lines above the user and logout controller:

    @UseGuards(AuthGuard)
    @Get('user') // this line is already there

    @UseGuards(AuthGuard)
    @Post('logout') // this line is already there

Don't forget to import:
import {AuthGuard} from "./auth.guard";
And add UseGuards to the imports from '@nestjs/common';




