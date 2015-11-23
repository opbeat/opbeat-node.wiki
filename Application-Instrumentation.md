## Supported modules

The Opbeat Node.js Agent records performance metrics for a lot of different Node.js modules. If a module is listed below, it means that we actively support it, and if you use it, it will show up on the performance graphs inside your Opbeat app.

Modules not listed below will continue to work as normal, but their performance will not be tracked by the Opbeat Node.js Agent. We will continuesly add support for more and more modules.

The module versions listed below are the versions which we've tested. Older or newer versions might work as well, but have not been tested.

| Module | Version | Note |
|--------|---------|------|
| http | >0.10.x | Will trace outgoing http requests |
| https | >0.10.x | Will trace outgoing https requests |
| express | 4.x | Will trace incoming http requests and group them according to the route names, e.g. `/users/{id}` |
| pg | 4.x | Will trace all quries |
| mongodb-core | 1.x | Will trace all quries. A lot of higher level MongoDB modules use mongodb-core, so those should be supported as well |
| mongodb | 2.x | Supported via mongodb-core |
| mongoose | 4.x | Supported via mongodb-core |
| mongojs | 1.x | Supported via mongodb-core |

## API

### `.setTransactionName(name)`

By default HTTP transaction names will be composed of the HTTP method and path, e.g. `GET /foo`. If your URL's contain id's or other dynamic content, this will be included in the transaction names, e.g. `POST /users/538`. It is strongly recommended that this is avoided. Instead you should find more appropriate names for the transactions, e.g. `POST /users/{id}` or `user:update`.

The Express 4.x integration automatically takes care of this fore you by naming the transactions based on the name of the routes. If you are not using Express 4.x, you can use this method to overwrite the default transaction name.

```js
var name = "my custom transaction"
opbeat.setTransactionName(name)
```