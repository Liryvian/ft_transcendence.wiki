## importing the ConfigModule

The goal is to have 1 .env file to contain all "secrets" (and non-secrets but shared settings)
We already have a .env file for DB stuff for docker, so we'll use the same one!

Packages that need to have been installed: @nestjs/config: (which has dotenv as a dependency, the underlying package to read .env files)
```zsh
npm i --save @nestjs/config
```


Add this to any module where you'll want to use the config (like in the `app.module.ts`)
```ts
import { ConfigModule } from '@nestjs/config';
```

And add the ConfigModule to the Imports array:
```ts
imports: [
	ConfigModule.forRoot()
]
```

_the `forRoot` can take options, but they seem irrellevant~ish for now_

---

## Using ConfigService

Now that the ConfigModule should be available everywhere, we can start using it.
Wherever you need it, import the ConfigService, for example in the `user.controller.ts` fiel

```ts
import { ConfigService } from '@nestjs/config';
```

And set a private and readonly attribute to the class so that it can access the ConfigService:
```ts
export class UserController {
	@Inject(ConfigService)
  	private readonly config: ConfigService;
}
```

Now you can use it like this (from within that class):
```ts
this.config.get<string>("POSTGRES_USER")
```

---

## Setting up the database connection

I created a new `service` with `nest g service typeorm`
And added this to the `typeorm/typeorm.service.ts` file:
```ts
import { Injectable, Inject } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { TypeOrmOptionsFactory, TypeOrmModuleOptions } from '@nestjs/typeorm';

@Injectable()
export class TypeOrmConfigService implements TypeOrmOptionsFactory {
	@Inject(ConfigService)
  	private readonly config: ConfigService;

	public createTypeOrmOptions(): TypeOrmModuleOptions {
		return {
			type: 'postgres',
			host: this.config.get<string>('TYPEORM_HOST'),
			port: this.config.get<number>('TYPEORM_PORT'),
			database: this.config.get<string>('TYPEORM_DATABASE'),
			username: this.config.get<string>('TYPEORM_USERNAME'),
			password: this.config.get<string>('TYPEORM_PASSWORD'),
			entities: ['dist/**/*.entity.{ts,js}'],
			migrations: ['dist/migrations/*.{ts,js}'],
			migrationsTableName: 'typeorm_migrations',
			logger: 'file',
			synchronize: true, // never use TRUE in production!
		};
	}
}
```

And in the `app.module.ts` imported the service:
```ts
import { TypeOrmConfigService } from './typeorm/typeorm.service';
```

And in the imports array, removed the old typeorm lines and added:
```ts
TypeOrmModule.forRootAsync({ useClass: TypeOrmConfigService })
```