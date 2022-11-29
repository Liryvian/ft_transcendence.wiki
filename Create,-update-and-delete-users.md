In order to create users you need to add a controller (after the @Get) to the file **user.controller.ts**
```ts
    @Post()
    async create(@Body() body: UserCreateDto): Promise<User> {
        const password = await bcrypt.hash('1234', 12)

        return this.userService.create({
            first_name: body.first_name,
            last_name: body.last_name,
            email: body.email,
            password
        });
    }
```
Don't forget to add 'Body' and 'Post' to the import from @nestjs/common
```ts
    import { Body, Controller, Get, Post } from '@nestjs/common';
```
You also import UserCreatedto, because you will create this dto in the next step.
```ts
    import {UserCreateDto} from "./models/user-create.dto";
```

Then you create a file **user-create.dto.ts** in de dir **user/models**
```ts
    import {IsEmail, IsNotEmpty} from "class-validator";

    export class UserCreateDto {
        @IsNotEmpty()
        first_name: string;

        @IsNotEmpty()
        last_name: string;

        @IsNotEmpty()
        @IsEmail()
        email: string;
    }
```
Because if we now test this code, the password is returned, we add the guard also to the user.controller.ts just above the start of the controllers:
```ts
    @UseInterceptors(ClassSerializerInterceptor)
    @UseGuards(AuthGuard)
```
Don't forget to import 
`import {AuthGuard} from "../auth/auth.guard";`
and UseGuards to the imports from '@nestjs/common'

To also be able to get a single user you add the following code to the `user.controller.ts`:
```ts
    @Get(':id')
    async get(@Param('id') id: number) {
        return this.userService.findOneBy({id})
    } 
```
For this you add Param to the imports from '@nestjs/common'

We now get an error because we miss a jwt module. In order to fix this we have to create a common module: <br>
 `nest g module common`

In the file **common.module.ts** we put the following code:
```ts
    import { Module } from '@nestjs/common';
    import {JwtModule} from "@nestjs/jwt";

    @Module({
        imports: [
            JwtModule.register({
                secret: 'secret',
                signOptions: {expiresIn: '1d'},
            }),
        ],
        exports: [
            JwtModule
        ]
    })
    export class CommonModule {
    }
```
And we remove the import under the @Module of the JWTModule from **auth.module.ts**
Instead we add an import under @Module **CommonModule** into **auth.module.ts** and **user.module.ts**
And we also import the CommonModule at the top of the files.

## Update users
To update users we add a controller to the file **user.controller.ts**
```ts
    @Put(':id')
    async update (
        @Param('id') id: number,
        @Body() body: UserUpdateDto
    ) {
        await this.userService.update(id, body);
        return this.userService.findOneBy({id});
    }
```
Also add on top:
```ts
    import { UserUpdateDto } from "./models/user-update.dto";
```
Add this code to the file **user.service.ts**
```ts
    async update(id: number, data): Promise<any> {
        return this.userRepository.update(id, data);
    }
```
And we create a new file in the dir user/models : **user.create.dto.ts**
```ts
    export class UserUpdateDto {
        first_name?: string;
        last_name?: string;
        email?: string;
    }
```
> Comment by Vincent:: - 
> Would this still require the email to be valid? Or is it now just okay to type anything in the email field?

## Delete users

Add this code to the file **user.controller.ts**
```ts
    @Delete( ':id')
    async delete(@Param('id') id: number) {
        return this.userService.delete(id);
    }
```
Also add on top Delete the imports from '@nestjs/common'

Add this code to the file **user.service.ts**
```ts
    async delete(id: number): Promise<any> {
        return this.userRepository.delete(id);
    }
```