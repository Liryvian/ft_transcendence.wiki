We create a new module for adding roles to our program (delete the spec files) :<br>
`nest g module role` <br>
`nest g controller role` <br>
`nest g service role`

Create a file **role.entity.ts** to add a table to the database

import {Column, PrimaryGeneratedColumn, Entity} from "typeorm";

    @Entity('roles')
    export class Role {
        @PrimaryGeneratedColumn()
        id: number;

        @Column()
        name: string;
    }

Add the following code to the following files:

role.module.ts

    import { RoleController } from './role.controller';
    import { RoleService } from './role.service';
    import {TypeOrmModule} from "@nestjs/typeorm";
    import {Role} from "./role.entity";

    @Module({
      imports: [
        TypeOrmModule.forFeature([Role]),
      ],
      controllers: [RoleController],
      providers: [RoleService]
    })
    export class RoleModule {}

role.controller.ts (for the methods)

    import {Body, Controller, Delete, Get, Param, Post, Put} from '@nestjs/common';
    import {RoleService} from "./role.service";

    @Controller('roles')
    export class RoleController {
        constructor(private roleService: RoleService) {
        }

        @Get()
        async all() {
            return this.roleService.all();
        }

        @Post()
        async create(
            @Body('name') name: string
        ) {
            return this.roleService.create({name});
        }

        @Get(':id')
        async get(@Param('id') id: number) {
            return this.roleService.findOneBy({id})
        }

        @Put(':id')
        async update (
            @Param('id') id: number,
            @Body('name') name: string
        ) {
            await this.roleService.update(id, {name});
            return this.roleService.findOneBy({id});
        }

        @Delete( ':id')
        async delete(@Param('id') id: number) {
            return this.roleService.delete(id);
        }
    }

role.service.ts

    import { Injectable } from '@nestjs/common';
    import {InjectRepository} from "@nestjs/typeorm";
    import {Repository} from "typeorm";
    import {Role} from "./role.entity";

    @Injectable()
    export class RoleService {
        constructor(
            @InjectRepository(Role) private readonly roleRepository: Repository<Role>
        ) {
        }
        async all(): Promise<Role[]> {
            return this.roleRepository.find();
        }

        async create(data): Promise<Role> {
            return this.roleRepository.save(data);
        }

        async findOneBy(condition): Promise<Role> {
            return this.roleRepository.findOneBy(condition);
        }

        async update(id: number, data): Promise<any> {
            return this.roleRepository.update(id, data);
        }

        async delete(id: number): Promise<any> {
            return this.roleRepository.delete(id);
        }
    }

<img width="903" alt="Schermafbeelding 2022-11-15 om 10 47 44" src="https://user-images.githubusercontent.com/74706108/201887122-dcd24d23-1c4c-4894-85f2-8ff2cb095131.png">

## Permissions
We create a new module for permissions to our program (delete the spec files) :<br>
`nest g module permission` <br>
`nest g controller permission` <br>
`nest g service permission`

Create a file **permission.entity.ts** to add a table to the database

    import {Column, Entity, PrimaryGeneratedColumn} from "typeorm";

    @Entity('permissions')
    export class Permission {
        @PrimaryGeneratedColumn()
        id: number;

        @Column()
        name: string;
    }

Add the following code to permission.module.ts

    import { Module } from '@nestjs/common';
    import { PermissionService } from './permission.service';
    import { PermissionController } from './permission.controller';
    import {TypeOrmModule} from "@nestjs/typeorm";
    import {Permission} from "./permission.entity";

    @Module({
      imports: [
        TypeOrmModule.forFeature([Permission]),
      ],
      providers: [PermissionService],
      controllers: [PermissionController]
    })
    export class PermissionModule {}

Now you can fill the table 'Permissions' in the database by just filling them in (it's a fixed table) Don't forget to submit with the arrow up button, otherwise your input is gone:

<img width="582" alt="Screen Shot 2022-11-17 at 11 51 24 AM" src="https://user-images.githubusercontent.com/74706108/202427343-5c07b017-04ef-40a3-8bda-5e7d233aeee0.png">

We add the following code to the file **permission.service.ts**

    import { Injectable } from '@nestjs/common';
    import {InjectRepository} from "@nestjs/typeorm";
    import {Permission} from "./permission.entity";
    import {Repository} from "typeorm";

    @Injectable()
    export class PermissionService {
        constructor(
            @InjectRepository(Permission) private readonly permissionRepository: Repository<Permission>
        ) {
        }
    
        async all(): Promise<Permission[]> {
            return this.permissionRepository.find();
        }
    }

And we just add a @Get controller in the file **permission.controller.ts**

    import { Controller, Get } from '@nestjs/common';
    import {PermissionService} from "./permission.service";

    @Controller('permissions')
    export class PermissionController {
        constructor(private permissionService: PermissionService) {
        }
    
        @Get()
        async all() {
            return this.permissionService.all();
        }
    }

## Make many to many relation with role
Connect permission to role with a many to many relationship

In the role.entity.ts we create a new table after name: string with the following code:

    @ManyToMany(() => Permission, {cascade:true})
    @JoinTable({
        name: 'role_permissions',
        joinColumn: {name: 'role_id', referencedColumnName: 'id'},
        inverseJoinColumn: {name: 'permission_id', referencedColumnName: 'id'}
    })
    permissions: Permission[];

In the **role.controller.ts** we add the permissions to the @Post:

    @Post()
    async create(
        @Body('name') name: string,
        @Body('permissions') ids: number[]
    ) {
        /*
            [1, 2]
            [{id: 1}, {id: 2}]
         */
        return this.roleService.create({
            name,
            permissions: ids.map(id => ({id}))
        });
    }

and @Put

    @Put(':id')
    async update (
        @Param('id') id: number,
        @Body('name') name: string,
        @Body('permissions') ids: number[]
    ) {
        await this.roleService.update(id, {name});
        const role = this.roleService.findOne({id});
        return this.roleService.create({
            ...role,
            permissions: ids.map(id => ({id}))
        })
    }

<img width="1067" alt="Screen Shot 2022-11-17 at 1 14 44 PM" src="https://user-images.githubusercontent.com/74706108/202443678-66201f73-2b47-44f1-8cad-3f9b5574d680.png">

We haven't added the permissions to the Get request yet. In order to do so we have to change and add the following code to the file **role.service.ts**

    async findOne(condition): Promise<Role> {
        return this.roleRepository.findOne({
            where: condition,
            relations: ['permissions'],
        });
    }

Note: The function findOneBy is changed to FindOne in order to make this work. This has to be changed in the file **role.controller.ts** as well in the @Get and the @Put

If we look in Postman we see this result:

<img width="1063" alt="Screen Shot 2022-11-21 at 8 09 33 AM" src="https://user-images.githubusercontent.com/74706108/202986965-10e99520-b40c-420f-a69f-71fd94baf3ac.png">

<img width="1066" alt="Screen Shot 2022-11-21 at 9 10 09 AM" src="https://user-images.githubusercontent.com/74706108/202997654-3efa903f-029f-4582-b003-33750bd158d6.png">



