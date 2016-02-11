## Supported modules

The Opbeat Node.js Agent records performance metrics for a lot of different Node.js modules. If a module is listed below, it means that we actively support it, and if you use it, it will show up on the performance graphs inside your Opbeat app.

Modules not listed below will continue to work as normal, but their performance will not be tracked by the Opbeat Node.js Agent. We will continuesly add support for more and more modules.

The module versions listed below are the versions which we've tested. Older or newer versions might work as well, but have not been tested.

| Module | Version | Note |
|--------|---------|------|
| http | >0.10.x | Will trace outgoing http requests |
| https | >0.10.x | Will trace outgoing https requests |
| express | 4.x | Will trace incoming http requests and group them according to the route names, e.g. `/users/{id}` |
| hapi | 9.x&nbsp;-&nbsp;11.x | Will trace incoming http requests and group them according to the route names, e.g. `/users/?` |
| pg | 4.x | Will trace all quries |
| mongodb-core | 1.x | Will trace all quries. A lot of higher level MongoDB modules use mongodb-core, so those should be supported as well |
| mongodb | 2.x | Supported via mongodb-core |
| mongoose | 4.x | Supported via mongodb-core |
| mongojs | 1.x | Supported via mongodb-core |

## API

### `.setTransactionName(name)`

If you use Express 4.x or Hapi >9.x the agent will automatically detect and group incoming HTTP requests according to the routes of the application. E.g. a request to `POST /users/3847383` will be grouped under your `POST /users/{id}` route.

If you do not use Express or Hapi or the agent for some reason cannot detect the name of the route an HTTP request should be grouped under, the agent will group it under `METHOD unknown route`, e.g. `POST unknown route`. To manually set the desired route name, call `opbeat.setTransactionName()` with the name of the transaction while the HTTP request related to the transaction is still active.

Example:

```js
var name = "my custom transaction"
opbeat.setTransactionName(name)
```

### Custom traces

**Note: This API is still in beta, so it might change in upcoming versions.**

If you want to track and time a custom event that happens in your application during a transaction, you can add a new trace to an existing transaction.

In the example below we create an Express app that tracks the time it takes to parse the JSON posted by the client:

```js
var opbeat = require('opbeat').start()
var app = require('express')()

app.post('/', function (req, res) {
  // `buildTrace` will only return a trace if there's an active transaction.
  // If configured correctly, Opbeat will automatically instrument Express apps
  // and start a new transaction for every incoming request. In this case the
  // transaction will automatically be named `POST /`.
  var trace = opbeat.buildTrace()

  // start the trace to measure the time it takes to fetch the body
  if (trace) trace.start('parse json')

  try {
    var json = JSON.parse(req.body)
  } catch (e) {}

  // when we've processed the json, stop the custom trace
  if (trace) trace.end()

  // process the data and respond to the client
  // ...
})

app.listen(3000)
```