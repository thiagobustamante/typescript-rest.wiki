### IoC

It is possible to delegate to [typescript-ioc](https://github.com/thiagobustamante/typescript-ioc) the instantiation of the service objects.

First, install typescript-ioc:

```sh
npm install --save typescript-ioc
```


Then, you can configure it in two ways:

  1. Create a file called ```rest.config``` and put it on the root of your project:

```json
{
   "useIoC": true
}

```

or 

  2. Programmatically. Ensure that you call ```Server.useIoC()``` in the beginning of your code, before any service declaration


```typescript
/* Ensure to call Server.useIoC() before your service declarations. 
It only need to be called once */
Server.useIoC();

@AutoWired
class HelloService {
  sayHello(name: string) {
    return "Hello " + name;
  }
}

@Path("/hello")
@AutoWired
class HelloRestService {
  @Inject
  private helloService: HelloService;

  @Path(":name")
  @GET
  sayHello( @PathParam('name') name: string): string {
    return this.sayHello(name);
  }
}
```


It is also possible to inform a custom serviceFactory to instantiate your services. To do this, 
call ```Server.registerServiceFactory()``` instead of ```Server.useIoC()``` and provide your own ServiceFactory implementation.

You can also use the ```serviceFactory``` property in rest.config file to configure it:


```json
{
   "serviceFactory": "./myServiceFactory"
}
```

And export as default your serviceFactory class on ```./myServiceFactory.ts``` file.

It could be used to allow the usage of other libraries, like [Inversify](http://inversify.io/).

