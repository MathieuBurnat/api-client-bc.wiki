# Documentation Postman
Il est possible d'obtenir la documentation générée par postman [ici](https://documenter.getpostman.com/view/21040685/UyxqAhZA). Cette option vous permettra d'ouvrir les requêtes sur l'application postman et ainsi de pouvoir les tester rapidement.

# Clients section
This section applies for clients endpoints.

## ``[GET]`` Clients

```typescript
//Method type : [GET]
/clients/
```

> Return `Json` of every client

## ``[Get]`` Client

```typescript
//Method type : [GET]
/clients/:id
```

> Return `Json` of a specify client by its `ID`.

## ``[Post]`` Create

This method allows you to create a new client.

```typescript
//Method type : [POST]
/clients/create
```

Non-nullable parameters :

```typescript
@IsEmail()
email: string;

@IsNotEmpty()
firstname: string;

@IsNotEmpty()
lastname: string;
```

---
# Products section
This section applies for products endpoints.

## `[GET]` Products

```typescript
//Method type : [GET]
/products/
```

> Return `Json` of every product

## `[GET]` Product

```typescript
//Method type : [GET]
/products/:id
```

> Return `Json` of a specify product by its `ID`.



## `[Post]` Create

This method allows you to create a new product.

```typescript
//Method type : [POST]
/products/create
```

Non-nullable parameters :

```typescript
@IsNotEmpty()
name: string;
published: boolean;
qrcode: string;

@IsNumber()
price: Decimal;

@IsDate()
warrantyExpiresOn: Date;
```

## `[Post]` Extend warranty

This method allows you to exetend a product's warranty.

```typescript
//Method type : [POST]
/products/warranty/extend/
```

Non-nullable parameters :

```typescript
  @IsNotEmpty()
  id: string;

  @IsNumber()
  delay: number;
```

## `[Post]` Retrieve a product

This method allows you to retrieve a product for a specify user.

```typescript
//Method type : [POST]
/products/retrieve/
```

Non-nullable parameters :

```typescript
@IsNotEmpty()
qrcode: string;

@IsNotEmpty()
ownerId: string;
```

---
# Event section

## `[GET]` Events

```typescript
//Method type : [GET]
/events/
```

> Return `Json` of every event

## `[GET]` Event

```typescript
//Method type : [GET]
/events/:id
```

> Return `Json` of a specify event by its `ID`.


## `[Post]` Create 
This method allows you to create a new event.

```typescript
//Method type : [POST]
/events/create
```

Non-nullable parameters :

```typescript
@IsNotEmpty()
content: string;

@IsNotEmpty()
productId: string;

@IsNotEmpty()
eventTypeId: string;
```

## `[Post]` Create commercial event
This method allows you to create a new event that oriented as commercial event.

```typescript
//Method type : [POST]
/events/commercials/create
```

Non-nullable parameters :

```typescript
@IsNotEmpty()
content: string;

@IsNotEmpty()
productId: string;

@IsNotEmpty()
eventTypeContent: string;

@IsNotEmpty()
action: Decimal;

@IsNotEmpty()
shall_expire_on: Date;
```

The two differences is the values `action` and `shall_expire_on`.

``shall_expire_on`` is curently used to set an expiration date to the commercial event. Even if the event shall be immuable, an commercial event could be out dated.

The `action` is generally an number (pourcentage), please read the action list that are provided by the ``eventTypeContent``.

Example  d'utilisation :
```json
{
    "content": "Votre garantie peut-être étendue de 20% !",
    "productId": "cl39u8d0b0000rof1cxbkaeq4",
    "eventTypeContent": "COMMERCIAL_WARRANTY_EXTENDED",
    "action": 20,
    "shall_expire_on": "2024-05-12T07:36:42.722Z"
}
```
---
# Blockchains section
This section applies for blockchains endpoints.

## ``[GET]`` Found blockchain transactions

```typescript
//Method type : [GET]
/blockchains/transactions/:id
```

> Return `Json` of every transactions made by an product id

## ``[Get]`` Generate keys

> Warning, this is an dev option ! More details [here](https://github.com/MathieuBurnat/api-client-bc/blob/8c6f7af862cd34a5e10ffc340d803258fd520f78/src/blockchains/adapters/bigchain.adapter.ts#L37).

```typescript
//Method type : [GET]
/blockchains/generate-keys
```

> Return `Json` of a specify client by its `ID`.



