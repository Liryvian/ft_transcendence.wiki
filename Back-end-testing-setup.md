## Setting up back-end unit and e2e tests:

So the first thing we need to do is create the unit testing file. This will be in the directory with its controller/service/module.

For simplicity we will combine all .service and .controller tests in one file. For the example you can find the unit test file in src/test_example/animal.specs.ts

This is what it looks like (+-) when generated with nest cli:
``` typescript
describe('AnimalController', () => {

  beforeEach(async () => {
      let testingModule = await Test.createTestingModule({}).compile();
  });
```

First we will connect to the testing database, this is the same for all the unit test files so you can easily copy and paste the setup part.
!!!Important!!! Remember to add the entity in imports, like shown in the example below:
``` typescript
describe('AnimalController', () => {

 beforeEach(async () => {
      let testingModule = await Test.createTestingModule({
      imports: [
        ConfigModule.forRoot({ isGlobal: true }),
        TypeOrmModule.forRootAsync({ useClass: TypeOrmConfigService }),
        TypeOrmModule.forFeature([AnimalEntity])
      ],
      controllers: [AnimalController],
      providers: [AnimalService],
    }).compile();
})
```

You will see that I define and instantiate a controller and a service, this is to have an instance of both the controller and the service of the module that we are testing. In other words this instantiated controller and service will be used to call the methods defined in our .controller and .service file.
Then we will seed the database:

``` typescript
describe('AnimalController', () => {
  let controller: AnimalController;
  let service: AnimalService;
  let testingModule: TestingModule;

  const testAnimals = ["Pikkewyn", "Renoster" ,"Kameelperd"];

  beforeEach(async () => {
      testingModule = await Test.createTestingModule({
      imports: [
        ConfigModule.forRoot({ isGlobal: true }),
        TypeOrmModule.forRootAsync({ useClass: TypeOrmConfigService }),
        TypeOrmModule.forFeature([AnimalEntity])
      ],
      controllers: [AnimalController],
      providers: [AnimalService],
    }).compile();

    // get an instance of the service and or controller you want to test
    controller = testingModule.get<AnimalController>(AnimalController);
    service = testingModule.get<AnimalService>(AnimalService);

    // seed db with animals for each testcase
    for (const animal in testAnimals) {
      await controller.create({name: testAnimals[animal]})
    }
  });
```

