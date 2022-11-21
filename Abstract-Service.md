In a lot of services we have the same functions: create, findOne, update etc. It would be more logical to have a general file were we have these functions. Therefor we create an abstract class. An abstract class cannot be used by its own but only by other classes (like in C++). We use it in other services to extend it.

`nest g service abstract`

Move the **abstract.service.ts** to the common folder and delete the abstract folder. Also remove AbstractService from the app.module.ts (import and providers). Remove the files app.service.ts and app.controller.ts to make things simpler (and remove the references to these files from the app.module.ts).

Go to the user.service.ts and copy all the methods that we need. Now we go to the abstract.service.ts and paste and adjust these methods:
Note: we use a protected constructor instead of private because this one has to be called from other classes.

    import { Injectable } from '@nestjs/common';
    import {Repository} from "typeorm";
    import {PaginatedResult} from "./paginated-result.interface";

    @Injectable()
    export abstract class AbstractService {

        protected constructor(
            protected readonly repository: Repository<any>
        ) {
        }

        async all(relations = []): Promise<any[]> {
            return this.repository.find({relations});
        }

        async paginate(page = 1, relations =[]): Promise<PaginatedResult> {
            const take = 15;

            const [data, total] = await this.repository.findAndCount({
                take,
                skip: (page -1) * take,
                relations
            });

            return {
                data: data,
                meta: {
                    total,
                    page,
                    last_page: Math.ceil(total / take)
                }
            }
        }

        async create(data): Promise<any> {
            return this.repository.save(data);
        }

        async findOne(condition, relations = []): Promise<any> {
            return this.repository.findOne({
                where: condition,
                relations: relations,
            });
        }

        async update(id: number, data): Promise<any> {
            return this.repository.update(id, data);
        }

        async delete(id: number): Promise<any> {
            return this.repository.delete(id);
        }
    }

For the return values of the paginate method we create a separate interface in the file **paginated-result.interface.ts**:

    export class PaginatedResult {
        data: any[];
        meta: {
            total: number,
            page: number,
            last_page: number
        }
    }

Now we are going to use it in the other services by extending them with the AbstractService. By doing so we inherit all the methods of the AbstractService. We need to call super (which means the class we inherit from) on the current repository:

**permission.service.ts**

    @Injectable()
    export class PermissionService extends AbstractService {
        constructor(
            @InjectRepository(Permission) private readonly permissionRepository: Repository<Permission>
        ) {
            super(permissionRepository);
        }
    }

**role.service.ts**

    @Injectable()
    export class RoleService extends AbstractService{
        constructor(
            @InjectRepository(Role) private readonly roleRepository: Repository<Role>
        ) {
            super(roleRepository);
        }
    }

**user.service.ts**

    @Injectable()
    export class UserService extends AbstractService {
        constructor (
            @InjectRepository(User) private readonly userRepository: Repository<User>
        ){
            super(userRepository);
        }

        async paginate(page = 1, relations= []): Promise<PaginatedResult> {
            const {data, meta} = await super.paginate(page, relations);

            return {
                data: data.map(user => {
                    const {password, ...data} = user;
                    return data;
                }),
                meta
            }
        }
    }

Don't forget to import the AbstractService in the other services.

Finally we change the **user.controller.ts**:

    @Get()
    async all(@Query('page') page= 1) {
        return this.userService.paginate(page, ['role']);
    }

    @Get(':id')
    async get(@Param('id') id: number) {
        return this.userService.findOne({id}, ['role'])
    }

