To create login functionality, add the following code after the last @Post block in the file **auth.controller.ts**:

    @Post('login')
        async login(
            @Body('email') email: string,
            @Body('password') password: string
        ) {
            const user = await this.userService.findOne({
		where: {
			name: name,
		},
	    });

            if (!user) {
                throw new NotFoundException('User not found');
            }
            if (!await bcrypt.compare(password, user.password)) {
                throw new BadRequestException('Invalid credentials');
            }
            return user;
        }


And add the following code to the Export class of the file **user.service.ts**

        async findOneBy(condition): Promise<User> {
            return this.userRepository.findOneBy(condition);
        }
