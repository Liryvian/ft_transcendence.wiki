Sometimes you want more specific data from the database or aggregate information. In that case you can write a raw SQL query.

You can add a method chart in the order.service.ts:

    async chart(){
        return this.orderRepository.query(`
            SELECT DATE_FORMAT(o.created_at, '%Y-%m-%d') as date, sum(i.price * i.quantity) as sum
            FROM orders o
            JOIN order_items i on o.id = i.order_id
            GROUP BY date;
        `);
    }

Note: the DATE_FORMAT is a mySQL function. Right now this isn't working. The PostgreSQL equivalent has to be found!

And we add the chart also to the order controller:

    @Get('chart')
    async chart() {
        return this.orderService.chart();
    }