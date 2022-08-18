
# Que son ? ⁉
* Las pruebas unitarias son pruebas pequeñas y cortas que verifican el comportamiento de un solo método o clase. Cuando el código que está probando se basa en otros métodos o clases, las pruebas unitarias se basan en simuladores de esas otras clases para que la prueba solo se enfoque en una cosa a la vez
# Que es xUnit? 😶
* xUnit.net is a free, open source, community-focused unit testing tool for the .NET Framework. Written by the original inventor of NUnit v2, xUnit.net is the latest technology for unit testing C#, F#, VB.NET and other .NET languages. xUnit.net works with ReSharper, CodeRush, TestDriven.NET and Xamarin. It is part of the [.NET Foundation](https://www.dotnetfoundation.org/), and operates under their [code of conduct](https://www.dotnetfoundation.org/code-of-conduct). It is licensed under [Apache 2](https://opensource.org/licenses/Apache-2.0) (an OSI approved license).

# Setup ⚙
Agregamos un nuevo proyecto a la solución . Selecciona Proyecto de Pruebas con XUnit, con el nombre ApiRest.Test con la versión 5.0 de Net.

![image](https://user-images.githubusercontent.com/36207601/185489135-bba12539-6dc9-418d-bd2b-a36cfe0757e7.png)

Se nos creara un archivo con la extensión .cs llamado UnitTest1 por el momento lo ignoraremos.

**Nuestra API puede ser vista desde distintos puntos de vista, puede ser vista a nivel entidad, a nivel modulo, a nivel funcionalidad, etc.**
**Tomando en cuenta esto vamos a segmentar nuestras pruebas en diferentes Apartados dividiendo nuestro nuevo proyecto de pruebas unitarias en carpetas.**

# Para que usar Pruebas Unitarias ? 🙉
## Para poder **comprobar** que un método concreto del código de producción funciona correctamente, y emitir ciertas regresiones en cualquier parte del ciclo de vida del desarrollo de software.

Iniciaremos este webinar primero creando la carpeta llamada **Helpers**, en esta carpeta contendremos clases en su mayoría estáticas que contengan recursos para solventar una o varias prueba unitaria.
* Crear la carpeta Helpers dentro del proyecto de pruebas unitarias
* Crear dentro de esta carpeta la clase NumericalExpressionsHelper.cs

``` csharp
    public static class NumericalExpressionsHelper
    {
        public const string PositiveIntegerOnly = "^[0-9]+$";
        public const string TenIntegersOnly = "^[0-9]{10}$";
        public const string SixAndTwo = @"^\d{1,6}(\.\d{1,2})?$";
        public const string Emails = @"^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*$";
    }
```
* Crear una carpeta llamada Tests a nivel de la carpeta Helpers
* Crear dentro da la carpeta tests una carpeta llamada ExpressionsTest
* Crear la Clase ExpressionsTest.cs



``` csharp
    public class ExpressionsTest
    {
        [Fact]
        public void EmailRegularExp_InvalidInput_ReturnInvalid()
        {

        }

        [Fact]
        public void EmailRegularExp_ValidInput_ReturnValid()
        {

        }
        [Theory]
        [InlineData("")]
        [InlineData("")]
        [InlineData(" ")]
        [InlineData("")]
        [InlineData("")]
        [InlineData("")]
        public void NumericalRegulaExp_PositiveIntegerOnly_InvalidInput_ReturnInvalid(string input)
        {

        }
        [Theory]
        [InlineData("")]
        [InlineData(")]
        [InlineData("")]
        public void NumericalRegulaExp_PositiveIntegerOnly_ValidInput_ReturnValid(string input)
        {
 
        }
        [Theory]
        [InlineData("")]
        [InlineData("")]
        [InlineData("")]
        [InlineData("")]
        [InlineData("")]
        [InlineData("")]
        public void NumericalRegulaExp_SixAndTwo_ValidInput_ReturnValid(string input)
        {

        }
    }
```
# Que es Fact y Theory ? 📰
El atributo **[Fact]** es utilizado por el ejecutor de pruebas de xUnit.net para identificar una prueba unitaria 'normal' - un método de prueba que no toma argumentos de método

El atributo **[Theory]** espera una o más instancias de DataAttribute para suministrar los valores de los argumentos del método de una prueba parametrizada

# Otros Recursos 📝
**ClaimsCompare.cs**

``` csharp
    public class ClaimsCompare : EqualityComparer<Claim>
    {
        public override bool Equals(Claim x, Claim y)
        {
            if (x == null || y == null)
                return false;
            return (x.Type == y.Type && x.Value == y.Value);
        }

        public override int GetHashCode([DisallowNull] Claim claim)
        {
            return claim.GetHashCode();
        }
    }
```

**ClaimsCompareTest.cs**

``` csharp
    public class ClaimsCompareTest
    {
        protected readonly ClaimsCompare _compare;
        public ClaimsCompareTest()
        {
            _compare = new ClaimsCompare();
        }
        [Fact]
        public void ClaimsCompare_GetHashcode()
        {

        }
        [Fact]
        public void ClaimsCompare_Equals_NullClaims_ReturnFalse()
        {

        }
        [Theory]
        [InlineData("123","123")]
        [InlineData("ABC","123")]
        public void ClaimsCompare_Equals_ValidateEqualClaims_ReturnTrue(string value,string type)
        {

        }
    }
```

# Que es Mock ? 🦧

Moq (pronounced "Mock-you" or just "Mock") is the only mocking library for .NET developed from scratch to take full advantage of .NET Linq expression trees and lambda expressions, which makes it the most productive, type-safe and refactoring-friendly mocking library available. And it supports mocking interfaces as well as classes. Its API is extremely simple and straightforward, and doesn't require any prior knowledge or experience with mocking concepts.