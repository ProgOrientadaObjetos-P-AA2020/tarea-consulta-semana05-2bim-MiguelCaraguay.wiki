JUnit es la herramienta utilizada para realizar pruebas unitarias en Java.

Definimos prueba unitaria como la prueba de uno de los módulos que componen un programa.

El concepto fundamental en estas herramientas es el caso de prueba (test case), y la suite de prueba (test suite). Los casos de prueba son clases o módulos que disponen de métodos para probar los métodos de una clase o módulo concreta/o. Así, para cada clase que quisiéramos probar definiríamos su correspondiente clase de caso de prueba. Mediante las suites podemos organizar los casos de prueba, de forma que cada suite agrupa los casos de prueba de módulos que están funcionalmente relacionados.

JUnit tiene integrados plugins en diferentes editores de texto que permiten que la generación de las plantillas necesarias para la creación de las pruebas de una clase Java se realice de manera automática.

El framework provee al usuario de herramientas, clases y métodos que le facilitan la tarea de realizar pruebas en su sistema y así asegurar su consistencia y funcionalidad.

## Métodos
A grandes rasgos, una clase de Test realizada para ser tratada por JUnit 4 tiene una estructura con 4 tipos de métodos:

### Método setUp:
 Asignamos valores iniciales a variables antes de la ejecución de cada test. Si solo queremos que se inicialicen al principio una vez, el método se debe llamar "setUpClass"
### Método tearDown: 
Es llamado después de cada test y puede servir para liberar recursos o similar. Igual que antes, si queremos que solo se llame al final de la ejecución de todos los test, se debe llamar "tearDownClass"
### Métodos Test:
 Contienen las pruebas concretas que vamos a realizar.
### Métodos auxiliares.

## Anotaciones
Se llama anotaciones a caracteres especiales. Se trata de palabras clave que se colocan delante de los métodos definidos antes y que indican a las librerías JUnit instrucciones concretas.

A continuación pasamos a ver las más relevantes:

### @RunWith:
 Se le asigna una clase a la que JUnit invocará en lugar del ejecutor por defecto de JUnit
### @Before:
 Indicamos que el siguiente método se debe ejecutar antes de cada test (precede al método setUp). Si tiene que preceder al método setUpClass, la notación será "@BeforeClass"
### @After: 
Indicamos que el siguiente método se debe ejecutar después de cada test (precede al método tearDown). Si tiene que preceder al método tearDownClass, la notación será "@AfterClass"
### @Test:
 Indicamos a Junit que se trata de un método de Test. En versiones anteriores de JUnit los métodos tenían que tener un nombre con la siguiente estructura: "test". Con esta notación colocada delante de los métodos podemos elegir el nombre libremente.

Las condiciones de aceptación del test se implementa con los asserts. Los más comunes son los siguientes:

* assertTrue/assertFalse (condición a testear): Comprueba que la condición es cierta o falsa.
* assertEquals/assertNotEquals (valor esperado, valor obtenido). Es importante el orden de los valores esperado y obtenido.
* assertNull/assertNotNull (object): Comprueba que el objeto obtenido es nulo o no.
* assertSame/assertNotSame(object1, object2): Comprueba si dos objetos son iguales o no.
* fail(): Fuerza que el test termine con fallo. Se puede indicar un mensaje.

Un ejemplo grafico de las funciones que nos permite hacer JUnit para una prueba unitaria de nuestros métodos.

![](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-MiguelCaraguay/master/imagenes/imagen.png)

(Dept. Ciencia de la Computación e IA. (s. f.-b). [Ejemplo descriptivo de JUnit ]. Recuperado de http://www.jtech.ua.es/j2ee/publico/lja-2012-13/sesion04-apuntes.html#Un+ejemplo+sencillo)

En conclusión  JUnit es un conjunto de clases opensource que nos permiten probar nuestras aplicaciones Java.

## Bibliografia:
* López, E. J. A. (s. f.). Guía rápida y definitiva para iniciarse con testing unitario. Recuperado 7 de julio de 2020, de https://blog.softtek.com/es/testing-unitario
* JUNTA DE ANDALUCÍA. (s. f.). JUnit | Marco de Desarrollo de la Junta de Andalucía. Recuperado 7 de julio de 2020, de http://www.juntadeandalucia.es/servicios/madeja/sites/default/files/historico/1.3.0/contenido-recurso-248.html
* Dept. Ciencia de la Computación e IA. (s. f.). Casos de prueba: JUnit. Recuperado 7 de julio de 2020, de http://www.jtech.ua.es/j2ee/publico/lja-2012-13/sesion04-apuntes.html#Un+ejemplo+sencillo