## API Model Validation

### Instalar Paquetes Nuget

~~~ powershell
Install-Package FluentValidation -version 11.0.2
~~~

Configurar el servicio de inyección de dependencias para el validador en el archivo `Startup.cs`.

``` csharp
services.AddScoped<IValidator<Customer>,CustomerValidator>();
```

Solicitar el validador en el constructor del controlador de clientes

``` csharp
public readonly IValidator<Customer> _customerValidator;

public UsersController(IValidator<Customer> customervalidator)
{
    _customerValidator = customervalidator;
}
``` 

Validar entrada de datos
``` csharp
var resultValidator = _customerValidator.Validate(customer);

if (!resultValidator.IsValid)
{
    return BadRequest(resultValidator.Errors);
}
``` 


### Validación Automática
~~~ powershell
Install-Package FluentValidation.DependencyInjectionExtension -version 11.0.2
~~~

~~~ powershell
Install-Package FluentValidation.AspNetCore -version 11.0.2
~~~
Registrar validadores que se encuentren en el ensamblado en el archivo `Startup.css`
``` csharp
services.AddFluentValidation(
    opt=> opt.RegisterValidatorsFromAssemblyContaining<CustomerValidator>()
    );
```
Como el método `RegisterValidatorsFromAssemblyContaining` realiza un registro dinámico, es necesario que los controladores que van a realizar las validaciones tengan la propiedad `[ApiController]`

``` csharp
[Route("api/v1")]
[ApiController]
public class CustomerController : ControllerBase
{

    private readonly Context _context;

    public CustomerController(Context context)
    {
        _context = context;
        
    }
}
```

## Práctica

Regex Correo Electrónico
``` csharp
^([\w-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([\w-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$
```
Tabla de Productos
``` sql
CREATE TABLE [dbo].[Products](
	[ProductId] [int] NOT NULL,
	[Description] [varchar](30) NOT NULL,
	[Price] [money] NULL,
	[Cost] [money] NULL,
	[Status] [bit] NULL,
	[CreateAt] [datetime] NULL,
 CONSTRAINT [PK_Products] PRIMARY KEY CLUSTERED 
(
	[ProductId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
```

Entidad `Product`

``` csharp
public class Product
{
    public int ProductId { get; set; }
    public string Description { get; set; }
    public decimal Price { get; set; }
    public decimal Cost { get; set; }
    public bool Status { get; set; }
    public DateTime CreateAt { get; set; }
}
```

Validador de Productos
``` csharp
public class ProductValidator:AbstractValidator<Product>
{
    public ProductValidator()
    {
        RuleFor(p => p).Must(p=> p.Cost < p.Price);
        RuleFor(p => p.ProductId).NotEmpty().NotNull();
        RuleFor(p => p.Description).NotEmpty().NotNull();
        RuleFor(p => p.Price).NotEmpty().NotNull().GreaterThan(0);
        RuleFor(p => p.Cost).NotEmpty().NotNull().GreaterThan(0);
    }
}
```

Controlador de Productos
``` csharp
[Route("api/v1")]
[ApiController]
public class ProductsController : ControllerBase
{
    private readonly Context _context;
    private readonly ILogger<ProductsController> _logger;

    public ProductsController(Context context, ILogger<ProductsController> logger)
    {
        _context = context;
        _logger = logger;
    }



    [HttpGet("products")]
    public async Task<IActionResult> AllProduct()
    {
        try
        {
            var result = await _context.Products.ToListAsync();
            return Ok(result);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex.Message);
            return StatusCode(500, "Error Interno del Servidor");
        }
    }

    [HttpPost("products")]
    public async Task<IActionResult> CreateProduct([FromBody] Product product)
    {
        try
        {
            await _context.AddAsync<Product>(product);
            await _context.SaveChangesAsync();

            return Ok(product);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex.Message);
            return StatusCode(500, "Error Interno del Servidor");
        }
    }

    [HttpDelete("products/{productId}")]
    public async Task<IActionResult> DeleteProduct([FromRoute]int productId)
    {
        try
        {
            var entity = await _context.Products.
                FirstOrDefaultAsync(c => c.ProductId == productId);

            if (entity == null)
            {
                return NotFound("El elemento no se encontró");
            }

            _context.Products.Remove(entity);
            await _context.SaveChangesAsync();

            return NoContent();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex.Message);
            return StatusCode(500, "Error Interno del Servidor");
        }
    }

}
```