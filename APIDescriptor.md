# APIDescriptor

Functional API Descriptor (Methods can be chained). 

## API

### http(path: String,verb: String): this

```js
Descriptor.http('/hello','post');
```

### accept({ arg: String, type: String, required: Boolean }): this

```js
Descriptor.accept({ arg : 'login', type: 'string', required: true });
```

### returns({ arg: String, type: String, root: Boolean }): this

```js
Descriptor.returns({ arg: 'response' , type: 'string' });
```

### getDescriptor(): Object

Return the Swagger 2.0 descriptor as Object for the remoteMethod of Loopback model.