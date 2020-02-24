# Functional Programming

## Introduction to the Functional Programming Challenges

La programación funcional es un enfoque para el desarrollo de software basado en la evaluación de funciones. Al igual que las matemáticas, las funciones en la programación asignan entrada a salida para producir un resultado. Puede combinar funciones básicas de muchas maneras para crear programas cada vez más complejos.

La programación funcional sigue algunos principios básicos:

* Las funciones son independientes del estado del programa o de las variables globales. Solo dependen de los argumentos que se les pasan para hacer un cálculo.

* Las funciones intentan limitar cualquier cambio en el estado del programa y evitar cambios en los objetos globales que contienen datos.

*  Las funciones tienen efectos secundarios mínimos en el programa.

El enfoque de desarrollo de software de programación funcional divide un programa en partes pequeñas y comprobables. Esta sección cubre los principios básicos de programación funcional en JavaScript.

__Upcoming Lessons__

* [Learn About Functional Programming](#learn_FP)
* [Understand Functional Programming Terminology](#under_fp)
* [Understand the Hazards of Using Imperative Code](#underst_hazards)

<a name="learn_FP"></a>
### Learn About Functional Programming

La programación funcional es un estilo de programación donde las soluciones son funciones simples y aisladas, sin efectos secundarios fuera del alcance de la función.

`` INPUT -> PROCESS -> OUTPUT``

La programación funcional:

1) Funciones aisladas: no hay dependencia del estado del programa, que incluye variables globales que están sujetas a cambios.

2) Funciones Puras: la misa entrada siempre da la misma salida.

3) Funciones con efectos secundarios limitados: cualquier cambio o mutación en el estado del programa fuera de la función se controla cuidadosamente.

A los miembros de freeCodeCamp les encante el té.

En el editor de código, las funciones prepareTea y getTea ya están definidas para usted. Llama a la función getTea para obtener 40 tazas de té para el equipo y almacénalas en la variable tea4TeamFCC.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Functional_Programming/learn-about-functional-programming.js)


<a name="under_fp"></a>
### Understand Functional Programming Terminology

El equipo de FCC tuvo un cambio de humor y ahora quiere dos tipos de té: té verde y té negro. Hecho general: los cambios de humos del cliente son bastante comunes.

Con esa información, tendremos que volver a visitar la función ``getTea`` del último desafío para manejar varias solicitudes de té. Podemos modificar ``getTea`` para aceptar una función como parámetro para poder cambiar el tipo de té que prepara. Esto hace que ``getTea`` sea más flexible y le da al programador más control cuando las solicitudes del cliente cambian.

Pero primero, cubramos algo de terminología funcional:

_Callbacks_ son las funciones que se deslizan o pasan a otra función para decidir la invocación de esa función. Es posible que los haya visto pasar a otros métodos, por ejemplo, ``filter``, la función de callbacks le dice a JavaScript los criterios para filtrar una matriz.

Las funciones que pueden asignarse a una variable, pasarse a otra función o devolverse desde otra función como cualquier otro valor normal, se denominan funciones de primera clase. En JavaScript, todas las funciones son funciones de primera clase.

Las funciones que toman una función como argumento devuelven una función como valor de retorno se denominan funciones de orden superior.

Cuando las funciones se pasan a otra función o se devuelven desde otra función, las funciones que pasan o devuelven se pueden llamar _lambda_.

Prepare 27 tazas de té verde y 13 de té negro y guárdelas en las variables tea4GreenTeamFCC y tea4GreenTeamFCC , respectivamente. Tenga en cuenta que la función getTea se ha modificado, por lo que ahora toma una función como primer argumento. 

Nota: Los datos (el número de tazas de té) se proporcionan como último argumento. Discutiremos esto en más lecciones posteriores.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Functional_Programming/understand-functional-programming-terminology.js)

<a name="underst_hazards"></a>
### Understand the Hazards of Using Imperative Code

La programación funcional es un buen hábito. Mantiene su código fácil de administrar y lo salva de errores furtivos. Pero antes de llegar allí, veamos un enfoque imperativo de la programación para resaltar dónde puede tener problemas.

En Inglés (y en muchos otros idiomas), el tiempo imperativo se usa para dar mandatos. Del mismo modo, un estilo imperativo en la programación es aquel que le da a la computadora un conjunto de declaraciones para realizar una tarea.

A menudo, las declaraciones cambian el estado del programa, como actualizar variables globales. Un ejemplo clásico es escribir un bucle for que proporcione instrucciones exactas para iterar sobre los índices de una matriz.

En contraste, la programación funcional es una forma de programación declarativa. Le dice a la computadora lo que quiere hacer llamando a un método o función.

JavaScript ofrece muchos métodos predefinidos que manejan tareas comunes, por lo que no necesita escribir como debe realizarlas la computadora. Por ejemplo, en lugar de usar un bucle for mencionado anteriormente, podría llamar al método de ``map`` que maneja los detalles de iterar sobre una matriz. Esto ayuda a evitar errores semánticos, como los "Off By One Errors" que se trataron en la sección Depuración.

Considere el escenario: está navegando por la web en su navegador y desea realizar un seguimiento de las pestañas que se ha abierto. Intentemos modelar esto usando un código simple orientado a objetos.

Un objeto Windows está formado por pestañas y, por lo general, tiene más de una ventana abierta. Los títulos de cada sitio abierto en cada objeto Windows se mantienen en una matriz. Después de trabajar en el navegador (abrir pestañas nuevas, fusionar ventanas y cerrar pestañas), desea imprimir las pestañas que aún están abiertas.Las pestañas cerradas se eliminan de la matriz y se agregan pestañas nuevas (por simplicidad) al final de la misma.

El editor de código muestra una implementación de esta funcionalidad con funciones para ``tabOpen()``, ``tabClose()``, ``join()``. Las pestañas de matriz forman parte del objeto Windows que almacena el nombre de las páginas abiertas.

Examina el código en el editor. Está utilizando un método que tiene efectos secundarios en el programa, causando un comportamiento incorrecto. La lista final de pestañas abiertas, almacenada en ``finalTabs.tabs``  debe ser ``['FB', 'Gitter', 'Reddit', 'Twitter', 'Medium', 'new tab', 'Netflix', 'YouTube', 'Vine', 'GMail', 'Work mail', 'Docs', 'freeCodeCamp', 'new tab']`` pero la lista producida por el código es ligeramente diferente.

Cambie ``Window.prototype.tabClose `` para que elimine la pestaña correcta.

El código con la solución se encuentra aquí:[Download]()