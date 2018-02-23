# loopbackModel

Improved version of the original Loopback Model. It will help you to build Model by letting you write much clean code.

## API

#### constructor(options: { isAuthenticated: Boolean })

```javascript
const AdminPannel = new advancedmodel({
    isAuthenticated: true
});
```

Create a new advanced model. The only option available is `isAuthenticated`. The default value of isAuthenticated option is `false` but if you update it for `true` all remoteMethods will be locked to only `$authenticated` role.

---

#### export(customHandler: (originalModel) => void): Function

```javascript
module.exports = AdminPannel.export(function(originalModel) {
    // Do action on originalModel
});
```

Execute and return the expected Loopback model. Can take a customHandler (will be executed with the original copy of the model as first argument).

---

#### defaultErrorHandler(handler: (err: Error) => Boolean | void): this

```js
AdminPannel.defaultErrorHandler(function errorHandler(E) {
    console.error('One of the Model remote method failed !!!');
    console.error(E);
    return true; // Dont throw an error into the middleware.
});
```

Define a default error handler that will be used by default by every remoteMethod. Return true as final statment if you do not want to propagate the error into the HTTP Server middleware.

> **Limitation :** Originaly we wanted to expose HTTP.Response to close the HTTP request from there. But that seem to be not possible because of some design limitation of Loopback version 3.

---

#### disableAllMethods(except: String[]): this

```js
AdminPannel.disableAllMethods([ 'create', 'find' ]);
```

Disable all built-in methods (The method can take an array of strings with all built-in methods you doesn't want to disable).

---

#### property(propertyName: string, configuration: Object): this

Create a new property with some validation configuration

```js
// Define User property 'id' as unique
UserModel.property('id',{
    unique: true
}); 

// Define User property 'name' with a min/max length.
UserModel.property('name',{
    min_length: 2,
    max_length: 12
});
```

All available properties are listed bellow (All the same as Loopback ModelValidator).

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

---

#### registerRemoteMethod(method: AsyncFunction, errorHandler?: Function, addToMiddleware: Boolean): APIDescriptor

Register a new remote Method (only take **non-anonymous asynchronous function**).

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

---

#### observe(hookName: string, hookHandler: Function): this

Observe overhead of the original observe Model method (nothing new right here).