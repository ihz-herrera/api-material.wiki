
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
## Para poder **comprobar **que un método concreto del código de producción funciona correctamente, y emitir ciertas regresiones en cualquier parte del ciclo de vida del desarrollo de software.

Iniciaremos este webinar primero creando la carpeta llamada **Helpers**, en esta carpeta contendremos clases en su mayoría estáticas que contengan recursos para solventar una o varias prueba unitaria.
* Crear la carpeta Helpers dentro del proyecto de pruebas unitarias
* Crear dentro de esta carpeta la clase NumericalExpressionsHelper.cs

``` csharp
