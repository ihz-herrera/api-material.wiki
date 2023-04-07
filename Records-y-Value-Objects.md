# [Record](https://learn.microsoft.com/es-mx/dotnet/csharp/language-reference/builtin-types/record)




## Declaración de Record

Los records se utilizan para almacenar información y típicamente para crear tipos inmutables.

A partir de C# 9, se usa la palabra clave record para definir un [tipo de referencia](https://learn.microsoft.com/es-mx/dotnet/csharp/language-reference/builtin-types/reference-types) que proporciona funcionalidad integrada para encapsular los datos. C# 10 permite la sintaxis record class como sinónimo para aclarar un tipo de referencia y record struct para definir un [tipo de valor](https://learn.microsoft.com/es-mx/dotnet/csharp/language-reference/builtin-types/value-types) con una funcionalidad similar.

Al crear un `record` por **valor** los método de igual se basan en los valores que contienen las propiedades del objeto y no en la referencia del objeto.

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

Para declarar un `record` como estructura es necesario utilizar la palabra reservada `struct`.

```csharp
public readonly record struct Point(double X, double Y, double Z);
```
```csharp
public record struct Point
{
    public double X { get; init; }
    public double Y { get; init; }
    public double Z { get; init; }
}
```

## Diferencias entre Record y Class
La principal diferencia entre clase y tipo de registro en C# es que un registro tiene el objetivo principal de <span style ="color:#ff6347;">almacenar datos</span>, mientras que una clase define la responsabilidad. Los registros son inmutables, mientras que las clases no lo son.

En pocas palabras, una clase es un concepto de programación orientada a objetos que envuelve datos con funcionalidad, mientras que un registro representa un conjunto de datos.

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

Un objeto de valor es un objeto pequeño que representa una entidad simple cuya igualdad no se basa en la identidad. Dos objetos de valor son iguales cuando tienen el mismo valor, no siendo necesariamente el mismo objeto

Características principales:

* No tienen identidad.
* Son inmutables.

### Inmutabilidad

Un `record` no es necesariamente inmutable. Es posible declarar propiedades con descriptores de acceso establecidos y campos que no son de solo lectura. Pero si bien los registros pueden ser mutables, facilitan la creación de modelos de datos inmutables.

### Igualdad

La igualdad de valores significa que dos variables de un `record` son iguales si los tipos coinciden y todos los valores de propiedades y campos coinciden. Para otros tipos de referencia, igualdad significa identidad. Es decir, dos variables de un tipo de referencia son iguales si se refieren al mismo objeto.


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

## [Class vs Record : Compilación](https://josipmisko.com/posts/c-sharp-class-vs-record)
Tras la compilación **CSharp** genera código "class code" basada en la definición de `record`.

![image](https://user-images.githubusercontent.com/4195935/230654575-73aced77-ac80-4d12-b1c8-b4f726ddaf1c.png)


Bibliografía
* [Records (C# reference)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)
* [Class vs Record: Difference between class and record type in C#](https://josipmisko.com/posts/c-sharp-class-vs-record)
* [C# 9.0 – Specification – Records](https://geeks.ms/jorge/2020/09/25/c-9-0-specification-records/)
* [[Best practice] C# 9 Records as DDD Value Objects with EF Core 6](https://dev.to/antoniofalcaojr/best-practice-c-9-records-as-ddd-value-objects-with-ef-core-6-502p)
* [C# 9 Records as DDD Value Objects](https://enterprisecraftsmanship.com/posts/csharp-records-value-objects/)
* [DDD Value Objects as C# Records: The Missing Manual](https://dev.to/x789/ddd-value-objects-as-c-records-the-missing-manual-2fja)