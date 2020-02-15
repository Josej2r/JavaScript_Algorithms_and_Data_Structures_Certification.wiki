# ECMAScript 6 

## Introduction to the ES6 Challenges

EMCAScript es un versión estandarizada de JavaScript con el objeto de unificar las especificaciones y características del lenguaje. Como todos los principales navegadores y tiempos de ejecución de JavaScript siguen esta especificación, el término ECMAScript es intercambiable con el término JavaScript.

La mayoría de los desafíos en freeCodeCamp utilizan la especificación ES5 del lenguaje, finalizada en 2009. Pero JavaScript es un lenguaje de programación en evolución. A medida que se agregan características y se realizan revisiones, se lanzan nuevas versiones del lenguaje para uso de los desarrolladores. 

La versión estandarizada más reciente se llama ES6, lanzada en 2015. Esta nueva versión del lenguaje agrega algunas características poderosas que se cubrirán en esta sección de desafíos, que incluyen:

* Arrow functions
* Classes
* Modules
* Promises
* Generators
* ``let`` y ``const``

Nota: No todos los navegadores son compatibles con las funciones de ES6. Si usa ES6 en sus proyectos, es posible que necesite usar un programa (transpiler) para convertir su código ES6 en ES5 hasta que los navegadores admitan ES6.


### Explore Differences Between the var and let Keywords

Uno de los mayores problemas al declarar variables con la palabra clave ``var`` es que puede sobrescribir las declaraciones de variables sin un erro.

```
var camper = 'James';
var camper = 'David';
console.log(camper);
// logs 'David'
```

Como puede ver en el código anterior, la variable ``camper`` se declara originalmente como ``James`` y luego se invalida cono ``David``. En una aplicación pequeña, es posible que no se encuentra con este tipo de problema, pero cuando su código se hace más grande, puede sobrescribir accidentalmente una variable que no pretendía sobre escribir. Debido a que este comportamiento no arroja un erro, buscar y corregir errores se vuelve más difícil.

Se introdujo una nueva palabra clave ``let`` en ES6 para resolver este problema potencial con la palabra clave ``var``. Si reemplazara ``var`` con ``let`` en la declaraciones de variables del código anterior, el resultado sería un error.

```
let camper = 'James';
let camper = 'David'; // throws an error
```

Este error se puede ver en la consola de su navegador. Entonces, a diferencia de var, cuando se usa let, una variable con el mismo nombre solo se puede declarar una vez. Tenga en cuenta el ``use strict``. Esto habilita el __Modo Estricto__, que detecta errores de codificación comunes y acciones "inseguras". Por ejemplo:

```
"use strict";
x = 3.14; // throws an error because x is not declared
```
Actualice el código para que solo use la palabra clave let.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/explore-differences-between-the-var-and-let-keywords.js)

### Compare Scopes of the var and let Keywords

Cuando declara una variable con la palabra clave var, se declara globalmente o localmente si se declara dentro de una función. 

La palabra ``let`` se comporta de manera similar, pero con algunas características adicionales. Cuando declara una variable con la palabra let dentro de un bloque, declaración o expresión, su alcance se limita a ese bloque, declaración o expresión.

Por ejemplo:

```
var numArray = [];
for (var i = 0; i < 3; i++) {
  numArray.push(i);
}
console.log(numArray);
// returns [0, 1, 2]
console.log(i);
// returns 3
```

Con la palabra clave var, se declara globalmente. Entonces, cuando se ejecuta i++, actualiza la variable global. Este código es similar al siguiente:

```
var numArray = [];
var i;
for (i = 0; i < 3; i++) {
  numArray.push(i);
}
console.log(numArray);
// returns [0, 1, 2]
console.log(i);
// returns 3
```

Este comportamiento causará problemas si crea una función y la almacena para su uso posterior dentro de un bucle for que usa la variable i. Esto se debe a que la función almacenada siempre se referirá al valor de la variable global i actualizada.

```
var printNumTwo;
for (var i = 0; i < 3; i++) {
  if (i === 2) {
    printNumTwo = function() {
      return i;
    };
  }
}
console.log(printNumTwo());
// returns 3
```

Como puede ver, printNumTwo() imprime 3 y no 2. Esto se debe a que el valor asignado a i se actualizó y printNumTwo () devuelve el i global y no el valor que tenía cuando se creó la función en el bucle for. La palabra clave ``let`` no sigue este comportamiento:

```
'use strict';
let printNumTwo;
for (let i = 0; i < 3; i++) {
  if (i === 2) {
    printNumTwo = function() {
      return i;
    };
  }
}
console.log(printNumTwo());
// returns 2
console.log(i);
// returns "i is not defined"

```

i no está definido porque no se declaró en el ámbito global. Solo se declara dentro de la instrucción for loop, printNumTwo() devolvió el valor correcto porque tres palabras clave son diferentes con valores únicos (0,1 y 2) fueron creadas por la palabra clave let dentro de la instrucción de bucle. 

Arregle el código para que declare en la instrucción if es una variable separada de lo que declare en la primera línea de la función. Asegúrese de no usa la palabra clave var en ningún lugar de su código.

Este ejercicio está diseñado para ilustrar la diferencia entre cómo var y let y el alcance de su declaración. Al programar una función similar a la utilizada en este ejercicio, a menudo es mejor usar diferentes nombres de variables para evitar confusiones.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/compare-scopes-of-the-var-and-let-keywords.js)

### Declare a Read-Only Variable with the const Keyword

La palabra clave ``let`` no es la única forma nueva de declarar variables. En ES6, también puede declarar variables utilizando la palabra clave ``const``

``const`` tiene todas las características increíbles que tiene, con la ventaja adicional de que las variables declaradas usando ``const`` son solo de lectura. Son un valor constante, lo que significa que una vez que una variable se asigna con const, no puede reasignar.

```
"use strict";
const FAV_PET = "Cats";
FAV_PET = "Dogs"; // returns error
```

Como puede ver, intentar reasignar una variable declarada con const arrojará un error. Siempre debe nombrar las variables que no desea reasignar utilizando la palabra clave ``const``. Esto ayuda cuando accidentalmente intenta reasignar una variable que debe mantenerse constante. Una práctica común al nombrar constantes es usar todas las letras mayúsculas, con palabras separadas por un guión bajo.

Nota: Es común que los desarrolladores usen identificadores de variables en mayúsculas para valores inmutables y minúculas o camelCase para valores mutables (objetos y matrices). En un desafío posterior, verá un ejemplo de un identificador de variable en minúsculas que se utiliza para una matriz.

Cambie el código para que todas las variables se declaren usando let o const. Use let cuando quiera que cambie la variable, y const cuando quiera que la variable permanezca constante. Además, cambie el nombre de las variables declaradas con const para cumplir con las prácticas comunes, lo que significa que las constantes deben estar en mayúsculas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/declare-a-read-only-variable-with-the-const-keyword.js)

### Mutate an Array Declared with const

La declaración ``const`` tiene muchos casos de uso en JavaScript moderno. 

Algunos desarrolladores prefieren asignar todas sus variables usando const por defecto, a menos que sepan que necesitarán reasignar el valor. Solo en ese caso, usan let.

Sin embargo es importante comprender que los objetos (incluidas matrices y funciones) asignados a una variable usando const todavía son mutables. El uso de la declaración const solo evita la reasignación del identificador de variable.

```
"use strict";
const s = [5, 6, 7];
s = [1, 2, 3]; // throws error, trying to assign a const
s[2] = 45; // works just as it would with an array declared with var or let
console.log(s); // returns [5, 6, 45]
```
Como puede ver, puede mutar el objeto [5, 6, 7] y la variable todavía apuntará a la matriz alterada  [5, 6, 45]. Al igual que todas las matrices, los elementos de la matriz en ``s`` son mutables, pero debido a que se usó conts, no puede usar el identificador de variable ``s`` para apuntar a una matriz diferentes usando el operador de asignación. 

Una matriz se declara como ``const s = [5, 7, 2]``. Cambie la matriz a [2, 5, 7] usando varias asignaciones de elementos.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/mutate-an-array-declared-with-const.js)

### Prevent Object Mutation

Como se vio en el desafío anterior, la declaración ``const`` por sí sola realmente no protege sus datos de la mutación. Para garantizar que sus datos no cambien, JavaScript proporciona una función ``Object.freeze`` para evitar la mutación de datos.

Una vez que el objeto está congelado, ya no puede agregar, actualizar o eliminar propiedades del mismo. Cualquier intento de cambiar el objeto será rechazado sin un error.

```
let obj = {
  name:"FreeCodeCamp",
  review:"Awesome"
};
Object.freeze(obj);
obj.review = "bad"; // will be ignored. Mutation not allowed
obj.newProp = "Test"; // will be ignored. Mutation not allowed
console.log(obj); 
// { name: "FreeCodeCamp", review:"Awesome"}
```
En este desafío, usará ``Object.freeze`` para evitar que las constantes matemáticas cambien. Debe congelar el objeto ´´MATH_CONSTANTS`` para que nadie pueda alterar el valor de PI, agregar o eliminar propiedades.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/prevent-object-mutation.js)

### Use Arrow Functions to Write Concise Anonymous Functions

En JavaScript, a menudo no necesitamos nombrar nuestras funciones, especialmente al pasar una función como argumento a otra función. En cambio, creamos funciones en línea. No necesitamos nombrar estas funciones porque no las reutilizaremos en ningún otro lugar.

Para lograr esto, a menudo usamos la siguiente sintaxis:

```
const myFunc = function() {
  const myVar = "value";
  return myVar;
}
```
ES6 nos proporciona el azúcar sintáctico para no tener que escribir funciones anónimas de esta manera. En su lugar, puede usar la sintaxis de la función de flecha.

```
const myFunc = () => {
  const myVar = "value";
  return myVar;
}
```
Cuando no hay un cuerpo de función, y solo un valor de retorno, la sintaxis de la función de flecha le permite omitir el return, así como los corchetes que rodean el código. Esto ayuda a simplificar funciones más pequeñas en declaraciones de una línea:

```
const myFunc = () => "value";
```
Este código aún devolverá value por defecto.

Vuelva a escribir la función asignada a la variable magic que devuelve una nueva Date() para usar la sintaxis de flecha. También asegúrese de que no se defina nada con var.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-arrow-functions-to-write-concise-anonymous-functions.js)

### Write Arrow Functions with Parameters

Al igual que una función normal, puede pasar argumentos a una función de flecha.

```
// doubles input value and returns it
const doubler = (item) => item * 2;
```
Si una función de flecha tiene un argumento único, los paréntesis que encierran el argumento pueden omitirse.

```
// the same function, without the argument parentheses
const doubler = item => item * 2;
```
Es posible pasar más de un argumento a una función de flecha.

```
// multiplies the first input value by the second and returns it
const multiplier = (item, multi) => item * multi;
```

Vuelva a escribir la función myContact que agrega el contenido de arr2 a arr1 para que la función usa la sintaxis de la función de flecha.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/write-arrow-functions-with-parameters.js)

### Set Default Parameters for Your Functions

Para ayudarnos a crear funciones más flexibles, ES6 presenta parámetros predeterminados para las funciones.

Mira este código:

```
const greeting = (name = "Anonymous") => "Hello " + name;

console.log(greeting("John")); // Hello John
console.log(greeting()); // Hello Anonymous
```

El parámetro predeterminado se activa cuando el argumento no está especificado ( no está definido). Como puede ver en el ejemplo anterior, el name del parámetro recibirá su valor predeterminado "Anonymous" cuando no proporcione un valor para el parámetro. Puede agregar valores predeterminados para tantos parámetros como desee.

Modifique el increment de la función agregando parámetros predeterminados para que agregue 1 al number si value no se especifica.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/set-default-parameters-for-your-functions.js)

### Use the Rest Parameter with Function Parameters

Para ayudarnos a crear funciones más flexibles, ES6 introduce el parámetro ``rest`` para parámetros de función. Con el parámetro rest (son los ... ), puede crear funciones que toman un número variable de argumentos. Estos argumentos se almacenan en una matriz a la que se puede acceder más tarde desde el interior de la función.

Mira este código:

```
function howMany(...args) {
  return "You have passed " + args.length + " arguments.";
}
console.log(howMany(0, 1, 2)); // You have passed 3 arguments.
console.log(howMany("string", null, [1, 2, 3], { })); // You have passed 4 arguments.
```
El parámetro rest elimina la necesidad de verificar la matriz de args y nos permite aplicar ``map()``, ``filter ()`` y ``reduce()`` en la matriz de parámetros.

Modifique la función ``sum`` usando el parámetro rest de tal manera que la suma de la función pueda tomar cualquier número de argumentos y devolver su suma.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-the-rest-parameter-with-function-parameters.js)

### Use the Spread Operator to Evaluate Arrays In-Place

ES6 presenta el operador _spread_ , que nos permite expandir matrices y otras expresiones en lugares donde se esperan múltiples parámetros o elementos. 

El siguiente código de ES5 utiliza ``apply()`` para calcular el valor máximo en una matriz:

```
var arr = [6, 89, 3, 45];
var maximus = Math.max.apply(null, arr); // returns 89
```
Tuvimos que usar ``Math.max.apply (null, arr)`` porque ``Math.max (arr)`` devuelve ``NaN. Math.max ()`` espera argumentos separados por comas, pero no una matriz. El operador spread hace que esta sintaxis sea mucho mejor para leer y mantener.

```
const arr = [6, 89, 3, 45];
const maximus = Math.max(...arr); // returns 89
```

``...arr`` devuelve una matriz desempaquetada. En otras palabras, extiende la matriz. Sin embargo, el operador de propagación solo funciona en el lugar, como en un argumento a una función o en una matriz literal. El siguiente código no funcionará:

```
const spreaded = ...arr; // will throw a syntax error
```

Copie todo el contenido de arr1 en otra matriz arr2 utilizando el operador spread (propagación).

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-the-spread-operator-to-evaluate-arrays-in-place.js)

### Use Destructuring Assignment to Extract Values from Objects

La _Destructuring Assignment_ es una sintaxis especial introducida en ES6, para asignar cuidadosamente los valores tomados directamente de un objeto.

Considere el siguiente código ES5:

```
const user = { name: 'John Doe', age: 34 };

const name = user.name; // name = 'John Doe'
const age = user.age; // age = 34
```
Aquí hay una declaración de asignación equivalente utilizando la sintaxis de desectructuración ES6:

```
const { name, age } = user;
// name = 'John Doe', age = 34
```
Aquí hay variables de ``name`` y ``age`` se crearán y se asignarán los valores de sus valores respectivos del objeto de usuario. Puedes ver cuánto más limpio es esto.

Puede extraer tantos o pocos valores del objeto como desee.

Reemplace las dos asignaciones con una asignación de desestructuraciones equivalente. Todavía debe asignar las variables today y tomorrow los valroes de today y tomorrow del objeto HIGH_TEMPERATURES.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-destructuring-assignment-to-extract-values-from-objects.js)

### Use Destructuring Assignment to Assign Variables from Objects 

La desestructurción le permite asignar un nuevo nombre de variable al extraer valores. Puede hacer esto colocando el nuevo nombre después de dos puntos al asignar el valor. 

Usando el mismo objeto del último ejemplo:

```
const user = { name: 'John Doe', age: 34 };
```
Aquí le mostramos cómo puede asignar nuevos nombres de variables en la asignación:

```
const { name: userName, age: userAge } = user;
// userName = 'John Doe', userAge = 34
```
Puede leerlo como "obtener el valor de ``user.name`` y asignarlo a una nueva variable llamada userName" y así sucesivamente. 

Reemplace las dos asignaciones con una asignación de desestructuración equivalente. Todavía debe asignar a las variables highToday  y  highTomorrow  los valores de hoy y mañana del objeto HIGH_TEMPERATURES. 

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-destructuring-assignment-to-assign-variables-from-objects.js)

### Use Destructuring Assignment to Assign Variables from Nested Objects

Puede usar los mismo principios de las dos lecciones anteriores para desestructurar los valores de los objetos anidados.

Usando un objeto similar a los ejemplos anteriores:

```
const user = {
  johnDoe: { 
    age: 34,
    email: 'johnDoe@freeCodeCamp.com'
  }
};
```

Aquí le mostramos cómo extraer los valores de las propiedades de los objetos y asignarlos a variables con el mismo nombre:

```
const { johnDoe: { age, email }} = user;
```

Y así es como puede asignar los valores de las propiedades de un objeto a variables con diferentes nombres:

```
const { johnDoe: { age: userAge, email: userEmail }} = user;
```

Reemplace las dos asignaciones con una asignación de desestructuración equivalente. Todavía debe asignar a las variables lowToday  y highToday  los valores de today.low y today.high del objeto LOCAL_FORECAST.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-destructuring-assignment-to-assign-variables-from-nested-objects.js)

### Use Destructuring Assignment to Assign Variables from Arrays

ES6 hace que las matrices de desestructuración sean tan fáciles como los objetos de desestructuración.

Una diferencia clave entre los operadores extendido (spread) y la desestructuración de la matriz es que el operador extendido desempaquetada todo el contenido de una matriz en una lista separada por comas. En consecuencia, no puede elegir qué elementos deseas asignar a las variables.

Desestructurar una matriz nos permite hacer exactamente eso:

```
const [a, b] = [1, 2, 3, 4, 5, 6];
console.log(a, b); // 1, 2
```

A la variable ``a`` se le asigna el primer valor de la matriz, y a ``b`` se le asigna el  segundo valor de la matriz. También podemos acceder al valor en cualquier índice en una matriz con desestructuración mediante el uso de comas para alcanzar el índice deseado:

```
const [a, b,,, c] = [1, 2, 3, 4, 5, 6];
console.log(a, b, c); // 1, 2, 5
```
Utilice la asignación de desestructuración para intercambiar los valores de a y b para que a reciba el valor almacenado en b y b reciba el valor almacenado en a .

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-destructuring-assignment-to-assign-variables-from-arrays.js)

### Use Destructuring Assignment with the Rest Parameter to Reassign Array Elements

En algunas situaciones que involucran la desestructuración que involucran la desesctucturación de la matriz, es posible que queramos recopilar el resto de los elementos en una matriz separada. 

El resultado es similar a `` Array.prototype.slice()`` como se muestra a continuación:

```
const [a, b, ...arr] = [1, 2, 3, 4, 5, 7];
console.log(a, b); // 1, 2
console.log(arr); // [3, 4, 5, 7]
```
Las variables a y b toman los valores primero y segundo de la matriz. Después de eso, debido a la presencia del parámetro rest, arr obtiene el resto de los valores en forma de matriz. El elemento resto solo funciona correctamente como la última variable en la lista. Como no puede usar el parámetro rest para capturar una submatriz que omita el último elemento de la matriz original.


Use la asignación de desestructuración con el parámetro rest para realizar un Array.prototype.slice() efectivo de modo que arr sea una sub-matriz de la fuente de la matriz original con los dos primeros elementos omitidos.

```
const source = [1,2,3,4,5,6,7,8,9,10];
function removeFirstTwo(list) {
  "use strict";
  // change code below this line
  const [a,b, ...arr]= source; // change this
  // change code above this line
  return arr;
}
const arr = removeFirstTwo(list);
console.log(arr); // should be [3,4,5,6,7,8,9,10]
console.log(source); // should be [1,2,3,4,5,6,7,8,9,10];

```
El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-destructuring-assignment-with-the-rest-parameter-to-reassign-array-elements.js)

### Use Destructuring Assignment to Pass an Object as a Function's Parameters

En algunos casos, puede desestructurar el objeto en un argumento de función en sí.

Considere el siguiente código:

```
const profileUpdate = (profileData) => {
  const { name, age, nationality, location } = profileData;
  // do something with these variables
}
```
Esto efectivamente destruye el objeto enviado a la función. Esto también se puede hacer en el lugar:

```
const profileUpdate = ({ name, age, nationality, location }) => {
  /* do something with these fields */
}
```
Esto elimina algunas líneas adicionales y hace que nuestro código se vea ordenado. Esto tiene el beneficio adicional de no tener que manipular un objeto completo en una función: solo los campos que se necesitan se copian dentro de la función.

Utilice la asignación de desestrucutaración dentro del argumento a la función half para enviar solo max y min dentro de la función.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_ES6/use-destructuring-assignment-to-pass-an-object-as-a-functions-parameters.js)

###








