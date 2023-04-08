Instalar Nuget

```powershell
Install-Package Microsoft.Extensions.Http.Polly -v 6.0.14
```

```powershell
Install-Package Polly.Contrib.WaitAndRetry -v 1.1.1
```

Importar Librerías
```csharp
using Polly;
using Polly.Contrib.WaitAndRetry;
using Polly.Extensions.Http;
```


Configurar la política
```csharp
private readonly IAsyncPolicy<HttpResponseMessage> _retryPolicy =
Policy<HttpResponseMessage>
.Handle<HttpRequestException>()
.OrResult(x => x.StatusCode is >= HttpStatusCode.InternalServerError or HttpStatusCode.RequestTimeout)
.WaitAndRetryAsync(
    sleepDurations: Backoff.DecorrelatedJitterBackoffV2(TimeSpan.FromSeconds(1), 10),
    onRetry: (ex, tempo, ctx) => Console.WriteLine("Reintento")
    );
```

Ejecutar la petición Http controlado por la política

```csharp
internal async Task<List<Cliente>> ConsultarTodos()
{
    using (HttpClient httpClient = new HttpClient())
    {
        var response = 
            await _retryPolicy.ExecuteAsync(()=> httpClient.GetAsync(
            "https://localhost:7155/v1/clientes"));

        //var response = 
        //    await httpClient.GetAsync( "https://localhost:7155/v1/clientes");

        response.EnsureSuccessStatusCode();

        var result = await response.Content.ReadFromJsonAsync<List<Cliente>>();

        return result;
    }
}
```




También se puede utilizar `HandleTransientHttpError` para controlar los errores transitorios Http en la configuración de la política.

```csharp
private readonly IAsyncPolicy<HttpResponseMessage> _retryPolicy =  HttpPolicyExtensions.HandleTransientHttpError()
    .WaitAndRetryAsync(
         sleepDurations: Backoff.DecorrelatedJitterBackoffV2(TimeSpan.FromSeconds(1), 10),
         onRetry: (ex, tempo, ctx) => Console.WriteLine("Reintento")
    );
