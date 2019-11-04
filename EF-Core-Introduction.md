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

## Configuring Connection String in Startup

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<BloggingContext>(options =>
        options.UseSqlServer(Configuration.GetConnectionString("BloggingDatabase")));
}
```

### Logging Queries to Console

* Add package Microsoft.Extensions.Logging.Console
* Configure Logging in Context

```
public static readonly ILoggerFactory MyLoggerFactory
    = LoggerFactory.Create(builder => { builder.AddConsole(); });

protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    => optionsBuilder
        .UseLoggerFactory(MyLoggerFactory) // Warning: Do not create a new ILoggerFactory instance each time
        .UseSqlServer(
            @"Server=(localdb)\mssqllocaldb;Database=EFLogging;Trusted_Connection=True;ConnectRetryCount=0");

```




