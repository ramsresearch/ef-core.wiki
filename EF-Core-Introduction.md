## What is EF Core?
* lightweight, extensible and cross platform ORM
* With EF Core, data access is performed using a **model**. A model is made up of **entity classes and a context object** that represents **a session** with the database, allowing you to query and save data

* EF core is a .NET Standard 2.1 library so .NET standard 2.1 support is required to install EF Core

* You can create Model from **existing database** (**hand code** model to match tables), or use dotnet ef tool to **reverse engineer ** model from databse(with some limitations) or **use EF Migrations to create new database** from your model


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

## Connection Resiliency
* Connection resiliency automatically retries failed database commands
* This feature can be useed with any database by supplying an "Execution Strategy"
* Stragety encaptuates logic to detect and retry failed commands

### Configure SQL Server Connection Resiliency

#### using Context - OnConfiguring

```
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    optionsBuilder
        .UseSqlServer(
            @"Server=(localdb)\mssqllocaldb;Database=EFMiscellanous.ConnectionResiliency;Trusted_Connection=True;ConnectRetryCount=0",
            options => options.EnableRetryOnFailure());
}
```

#### Using ASP.NET Core Startup

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<PicnicContext>(
        options => options.UseSqlServer(
            "<connection string>",
            providerOptions => providerOptions.EnableRetryOnFailure()));
}
```

* you can also use custom execution stragety

## Execution Strategy and transactions

* connection strategy should be able to try each operation in the retry block when it fails(each query and call to savechanges)
* However code initiated transactions using BeginTransaction() are not individually retryable so execution strategy will throw runtime error with code initiated transaction. 

* solution to the above issue is 'manually invoke execution stragety

```
using (var db = new BloggingContext())
{
    var strategy = db.Database.CreateExecutionStrategy();

    strategy.Execute(() =>
    {
        using (var context = new BloggingContext())
        {
            using (var transaction = context.Database.BeginTransaction())
            {
                context.Blogs.Add(new Blog {Url = "http://blogs.msdn.com/dotnet"});
                context.SaveChanges();

                context.Blogs.Add(new Blog {Url = "http://blogs.msdn.com/visualstudio"});
                context.SaveChanges();

                transaction.Commit();
            }
        }
    });
}
```
#### This approach can also be used with ambient transactions.

```
using (var context1 = new BloggingContext())
{
    context1.Blogs.Add(new Blog { Url = "http://blogs.msdn.com/visualstudio" });

    var strategy = context1.Database.CreateExecutionStrategy();

    strategy.Execute(() =>
    {
        using (var context2 = new BloggingContext())
        {
            using (var transaction = new TransactionScope())
            {
                context2.Blogs.Add(new Blog { Url = "http://blogs.msdn.com/dotnet" });
                context2.SaveChanges();

                context1.SaveChanges();

                transaction.Complete();
            }
        }
    });
}
```

# Ambient Transaction

* An ambient transaction is one that works at the thread level. Thus, all operations that occur in that context will be part of the transaction

```
static void Main(string[] args)
{
    using (var scope = new TransactionScope())
    {
        CreateStudent();
        CreateCourse();
        // Uncomment the following line if you want to
        // have the previous operations persisted in the Database
        //scope.Complete();
    }
}
 
private static void CreateCourse()
{
    using (var context = new ApplicationDbContext())
    {
        var course = new Course();
        course.Name = "Programming I";
        context.Add(course);
        context.SaveChanges();
    }
}
 
private static void CreateStudent()
{
    using (var context = new ApplicationDbContext())
    {
        var student1 = new Student();
        student1.Name = "Transaction Scope";
        context.Add(student1);
        context.SaveChanges();
    }
}
```
In this example we see that we have the CreateCourse and CreateStudent methods which, by their own, instantiate their own Data Context, use it, and save changes. However, both operations occur within the context of an ambient transaction.



