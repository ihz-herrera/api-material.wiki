__HelthCheck__ es un middleware de comprobaciones de estado y bibliotecas para informar sobre el estado de los componentes de una aplicación.

Los diferentes niveles de Health Check son:
* **Healthy**: nuestra aplicación esta en un estado de trabajo normal.
* **Unhealthy**: nuestra aplicación esta fuera de línea o funciona parcialmente.
* **Degrated**: nuestra aplicación continua corriendo, pero no responde con un tiempo de respuesta esperado.

## Implementar Health Checks

Instalar librerías Nuget

``` powershell
Install-Package AspNetCore.HealthChecks.UI -version 5.0.1
```
Agregamos el servicio Health Check a nuestra aplicación en el archivo `Startup.cs`
``` csharp
services.AddHealthChecks();
```


Agregamos el mapeo en nuestros endpoint en el archivo `Startup.cs` en en la configuración del método `UseEndPoints()`

``` csharp
endpoints.MapHealthChecks("/health-check");
```
Configuración de Health Check
``` csharp
services.AddHealthChecks()
    .AddCheck("App Running", () =>HealthCheckResult.Healthy("Api is working as expected"));
```
## Recuperar detalles de validaciones
Instalar librerías Nuget
```
Install-Package AspNetCore.HealthChecks.UI.Client -version 5.0.1
```
Configurar endpoint para serializar la respuesta
``` csharp
endpoints.MapHealthChecks("/health-details", new HealthCheckOptions
  {
     ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
  }
);
```
## Health Check para comprobación de base de datos
Instalación de paquetes Nuget
``` powershell
Install-Package AspNetCore.HealthChecks.SqlServer -version 5.0.3
```
Configurar servicio Health Check
``` csharp
services.AddHealthChecks()
    .AddCheck("App Running", () => HealthCheckResult.Healthy("Api is working as expected")
    )
    .AddSqlServer(
        cnnString,
        healthQuery: "select 1", 
        name: "SQL Server Status", 
        failureStatus:HealthStatus.Unhealthy
    );
```
## Implementando un Dashboard para monitorear la salud de la aplicación
Instalar paquetes Nuget
``` powershell
Install-Package AspNetCore.HealthChecks.UI.InMemory.Storage -version 5.0.1
```
Configurar servicio de persistencia y Health Check UI
``` csharp
services.AddHealthChecksUI().AddInMemoryStorage();
```

Agregar el mapeo de Health Check UI en el archivo `Setup.cs`
~~~ csharp
endpoints.MapHealthChecksUI( setup=>
{
    setup.AddCustomStylesheet("dotnet.css");        
});
~~~
Agregar configuración en archivo `appsettings.json`
``` json
 "HealthChecksUI": {

    "HealthChecks": [
      {
        "Name": "My Health Checks",
        "Uri": "/health-details"
      }
    ],
    "EvaluationTimeInSeconds": 10
  }
``` 
Agregar estilo
``` css
:root {
 --logoImageUrl: url('https://upload.wikimedia.org/wikipedia/commons/thumb/e/e3/.NET_Foundation_Logo.svg/1200px-.NET_Foundation_Logo.svg.png');
}
```
## Validación de Uris
Instalar paqeutes Nuget
``` powershell
Install-Package AspNetCore.HealthChecks.Uris -version 5.0.1
```
Agregamos el Health Check de Uris en el servicio en el archivo `Startup.cs`
```
services.AddHealthChecks()
    .AddCheck("App Running", () => HealthCheckResult.Healthy("Api is working as expected")
    )
    .AddSqlServer(
        cnnString,
        healthQuery: "select 1", 
        name: "SQL Server Status", 
        failureStatus:HealthStatus.Unhealthy
    ).AddUrlGroup(
        new Uri("https://auth.bisoft.com.mx/.well-known/openid-configuration"),
        name: "Security Server",
        failureStatus: HealthStatus.Degraded
    );
```
