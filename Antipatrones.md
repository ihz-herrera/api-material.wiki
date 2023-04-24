# Antipatrones de Diseño

## The God
Un programa omnipresente y desconocido. Aquel sistema donde una sola clase ó modulo (la función main o equivalente) hace todo. Así que el programa es un solitario y único archivo de muchísimas líneas. En consecuencia, tenemos un código desorganizado y fuertemente interdependendiente.

## Golden Hammer
También conocida como la técnica de la barita mágica. Es un vicio relacionado con aferrarse a un paradigma, para solucionar todos los problemas que se nos presenten al desarrollar sistemas, como por ejemplo, siempre querer usar el mismo lenguaje de programación para todos los desarrollos, sea o no conveniente. Es el caso de enamorarnos de .Net, de Java, de PHP. Es importante comprender que cada uno tiene capacidades y limitaciones en aplicaciones particulares. En consecuencia se trata de, uno, el uso obsesivo de una herramienta, y dos, una terquedad de los desarrolladores para usar un paradigma de solución en todos los programas. Lo cual conlleva ocasionalmente a consumir mucho más esfuerzo para resolver un problema.

## Lava Flow 
Tal como lo indica su nombre “programar al estilo volcán”. Es construir grandes cantidades de código de manera desordenada, con poca documentación y poca claridad de su función en el sistema. Conforme el sistema avanza en su desarrollo, y crece, se dice que estos flujos de lava se solidifican, es decir, se vuelve mucho más complicado corregir los problemas que originan, y el desorden va creciendo geométricamente.

## Packratting
Consumir recursos de memoria en exceso debido a no liberar objetos reservados dinámicamente una vez que ya han dejado de ser utilizados.

## Poltergeist 
Son diseños no dimensionados correctamente, es decir se tienen demasiadas clases en un programa o tablas en una base de datos. También puede ser clases o tablas con mínimas responsabilidades. Muchas veces se utiliza para disfrazar la presencia del anti-patrón The God. Se colocan clases inútiles, que disfrazan el hecho que todo el sistema se encuentra construido en uno, o unos cuantos archivos, módulos o clases. Este anti-patrón sugiere un modelo de análisis y/o diseño inestable: el diseño no coincide con la implementación, y por ello es imposible hacer extensiones al sistema, porque entre tanto “fantasma”, encontrar los elementos relevantes es imposible.

## Input kludge
No especificar e implementar el manejo de entradas inválidas.

## Sequential coupling 
Construir una clase que necesita que sus métodos se invoquen en un orden determinado.

## Heroic naming
Identificar los componentes de un programa (interfaces, clases, propiedades, métodos…) con nombres que provocan aparente una estandarización con la ingeniería del software pero que en realidad oculta una implementación anárquica.

## Boat anchor
Retener partes del sistema que ya no tienen utilidad.

## Hard code
Hacer supuestos sobre el comportamiento del sistema en su estructura o secuencia de implementación, por ejemplo: flujos estáticos e invariables debido a falta de previsión sobre elementos que puedan variar en el futuro.

## Blind faith
Despreocuparse de la comprobación de los resultados que produce una subrutina, o bien de la efectividad de un parche o solución a un problema.

## Primitive Obsession
Es un code smell y tipo de anti-patron donde estas tratando de usar datos primitivos para definir modelos basicos de dominio. Es una obsesion en usar primitivos para todo, y ciertamente no es la mejor manera.

## Modelo de Dominio Anémico

En domain driven design se suele hablar del anti-patrón o smell del modelo anémico. Este anti-patrón ocurre cuando las entidades de dominio están diseñadas de tal modo que no son más que simples DTO, objetos que contienen estado, pero que no tienen apenas comportamiento de negocio, o simplemente no tienen ninguno en absoluto.

En esos casos, el comportamiento de negocio suele estar distribuido en diferentes tipos de objetos: servicios, managers, etc, los cuales se realizan su tarea preguntando a nuestras magras entidades sobre su estado y cambiándolo si es necesario.

## [Naming Smell](https://hilton.org.uk/blog/naming-smells)

## [Naming Part 2](https://www.mindprod.com/jgloss/unmainnaming.html)


## [variable-name-anti-patterns](https://www.codewithjason.com/variable-name-anti-patterns/)