# Basic Data Structure

## Introduction to the Basic Data Structure Challenges

Los datos se pueden almacenar y acceder de muchas maneras diferentes, tanto en JavaScriptt como en otros idiomas. Esta sección le enseñará cómo manipular matrices, así como acceder y copiar la información dentro de ellas. También le enseñará cómo manipular y acceder a los datos dentro de los objetos de JavaScript, utilizando la notación de punto y paréntesis. Cuando haya terminado con esta sección, debe comprender las propiedades básicas y las diferencias entre matrices y objetos, así como cómo elegir cuál usar para un propósito determinado.

### Use an Array to Store a Collection of Data

El siguiente es un ejemplo de la implementación más simple de una estructura de datos de matriz. Esto se conoce como una matriz unidimensional, lo que significa que solo tiene un nivel o que no tiene otras matrices anidadas dentro de ella. Observe que contiene booleanos, cadenas y números, entre otros tipos de datos válidos de JavaScript:

```
let simpleArray = ['one', 2, 'three', true, false, undefined, null];
console.log(simpleArray.length);
// logs 7
```
Todos los arreglos tienen una propiedad de longitud, que como se muestra arriba, se puede acceder fácilmente con la sintaxis `` Array.length``. Una implementación más compleja de una matriz se puede ver a continuación. Esto se conoce como una matriz multidimensional o una matriz que contiene otras matrices. Tenga en cuenta que esta matriz también contiene objetos JavaScript, que examinaremos muy de cerca en nuestra próxima sección, pero por ahora, todo lo que necesita saber es que las matrices son capaces de almacenar objetos complejos.

```
let complexArray = [
  [
    {
      one: 1,
      two: 2
    },
    {
      three: 3,
      four: 4
    }
  ],
  [
    {
      a: "a",
      b: "b"
    },
    {
      c: "c",
      d: "d"
    }
  ]
];
```
Hemos definido una variable llamadaa yourArray. Complete la declaración asignando una matriz de al menos 5 elementos de longitud a la variable yourArray. Su matriz debe contener al menos una cadena, un número y un booleano.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_Data_Structures/use-an-array-to-store-a-collection-of-data.js)

### Access an Array's Contents Using Bracket NotationPassed

La característica fundamental de cualquier estructura de datos es por supuesto, la capacidad no solo de almacenar datos, sino también de poder recuperar esos datos por comando. Entonces, ahora hemos aprendido cómo crear una matriz, comencemos a pensar en cómo podemos acceder a la información de esa matriz.

Cuando definimos una matriz simple como se ve a continuación, hay 3 elementos en ella:

```
let ourArray = ["a", "b", "c"];
```

En una matriz, cada elemento de la matriz tiene un índice. Este índice se duplica como la posición de ese elemento en la matriz y cómo lo referencia. Sin embargo, es importante tener en cuenta que las matrices de JavaScript están indexadas a cero, lo que significa que el primer elemento de una matriz está realmente en la posición cero, no el primero. Para recuperar un elemento de una matriz podemos encerrar un índice entre paréntesis y agregarlo al final de una matriz, o más comúnmente, a una variable que hace referencia a un objeto de matriz. Esto se conoce como notación de corchetes. Por ejemplo, si queremos recuperar la "a" de nuestra matriz y asignarla a una variable, podemos hacerlo con el siguiente código:

```
let ourVariable = ourArray[0];
// ourVariable equals "a"
```
Además de acceder al valor asociado con un índice, también puede establecer un índice en un valor utilizando la misma notación:

```
ourArray[1] = "not b anymore";
// ourArray now equals ["a", "not b anymore", "c"];
```

Para completar este desafío, establezca la segunda posición de myArray a lo que desee, además de "b".

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_Data_Structures/access-an-arrays-contents-using-bracket-notation.js)

### Add Items to an Array with push() and unshift()

La longitud de una matriz, como los tipos de datos que puede contener, no es fija. Las matrices se pueden definir con una longitud de cualquier número de elementos, y los elementos se pueden agregar o eliminar con el tiempo; en otras palabras, las matrices son mutables. En este desafío, veremos dos métodos con los que podemos modificar mediante programación una matriz: ``Array.push()`` y ``Array.unshift()``.

Ambos métodos toman uno o más elementos como parámetros y agregan esos elementos a la matriz a la que se llama el método: el método ``push()`` agrega elementos al final de la matriz, y ``unshift()`` agrega elementos al principio. Considera lo siguiente:

```
let twentyThree = 'XXIII';
let romanNumerals = ['XXI', 'XXII'];

romanNumerals.unshift('XIX', 'XX');
// now equals ['XIX', 'XX', 'XXI', 'XXII']

romanNumerals.push(twentyThree);
// now equals ['XIX', 'XX', 'XXI', 'XXII', 'XXIII']Notice that we can also pass variables, which allows us even greater flexibility in dynamically modifying our array's data.
```

Hemos definido una función, mixedNumbers, a la que estamos pasando una matriz como argumento. Modifique la función usando push() para agregar 'I', '2', 'three' al comienzo de la matriz y '7', 'VIII','9' al final para la matriz devuelta contenga representaciones de los números 1-9 en orden.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_Data_Structures/add-items-to-an-array-with-push-and-unshift.js)

### Remove Items from an Array with pop() and shift()



