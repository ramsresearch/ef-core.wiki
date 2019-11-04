## What is EF Core?
* lightweight, extensible and cross platform ORM
* data access is performed using **Model**
* Model consists of **entity** classes and **context**
* context is a session with the database

## Install EF Core
```
dotnet add package Microsoft.EntityFrameworkCore.Sqlite to add SQLite
dotnet add package Microsoft.EntityFrameworkCore.SqlServer to add SQL Server

dotnet tool install --global dotnet-ef
dotnet add package Microsoft.EntityFrameworkCore.Design

dotnet ef migrations add initial-create
dotnet ef database update
```





