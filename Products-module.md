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

Add the following code to the file **product.controller.ts**:

    import {ProductCreateDto} from "./models/product-create.dto";
    import {ProductUpdateDto} from "./models/product-update.dto";
   
    @UseGuards(AuthGuard)
    @Controller('products')
    export class ProductController {
        constructor(private productService: ProductService) {
         }

        @Get()
         async all(@Query('page') page = 1) {
            return this.productService.paginate(page);
        }

        @Post()
        async create(@Body() body: ProductCreateDto) {
            return this.productService.create(body);
        }

        @Get(':id')
        async get(@Param(':id') id: number) {
            return this.productService.findOne({id});
        }

        @Put(':id')
        async update(
             @Param( 'id') id: number,
            @Body() body: ProductUpdateDto
        ) {
            await this.productService.update(id, body);

            return this.productService.findOne({id});
        }

        @Delete(':id')
        async delete(@Param('id') id: number) {
            return this.productService.delete(id);
        }
    }

Add the following files to the folder models:

**product-create.dto.ts**

    import {IsNotEmpty} from "class-validator";

    export class ProductCreateDto {
        @IsNotEmpty()
        title: string;

        @IsNotEmpty()
        description: string;

        @IsNotEmpty()
        image: string;

        @IsNotEmpty()
        price: number;
    }

**product-update.dto.ts**

    export class ProductUpdateDto {
        title?: string;
        description?: string;
        image?: string;
        price?: number;
    }

<img width="1053" alt="Screen Shot 2022-11-22 at 11 09 16 AM" src="https://user-images.githubusercontent.com/74706108/203286813-68394742-6ebd-43f5-9005-a714a2630880.png">

<img width="1050" alt="Screen Shot 2022-11-22 at 11 10 13 AM" src="https://user-images.githubusercontent.com/74706108/203286976-2a810635-a083-491d-8309-1f65522250d2.png">

