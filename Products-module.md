Create a new module, controller and service for products:

`nest g module product`
`nest g controller product`
`nest g service product`

Create a new folder **models** in the product folder. Within this folder create the file **product.entity.ts** with the following code:

    import {Column, Entity, PrimaryGeneratedColumn} from "typeorm";

    @Entity('products')
    export class Product {

        @PrimaryGeneratedColumn()
        id: number;

        @Column()
        title: string;

        @Column()
        description: string;

        @Column()
        image: string;

        @Column()
        price: number;
    }

Add the following code to the file **product.module.ts**:

    import { Module } from '@nestjs/common';
    import { ProductController } from './product.controller';
    import { ProductService } from './product.service';
    import {TypeOrmModule} from "@nestjs/typeorm";
    import {Product} from "./models/product.entity";
    import {CommonModule} from "../common/common.module";

    @Module({
      imports: [
          TypeOrmModule.forFeature([Product]),
          CommonModule
      ],
      controllers: [ProductController],
      providers: [ProductService]
    })
    export class ProductModule {}

Add the following code to the file **product.service.ts**:

    import { Injectable } from '@nestjs/common';
    import {AbstractService} from "../common/abstract.service";
    import {InjectRepository} from "@nestjs/typeorm";
    import {Product} from "./models/product.entity";
    import {Repository} from "typeorm";

    @Injectable()
    export class ProductService extends AbstractService {
        constructor(
            @InjectRepository(Product) private readonly productRepository: Repository<Product>
        ) {
            super(productRepository);
        }
    }
