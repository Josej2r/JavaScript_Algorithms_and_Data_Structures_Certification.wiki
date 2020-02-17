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

A veces, debe hacer coincidir un carácter (o grupo de caracteres) que aparece una o más veces seguidas. Esto significa que ocurre al menos una vez y puede repetirse.

Puede usar el carácter ``+`` para verificar si ese es el caso. Recuerde, el personaje o patrón tiene que estar presente consecutivamente. Es decir, el personaje tiene que repetir uno tras otro.

Por ejemplo, ``/a+/g`` encontraría una coincidencia en ``"abc"`` y devolvería ``["a"]``. Debido al  +, también encontraría una sola coincidencia en "aabc" y devolvería ``["aa"]``.

Si, en cambio, estuviera comprobando la cadena "abab", encontraría dos coincidencias porque los caracteres a no están en un fila,hay una b entre ellos. Finalmente, dado que no hay "a" en la cadena "bcd", no encontraría una coincidencia.

Debería buscar coincidencias cuando la letra s aparece una o más veces en "Mississippi". Escriba una expresión regular que use el signo +.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-characters-that-occur-one-or-more-times.js)

### Match Characters that Occur Zero or More Times

El último desafío el signo más +,para buscar los caracteres que aparecen una o más veces. También hay una opción que coincide con los caracteres que ocurren cero o más veces.

El personaje para hacer esto es el asterisco o estrella : ``*``

```
let soccerWord = "gooooooooal!";
let gPhrase = "gut feeling";
let oPhrase = "over the moon";
let goRegex = /go*/;
soccerWord.match(goRegex); // Returns ["goooooooo"]
gPhrase.match(goRegex); // Returns ["g"]
oPhrase.match(goRegex); // Returns null
```
Para este desafío, ``chewieQuote `` se ha inicializado como "¡Aaaaaaaaaaaaaaaarrrgh!" detrás de escena. Cree una expresión regular ``chewieRegex `` que use el carácter ``*`` para que coincida con un carácter "A" en mayúscula seguido inmediatamente por cero o más caracteres "a" en minúscula en ``chewieQuote`` . Su expresión regular no necesita banderas ni clases de caracteres, y no debe coincidir con ninguna de las otras citas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-characters-that-occur-zero-or-more-times.js)

### Find Characters with Lazy Matching

En expresiones regulares, una coincidencia codiciosa encuentra la parte más larga posible de una cadena que se ajusta el patrón de expresiones regulares y la devuelva como una coincidencia. La alternativa se llama una coincidencia diferida, que encuentra la parte más pequeña posible de la cadena que satisface el patrón de expresiones regulares. 

Puede aplicar la expresión regular ``/t[a-z]*i/`` a la cadena ``"titanic"`` . Esta expresión regular es básicamente un patrón que comienza con ``t``, termina con ``i`` y tiene algunas letras en el medio.

Las expresiones regulares son codiciosas por defecto, por lo que la coincidencia devolvería ``["titani"]``. Encuentra la subcadena más grande posible para ajustarse al patrón.

Sin embargo, puedes usar el ``?`` personaje para cambiarlo a coincidencia perezosa. "titanic" comparado con la expresión regular ajustada de ``/t[a-z]*?i/`` devuelve ``["ti"]``.

Nota. Se debe evitar analizar HTML con expresiones regulares, pero el patrón que coincide con una cadena HTML con expresiones regulares está completamente bien.

Arregle la expresión regular ``/<.*>/`` para que devolver la etiqueta HTML ``<h1>`` y no el texto ``"<h1> Se acerca el invierno </h1>"``. Recuerda el comodín ``.`` en una expresión regular coincide con cualquier caracter.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/find-characters-with-lazy-matching.js)

### Find One or More Criminals in a Hunt

Es hora de hacer una pausa y probar tus nuevas habilidades de escritura de expresiones regulares. Un grupo de delincuentes escapó de la cárcel y huyó, pero no sabes cuántos. Sin embargo, usted sabe que permanecen juntos cuando están cerca de otras personas. Usted es responsable de encontrar a todos los criminales a la vez.

Aquí hay un ejemplo para revisar cómo hacer esto:

La expresión regular ``/z+/`` coincide con la letra z cuando aparece una o más veces seguidas. Encontraría coincidencias en todas las siguientes cadenas:

```
"z"
"zzzzzz"
"ABCzzzz"
"zzzzABC"
"abczzzzzzzzzzzzzzzzzzzzzabc"
```
Pero no encuentra coincidencias en las siguientes cadenas ya que no hay caracteres de z:

```
""
"ABC"
"abcabc"
```
Escribe una expresión regular codiciosa que encuentre uno o más delincuentes dentro de un grupo de personas. Un criminal está representado por la letra mayúscula C.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/find-one-or-more-criminals-in-a-hunt.js)

### Match Beginning String Patterns

Los desafíos anteriores mostraron que las expresiones regulares se pueden usar para buscar varias coincidencias. También se utilizan para buscar patrones en posiciones específicas en cadenas.

En un desafío anterior, usó el carácter de intercalación ``^`` dentro de un conjunto de caracteres para crear un conjunto de caracteres negando de la forma ``[^ thingsThatWillNotBeMatched]``. Fuera de un conjunto de caracteres, el cursor se usa para buscar patrones al comienzo de las cadenas. 

```
let firstString = "Ricky is first and can be found.";
let firstRegex = /^Ricky/;
firstRegex.test(firstString);
// Returns true
let notFirst = "You can't find Ricky now.";
firstRegex.test(notFirst);
// Returns false
```

Use el carácter de intercalación en una expresión regular para encontrar "Cal" solo al comienzo de la cadena rickAndCal.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-beginning-string-patterns.js)

### Match Ending String Patterns

En el último desafío, aprendiste a usar el carácter de intercalación para buscar patrones al comienzo de las cadenas. También hay una forma de buscar patrones al final de las cadenas.

Puede buscar el final de las cadenas con el signo ``$`` al final de la expresión regular.

```
let theEnding = "This is a never ending story";
let storyRegex = /story$/;
storyRegex.test(theEnding);
// Returns true
let noEnding = "Sometimes a story will have to end";
storyRegex.test(noEnding);
// Returns false
```
Use el carácter de anclaje $ para hacer coincidir la cadena "caboose"al final de la cadena caboose.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-ending-string-patterns.js)

### Match All Letters and Numbers

Usando clases de caracteres, pudo buscar todas las letras del alfabeto con [a-z]. Este tipo de clase de caracteres es lo suficientemente común como para que tenga un acceso directo, aunque también incluye algunos caracteres adicionales.

La clase de caracteres más cercana en JavaScript que coincide con el alfabeto es ``\w``. Este acceso directo es igual a ``[A-Za-z0-9_]``. Esta clase de caracteres coincide con letras mayúsculas y minúsculas más números. Tenga en cuenta que estra clase de caracteres también incluye el carácter de subrayado (_).

```
let longHand = /[A-Za-z0-9_]+/;
let shortHand = /\w+/;
let numbers = "42";
let varNames = "important_var";
longHand.test(numbers); // Returns true
shortHand.test(numbers); // Returns true
longHand.test(varNames); // Returns true
shortHand.test(varNames); // Returns true
```
Estas clases de caracteres de acceso directo también se conocen como clases de caracteres abreviados.

Estas clases de caracteres de acceso directo también se conocen como clases de caracteres abreviados.

Use la clase de caracteres abreviados \w para contar el número de caracteres alfanuméricos en varias comillas y cadenas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-all-letters-and-numbers.js)

### Match Everything But Letters and Numbers

Aprendiste que puedes usar un atajo para unir alfanuméricos ``[A-Za-z0-9_]`` usando ``\w``. Un patrón natural que quizás desee buscar es lo contrario de los alfanuméricos.

Puede buscar el opuesto de ``\w`` con ``\W``. Tenga en cuenta que el patrón opuesto usa una letra mayúscula. Este acceso directo es el mismo que ``[^ A-Za-z0-9_]``.

```
let shortHand = /\W/;
let numbers = "42%";
let sentence = "Coding!";
numbers.match(shortHand); // Returns ["%"]
sentence.match(shortHand); // Returns ["!"]
```
Utilice la clase de caracteres abreviados \W para contar el número de caracteres no alfanuméricos en varias comillas y cadenas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-everything-but-letters-and-numbers.js)

### Match All Numbers

Has aprendido atajos para patrones de cadena comunes como los alfanuméricos. Otro patrón común es buscar solo dígitos o números.

El acceso directo para buscar caracteres de dígitos es ``\d``, con un minúscula d. Esto es igual a la clase de caracteres ``[0-9]``, que busca un solo carácter de cualquier número entre cero y nueve.

Use la clase de caracteres abreviados ``\d`` para contar cuántos dígitos hay en los títulos de las películas. Los números escritos ("six" en lugar de 6) no cuentan.

El código con la solución se encuentra aquí:[Dowload](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-all-numbers.js)

### Match All Non-Numbers

El último desafío mostró cómo buscar dígitos usando el acceso director ``\d`` con una d minúscula. También puede buscar no dígitos utilizando un acceso directo similar que utiliza una D mayúscula en su lugar.

El atajo para buscar caracteres que no sean dígitos es ``\D``. Esto es igual a la clase de caracteres ``[^0-9], que busca un solo carácter que no sea un número entre cero y nueve.

Use la clase de caracteres abreviados para no dígitos \D para contar cuántos no dígitos  hay en los títulos de las películas.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Regular_Expressions/match-all-non-numbers.js)

### Restrict Possible Usernames

Los nombres de usuario se usan en todas partes en internet. Son los que dan a los usuarios una identidad única en sus sitios favoritos.

Debe verificar todos los nombres de usuario en una base de datos. Aquí hay algunas reglas simples que los usuarios deben seguir al crear su nombre de usuario.

1) Los nombres de usuario solo pueden usar caracteres alfanuméricos.
2) Los únicos números en el nombre de usuario deben estar al final.Puede haber cero o más de ellos al final.
3) Las letras de los nombres de usuario pueden ser minúsculas y mayúsculas.
4) Los nombres de usuario deben tener al menos dos caracteres de longitud. Un nombre de usuario de dos caracteres solo puede usar letras del alfabeto como caracteres.

 Cambie la expresión regular userCheck para que se ajuste a las restricciones enumeradas anteriormente.

El código con la solución se encuentra aquí:[Download]()


