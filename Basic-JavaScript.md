# Basic JavaScript

## Introduction to JavaScript

JavaScript es un lenguaje de programación de alto nivel que admiten todos los navegadores web modernos. También es una de las tecnologías principales de la web, junto con HTML y CSS que pueden haber aprendido anteriormente. Esta sección cubrirá conceptos básicos de JavaScript, que van desde variables y aritmética hasta objetos y bucles.

### Comment Your JavaScript Code

Los comentarios son líneas de código que JavaScript ignorará intencionalmente. Los comentarios son una excelente manera de dejar notas para usted y para otras personas que luego necesitarán averiguar qué hace ese código.

Hay dos maneras de escribir comentarios en JavaScript.

Usando ``//`` le indicará a JavaScript que ignore el resto del texto de la línea actual:

```
//This is a in-line comment.
```

Puede hacer un comentario de varias líneas que comiencen con ``/*`` y termine con ``*/`` .

```
/* This is a 
multi-line comment*/
```
__Best Practice__

A medida que escribe el código, debe agregar comentarios regularmente para aclarar la función de partes de su código. Un buen comentario puede ayudar a comunicar la intención de su código, tanto para los demás como para su futuro.

Intente crear un comentario de cada tipo.

El código con la solución se encuentra aquí: [Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/comment-your-javascript-code.js)

### Declare JavaScript Variables

En informática, los datos son cualquier cosa que sea significativa para la computadora. JavaScript proporciona siete tipos de datos diferentes que son ``undefined``, ``null``, `` boolean``, ``string``, `` symbol``, ``number`` y ``object``.

Por ejemplo, los ordenadores distinguen entre el número 12, y cadenas strings como "12", "dog" o "123 cats", que son colecciones de caracteres. Las computadoras pueden realizar operaciones matemáticas en un número, pero no en un string.

Las _Variables_  permiten a las computadoras almacenar y manipular datos de forma dinámica. Lo hacen mediante el uso de una ``label`` para señalar los datos en lugar de utilizar los datos en sí. Cualquiera de los siete tipos de datos puede almacenarse en una variable.

 Las ``Variables`` son similares a las variables x e y que se usan en matemáticas, lo que significa que son un nombre simple para representar los datos a los que nos referimos. Las variables de computadora difieren de las variables matemáticas en que pueden almacenar diferentes valores en diferentes momentos.

Le decimos a JavaScript que cree o declare una variable colocando la palabra clave ``var`` delante de ella así:

`` var ourName;``

ese código crea una variable, llamada ourName. En JavaScript terminamos las declaraciones con un punto y coma. Los nombres de las variables pueden estar formadas por números, letras, $ o _ , pero no pueden contener espacios ni comenzar con un número.

Use la palabra var, para crear una variable llamada myName. 

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/declare-javascript-variables.js)

### Storing Values with the Assignment Operator

En JavaScript, puede almacenar un valor en una variable con el operador de asignación (=).

`` myVariable = 5;``

Esto asigna el valor del número 5 a la variable, myVariable.

La asignación va siempre de derecha a izquierda. Todo a la derecha del operador = se resuelve antes de asignar el valor a la variable de la izquierda del operados.

```
myVar = 5;
myNum = myVar;
```
Esto asigna 5 a myVar y myVar a myNum.

Asigne el valor 7 a la variable a y luego asigne el contenido de a a la variable b.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/storing-values-with-the-assignment-operator.js)

### Initializing Variables with the Assignment Operator

Es común inicializar una variable a un valor inicial en la misma línea que se declara.

``var myVar = 0;``

Crea una nueva variable llamada myVar y le asigna un valor inicial de 0.

Defina una variable a con un var e inicialícela en un valor de 9.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/initializing-variables-with-the-assignment-operator.js)

### Understanding Uninitialized Variables

Cuando se declaran las variables de JavaScript, tienen un valor inicial de ``undefined``. Si realiza una operación matemática en una variable undifined, su resultado será ``Nan``, que significa, Not a Number. Si concatena un string con una variable undefined, obtendrá un string "undefined".

Inicialice las tres variables a, b y c, con 5, 10 y "I am a" respectivamente para que no estén indefinidas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/understanding-uninitialized-variables.js)

### Understanding Case Sensitivity in Variables

En JavaScript, todas las variables y nombres de funciones distinguen entre mayúsculas y minúsculas. Esto significa que la capitalización importa.













