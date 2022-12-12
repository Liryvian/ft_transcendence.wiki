## TypeORM Integration
For integrating with SQL and NoSQL databases, Nest provides the @nestjs/typeorm package. Nest uses TypeORM because it's the most mature Object Relational Mapper (ORM) available for TypeScript. Since it's written in TypeScript, it integrates well with the Nest framework.

Install TypeORM by typing in: `npm install --save @nestjs/typeorm typeorm postgresql` in de backend folder

After installation TypeORM has to be added to imports in the file app.module.ts

    @Module({
      imports: [
        UserModule,
        TypeOrmModule.forRoot({
          type: 'postgres',
          host: 'db',
          database: 'dbtrans',
          username: 'admin',
          password: 'admin',
          autoLoadEntities: true,
          synchronize: true,
        }),
      ],
      controllers: [AppController],
      providers: [AppService],
    })

Don't forget to add `import { TypeOrmModule } from '@nestjs/typeorm';` in the top for importing

Now we can connect to the database. If you work in CLion you find the button to open the database menu on the right side (very tiny). When the menu is open, click on the + button and choose PostgreSQL. A form opens where you can fill in the following values. You can test the configuration and if it succeeds you can save it.

<img width="300" alt="Schermafbeelding 2022-11-10 om 17 22 22" src="https://user-images.githubusercontent.com/74706108/201150547-fa1b213f-5043-4860-8dba-6780040391bd.png">

<img width="350" alt="Schermafbeelding 2022-11-11 om 12 53 09" src="https://user-images.githubusercontent.com/74706108/201341844-b4204b64-0b82-415b-8e37-b0f76838dfe7.png">

