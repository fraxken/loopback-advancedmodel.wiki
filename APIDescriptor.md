# APIDescriptor

Functional API Descriptor (Methods can be chained). 

## API

### http(path: String,verb: String): this

```js
Descriptor.http('/hello','post');
```

### get(path: String): this

Shortcut for Descriptor.http(path,'get');

### post(path: String): this

Shortcut for Descriptor.http(path,'post');

### put(path: String): this

Shortcut for Descriptor.http(path,'put');

### delete(path: String): this

Shortcut for Descriptor.http(path,'get');

### patch(path: String): this

Shortcut for Descriptor.http(path,'patch');

### accept({ arg: String, type: String, required: Boolean, source?: String }): this

```js
Descriptor.accept({ arg : 'login', type: 'string', required: true });
```

### accept_response(): this

Shortcut for `Descriptor.accept({ arg: 'res', type: 'object', source: 'res' });`

### accept_request(): this

Shortcut for `Descriptor.accept({ arg: 'res', type: 'object', source: 'req' });`

### returns({ arg: String, type: String, root: Boolean }): this

```js
Descriptor.returns({ arg: 'response' , type: 'string' });
```

### content(contentType): this

Set the response Content-Type 

```js
Descriptor.content('image/png');
```

### allow(principalId,accessType): this

Allow a principalId Role (dynamic-role only) to access the remoteMethod

```js
Descriptor.allow('authenticated','READ');
```

### deny(principalId,accessType): this

Denya principalId Role (dynamic-role only) to access the remoteMethod

```js
Descriptor.deny('everyone','READ');
```

### getDescriptor(): Object

Return the Swagger 2.0 descriptor as Object for the remoteMethod of Loopback model.