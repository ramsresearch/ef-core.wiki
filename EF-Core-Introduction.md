## What is EF Core?
* lightweight, extensible and cross platform ORM
* data access is performed using **Model**
* Model consists of **entity** classes and **context**
* context is a session with the database

* EF core is a .NET Standard 2.1 library so .NET standard 2.1 support is required to install EF Core


## Install EF Core
```
dotnet add package Microsoft.EntityFrameworkCore.Sqlite to add SQLite
dotnet add package Microsoft.EntityFrameworkCore.SqlServer to add SQL Server

dotnet tool install --global dotnet-ef
dotnet add package Microsoft.EntityFrameworkCore.Design

dotnet ef migrations add initial-create
dotnet ef database update
```

## ASP.NET Core connection strings

```
{
  "ConnectionStrings": {
    "BloggingDatabase": "Server=(localdb)\\mssqllocaldb;Database=EFGetStarted.ConsoleApp.NewDb;Trusted_Connection=True;"
  },
}
```




