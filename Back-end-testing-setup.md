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
You will need to add the controllers and providers as you do in the module of the part you are testing. So the animal.module in this case.
So    `controllers: [AnimalController]`
      `providers: [AnimalService]`

_!!! Important !!!_
Remember to add the entity in imports, like shown in the example below:

For the DB connection this only needs to happen once, so `beforeAll()` is the logical choice here.
``` typescript
describe('AnimalController', () => {

 beforeAll(async () => {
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
// A describe block defines the setup for a group of tests
describe('AnimalController', () => {
  let controller: AnimalController;
  let service: AnimalService;
  let testingModule: TestingModule;

  const testAnimals = ["Pikkewyn", "Renoster" ,"Kameelperd"];

// A beforeAll block will run before every describe block that encapsulates it
  beforeAll(async () => {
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

    // seed db with animals
    // use controller instance to put data in the db
    for (const animal in testAnimals) {
      await controller.create({name: testAnimals[animal]})
    }
  })

  // delete all data in db after all the tests in the `describe()` block has run 
  // otherwise Jest moans about leaks
  afterAll(async () => {
    let repoOfAnimals = await controller.findAll();
    
    for (let i = 0; i < repoOfAnimals.length; i++) {await controller.remove(i + 1);}
  })

});

```

OK cool, bamn, setup done! Now let's right a test!
First you need to make an it() block, encapsulated in the describe block, but I'm leaving that out here as to keep it clear:
``` typescript
 it('name of what "it" should test', async () => {
//      right test here
  })
```

Ok let's fill-in this bad-boy!
I choose to save the result of findAll() in a clear variable name for readability purposes.
Note that I use the controller, instantiated in the setup part, to test the specific controller method, findAll().
We are testing if the length of the array is what we expect after seeding three animals
``` typescript
  it('Get all seed animals', async () => {
    const allAnimals = await controller.findAll();
    expect(allAnimals).toHaveLength(3);
  });
```
That seems to go well! What else can we test with this controller? Maybe that the data objects in the returned array contains the data we expect, so in this case, an ID and a NAME. Because we seed and clear the DB before and after every test, we have a clear idea what to expect:

``` typescript
  it('Get all seed animals', async () => {
    const allAnimals = await controller.findAll();
    expect(allAnimals).toHaveLength(3);
    for (let index = 0; index < allAnimals.length; index++) {
      expect(allAnimals[index].id).toBe(index + 1) // starts indexing in table from 1 not 0
      expect(allAnimals[index].name).toBe(testAnimals[index])
    }
  });
  
```

Booom! Test written! :)

The e2e tests follow a similar pattern, if necessary I'll write it out completely as well, but hopefully it's a bit more obvious when looking at the animal example.

Please keep in mind that figuring this out took at least a full week, excluding the time spent on it with the previous group. It is always a bit frustrating to get into testing or a new project. So what I'm trying to say is, a bit a patience goes a long way with this, but also to not get stuck on this for too long, ask sooner rather than later :D 


