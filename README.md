# portfolio-api-dotnet

A REST API for my personal portfolio site, written in **C# / ASP.NET Core 8**.
It serves the site's content (projects, work experience, page sections) and
handles user sign-up and login for the admin side.

I also built a Node/Express back end for the same portfolio:
[Personal-Portfolio-api](https://github.com/dsutton1080/Personal-Portfolio-api).

## Stack

| | |
|---|---|
| Framework | ASP.NET Core 8 Web API (controllers) |
| Language | C# 12 with nullable reference types |
| Data | Entity Framework Core (in-memory provider), seeded on startup |
| Docs | Swagger / OpenAPI via Swashbuckle |

## Endpoints

| Resource | Routes |
|---|---|
| Projects | `GET /Project`, `GET /Project/{id}`, `POST /Project`, `PUT /Project/{id}`, `DELETE /Project/{id}` |
| Experience | `GET /Experience`, `GET /Experience/{id}`, `POST /Experience`, `PUT /Experience/{id}`, `DELETE /Experience/{id}` |
| Sections | `GET /Section`, `GET /Section/{id}`, `GET /Section/count`, `POST /Section`, `PUT /Section/{id}`, `DELETE /Section/{id}` |
| Users | `GET /User`, `GET /User/{id}`, `POST /User`, `POST /User/signup`, `POST /User/login`, `PUT /User/{id}`, `DELETE /User/{id}` |
| Health | `GET /health` |

Sections hold ordered content blocks, which lets the front end build page
sections without code changes.

## Project structure

```
portfolio-api-dotnet/
  Controller/   One controller per resource
  Models/       Entity classes (Project, Experience, Section + content, User)
  Services/     DbContext and a generic EF service used by the controllers
  Program.cs    DI setup, database seeding, Swagger, routing
```

## Running locally

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download).

```bash
cd portfolio-api-dotnet
dotnet run
```

The API listens on `http://localhost:5072`. In development, Swagger UI is at
`http://localhost:5072/swagger`.

## Notes

This was built to learn ASP.NET Core, not as the production back end. Data
lives in an in-memory database and resets on restart, and passwords are stored
as plain text. A production version would use a persistent database (the
MongoDB driver is already referenced), hashed passwords and token-based auth.
