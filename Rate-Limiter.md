[Rate Limiting Middleware](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit?view=aspnetcore-7.0)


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


