[Rate Limiting Middleware](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit?view=aspnetcore-7.0)

## Rate Limiter .Net 7 +

Para implementar el limitador de solicitudes es necesario importar las siguientes librerías que solo están disponibles en net 7 en el archivo `program.cs` de la aplicación aspnet core.

``` csharp
using Microsoft.AspNetCore.RateLimiting;
using System.Threading.RateLimiting;
```

Agregar la política que se utilizará para limitar el acceso.

``` csharp
builder.Services.AddRateLimiter(_ => _
    .AddFixedWindowLimiter(policyName: "fixed", options =>
    {
        options.PermitLimit = 4;
        options.Window = TimeSpan.FromSeconds(12);
        options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        options.QueueLimit = 2;
    }));

```

Agregar el middleware 

``` csharp
app.UseRateLimiter();

```


Por último establecer al framework el uso de ratelimit en los endpoints necesarios.

``` csharp
app.MapControllers()
    .RequireRateLimiting("fixed");
```


También es posible activar o desactivar el limitador de solicitudes de manera explicita en cada uno de los endpoints con los atributos `[EnableRateLimiting]` y `[DisableRateLimiting]`


``` csharp
[EnableRateLimiting("fixed")]
public class Home2Controller : Controller
{
    private readonly ILogger<Home2Controller> _logger;

    public Home2Controller(ILogger<Home2Controller> logger)
    {
        _logger = logger;
    }

    public ActionResult Index()
    {
        return View();
    }

    [EnableRateLimiting("sliding")]
    public ActionResult Privacy()
    {
        return View();
    }

    [DisableRateLimiting]
    public ActionResult NoLimit()
    {
        return View();
    }

    [ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
    public IActionResult Error()
    {
        return View(new ErrorViewModel { RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier });
    }
}
```

### Responder con un mensaje en caso de que se rechace la solicitud


``` csharp
//Rate limiter policy
builder.Services.AddRateLimiter(_ =>
{ 
 _.OnRejected = (context, _) =>
 {
     if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
     {
         context.HttpContext.Response.Headers.RetryAfter =
             ((int)retryAfter.TotalSeconds).ToString(NumberFormatInfo.InvariantInfo);
     }

     context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
     context.HttpContext.Response.WriteAsync("Too many requests. Please try again later.");

     return new ValueTask();
 };

_.AddFixedWindowLimiter(policyName: "Fixed", options =>
{
    options.PermitLimit = 4;
    options.Window = TimeSpan.FromSeconds(60);
    options.QueueProcessingOrder = System.Threading.RateLimiting.QueueProcessingOrder.OldestFirst;
    options.QueueLimit = 0;
});

});
```

## Rate Limiter Net 6

### Utilizar la Biblioteca AspNetCoreRateLimit

Otra alternativa es utilizar una biblioteca de terceros, como [AspNetCoreRateLimit](https://github.com/stefanprodan/AspNetCoreRateLimit). Esta biblioteca facilita la implementación de limitación de solicitudes.

1. **Instalar el paquete NuGet**:

   ```bash
   dotnet add package AspNetCoreRateLimit
   ```

2. **Configurar en `Program.cs` o `Startup.cs`**:

   Añade las configuraciones para AspNetCoreRateLimit:

   ``` csharp
   public class Startup
   {
       public void ConfigureServices(IServiceCollection services)
       {
           services.AddMemoryCache();
           services.Configure<IpRateLimitOptions>(options =>
           {
               options.GeneralRules = new List<RateLimitRule>
               {
                   new RateLimitRule
                   {
                       Endpoint = "*",
                       Limit = 10,
                       Period = "1m"
                   }
               };
           });
           services.AddInMemoryRateLimiting();
           services.AddSingleton<IRateLimitConfiguration, RateLimitConfiguration>();

           services.AddControllers();
       }

       public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
       {
           app.UseIpRateLimiting();

           app.UseRouting();
           app.UseEndpoints(endpoints =>
           {
               endpoints.MapControllers();
           });
       }
   }
   ```

   En este ejemplo, la configuración establece un límite de 10 solicitudes por minuto para cualquier endpoint (`*`).

3. **Añadir Configuración de Archivo JSON**:

   También puedes agregar configuraciones en el archivo `appsettings.json` para hacer el rate limiting más configurable:

   ```json
   "IpRateLimiting": {
       "EnableEndpointRateLimiting": true,
       "StackBlockedRequests": false,
       "RealIpHeader": "X-Real-IP",
       "ClientIdHeader": "X-ClientId",
       "HttpStatusCode": 429,
       "GeneralRules": [
           {
               "Endpoint": "*",
               "Period": "1m",
               "Limit": 10
           }
       ]
   }
   ```

### Segmentar Rate Limiter por Ip - .Net 7+

```csharp
var builder = WebApplication.CreateBuilder(args);

// Configurar el servicio de Rate Limiting usando particionamiento por IP
builder.Services.AddRateLimiter(options =>
{
    options.AddPartitionedRateLimiter<HttpContext, string>("IpRateLimiting", context =>
    {
        var clientIp = context.Connection.RemoteIpAddress?.ToString();

        return RateLimitPartition.GetFixedWindowLimiter(clientIp ?? "unknown", partition =>
        {
            return new FixedWindowRateLimiterOptions
            {
                PermitLimit = 10, // Límite de solicitudes permitidas
                Window = TimeSpan.FromMinutes(1), // Ventana de 1 minuto
                QueueProcessingOrder = QueueProcessingOrder.OldestFirst,
                QueueLimit = 2 // Límite de cola para solicitudes adicionales
            };
        });
    });

    // Opcional: Configurar la acción al rechazar una solicitud
    options.OnRejected = (context, cancellationToken) =>
    {
        context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        return context.HttpContext.Response.WriteAsync("Rate limit exceeded. Try again later.", cancellationToken);
    };
});

var app = builder.Build();

// Usar el middleware de Rate Limiting
app.UseRateLimiter();

// Configurar los endpoints y aplicar la política de Rate Limiting por IP
app.MapGet("/weatherforecast", () =>
{
    return Results.Ok("Weather data");
}).RequireRateLimiting("IpRateLimiting");

app.Run();
```