In a lot of services we have the same functions: create, findOne, update etc. It would be more logical to have a general file were we have these functions. Therefor we create an abstract class. An abstract class cannot be used by its own but only by other classes (like in c++). We use it in other services to extend it.

`nest g service abstract`

Move the **abstract.service.ts** to the common folder and delete the abstract folder. Also remove AbstractService from the app.module.ts (import and providers). Remove the files app.service.ts and app.controller.ts to make things simpler (and remove the references to these files from the app.module.ts).

Go to the user.service.ts and copy all the methods that we need.