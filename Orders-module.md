Create the files for the order module:

`nest g module order`
`nest g controller order`
`nest g service order`

In the folder order create the following two entity files: **order.entity.ts** and **order-item.entity.ts**

**order.controller.ts:**

    import {
        ClassSerializerInterceptor,
        Controller,
        Get,
        Post,
        Query,
        Res,
        UseGuards,
        UseInterceptors
    } from '@nestjs/common';
    import {OrderService} from "./order.service";
    import {AuthGuard} from "../auth/auth.guard";
    import {Response} from 'express';
    import {Parser} from "json2csv";
    import {Order} from "./order.entity";
    import {OrderItem} from "./order-item.entity";
    import {HasPermission} from "../permission/has-permission.decorator";

    @UseInterceptors(ClassSerializerInterceptor)
    @UseGuards(AuthGuard)
    @Controller()
    export class OrderController {
        constructor(private orderService: OrderService) {
        }

        @Get('orders')
        @HasPermission('orders')
        async all(@Query('page') page = 1) {
            return this.orderService.paginate(page, ['order_items']);
        }

        @Post('export')
        @HasPermission('orders')
        async export(@Res() res: Response) {
            const parser = new Parser({
                fields: ['ID', 'Name', 'Email', 'Product Title', 'Price', 'Quantity']
            });

            const orders = await this.orderService.all(['order_items']);

            const json = [];

            orders.forEach((o: Order) => {
                json.push({
                    ID: o.id,
                    Name: o.name,
                    Email: o.email,
                    'Product Title': '',
                    Price: '',
                    Quantity: ''
                });

                o.order_items.forEach((i: OrderItem) => {
                    json.push({
                        ID: '',
                        Name: '',
                        Email: '',
                        'Product Title': i.product_title,
                        Price: i.price,
                        Quantity: i.quantity
                    });
                })
            });

            const csv = parser.parse(json);
            res.header('Content-Type', 'text/csv');
            res.attachment('orders.csv');
            return res.send(csv);
        }

        @Get('chart')
        @HasPermission('orders')
        async chart() {
            return this.orderService.chart();
        }
    }

**order.module.ts**

    import {Module} from '@nestjs/common';
    import {OrderController} from './order.controller';
    import {OrderService} from './order.service';
    import {CommonModule} from "../common/common.module";
    import {TypeOrmModule} from "@nestjs/typeorm";
    import {Order} from "./order.entity";
    import {OrderItem} from "./order-item.entity";

    @Module({
      imports: [
        CommonModule,
        TypeOrmModule.forFeature([Order, OrderItem])
      ],
      controllers: [OrderController],
      providers: [OrderService]
    })
    export class OrderModule {
    }

**order.service.ts**

    import {Injectable} from '@nestjs/common';
    import {AbstractService} from "../common/abstract.service";
    import {InjectRepository} from "@nestjs/typeorm";
    import {Order} from "./order.entity";
    import {Repository} from "typeorm";
    import {PaginatedResult} from "../common/paginated-result.interface";

    @Injectable()
    export class OrderService extends AbstractService {
        constructor(
            @InjectRepository(Order) private readonly orderRepository: Repository<Order>
        ) {
            super(orderRepository);
        }

        async paginate(page = 1, relations = []): Promise<PaginatedResult> {
            const {data, meta} = await super.paginate(page, relations);

            return {
                data: data.map((order: Order) => ({
                    id: order.id,
                    name: order.name,
                    email: order.email,
                    total: order.total,
                    created_at: order.created_at,
                    order_items: order.order_items
                })),
                meta
             }
        }

        async chart(){
            return this.orderRepository.query(`
                SELECT DATE_FORMAT(o.created_at, '%Y-%m-%d') as date, sum(i.price * i.quantity) as sum
                FROM orders o
                JOIN order_items i on o.id = i.order_id
                GROUP BY date;
            `);
        }
    }

**order.entity.ts**

    import {Column, CreateDateColumn, Entity, OneToMany, PrimaryGeneratedColumn} from "typeorm";
    import {OrderItem} from "./order-item.entity";
    import {Exclude, Expose} from "class-transformer";

    @Entity('orders')
    export class Order {
         @PrimaryGeneratedColumn()
        id: number;

        @Column()
        @Exclude()
        first_name: string;

        @Column()
        @Exclude()
        last_name: string;

        @Column()
        email: string;

        @CreateDateColumn()
        created_at: string;

        @OneToMany(() => OrderItem, orderItem => orderItem.order)
        order_items: OrderItem[];

        @Expose()
        get name(): string {
            return `${this.first_name} ${this.last_name}`;
        }

        @Expose()
        get total(): number {
            return this.order_items.reduce((sum, i) => sum + i.quantity * i.price, 0);
        }
    }

**order-item.entity.ts**

    import {Column, Entity, JoinColumn, ManyToOne, PrimaryGeneratedColumn} from "typeorm";
    import {Order} from "./order.entity";

    @Entity('order_items')
    export class OrderItem {
        @PrimaryGeneratedColumn()
        id: number;

        @Column()
        product_title: string;

        @Column()
        price: number;

        @Column()
        quantity: number;

        @ManyToOne(() => Order, order => order.order_items)
        @JoinColumn({name: 'order_id'})
        order: Order;
    }
