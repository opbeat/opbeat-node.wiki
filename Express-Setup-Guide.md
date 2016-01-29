This guide will show you how to configure Opbeat to work with your Express application.

## Initialization

It's important that the Opbeat agent is started before you require **any** other modules in your Node.js application. I.e. before `express`, before `http`, even before Babel if you use that.

```js
// Start the Opbeat agent before any thing else in your app
var opbeat = require('opbeat').start({
  appId: '...',
  organizationId: '...',
  secretToken: '...'
})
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