# How the event's certification is carried out

## Endpoint
The endpoint `/blockchains/verify/events/:ProductId`

## Verification key points
The method `verifyEvents(id)` will verify if the event's products within the blockchain are the same than the event's within our database.

To compare it, we use `JSON.stringify` as :
```ts
if (JSON.stringify(a) === JSON.stringify(b)) {
  console.log('✅ objects are equal');
          ....
}
```

