# Getting started (WIP)
* [Introduction](#Introduction)
* [Entities & their relations](#Entities-&-their-relations)
* [Project architecture](#Project-architecture)
* [Project structure](#Project-structure)
* [Interacting with endpoints](#Interacting-with-endpoints)
* [Authentiphication & authorization](#Authentiphication-&-authorization)
* [Useful links](#Useful-links)
---
## Introduction
General logic & application purpose description 

**PLACEHOLDER**

## Entities & their relations
Divide into subchapters and describe. Add ER-model

**PLACEHOLDER**

### attachments
### mentors

## Project architecture
The architecture of our project is multi-layered, each of which has its own responsibilities:
The main layer of interaction is the API with which the client works
Associated with him
  * The main part of the project with
*    * Data layer
* *    Core level
* *    Business logic level
*   Admin panel
*   Message sending microservices
Brief description of project components and how they interact with each other:

**PLACEHOLDER**

## Project structure
Back-end side of the project is stored inside *CharlieBackend* solution, which is a container for projects in Visual Studio.

The solution consists of the following projects:

![solution-structure](https://user-images.githubusercontent.com/38729881/110551011-6ad0f780-813d-11eb-9899-2339af205089.png)

* **CharlieBackend.Core** is a project that stores core elements of the application such as entities, DTOs and models.
    * project type: class library
    * references to other projects: none
* **CharlieBackend.Data** is a project that stores: application's database context, configurations for all of the entities, and repositories that provide access to database interaction operations (including basic CRUD operations).
    * project type: class library
    * references to other projects: CharlieBackend.Core
* **CharlieBackend.Business** is a project that stores business logic services (both interfaces and their implementations).
    * project type: class library
    * references to other projects: CharlieBackend.Core, CharlieBackend.Data
* **CharlieBackend.Api** is a ASP<span>.</span>NET Core Web API project that is responsible for handling HTTP requests.
    * project type: web application
    * references to other projects: CharlieBackend.Core, CharlieBackend.Business, CharlieBackend.Root
* **CharlieBackend.Root** is a composition root project for dependency injection.
    * project type: class library
    * references to other projects: CharlieBackend.Business, CharlieBackend.Data
* **CharlieBackend.Api.UnitTest** is a project that stores unit tests.
    * project type: unit test project
    * references to other projects: CharlieBackend.Core, CharlieBackend.Business, CharlieBackend.Data
* **CharlieBackend.AdminPanel** is a ASP<span>.</span>NET Core MVC project that provides admin-specific UI for application's administrator.
    * project type: web application
    * references to other projects: CharlieBackend.Core

### Targeted framework
Currently all of the projects are targeting [.NET Core 3.1](https://dotnet.microsoft.com/download/dotnet/3.1)

### Installed NuGet packages
In the list below you can see some of the main NuGet packages that are installed and used by the projects:
* **CharlieBackend.Core**
    - [AutoMapper](https://www.nuget.org/packages/AutoMapper)
    - [FluentValidation.AspNetCore](https://www.nuget.org/packages/FluentValidation.AspNetCore)
* **CharlieBackend.Data**
    - [Microsoft.EntityFrameworkCore](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore)
    - [Pomelo.EntityFrameworkCore.MySql](https://www.nuget.org/packages/Pomelo.EntityFrameworkCore.MySql)
* **CharlieBackend.Business**
    - [Azure.Storage.Blobs](https://www.nuget.org/packages/Azure.Storage.Blobs)
    - [ClosedXML](https://www.nuget.org/packages/ClosedXML)
* **CharlieBackend.Api**
    - [Swashbuckle.AspNetCore](https://www.nuget.org/packages/Swashbuckle.AspNetCore)
    - [Microsoft.AspNetCore.Authentication.JwtBearer](https://www.nuget.org/packages/Microsoft.AspNetCore.Authentication.JwtBearer)
    - [DotNetEnv](https://www.nuget.org/packages/DotNetEnv)
* **CharlieBackend.Api.UnitTest**
    - [Microsoft.NET.Test.Sdk](https://www.nuget.org/packages/Microsoft.NET.Test.Sdk)
    - [xUnit](https://www.nuget.org/packages/xunit)
    - [Moq](https://www.nuget.org/packages/Moq)
    - [FluentAssertions](https://www.nuget.org/packages/FluentAssertions)

Some of the projects may reference same NuGet packages.

## Interacting with endpoints
Description
See [wiki page](https://github.com/ita-social-projects/what-front/wiki/Endpoints-Scheme)

**PLACEHOLDER**

## Authentiphication & authorization

    To log in to the app you should open Swagger and in the “Account” section choose first request (path “/api/accounts/auth”) and pass email and password (remember, that in the table accounts in the column ‘password’ we store encrypted passwords and you can’t use them). 
If you passed the wrong parameters you'll get error 401 “Incorrect credential, please, try again”. In case of successful operation you’ll get code 200 and information about your account. 

    For account, validation uses the JSON web security token (JWT). It allows protecting information transferred between client and server in one of the safest ways. JWT contains: 
- header - information on how the JWT signature should be calculated
- payload - carry the bulk of our JWT, also called the JWT Claims.
- signature - a hash of the following components: the header, the payload, secret.

    After the successful operation, you get the bearer token - a cryptic string, generated by the server in response to a login request. You should send this token in the Authorize field before making requests.

    In the application are four user roles:
 - student (role id 1 in the database),
 - mentor (role id 2 in the database),
 - secretary (role id 3 in the database),
 - admin (role id 4 in the database).

    During account registration, you should enter email, first name, last name, password (and confirm it). After it you’ll have a user account without an assigned role. It should be added later. You can choose only three roles: student, mentor, secretary in the appropriate API section (admin can be added only to the database and by other admin).


**PLACEHOLDER**

## Useful links
**PLACEHOLDER**