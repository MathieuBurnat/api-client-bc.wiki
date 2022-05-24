Before to trigger an event, we suggest you to read this article : [NestJs Event - Event Emitter package](https://docs.nestjs.com/techniques/events).

# Emit
[EventEmitter2](https://github.com/EventEmitter2/EventEmitter2) is used to emit and listening an event. It's possible to see code production samples inside the [products.service.ts](https://github.com/MathieuBurnat/api-client-bc/blob/master/src/products/products.service.ts).

For example, after the creation of a product, the line bellow is used:
```js
this.eventEmitter.emit('product.created', product);
```
This emit `product.created`, it means than a product has been created.

## Event emited type



| Type | Describe | Note |
| -------- | -------- | -------- |
| product.created | A product has been created ||
| product.retrieve | A product has been retrieved by someone ||
| product.warranty.extend | An product's warranty has been extended ||
| product.status.update | A product's status has been updated ||
| commercial.event | A commercial event has been emited | |

# Listener

[The listener](https://github.com/MathieuBurnat/api-client-bc/blob/master/src/events/listeners/product.listener.ts) will read the event emited and create an event on the database and the blockchain. This event shall have an [event type](https://github.com/MathieuBurnat/api-client-bc/wiki/Events-type-(eventTypeContent))

Example :
```js  
//Handle and process on created
@OnEvent('product.created')
handleCreatedEvent(product) {
const event = {
  content: 'A product has been created',
  type: 'PRODUCT_CREATED',
};
this.saveEventOnDataBase(event, product);
this.saveEventOnBlockchain(event, product);
}
```

You may have seen than an `event type` and an `event emited type` have common name. It's because the `event emited type` will trigger the creation of an event that contains an ``event`` and a ``product`` object with an `event type`. 
