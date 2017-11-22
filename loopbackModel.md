# loopbackModel

Create a new loopback model 
```js
const advancedmodel = require('loopback-advancedmodel'); 

// Create MyModel
const MyModel = new advancedmodel(); 

// Listen for event 'dataSourceAttached'
MyModel.on('dataSourceAttached',() => {
    console.log('data source attached to MyModel');
});

// Export MyModel
module.exports = MyModel.export();
```

## API

### constructor(options)

Create a new advanced model (no options). The only option available is `isAuthenticated`. The default value of this option is `false` but if you update it for `true` all remoteMethods will be locked to only `$authenticated` role.

### export(customHandler: Function): Function

Export model. Can take a customHandler (will be executed like the original loopback Model export).

```js
module.exports = MyModel.export((Model) => {
    // ... Use original Model handler here!
});
```

### defaultErrorHandler(handler: Function): this

Define a default error handler that will be used by default by every remoteMethod

```js
MyModel.defaultErrorHandler(function errorHandler(E) {
    console.error('Remote method failed!');
    return true; // Dont throw an error into the middleware.
});
```

### disableAllMethods(except: Array<String>): this

Disable all built-in methods (You can pass a array of strings with all built-in methods you doesn't want to deactive)

```js
MyModel.disableAllMethods(['create','findOne']);
```

### property(propertyName: string,configuration: Object): this

Create a new property with some validation configuration

```js
MyModel.property('id',{
    unique: true
}); 

MyModel.property('name',{
    min_length: 2,
    max_length: 12
});
```

Available property configuration (Exactly the same as Model validator).

| Property | Type |
| --- | --- |
| unique | Boolean |
| presence | Boolean |
| min_length | Number |
| max_length | Number |
| numeric | Boolean |
| absence | Boolean |
| inclusion | Array |
| exclusion | Array |

### registerRemoteMethod(method: Function,errorHandler?: Function,addToMiddleware: bool = true): APIDescriptor

Register a new remote Method (only take non-anonymous asynchronous function).

```js
async function listObjects({ params = [], model, app }) {
    console.log(params); // Method params as Array
    const { AccessToken } = app.model; // App is directly returned into the function middleware
    return await model.find({});
}
MyModel.registerRemoteMethod(listObjects,(E) => {
    console.error('Catch error from listObjects method right here');
    console.error(E);
    throw E; // Throw into the middleware (or skip)
});
```

The method will return a new APIDescriptor object to describe the REST endpoint ! (See the APIDescriptor API for further informations).

### observe(hookName: string,hookHandler: Function): this

Observe overhead of the original observe Model method (nothing new right here).