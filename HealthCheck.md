__HelthCheck__ es un middleware de comprobaciones de estado y bibliotecas para informar sobre el estado de los componentes de una aplicación.

Los diferentes niveles de Health Check son:
* **Healthy**: nuestra aplicación esta en un estado de trabajo normal.
* **Unhealthy**: nuestra aplicación esta fuera de línea o funciona parcialmente.
* **Degrated**: nuestra aplicación continua corriendo, pero no responde con un tiempo de respuesta esperado.

## Implementar Health Checks

Intalar librerias Nuget

``` powershell
Install-Package AspNetCore.HealthChecks.UI -version 5.0.1
```
Agregamos el servicio Health Check a nuestra aplicación en el archivo `Startup.cs`
``` csharp
services.AddHealthChecks();
```



```
Install-Package AspNetCore.HealthChecks.UI.Client -version 5.0.1
```