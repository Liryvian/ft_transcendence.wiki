## Adding a module and controller

A module is a class annotated with a @Module() decorator. The @Module() decorator provides metadata that Nest makes use of to organize the application structure. Each application has at least one module, a root module. The root module is the starting point Nest uses to build the application graph - the internal data structure Nest uses to resolve module and provider relationships and dependencies. While very small applications may theoretically have just the root module, this is not the typical case. We want to emphasize that modules are strongly recommended as an effective way to organize your components.

Controllers are responsible for handling incoming requests and returning responses to the client. A controller's purpose is to receive specific requests for the application. The routing mechanism controls which controller receives which requests. Frequently, each controller has more than one route, and different routes can perform different actions.

By typing in: **nest**, you get a list of all possible elements in nest:

<img width="750" alt="Schermafbeelding 2022-11-10 om 14 35 17" src="https://user-images.githubusercontent.com/74706108/201106569-e746d804-6e37-48fa-b425-44d4f3416ca4.png">

### Adding a module
`nest g module [name new module]`

Note: g stands for generate

### Adding a controller
`nest g controller [name new module]`

If the new module is called user than change the code in **user.controller.ts** in

    import { Controller, Get } from '@nestjs/common';

    @Controller('users')
    export class UserController {

        @Get()
        all() {
            return ['users'];
        }
    }

Now if you go to localhost:8000/users, you wil see an array with a string of users.
