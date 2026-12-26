# Flying Nomad API

The back end for Flying Nomad, a storefront for Ohio State apparel. It is an ASP.NET Core Web API that stores products in SQLite through Entity Framework Core. The React front end is in [Flying-Nomad-web](https://github.com/JamesPentecost1/Flying-Nomad-web).

A team of three built it in spring 2025 for ACCTMIS 4630, Business Systems Application Development, at Ohio State.

## Tech stack

C# · ASP.NET Core 9 Web API · Entity Framework Core 9 · SQLite

## Run it

Requires the .NET 9 SDK.

```bash
git clone https://github.com/JamesPentecost1/Flying-Nomad-api.git
cd Flying-Nomad-api/flying.nomad.Api
dotnet run --launch-profile http
```

Then open http://localhost:5075/catalog. The repository includes a SQLite database with two sample products.

## Endpoints

| Method | Route | Purpose |
| --- | --- | --- |
| GET, POST | `/catalog` | List products or add one |
| GET, PUT, DELETE | `/catalog/{id}` | Read, update or delete a product |
| POST | `/catalog/{id}/ratings` | Submit a product rating |

## Project structure

- `flying.nomad.Api`: controllers, startup code and database migrations
- `flying.nomad.Data`: Entity Framework Core context and sample data
- `flying.nomad.Domain`: product, rating and order classes

## What I built

- The solution setup and the first version of the catalog controller
- The product and rating classes, including their validation rules
- The Entity Framework Core and SQLite setup, migration and sample data

My teammates built most of the catalog endpoints and the order classes.

## Limits

This is a class project with no sign-in, payments or automated tests. The orders controller is written, but the database still needs a migration that adds the orders tables before those routes will work.
