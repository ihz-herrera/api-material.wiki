## Configurar Basic-Auth


Configuración de Servicio en `Startup.cs`

``` csharp
services.AddAuthentication("BasicAuthentication")
    .AddScheme<AuthenticationSchemeOptions,BasicAuthHandler>("BasicAuthentication",null);
``` 

Implementación de Middleware.

Debe de colocarse justo antes de la autorización

``` csharp
app.UseAuthentication();
app.UseAuthorization();
``` 

Crear Handler

``` csharp
public class BasicAuthHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{

    public BasicAuthHandler(IOptionsMonitor<AuthenticationSchemeOptions> options,
        ILoggerFactory logger, UrlEncoder encoder, ISystemClock clock):base(options,logger,encoder,clock)
    {

    }


    protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.ContainsKey("Authorization"))
            return AuthenticateResult.Fail("No se encuntra el encabezado Authorization");

        try
        {
            var authHeader = AuthenticationHeaderValue.Parse(Request.Headers["Authorization"]);
            var credentialBytes = Convert.FromBase64String(authHeader.Parameter);
            var credentials = Encoding.UTF8.GetString(credentialBytes).Split(":",2);
            
            //Todo: Buscar en base de datos de usaurios
            if(credentials[0]=="user" && credentials[1] == "supersecret")
            {

                var claims = new List<Claim>()
                {
                    new Claim(ClaimTypes.NameIdentifier,"ivanh@cmail.com.mx"),
                    new Claim(ClaimTypes.Role,"Administrador")
                };

                var identity = new ClaimsIdentity(claims, Scheme.Name);
                var principal = new ClaimsPrincipal(identity);
                var ticket = new AuthenticationTicket(principal, Scheme.Name);
                
                return AuthenticateResult.Success(ticket);
            }
            return AuthenticateResult.Fail("No Autorizado");
        }
        catch (Exception ex)
        {
            return AuthenticateResult.Fail("Error de Authenticacion");
        }
    }
}
```