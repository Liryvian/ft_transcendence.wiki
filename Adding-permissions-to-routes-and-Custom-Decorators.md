We are creating a custom decorator to add permissions to the routes. In the folder permission you create the file has-**permission.decorator.ts** with the following code:

    import {SetMetadata} from "@nestjs/common";

    export const HasPermission = (access: string) => SetMetadata('access', access);

We also create a permission guard (in the folder permission)

`nest g guard permission`

In the file we add the following code:

    import {CanActivate, ExecutionContext, Injectable} from '@nestjs/common';
    import {Observable} from 'rxjs';
    import {Reflector} from "@nestjs/core";
    import {AuthService} from "../auth/auth.service";
    import {UserService} from "../user/user.service";
    import {RoleService} from "../role/role.service";
    import {User} from "../user/models/user.entity";
    import {Role} from "../role/role.entity";

    @Injectable()
    export class PermissionGuard implements CanActivate {
        constructor(
            private relfector: Reflector,
            private authService: AuthService,
            private userService: UserService,
            private roleService: RoleService
        ) {
        }

        async canActivate(context: ExecutionContext) {
            const access = this.relfector.get<string>('access', context.getHandler());
            if (!access) {
                return true;
            }

            const request = context.switchToHttp().getRequest();

            const id = await this.authService.userId(request);

            const user: User = await this.userService.findOne({id}, ['role']);

            const role: Role = await this.roleService.findOne({id: user.role.id}, ['permissions']);

            if (request.method === 'GET') {
                return role.permissions.some(p => (p.name === `view_${access}`) || (p.name === `edit_${access}`));
            }

            return role.permissions.some(p => p.name === `edit_${access}`);
        }
    }

Add the CommonModule to the **permission.module.ts**
Add the decorator @UseGuards(AuthGuard) to permission.controller.ts

Now in all the controllers add the @HasPermission('<permission>') decorator.

<img width="1111" alt="Schermafbeelding 2022-11-23 om 10 10 10" src="https://user-images.githubusercontent.com/74706108/203560338-6d049b6b-4509-4722-b086-5239f8a82eb6.png">

Add a section providers to the app.module.ts:

    providers: [
        {
          provide: APP_GUARD,
          useClass: PermissionGuard
        }
      ]



