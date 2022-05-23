# Documentation Postman
Il est possible d'obtenir la documentation générée par postman [ici](https://documenter.getpostman.com/view/21040685/UyxqAhZA). Cette option vous permettra d'ouvrir les requêtes sur l'application postman et ainsi de pouvoir les tester rapidement.

# Clients
This section applies for clients endpoints.

## Root

```typescript
//Method type : [GET]
/clients/
```

> Return `Json` of every client

## Client

```typescript
//Method type : [GET]
/clients/:id
```

> Return `Json` of a specify client by its `ID`.

## Create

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
# Products
This section applies for products endpoints.

## Root

```typescript
//Method type : [GET]
/products/
```

> Return `Json` of every product

## Product

```typescript
//Method type : [GET]
/products/:id
```

> Return `Json` of a specify product by its `ID`.



## Create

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

## Extend warranty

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

## Retrieve a product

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