Controllers are a cleaner way to handle your requests and avoid a file full of closure.

To define a controller you need to extend the `Controller` class found in the package. The `Controller` class provides functions to help to respond text, files and errors.

All the actions must be declared as a public function and they receive two parameters: request and response.

```ts
// file: /Controllers/IndexController
import { Controller, Request, Response } from 'router-ex';
export default class IndexController extends Controller {

    /** Returns a simple text response */
    public index(request: Request, response: Response) {
        return 'Hello World!';
    }

    /** Returns a file as response */
    public file(request: Request, response: Response) {
        return this.respondFile('/index.html');
    }

    /** Returns a error */
    public error(request: Request, response: Response) {
        return this.respondError(500, 'Error');
    }
}
```