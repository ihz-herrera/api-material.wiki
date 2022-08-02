## Configuración

Configuración de Servicio en `Startup.cs`

``` csharp
services.AddAuthentication(opt =>
{
    opt.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    opt.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
}).AddJwtBearer(JwtBearerDefaults.AuthenticationScheme, options =>
{
    options.Authority = Configuration["Authority"];
    options.RequireHttpsMetadata = false;
    options.Audience = Configuration["Audience"];

});
JwtSecurityTokenHandler.DefaultInboundClaimTypeMap.Clear();
services.AddAuthorization(options =>
{
    options.AddPolicy("ApiScope", policy =>
        {
            policy.RequireAuthenticatedUser();
            policy.RequireClaim("scope", new List<string> { "Ecm.BasicScope" });
        });
    options.AddPolicy("Prueba", policy =>
    {
        policy.RequireAuthenticatedUser();
        policy.RequireClaim("Role", "Prueba"); 
    });
}
);


```

Agregar configuracion en appsettings.Json
``` csharp
"Authority": "http://bisoftguard.azurewebsites.net/",
"Audience": "http://bisoftguard.azurewebsites.net/resources",
``` 

Modificación para el Controller

``` csharp
[HttpGet("v3/customer")]
[Authorize("ApiScope")]
public IActionResult QueryCustomer_v3()
{
    try
    {
        var customersList = _context.Customers.ToList();
        return Ok(customersList);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex.Message);
        return StatusCode(500, "Error Interno del Servidor");
    }
}

[HttpGet("v4/customer")]
[Authorize("Prueba")]
public IActionResult QueryCustomer_v4()
{
    try
    {
        var customersList = _context.Customers.ToList();
        return Ok(customersList);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex.Message);
        return StatusCode(500, "Error Interno del Servidor");
    }
}
``` 

Habilitar autenticación con Swagger por JWT

``` csharp
c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        In = ParameterLocation.Header,
        Description = "Please insert JWT with Bearer into field",
        Name = "Authorization",
        Type = SecuritySchemeType.ApiKey
    });
c.AddSecurityRequirement(new OpenApiSecurityRequirement {
        {
            new OpenApiSecurityScheme
            {
            Reference = new OpenApiReference
            {
                Type = ReferenceType.SecurityScheme,
                Id = "Bearer"
            }
            },
            new string[] { }
        }
    });
```