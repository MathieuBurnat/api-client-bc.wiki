# Seeder
When the command `npx prisma db seed` is executed, the database will be seeded.
Seeders concerns two categories : 
- Product Types
- Event Types
## Product Types

The following endpoint could create product-type.
```
/product-types/create
```

However **we don't** recommend you to do this because the cleanest way to add product type is to create a seeder or to improve the seeder file.



Seeder could be edited into [this file](https://github.com/MathieuBurnat/api-client-bc/blob/master/prisma/seed.ts) : `./prisma/seed.ts`.