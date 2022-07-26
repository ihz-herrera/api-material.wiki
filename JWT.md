## Configurar JWT

Instalación de Nugget JwtBearer
```
Install-Package Microsoft.AspNetCore.Authentication.JwtBearer -Version 5.0.17
```
Configuración de Servicio en `Startup.cs`

``` csharp
services.AddAuthentication(opt =>
{
    opt.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    opt.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
}).AddJwtBearer(opt => {
    opt.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,

        ValidIssuer = "https://localhost:5001",
        ValidAudience = "https://localhost:5001",
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("suP32@cR3T00$24T"))
    };
    });
``` 

Implementación de Middleware.

Debe de colocarse justo antes de la autorización

``` csharp
app.UseAuthentication();
app.UseAuthorization();
``` 

Generar Token en método de loggeo

``` csharp
if(user == null)
{
    return BadRequest("Usuario Invalido");
}

if(user.UserId == 0 && user.Description == "contraseña")
{
    var secretKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("suP32@cR3T00$24T"));
    var credentials = new SigningCredentials(secretKey, SecurityAlgorithms.HmacSha256);

    var tokenOption = new JwtSecurityToken(
            issuer: "https://localhost:5001",
            audience: "https://localhost:5001",
            expires: DateTime.Now.AddMinutes(5),
            signingCredentials: credentials,
            claims: new List<Claim>()
        );

    var tokenString = new JwtSecurityTokenHandler().WriteToken(tokenOption);

    return Ok(new { Token = tokenString });
    
}

return Unauthorized();
``` 


Uso de atributo en end-points que se requiere proteger
``` csharp
[HttpGet("customer")]
[Authorize]
public IActionResult AllCustomer()
{
    var result = _context.Customers.ToString();
    return Ok(result);
}
```
