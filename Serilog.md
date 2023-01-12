## Configurar Serilog HardCode

### Instalar Librerías Nuget
``` powershell
Install-Package Serilog.AspNetCore -version 5.0.0
```



``` csharp
Log.Logger = new LoggerConfiguration()
   .MinimumLevel.Debug()
   .WriteTo.Console()
   .WriteTo.SQLite(@"D:\01.Entrenamiento\logs\log.db")
   .MinimumLevel.Override("Microsoft",Serilog.Events.LogEventLevel.Warning)
   .CreateLogger();
```


## Configurar Serilog  appsettings.json

Agregar configuración de Serilog en archivo  `program.cs` 

``` csharp

//Tag: Cargar configuracion de logger
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
    .Build();

//Tag: Construir Logger
Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(configuration)
    .CreateLogger();
```            

Implementar Serilog en los servicios
``` csharp
public static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
        .UseSerilog() //Tag: Implementación Serilog
        .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseStartup<Startup>();
        })
    ;
```

Agregar configuración de Serilog en appsettings.json

``` json
"Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "Enrich": [ "FromLogContext", "WithMachineName", "WithProcessId", "WithThreadId" ],
    "WriteTo": [
      { "Name": "Console" },
      {
        "Name": "SQLite",
        "Args": {
          "sqliteDbPath": "D:\\01.Entrenamiento\\logs\\AppLogger.db",
          "tableName": "Log",
          "restrictedToMinimumLevel": "Warning"
        }
      },
      {
        "Name": "MSSqlServer",
        "Args": {
          "connectionString": "Data Source=servername,port; Initial Catalog=BDEntrenamiento;Integrated Security=True",
          "tableName": "events",
          "schemaName": "log",
          "autoCreateSqlTable": true,
          "restrictedToMinimumLevel": "Information"
        }
      }
    ]
  }
```

## Capturar peticiones 
Agregar el middleware al método Configure (net5) en archivo `Startup.cs`  
``` csharp
app.UseSerilogRequestLogging();
```
