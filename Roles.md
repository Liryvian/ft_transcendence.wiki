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









## Make many to one relation with users
One user has one role | one role has many users
