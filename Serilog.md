## Configurar Serilog desde appsettings.json

Agregar configuración de Serilog en archivo  `program.cs` 

``` csharp
public static void Main(string[] args)
{

    //Tag: Cargar configuracion de logger
    var configuration = new ConfigurationBuilder()
        .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
        .Build();

    //Tag: Construir Logger
    Log.Logger = new LoggerConfiguration()
        .ReadFrom.Configuration(configuration)
        .CreateLogger();
            

    try
    {
        Log.Information("Aplicación Iniciada");
        CreateHostBuilder(args).Build().Run();

    }catch(Exception ex)
    {
        Log.Fatal(ex, "La aplicación no pudo ser iniciada");
    }
    finally
    {
        Log.CloseAndFlush();
    }
}

public static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
        .UseSerilog() //Tag: Implementación Serilog
        .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseStartup<Startup>();
        })
    ;
```

