# XTracker

API back-end do XTracker, aplicativo de acompanhamento de hábitos e lista de tarefas. Expõe controllers de autenticação (`AuthController`), usuários (`UserController`), hábitos (`HabitController`) e tarefas (`ToDoController`), com modelos, DTOs, repositórios e migrations do Entity Framework.

O front-end em React, TypeScript e Redux fica no repositório [XTrackerFront](https://github.com/Pedro-L-Lopes/XTrackerFront) e os testes unitários com xUnit ficam no [XTrackerXUnitTests](https://github.com/Pedro-L-Lopes/XTrackerXUnitTests).

## Tecnologias

- C# e .NET 8 (ASP.NET Core)
- Entity Framework Core, com MySQL (Pomelo) e SQL Server
- ASP.NET Core Identity e autenticação JWT (Bearer)
- AutoMapper
- Swagger/OpenAPI (Swashbuckle)

## Como rodar

Pré-requisitos: SDK do .NET 8 e um banco MySQL ou SQL Server configurado na connection string do `appsettings.json`.

```bash
dotnet restore
dotnet run
```

Com a API rodando, a documentação dos endpoints fica disponível no Swagger.
