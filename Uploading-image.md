Create a file **upload.controller.ts** and move the file to the folder product.

`nest g controller upload`

Remove the upload folder and spec file. And remove the upload controller from the file **app.module.ts** and add it to the product module.

Add the following code to the file **upload.controller.ts**:

    import {Controller, Get, Param, Post, Res, UploadedFile, UseInterceptors} from '@nestjs/common';
    import {FileInterceptor} from "@nestjs/platform-express";
    import {diskStorage} from 'multer';
    import {extname} from 'path';
    import {Response} from "express";

    @Controller()
    export class UploadController {

        @Post('upload')
        @UseInterceptors(FileInterceptor('image', {
            storage: diskStorage({
                destination: './uploads',
                filename(_, file, callback) {
                    const randomName = Array(32).fill(null).map(() => (Math.round(Math.random() * 16)).toString(16)).join('');
                    return callback(null, `${randomName}${extname(file.originalname)}`);
                }
            })
        }))
        uploadFile(@UploadedFile() file) {
            console.log(file);
            return {
                url: `http://localhost:8000/api/uploads/${file.filename}`
            }
        }

        @Get('uploads/:path')
        async getImage(
            @Param('path') path,
            @Res() res: Response
        ) {
            res.sendFile(path, {root: 'uploads'});
        }
    }

When we add a file in Postman we see this back in the console log:

<img width="1056" alt="Screen Shot 2022-11-22 at 12 02 54 PM" src="https://user-images.githubusercontent.com/74706108/203298507-86247d7a-f0c3-462a-a782-aee9c6e6498f.png">

<img width="777" alt="Screen Shot 2022-11-22 at 12 04 47 PM" src="https://user-images.githubusercontent.com/74706108/203298570-9dcab3d5-e122-48bc-8ec3-6334cba88a00.png">

Now we create a folder **uploads** (on root level) to actually store the uploaded files.
Install multer:

`npm i multer @types/multer`


