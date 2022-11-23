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

