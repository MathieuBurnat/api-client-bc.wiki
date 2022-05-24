Before to trigger an event, we suggest you to read this article : [NestJs Event - Event Emitter package](https://docs.nestjs.com/techniques/events).

# Emit
[EventEmitter2](https://github.com/EventEmitter2/EventEmitter2) is used to emit and listening an event. It's possible to see code production samples inside the [products.service.ts](https://github.com/MathieuBurnat/api-client-bc/blob/master/src/products/products.service.ts).

For example, after the creation of a product, line bellow is used:
```js
    this.eventEmitter.emit('product.created', product);
```
This emit `product.created`, it means than a product has been created.

## Event type


https://github.com/MathieuBurnat/api-client-bc/blob/master/src/events/listeners/product.listener.ts