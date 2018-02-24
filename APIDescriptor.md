# APIDescriptor

Functional (Factory) API Descriptor (Methods can be chained). Every remoteMethod from loopbackModel return a APIDescriptor class instance.

## API

#### extend(API: APIDescriptor): this

```js
const defaultDescriptor = new advancedmodel.APIDescriptor()
    .accept_request()
    .accept_response()
    .returns({ type: 'Object' });

Model.registerRemoteMethod(asyncFunction).extend(defaultAPI);
```
Extend an APIDescriptor by a another one (it make a deep clone of the API property).

---

#### http(path: String,verb: String): this

```js
Descriptor.http('/restEndPoint', 'post');
```

Write OpenAPI HTTP Verbosity and path


#### get(path: String): this

Shortcut for `Descriptor.http(path,'get')`

#### post(path: String): this

Shortcut for `Descriptor.http(path,'post')`

#### put(path: String): this

Shortcut for `Descriptor.http(path,'put')`

#### delete(path: String): this

Shortcut for `Descriptor.http(path,'delete')`

#### patch(path: String): this

Shortcut for `Descriptor.http(path,'patch')`

#### accept({ arg: String, type: String, required: Boolean, source?: String, validation?: Function }): this

Add a new accepted argument ! The source is optional and can be set to : res,req or body ! 

```js
Descriptor.accept({ arg : 'login', type: 'string', required: true });
```

#### accept_response(): this

Shortcut for `Descriptor.accept({ arg: 'res', type: 'object', source: 'res' });`

#### accept_request(): this

Shortcut for `Descriptor.accept({ arg: 'res', type: 'object', source: 'req' });`

#### returns({ arg: String, type: String, root: Boolean }): this

```js
Descriptor.returns({ arg: 'response' , type: 'string' });
```

#### content(contentType): this

Set the response Content-Type 

```js
Descriptor.content('image/png');
```

#### allow(principalId,accessType): this

Allow a principalId Role (dynamic-role only) to access the remoteMethod

```js
Descriptor.allow('authenticated','READ');
```

#### deny(principalId,accessType): this

Denya principalId Role (dynamic-role only) to access the remoteMethod

```js
Descriptor.deny('everyone','READ');
```

#### status(code: Number): this

Setup the response status ! 

#### errorStatus(errorCode: number): this 

Setup the error code returned by the response in case of any error ! 

#### getDescriptor(): Object

Return the Swagger 2.0 descriptor as Object for the remoteMethod of Loopback model.

The returned object is something like this : 

```js
{
    http: {
        verb: 'http',
        path: '/path'
    },
    accepts: [
        {
            arg: 'yourArg',
            type: 'string'
        }
    ],
    returns: {
        arg: 'response', 
        type: 'string'
    }
};
```