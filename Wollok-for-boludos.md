# Woah there  
Cómo llegaste acá?

Welcome to the gloriosa™ guía de Wollok. Porque Wollok es una cagada, y si pensaste que buscar en google te iba a servir de algo, estás equivocado.

En un principio, necesitamos instalar Wollok. Todas las instrucciones de cómo instalarlo están [acá](http://www.wollok.org/instalacion/), pero pasando rápido, necesitamos el [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), y el Wollok propiamente dicho se baja de la página anterior. El JDK se instala a través del archivo descargado, y para Wollok se descomprime el .rar y en teoría todo debería estar listo. Así que el Wollok es portable y lo pueden poner en cualquier carpeta que quieran

# Arrancamos?

Ya tenemos Wollok listo para trabajar. Para iniciarlo hacemos lo de siempre: doble click en el wollok.exe que tienen en la carpeta que descomprimieron. Lo próximo que queremos hacer es abrir un proyecto nuevo. Archivo -> Nuevo -> Proyecto Wollok. Esto debería mostrarles una ventana que les pide un nombre y un directorio para el proyecto. Por ahora no nos importa la dirección del proyecto, se guarda por default en la carpeta "Workspace", que está dentro de la carpeta Wollok que descomprimimos, pero más adelante vamos a volver a la dirección del proyecto y todo eso.

Una vez que creamos el proyecto, se crea una carpeta a la izquierda, y para empezar a programar, tenemos que abrir esta carpeta, y abrir la carpeta dentro (src), y luego abrimos el archivo .wlk, llamado por default 'example'. Si queremos cambiarle el nombre, click derecho -> refactorizar -> redenominar, y le ponemos el nombre que queremos (lo mismo aplica a la carpeta del proyecto wollok que creamos).  

![](https://i.imgur.com/W3lxFmt.png)

### Eclipse en general

Wollok usa Eclipse como interfaz de trabajo. De hecho, todo lo dicho hasta acá es más Eclipse que Wollok. Por default, el tema clásico es todo blanco, pero es horrible. Se puede arreglar de una simple manera: click derecho en la pantalla -> Preferencias -> General -> Aspecto. Personalmente me gusta el Dark, porque no te mata la vista. Ahora, para que los cambios se concreten, hay que reiniciar Wollok (Archivo -> Reiniciar). Pero ahora no vemos las variables, entre otras, porque son azul oscuro. Click derecho -> Wollok -> Coloreado de sintaxis. Y le podemos cambiar los colores a todas las palabras, cuestión de elegir el que más guste a cada uno.

![](https://i.imgur.com/ANJ5edx.png)  
Ejemplo de cómo lo tengo yo

Otra herramienta bastante útil de Eclipse es la capacidad de cambiar el nombre de una variable, y cambiar el nombre de _todas_ las variables con ese nombre, dentro de un mismo objeto.

Y hace un rato hable del directorio del proyecto. Como ya dije antes, por default es la carpeta Workspace. El directorio le proporciona a Eclipse los proyectos con los cuáles trabajar. Si queremos abrir un proyecto que no esta en el directorio, podemos simplemente ir a Archivo -> Abrir fichero y buscamos el .wlk que queremos. Pero si queremos el proyecto completo, tenemos que importarlo. Pero para importar un proyecto, necesitamos **otro** proyecto sobre el cual importarlo.

1. Primero creamos un proyecto nuevo, este proyecto no importa porque lo vamos a sobrescribir.  
2. Vamos a Archivo -> Importar -> General -> Sistema de Archivos. Esto abre una ventana en la cuál tenemos dos carpetas a buscar: la superior es el proyecto que queremos importar, y la inferior el proyecto sobre el cual importar.  
3. Tildamos la carpeta que aparece de nuestro proyecto y le damos a finalizar, sí a todo. Ahora tenemos el proyecto listo para trabajar.

![](https://i.imgur.com/4Xh4mO7.png)

Lo bueno de esto es que una vez que lo importamos una vez el proyecto, ya queda ahí para siempre. 

Hasta acá todo bien, obviamente sería más fácil mover el proyecto a Workspace y nos ahorramos varios clicks. Pero, ¿qué pasa si tengo 30 proyectos? Usando el método anterior, uno por uno, es una pérdida de tiempo. Y si quiero pasarlos de una carpeta a otra, con el espacio que ocupan puede tomar un buen tiempo. Hay dos maneras:

**Abrir proyecto desde el sistema**  
Archivo -> Open Projects from file System y de acá buscamos la carpeta para importar. Podemos importar una carpeta completa donde estén todos los proyectos, o un solo proyecto. Y ya tenemos todo listo para trabajar.

![](https://i.imgur.com/dSIOpLG.png)

**Cambiar el espacio de trabajo**  
Entonces, si lo que queremos es cambiar el directorio, vamos a Archivos -> Cambiar espacio de trabajo -> Otras, y buscamos la carpeta raíz donde estén todos nuestros proyectos. Wollok se reinicia para actualizar el espacio de trabajo actual, y ahora tenemos todos los proyectos de esa carpeta. Y ahora la próxima vez que vayamos a cambiar el espacio de trabajo, debería aparecer sobre otras, como una entrada de acceso rápido (el proceso de reinicio de Wollok sucede siempre de todos modos).

![](https://i.imgur.com/DTFm8hh.png)

**Nota:** supuestamente hay una forma de hacer que Eclipse te pregunte el espacio de trabajo al iniciar, ahorrándote el reiniciar. Para eso vamos a Ventana -> Preferencias -> General -> Inicio y apagado, y marcamos la opción que dice "renovar espacio de trabajo al iniciar". Por lo pronto, a mi no me funcionó, pero puede ser nomás mi mala suerte.~ 

**Protip:** ctrl+E abre una lista de todas las tabs, mientras que ctrl+F6 abre una lista de las tabs sobre donde tienen el cursor parado para navegar rápidamente entre las pestañas que tengan abiertas.
 
### Wollok

Como noción básica del tema, voy a pasar rápidamente por la sintaxis general de las estructuras principales:  
* `object nombreDelObjeto{ <bloqueDeCódigo> }`  
* `method nombreDelMetodo(<parametrosQueNecesite>){ <asignacion o return > }`  
* `var nombreDeLaVariable`  
* `class NombreDeLaClase _(inherits NombreDeOtraClase)_ { <bloqueDeCódigo> } ` 

Muy por arriba acá están todas las estructuras que usamos (hasta ahora). Ahora con cosas de Wollok que vamos a usar.  
Lo primero, los tests. Nos sirven para asegurarnos que lo que estamos haciendo está funcionado como debería. Por ejemplo, si yo hago un programa que sume dos números, y le paso 2 y 3, quiero que me devuelva 5. El test me permite chequear esto sin que yo tenga que probarlo por la consola.  
Obviamente, la idea del test es probarlo con cosas que requieren un poco más de trabajo (como asignar distintos objetos y variables). Hay que confiar en que si el test está dando positivo, es porque el programa está funcionando correctamente. 

Pero bueno, vamos al punto. Para iniciar un test, hacemos click derecho en el proyecto -> Nueva -> test de Wollok. Esto  nos abre una nueva página de código, con extensión .wtest, por default llamado test.wtest. La sintaxis básica de un test es de la forma:

`import example.*`  
`test "lo que quiero testear"{`  
`<un bloque de código a procesar>`  
`assert.equals(algoAComparar, otroAComparar)`  
`}`

Lo que quiere decir esto es, declaramos un test, con un string que es lo que estoy queriendo testear (el ejemplo anterior, "2 más 3 es 5". En el bloque de código ponemos el procesamiento que sea necesario, como asignar el valor a una variable, o declarar una nueva variable con un valor. En el assert chequeamos el valor deseado con el valor resultado. Por ejemplo, para 2 + 3 = 5 pondría (5, 2 + 3), lo cual es correcto. También existe assert.that, que chequea una comparación. A modo de ejemplo, 5 es mayor a 2, entonces lo chequeo: assert.that(5 > 2).  
Entonces, en resumen, en el test tenemos que hacer el procesamiento de datos (asignación de variables, declaración, etc.), para luego corroborar que el valor deseado coincida con el valor procesado. De esto, debemos suponer que el programa funciona correctamente.  

**Nota:** para acceder a lang.wlk escribimos new List en una hoja de test, y parado sobre la palabra List apretamos F3. Esto debería abrir una nueva hoja de trabajo llamada lang.wlk, donde especifica (supongo todos) los métodos de Wollok para cada tipo de variable, y algunas cosas más.

![](https://i.imgur.com/N24c0rA.png)

Por último, pero no menos importante, es la opción de trabajar con varios archivos .wlk en simultáneo. La utilidad de esto es poder separar las distintas estructuras entre sí. Por ejemplo, tener las clases por un lado y los WKO (Well-Known object) por otro. Para ello, hacemos click derecho en el .wlk -> Nueva -> Objetos y Clases de Wollok. Le asignamos un nombre (lo de objetos y clases, por lo pronto, no parece influir), y de acá arrancamos a programar cada cosa por separado.

Eh, pero loco! Ahora ya no puedo llamar a una clase o a un objeto si están separados!

Para eso, arriba de todo debemos escribir  
`import <nombreDelArchivo>.*`  

El asterisco indica que se están importando **todos** los contenidos del archivo. Si yo quiero limitar lo que importe, uso  
`import <nombreDelArchivo>.<nombreDeLoQueImportar>`

![](https://i.imgur.com/ZwKYB9B.png)

Y por ahora esto es todo lo que logré entender de Wollok. Wollok es feo.