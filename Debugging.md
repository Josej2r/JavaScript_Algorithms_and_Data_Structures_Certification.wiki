# Debugging 

## Introduction to the Debugging Challenges

La depuración es una herramienta valiosa y (desafortunadamente) necesaria para los programadores. Sigue la fase de prueba de verificar si su código funciona según lo previsto, y descubrirlo no. La depuración es el proceso de encontrar exactamente lo que no funciona y solucionarlo. Después de pasar tiempo creando un brillante bloque de código, es difícil darse cuenta de que puede tener errores. Estos problemas generalmente vienen en tres formas:

1.  errores de sintaxis que impiden que un programa se ejecute.

2. errores de tiempo de ejecución cuando el código no se ejecuta o tiene un comportamiento inesperado.

3. errores semánticos (o lógicos) cuando el  código no hace lo que debe hacer.

Los editores de código modernos (y la experiencia) pueden ayudar a identificar errores de sintaxis. Los errores semánticos y de tiempo de ejecución son más difíciles de encontrar. Pueden hacer que su programa se bloquee, hacer que se ejecute para siempre o dar un resultado incorrecto. Piense en la depuración como tratando de entender por qué su código se comporta de la manera que lo hace. Ejemplo de un error de sintaxis, a menudo detectando por el editor código:

```
 funtcion willNotWork( 
  console.log("Yuck");
}
// "function" keyword is misspelled and there's a missing parenthesis
```

Aquí hay un ejemplo de un error de tiempo de ejecución, a menudo detectando mientra se ejecuta el el programa:

```
function loopy() {
  while(true) {
    console.log("Hello, world!");
  }
}
// Calling loopy starts an infinite loop, which may crash your browser
```
Ejemplo de un error semántico, a menudo detectado después de probar la salida del código:

```
function calcAreaOfRect(w, h) {
  return w + h; // This should be w * h
}
let myRectArea = calcAreaOfRect(2, 3);
// Correct syntax and the program executes, but this gives the wrong answer

```
La depuración es frustrante, pero ayuda a desarrollar (y seguir) un enfoque paso a paso para revisar su código. Esto significa verificar los valores intermedios y los tipos de variables para ver si son lo que deberían ser. Puede comenzar con un simple proceso de eliminación.

Por ejemplo, si la función A funciona y devuelve lo que se supone que debe hacer, entonces la función B puede tener el problema. O comience a verificar los valores en un bloque de código desde el medio para intentar reducir el espacio de búsqueda a la mitad. Un problema en un lugar indica un error en la primera mitad del código. Si no, es probable en el segundo.

Esta sección cubrirá un par de herramientas útiles para encontrar errores, y algunas de las formas comunes que toman. Afortunadamente, la depuración es una habilidad que se puede aprender que solo requiere un poco de paciencia y práctica para dominar.

### Use the JavaScript Console to Check the Value of a Variable

Tanto Chrome como Firefox tienen excelentes consolas de JavaScript, también conocidas como DevTools, para depurar tu JavaScript.

Puedes encontrar herramientas para desarrolladores en el menú de Chrome o Consola web en el menú de FireFox. Si está utilizando un navegador diferente o un teléfono móvil, le recomendamos que cambie a Firefox o Chrome de escritorio.

El método ``console.log()`` que "imprime" la salida de lo que está entre paréntesis en la consola, probablemente se la herramienta de depuración más útil. Colocarlo en puntos estratégicos de su código puede mostrarle los valores intermedios de la variable. Es una buena idea tener una idea de cuál debería ser la salida antes de ver cuál es. Tener puntos de verificación para ver el estado de sus cálculos en todo su código ayudará a reducir dónde está el problema.

Aquí hay un ejemplo para imprimir 'Hello World' en la consola.

```
console.log('Hello world!');
```

Use el método console.log() para imprimir el valor de la variable a donde se indica en el código.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/tree/master/Codes_Debugging)

### Understanding the Differences between the freeCodeCamp and Browser Console

Es posible que haya notado que algunos desafíos de JavaScript freeCodeCamp incluyen su propia consola. Esta consola se comporta de manera un poco diferente a la consola del navegador que utilizó en el último desafío.

En el siguiente desafío tiene como objetivo resaltar la diferencia principal entre la consola freeCodeCamp y la consola de su navegador.

Cuando ejecuta JavaScript ordinario, la consola del navegador mostrará sus declaraciones ``console.log()`` la cantidad exacta de veces que solicitó.

La consola de freeCodeCamp imprimirá sus declaraciones console.log() para cada prueba de ese desafío, así como una vez más para cualquier llamada de función que tenga en su código .

Esto se presta a un comportamiento interesante y podría tropezar al principio, porque un valor registrado que espera ver solo una vez puede imprimirse muchas más veces.

Si desea ver solo su salida única y no tener que preocuparse por ejecutar los ciclos de prueba, puede usar ``console.clear()`` y verificar la consola del navegador.

Primero, use console.clear() para borrar la consola del navegador. Después de eso, use console.log para registrar la variable de output.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Debugging/understanding-the-differences-between-the-freecodecamp-and-browser-console.js)

### 

