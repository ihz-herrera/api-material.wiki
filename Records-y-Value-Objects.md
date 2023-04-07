# [Record](https://learn.microsoft.com/es-mx/dotnet/csharp/language-reference/builtin-types/record)



## Declaración de Record

Los records se utilizan para almacenar información y típicamente para crear tipos inmutables.

A partir de C# 9, se usa la palabra clave record para definir un [tipo de referencia](https://learn.microsoft.com/es-mx/dotnet/csharp/language-reference/builtin-types/reference-types) que proporciona funcionalidad integrada para encapsular los datos. C# 10 permite la sintaxis record class como sinónimo para aclarar un tipo de referencia y record struct para definir un [tipo de valor](https://learn.microsoft.com/es-mx/dotnet/csharp/language-reference/builtin-types/value-types) con una funcionalidad similar.

## Record Class

En los dos ejemplos siguientes se muestran tipos de referencia record (o record class):

```csharp
public record Person(string FirstName, string LastName);
```

```csharp
public record Person
{
    public required string FirstName { get; init; }
    public required string LastName { get; init; }
};
```

## Record Struct


## Diferencias entre Record y Class


## Serialización

Es posible que le interese agregar atributos a cualquiera de estos elementos que el compilador crea a partir de la definición de registro. Puede agregar un destino a cualquier atributo que aplique a las propiedades del registro posicional. En el ejemplo siguiente se aplica [System.Text.Json.Serialization.JsonPropertyNameAttribute](https://learn.microsoft.com/es-es/dotnet/api/system.text.json.serialization.jsonpropertynameattribute) a cada propiedad del registro Person. El destino property: indica que el atributo se aplica a la propiedad generada por el compilador. Otros valores son field: para aplicar el atributo al campo y param: para aplicar el atributo al parámetro.

```csharp
/// <summary>
/// Person record type
/// </summary>
/// <param name="FirstName">First Name</param>
/// <param name="LastName">Last Name</param>
/// <remarks>
/// The person type is a positional record containing the
/// properties for the first and last name. Those properties
/// map to the JSON elements "firstName" and "lastName" when
/// serialized or deserialized.
/// </remarks>
public record Person([property: JsonPropertyName("firstName")] string FirstName, 
    [property: JsonPropertyName("lastName")] string LastName);
```


## Value Object




## Record como Value Object EFC



## Mutación y Mutación No Destructiva

Si necesita copiar una instancia de registro con algunas modificaciones, puede usar una expresión with para lograr una mutación no destructiva. Una expresión with crea una instancia de registro que es una copia de una instancia de registro existente, con las propiedades y los campos especificados modificados. Use la sintaxis del [inicializador de objeto](https://learn.microsoft.com/es-mx/dotnet/csharp/programming-guide/classes-and-structs/object-and-collection-initializers) para especificar los valores que se van a cambiar, como se muestra en el ejemplo siguiente:

```csharp
public record Window
{
    public int Size { get; init; }
    public string Color { get; init; }

}

var firstWindow = new Window { Size = 10, Color = "Red" };
Console.WriteLine(firstWindow); // Window { Size = 10, Color = Red }

var secondWindow = firstWindow with { Color = "Blue" };
Console.WriteLine(secondWindow); // Window { Size = 10, Color = Blue }
```
En el ejemplo se crea un nuevo elemento Window con un color distinto.

## [Class vs Record : Compilación] (https://josipmisko.com/posts/c-sharp-class-vs-record)
Tras la compilación **CSharp** genera código "class code" basada en la definición de `record`.

![image](https://user-images.githubusercontent.com/4195935/230654575-73aced77-ac80-4d12-b1c8-b4f726ddaf1c.png)
 