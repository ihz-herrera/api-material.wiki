## DataBase First

Scaffold-DbContext [-Connection] [-Provider] [-OutputDir] [-Context] [-Schemas>] [-Tables>] 
                    [-DataAnnotations] [-Force] [-Project] [-StartupProject] [<CommonParameters>]


``` csharp
Scaffold-DbContext "Server=.\SQLExpress;Database=SchoolDB;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Entidades
```

## Configurar Cadena de conexión

``` csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
  if (!optionsBuilder.IsConfigured)
  {
     optionsBuilder.UseSqlServer(@"Server = sqlservername; Initial Catalog=BDEntrenamiento; Trusted_Connection = True ");
  }
}
```

## Inyectar DbContext
``` csharp
//Todo: desactivar log de EntityFramework
var connectionString = config.GetConnectionString("MSSqlConnectionString");
service.AddDbContext<DataBaseContext>(o => o.UseSqlServer (connectionString)
   .LogTo(Console.WriteLine,
         new[] { DbLoggerCategory.Database.Command.Name },
         Microsoft.Extensions.Logging.LogLevel.Information)
   .EnableSensitiveDataLogging()
);
```

## Cadenas de Conexión
``` csharp
"ConnectionStrings": {
    "MSSqlConnection": "server= .\\MSSQLServer01; Initial Catalog= BDEntrenamiento; Trusted_Connection=True",
    "PGConnection": "Server=127.0.0.1;Port=5432;Database=BDEntrenamiento;User ID= usuario;password=password;"
  }
```
## Obtener Cadena de Conexión

>Obtener cadena de conexión de `appsettings.json` en `Startup.cs`

``` csharp
var cnnString = Configuration.GetConnectrionString("connectionName");
```
>Configurar **DbContext** en `Startup.cs`
``` csharp
services.AddDbContext<DbContext>(o => o.UseSqlServer(cnnString));
```

