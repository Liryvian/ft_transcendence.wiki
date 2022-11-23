Sometimes you don't want to present the content of each field in the database separate but you want to combine or calculate the sum of fields. In these situations you can create a new method to do that with the @Expose() decorator.

**order.entity.ts**

    @Expose()
    get name(): string {
        return `${this.first_name} ${this.last_name}`;
    }

    @Expose()
    get total(): number {
        return this.order_items.reduce((sum, i) => sum + i.quantity * i.price, 0);
    }

Don't forget to add and import the ClassSerializerInterceptor in the order controller

## Export CSV
Sometimes it's convenient to export your orders in a csv file. Therefore we need a new package json2csv:

`npm i json2csv @types/json@csv`

In the order.controller.ts we add the following code:

    @Post('export')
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

<img width="1111" alt="Schermafbeelding 2022-11-23 om 10 10 10" src="https://user-images.githubusercontent.com/74706108/203508513-3bbcb1fb-b8c9-4207-9b0d-0a8a490d71da.png">

