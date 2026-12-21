# NestJS Shop API (v2)

Second version of the e-commerce REST API: authentication, roles and a full order flow.

## Features

- JWT authentication with role-based guards
- Products, users and orders (commandes) modules
- Auth middleware and DTO validation
- Prisma data layer

## Tech stack

- NestJS (TypeScript)
- Prisma ORM
- PostgreSQL
- Passport / JWT
- Jest for unit and e2e tests

## Getting started

```bash
git clone https://github.com/ghostland-dev/nestjs-shop-api-v2.git
cd nestjs-shop-api-v2
npm install
cp .env.example .env   # then fill in your own values
npm run start:dev
```

Run the tests with `npm run test` and `npm run test:e2e`.

## Author

**Ismail Mouyahada**, software and DevOps engineer

- [GitHub](https://github.com/ghostland-dev)
- [LinkedIn](https://www.linkedin.com/in/ismail-mouyahada/)
- [Website](https://www.ismail-mouyahada.com)
