### Post Processors

It is possible to add a function to run after the handler on an endpoint. It is similar to [PreProcessor](./@PreProcessor-Decorator), but executed after the endpoint service.

```typescript
function logProcessor(req: express.Request): express.Request {
  console.log('Endpoint executed');
}

@Path('myservice')
export class MyService {
  
  @Path('test')
  @POST
  @PostProcessor(logProcessor)
  test(body: any) {
  }
}
```

PostProcessors can also be added to a class, applying it to all endpoints on the class

```typescript
@Path('myservice')
@PostProcessor(logProcessor)
export class MyService {
  
  @Path('test')
  @POST
  test(body: any) {
  }
}
```