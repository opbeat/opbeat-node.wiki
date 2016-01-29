## Initialization

It's important that the Opbeat agent is started before you require **any** other modules in your Node.js application. I.e. before `express`, before `http`, even before Babel if you use that.

```js
// Start the Opbeat agent before any thing else
var opbeat = require('opbeat').start({
  appId: '...',
  organizationId: '...',
  secretToken: '...'
})
```

In the above example we initialize the agent by calling the `start()` function. This function takes an optional options object used to configure the agent. Any option not supplied via the options object can instead be configured using environment variables, so if you prefer, you could instead set the following three environment variables:

```
OPBEAT_APP_ID=...
OPBEAT_ORGANIZATION_ID=...