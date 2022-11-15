Because the list of users can be quite big we add a function paginate to the file **user.service.ts**

    async paginate(page = 1): Promise<any> {
        const take = 15;

        const [users, total] = await this.userRepository.findAndCount({
            take,
            skip: (page -1) * take
        });

        return {
            data: users,
            meta: {
                total,
                page,
                last_page: Math.ceil(total / take)
            }
        }
    }

In the file **user.controller.ts** we change this function:

    @Get()
    async all(@Query('page') page= 1): Promise<User[]> {
        return this.userService.paginate(page);
    }

Now if we go to Postman we can see the effect (this screenshot is from a version in which the pages contain only one user, in the final function it contains 15 users):

<img width="916" alt="Schermafbeelding 2022-11-15 om 09 30 03" src="https://user-images.githubusercontent.com/74706108/201868849-15cc3c71-8fd6-49f4-a865-14a2f825fddb.png">
