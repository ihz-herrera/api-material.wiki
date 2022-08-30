# Entity Framework Core

* Es una tecnología de acceso a datos
* Es multiplataforma y de código abierto
* Permite controlar una base de datos relacional usando un lenguaje de programación en lugar de * SQL estándar o uno de sus dialectos
* Libera al programador de escribir gran cantidad de código repetitivo para acceder a los datos.

### Fluent API en Entity Framework Core
* **Configuración del modelo**: configura un modelo EF para asignaciones de bases de datos. Configura el esquema predeterminado, las funciones de base de datos, los atributos de anotación de datos adicionales y las entidades que se excluirán del mapeo.
* **Configuración de la entidad**: configura la entidad a la tabla y la asignación de relaciones, por ejemplo, clave principal, clave alternativa, índice, nombre de la tabla, relaciones uno a uno, uno a muchos, muchos a muchos, etc.
* **Configuración de propiedades**: configura la propiedad para la asignación de columnas, por ejemplo, nombre de columna, valor predeterminado, nulabilidad, clave externa, tipo de datos, columna de concurrencia, etc.

***

## Comandos Prácticos



### Ignorar Referencia Circular en [NewtonSoftSerializer](https://docs.microsoft.com/en-us/dotnet/standard/serialization/system-text-json-preserve-references?pivots=dotnet-5-0#ignore-circular-references)
 ``` csharp
services.AddControllers().AddJsonOptions(x => x.JsonSerializerOptions.ReferenceHandler = ReferenceHandler.Preserve);
 ``` 


 ``` csharp
 services.AddControllers()
    .AddXmlSerializerFormatters();
 ```


 ### Instalar Paquete Nuget

 ``` powershell
Install-Package Microsoft.AspNetCore.Mvc.NewtonsoftJson -Version 5.0.17
 ```

 Configurar Servicio
 ``` csharp
 services.AddControllersWithViews()
                .AddNewtonsoftJson(options =>
                options.SerializerSettings.ReferenceLoopHandling = Newtonsoft.Json.ReferenceLoopHandling.Ignore
            );
 ```





