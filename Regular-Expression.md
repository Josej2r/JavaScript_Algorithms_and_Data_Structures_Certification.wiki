# Regular Expression

## Introduction to the Regular Expression Challenges

Las expresiones regulares son cadenas especiales que representan un patrón de búsqueda. También conocidos como "regex" o "regexp", ayudan a los programadores a unir, buscar y reemplazar texto. Las expresiones regulares pueden parecer cítricas porque algunos caracteres tienen un significado especial. El objetivo es combinar los símbolos y el texto en un patrón que coincida con lo que desea, pero solo con lo que desea. Esta sección cubrirá los caracteres, algunos atajos y los usos comunes para escribir expresiones regulares.

### Using the Test Method

Las expresiones regulares se utilizan en lenguajes de programación para unir partes de cadenas. Crear patrones para ayudarte a hacer esa coincidencia.

Si desea encontrar la palabra ``"the"`` en la cadena ``"The dog chased the cat"`` , puede usar la siguiente expresión regular: ``/the/``. Tengan en cuenta que las comillas no son necesarias dentro de la expresión regular.

JavaScript tiene múltiples formas de usar expresiones regulares. Una forma de probar una expresión regular es usando el método ``.test()``. El mètodo ``.test()`` toma la exprsioón regular, la aplica a una cadena (que se coloca entre paréntesis) y devuelve true o false si su patrón encuentra algo o no.

```
let testStr = "freeCodeCamp";
let testRegex = /Code/;
testRegex.test(testStr);
// Returns true
```
Aplique la expresión regular myRegex en la cadena myString usando el método .test().

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/using-the-test-method.js)

### Match Literal Strings

En el último desafío, buscó la palabra "Hello" usando la expresión regular /Hello/. Esa expresión regular buscó una coincidencia literal de la cadena "Hello". Aquí hay otro ejemplo buscando una coincidencia literal de la cadena "Kevin":

```
let testStr = "Hello, my name is Kevin.";
let testRegex = /Kevin/;
testRegex.test(testStr);
// Returns true
```
Cualquier otra forma de "Kevin" no coincidirá. Por ejemplo, la expresión regular /Kevin/ no coincidirá con "kevin" o "KEVIN".

```
let wrongRegex = /kevin/;
wrongRegex.test(testStr);
// Returns false
```
Un desafío futuro mostrara cómo combinar esas otras formas también.

Complete la expresión regular waldoRegex para encontrar "Waldo" en la cadena waldoIsHiding  con una coincidencia literal.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-literal-strings.js)

### Match a Literal String with Different Possibilities

Usando expresiones regulares como /coding/ , puede buscar el patrón "coding" en otra cadena.

Esto es poderoso para buscar cadenas individuales, pero está limitado a un solo patrón. Puede buscar múltiples patrones utilizando la alternancia el operador OR.

Este operador hace coincidir los patrones antes o después. Por ejemplo, si deseas hacer coincidir "yes" o "no", la expresión regular que desea es /yes|no/.

También puede buscar más que solo dos patrones. Puede hacer esto agregando más patrones con más operadores OR separándolos, como /yes|no|maybe/.

Complete la expresión regular petRegex para que coincida con las mascotas "dog", "cat", "bird" o "fish".

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-a-literal-string-with-different-possibilities.js)

### Ignore Case While Matching

Hasta ahora, has visto expresiones regulares para hacer coincidencia literales de cadenas. Pero a veces, es posible que también desee hacer coincidencias las diferencias entre mayúsculas y minúsculas.

Puede hacer coincidir ambos casos usando lo que se llama una bandera. Hay otras banderas, pero aquí se centrará en la bandera que ignora las mayúsculas y minúsculas: la bandera ``i``. Puede usarlo agregándolo a la expresión regular. Un ejemplo de uso de este indicador es ``/ignorecase/i``. Esta expresión regular puede coincidir con las cadenas "ignorecase", "igNoreCase" e "IgnoreCase".

Escriba una expresión regular fccRegex para que coincida con "freeCodeCamp", sin importar su case. Su expresión regular no debe coincidir con ninguna abreviatura o variación con espacios.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/ignore-case-while-matching.js)

### Extract Matches

Hasta ahora, solo ha estado comprobando si existe un patrón o no dentro de una cadena. También puede extraer las coincidencias reales que encontró con el método ``.match()``.

Para usar el método ``.match()``, aplique el método en una cadena y pase la expresión regular dentro de los paréntesis. Aquí hay un ejemplo:

```
"Hello, World!".match(/Hello/);
// Returns ["Hello"]
let ourStr = "Regular expressions";
let ourRegex = /expressions/;
ourStr.match(ourRegex);
// Returns ["expressions"]
```
Aplique el método ``.match()`` para extraer la palabra coding.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/extract-matches.js)

### Find More Than the First Match

Hasta ahora, solo ha podido extraer o buscar un patrón una vez.

```
let testStr = "Repeat, Repeat, Repeat";
let ourRegex = /Repeat/;
testStr.match(ourRegex);
// Returns ["Repeat"]
```
Para buscar o extraer un patrón más de una vez, puede usar la bandera ``g``.

```
let repeatRegex = /Repeat/g;
testStr.match(repeatRegex);
// Returns ["Repeat", "Repeat", "Repeat"]
```
Usando la expresión regular startRegex, encuentre y extraiga ambas palabras "Twinkle" de la cadena twinkleStar.

Nota: Puede tener varias banderas en su expresión regular como ``/search/gi``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/find-more-than-the-first-match.js)

### Match Anything with Wildcard Period

A veces no (o no necesita) conocer los caracteres exactos en sus patrones. Pensando en todas las palabras que coinciden, digamos, un error ortográfico llevaría mucho tiempo. Afortunadamente, puede ahorrar tiempo usando el carácter comodín: ``.``.

El carácter comodín, coincidirá con cualquier personaje. El comodín también se llama ``dot`` y ``period``. Puede usar el carácter comodín como cualquier otro personaje en la expresión regular. Por ejemplo, si desea hacer coincidir "hug", "hug", "hut" y "hut", puede usar la expresión regular ``/hu./`` para unir las cuatro palabras.

```
let humStr = "I'll hum a song";
let hugStr = "Bear hug";
let huRegex = /hu./;
huRegex.test(humStr); // Returns true
huRegex.test(hugStr); // Returns true
```

Complete el unRegex para que coincida con las cadenas "run", "sun", "fun", "pun", "num" y "bun". Su expresión regular deber usar el carácter comodín.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-anything-with-wildcard-period.js)

### Match Single Character with Multiple Possibilities

Aprendió a unir patrones literales (/literal/) y caracteres comodín (/./). Esos son los extremos de la expresiones regulares, donde uno encuentra coincidencias exactas y el otro coincide con todo.Hay opciones que son un equilibrio entre los dos extremos.

Puede buscar un patrón literal con cierta flexibilidad con las clases de caracteres. Las clases de caracteres le permiten definir un grupo de caracteres que desea unir colocándolos dentro de corchetes cuadrados ([ y ]).

Por ejemplo, desea hacer coincidir "bag", "big", y "bug", pero no "bog". Puede crear la expresión regular ``/b[aiu]g/`` para hacer esto. El ``[aiu]`` es la clase de caracteres que solo coincidirá con los caracteres "a", "i" o "u".

```
let bigStr = "big";
let bagStr = "bag";
let bugStr = "bug";
let bogStr = "bog";
let bgRegex = /b[aiu]g/;
bigStr.match(bgRegex); // Returns ["big"]
bagStr.match(bgRegex); // Returns ["bag"]
bugStr.match(bgRegex); // Returns ["bug"]
bogStr.match(bgRegex); // Returns null
```

Use una clase de caracteres con vocales (a, e, i, o, u) en su expresión regular vowelRegex para encontrar todas las vocales en la cadena quoteSample.

Nota. Asegúrese de hacer coincidir las vocales mayúsculas u minúsculas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-single-character-with-multiple-possibilities.js)

### Match Letters of the Alphabet

Viste cómo puedes usar conjuntos de caracteres para especificar un grupo de caracteres para que coincidan , pero eso es mucho escribir cuando necesitas unir una gran variedad de caracteres (por ejemplo, cada letra del alfabeto). Afortunadamente, hay una característica incorporada que hace que esto sea breve y simple.

Dentro de un conjunto de caracteres, puede definir un rango de caracteres para que coincida con un guión: ``-``.

Por ejemplo, para hacer coincidir las letras minúsculas de la a a la e, usaría [a-e].

```
let catStr = "cat";
let batStr = "bat";
let matStr = "mat";
let bgRegex = /[a-e]at/;
catStr.match(bgRegex); // Returns ["cat"]
batStr.match(bgRegex); // Returns ["bat"]
matStr.match(bgRegex); // Returns null
```
Haga coincidir todas las letras en la cadena quoteSample.

Nota: Asegúrese de hacer coincidir las letras mayúsculas y minúsculas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-letters-of-the-alphabet.js)

### Match Numbers and Letters of the Alphabet

El uso del guión - para hacer coincidir un rango de caracteres no se limita a las letras. También funciona para hacer coincidir un rango de números.

Por ejemplo, /[0-5]/ coincide con cualquier número entre 0 y 5 , incluidos los 0 y 5.

Además, es posible combinar un rango de letras y números en un solo conjunto de caracteres.

```
let jennyStr = "Jenny8675309";
let myRegex = /[a-z0-9]/ig;
// matches all letters and numbers in jennyStr
jennyStr.match(myRegex);
```

Cree una expresión regular única que coincida con un rango de letras entre h y s, y un rango de números entre 2 y 6. Recuerde incluir las banderas apropiadas en la expresión regular.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-numbers-and-letters-of-the-alphabet.js)

### Match Single Characters Not Specified

Hasta ahora, ha creado un conjunto de caracteres que desea unir, pero también puede crear un conjunto de caracteres que no desea unir. Estos tipos de conjuntos de caracteres se denominan conjuntos de caracteres negados.

Para crear un conjunto de caracteres negados, coloque un carácter de intercalación (^) después del corchete que no desea hacer coincidir. 

Por ejemplo, ``/ [^ aeiou] /gi`` coincide con todos los caracteres que no son vocales. Tenga en cuenta que los caracteres como ``.``,``!``,``[``,``]``,``@``, ``/`` y el espacio en blanco coinciden el conjunto de caracteres de vocales negados solo excluye los caracteres de vocales.

Cree una expresión regular única que coincida con todos los caracteres que no son un número o una vocal. Recuerde incluir las banderas apropiadas en la expresión regular.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-single-characters-not-specified.js)

### Match Characters that Occur One or More Times






