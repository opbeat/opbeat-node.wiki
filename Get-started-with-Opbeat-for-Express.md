This guide will show you how to configure Opbeat to work with your Express application.

**Table of Contents:**

- [Initialization](#initialization)
- [Express errors](#express-errors)
- [Log errors manually](#log-errors-manually)
- [Ignore 404 Not Found errors](#ignore-404-not-found-errors)
- [Troubleshooting](#troubleshooting)

## Initialization

It's important that the Opbeat agent is started before you require **any** other modules in your Node.js application. I.e. before `express`, before `http`, even before Babel if you use that.

```js
// Start the Opbeat agent before any thing else in your app
var opbeat = require('opbeat').start({
  appId: '...',
  organizationId: '...',
  secretToken: '...'
})

// And then all other require statements...
var express = require('express')
```

In the above example we initialize the agent by calling the `start()` function. This function takes an optional options object used to configure the agent. Any option not supplied via the options object can instead be configured using environment variables. So if you prefer, you can could set the following three environment variables:

```
OPBEAT_APP_ID=...
OPBEAT_ORGANIZATION_ID=...
OPBEAT_SECRET_TOKEN=...
```

And then just start the agent like so:

```js
// Start the Opbeat agent before any thing else in your app
var opbeat = require('opbeat').start()
```

See all possible configuration options [in the agent README](https://github.com/opbeat/opbeat-node#configuration).

The Opbeat agent will now monitor the performance of your Express application and record any uncaught exceptions.

## Express errors

Express works by funnelling all incoming http requests through a series of middleware (one of which being your router). If an error is either thrown synchronously inside one of the middleware functions or is passed as the first argument to the middleware `next()` function, it will be passed to the [Express error handler](http://expressjs.com/en/guide/error-handling.html).

It's recommended that you register Opbeat as an Express error handler. In the case where you have multiple Express error handlers, the Opbeat error handler should be the first in the chain to ensure that it will receive the error correctly.

```js
var opbeat = require('opbeat').start()
var express = require('express')

var app = express()

// Your regular middleware and router...
app.use(...)
app.use(...)
app.use(...)

// Add the Opbeat middleware after your regular middleware
app.use(opbeat.middleware.express())

// ...but before any other error handler
app.use(function (err, req, res, next) {
  // Custom error handling goes here
})
```

## Log errors manually

Not all errors are thrown. If you receive an error object in a callback or create one manually, you most likely want to register it with Opbeat. Do this using the `captureError()` function:

```js
var err = new Error('Ups, something broke')

opbeat.captureError(err)
```

For advanced logging of errors, including adding extra meta-data to the error, see the [Advanced usage section](https://github.com/opbeat/opbeat-node#advanced-usage) in the README.

## Ignore 404 Not Found errors

By default Express will treat http requests that doesn't match any route as an error. This is a good idea in development, but usually not something you want in production. To avoid sending "404 Not Found" errors to Opbeat, make sure you handle those **before** they reach the Opbeat middleware.

```js
// Your regular middleware and router...
app.use(...)
app.use(...)
app.use(...)

// Put a catch-all route handler as the very last route handler
app.use(function (req, res) {
  // If we reach this point it means that no prior route matched.
  // This means that we should render a "404 Not Found" page. Notice
  // that we do not call next() here as we don't want to forward the
  // request to the error handler below.
  
  // Send a 404 to the user
  res.status(404).send('This aren\'t the page you\'re looking for')
})

// After the 404 Not Found handler, add the Opbeat error handler
app.use(opbeat.middleware.express())
```

## Troubleshooting

If you can't get the Opbeat agent to work as expected, please follow the [Troubleshooting Guide](https://github.com/opbeat/opbeat-node/wiki/Troubleshooting).