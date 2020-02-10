# Basic JavaScript

## Indice de contenidos

* [Introduction to JavaScript](#Introduction)

* [Comment Your JavaScript Code](#Comment)


<a name="Introduction"></a> 
## Introduction to JavaScript

JavaScript es un lenguaje de programación de alto nivel que admiten todos los navegadores web modernos. También es una de las tecnologías principales de la web, junto con HTML y CSS que pueden haber aprendido anteriormente. Esta sección cubrirá conceptos básicos de JavaScript, que van desde variables y aritmética hasta objetos y bucles.

<a name="Comment"></a>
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


MYVAR no es lo mismo que MyVar ni myvar. Es posible tener múltiples variables distintas con el mismo nombre pero con una carcasa diferente. Se recomienda encarecidamente que, en aras de la claridad, no utilice esta forma de lenguaje.

__Best Practice__

Escribe nombres de variables en JavaScript en _camelCase_. En _camelCase_, los nombres de variables de varias palabras tienen la primera palabra en minúscula y la primera letra de cada palabra subsiguiente está en mayúscula.

Ejemplos:

```
var someVariable;
var anotherVariableName;
var thisVariableNameIsSoLong;
```
Modifique las declaraciones y asignaciones existentes para que sus nombres usen camelCase. No cree ninguna variable nueva.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/understanding-case-sensitivity-in-variables.js)

### Add Two Numbers with JavaScriptPassed

``Number`` es un tipo de datos en JavaScript que representa datos numéricos.

Ahora intentemos agregar dos números usando JavaScript.

JavaScript usa el símbolo ``+`` como operador de suma cuando se coloca entre dos números.

Ejemplo:

```
myVar = 5 + 10; // assigned 15
```
Cambie el 0 para que la suma sea igual a 20.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/add-two-numbers-with-javascript.js)

### Subtract One Number from Another with JavaScript

También podemos restar un número de otro. JavaScript usa el símbolo ``-`` para la resta.

Ejemplo:

```
myVar = 12 - 6; // assigned 6
```
Cambie el 0 para que la diferencia sea 12.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/subtract-one-number-from-another-with-javascript.js)

### Multiply Two Numbers with JavaScript

También podemos multiplicar un número por otro. JavaScript usa el símbolo ``*`` para la multiplicación de dos números.

Ejemplo:

```
myVar = 13 * 13; // assigned 169
```
Cambie el 0 para que el producto sea 80.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/multiply-two-numbers-with-javascript.js)

### Divide One Number by Another with JavaScriptPassed

También podemos dividir un número por otro. JavaScript usa el símbolo ``/`` para la división.

Ejemplo:

```
myVar = 16 / 2; // assigned 8
```
Cambie el 0 para que ``quotient`` sea igual a 2.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/divide-one-number-by-another-with-javascript.js)

### Increment a Number with JavaScript

Puedes incrementar o agregar fácilmente uno a una variable con el operador ``++``.

``i++``

es  igual que

`` i = i + 1: ``

Nota: Toda la línea se convierte en i++, eliminando la necesidad del signo igual.

Cambie el código para usar el operador ++ en myVar.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/increment-a-number-with-javascript.js)

### Decrement a Number with JavaScript

Puede decrementar o disminuir fácilmente una variable en uno con el operador ``--``.

``i--;``

es equivalente a 

``i = i -1;``

Nota: Toda la línea se convierte en i--; eliminando la necesidad del signo igual.

Cambie el código para usar el operador -- en myVar.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/decrement-a-number-with-javascript.js)

### Create Decimal Numbers with JavaScriptPassed

También podemos almacenar números decimales en variables. Los números decimales a veces se denominan números reales se pueden representar con precisión en como flotante. Esto puede conducir a errores de redondeo.

Nota: No todos los números reales se pueden representar con precisión en como flotante. Esto puede conducir a errores de redondeo.

Cree una variable ``myDecimal`` y asígnele un valor decimal con una parte fraccionaria (por ejemplo 5.7).

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/create-decimal-numbers-with-javascript.js)

### Multiply Two Decimals with JavaScript

En JavaScript, también puede realizar cálculos con números decimales, al igual que los números enteros.

Multipliquemos dos decimales para obtener su producto.

Cambie 0.0 para que el producto sea igual a 5.0.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/multiply-two-decimals-with-javascript.js)

### Divide One Decimal by Another with JavaScriptPassed

Ahora dividamos un decimal por otro.

Cambia 0.0 para que el cociente sea igual a 2.2.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/divide-one-decimal-by-another-with-javascript.js)

### Finding a Remainder in JavaScript

El operador ``%`` da el resto de la división entre dos números.

Ejemplo:

```
5 % 2 = 1 because
Math.floor(5 / 2) = 2 (Quotient)
2 * 2 = 4
5 - 4 = 1 (Remainder)
```

Uso.

En matemáticas, se puede verificar que un número sea par o impar marcando el resto de la división del número entre 2.

```
17 % 2 = 1 (17 is Odd)
48 % 2 = 0 (48 is Even)
```

__Nota__
El operador _remainder_ a veces se denomina incorrectamente operador de _modulo_. Es muy similar al módulo, pero no funciona correctamente con números negativos.

Establezca el ``remainder`` igual al resto de 11 dividido por 3 utilizando el operador resto.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/finding-a-remainder-in-javascript.js)

### Compound Assignment With Augmented Addition

En programación, es común usar asignaciones para modificar el contenido de una variable. Recuerde que todo a la derecha del signo igual se evalúa primero, por lo que podemos decir:

```
myVar = myVar + 5;
```
Para agregar 5 a myVar. Dado que este es un patrón tan común, hay operadores que realizan tanto una operación matemática como una asignación en un solo paso.

Uno de esos operadores es ``+=``.

```
var myVar = 1;
myVar += 5;
console.log(myVar); // Returns 6
```

Convierta las asignaciones para a, b y c para usar el operador +=.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/compound-assignment-with-augmented-addition.js)

### Compound Assignment With Augmented Subtraction

Al igual que el operador ``+=``, ``-=`` resta un número de una variable.

```
myVar = myVar - 5;
```
restará 5 de myVar. Esto puede reescribirse como:

```
myVar -= 5;
```
Convierte las asignaciones para a, b y c para usar el operador -=.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/compound-assignment-with-augmented-subtraction.js)

### Compound Assignment With Augmented Multiplication

El operador ``*=`` multiplica una variable por un número.

``myVar = myVar *5;``

multiplicará ``myVar`` por 5. Esto puede reescribirse como:

``myVar*=5;``

Convierte las asignaciones para a, b y c para usar el operador ``*=``.

El código con las solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/compound-assignment-with-augmented-multiplication.js)

### Compound Assignment With Augmented Division

El operador ``/=`` divide una variable por otro número.

``myVar = myVar / 5;

Dividirá myVar por 5. Esto puede reescribirse como:

``myVar /= 5;``

Convierta las asignaciones para a, b y c para usar el operador /=.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/compound-assignment-with-augmented-division.js)

### Declare String Variables

Anteriormente hemos usado el código:

`` var myName = "your name";``

``"your name"`` se llama string literal. Es una cadena porque es una serie de cero o más caracteres encerrados entre comillas simples o dobles.

Cree dos nuevas variables de cadena: myFirstName y myLastName y asígneles los valores de su nombre y apellido, respectivamente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/declare-string-variables.js)

### Escaping Literal Quotes in Strings

Cuando define un string, debe comenzar y terminar con una comilla simple o doble. ¿qué sucede cuando necesita una comilla de forma literal `'`o ``"`` dentro de su cadena?

En JavaScript, se puede hacerte esto utilizando un barra invertida ``\`` delante de las comillas.

`` var sampleStr = "Alan said, \"Peter is learning JavaScript\".";``

Esto le indica a JavaScript que la siguiente cita no es el final de la cadena, sino que debería aparecer dentro de la cadena. Entonces, si imprimiera esto en la consola, obtendría:

`` Alan said, "Peter is learning JavaScript".``

Use las barras invertidas para asignar una cadena a la variable myStr de modo que si la imprimiera en la consola, vería: `` I am a "double quoted" string inside "double quotes".``

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/escaping-literal-quotes-in-strings.js)

### Quoting Strings with Single Quotes

Los valores de String en JavaScript pueden escribirse con comillas simples o dobles, siempre que comience y termine con el mismo tipo de comillas. A diferencia de otros lenguajes de programación, las comillas simples y dobles funcionan igual en JavaScript.

```
doubleQuoteStr = "This is a string"; 
singleQuoteStr = 'This is also a string';
```
La razón por la que es posible que desee utilizar un tipo de cita sobre el otro es si desea utilizar ambos en una cadena. Esto puede suceder si desea guardar una conversación en una cadena y tener la conversación entre comillas. Otro uso para esto sería guardar y una etiqueta ``<a>`` con varios atributos entre comillas, todo dentro de una cadena.

```
conversation = 'Finn exclaims to Jake, "Algebraic!"';
```
Sin embargo, esto se convierte en un problema si necesita usar las comillas más externas dentro de él. Recuerde, una cadena tiene el mismo tipo de comillas al principio y al final. Pero si tiene esa misma cita en algún lugar en el medio, la cadena se detendrá antes y arrojará un error.

```
goodStr = 'Jake asks Finn, "Hey, let\'s go on an adventure?"'; 
badStr = 'Finn responds, "Let's go!"'; // Throws an error
```

En _goodStr_ anterior, puede utilizar ambas comillas de forma segura utilizando la barra invertida \ como carácter de escape. 
__Nota:__ La barra invertida \ no debe confundirse con la barra diagonal /. No hacen lo mismo.

Cambie la cadena proporcionada a una cadena con comillas simples al principio y al final y sin caracteres de escape.

En este momento, la etiqueta ``<a>`` en la cadena usa comillas dobles en todas partes. Deberá cambiar las comillas externas a comillas simples para poder eliminar los caracteres de escape.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/quoting-strings-with-single-quotes.js)

### Escape Sequences in Strings

Las citas no son los únicos caracteres que se pueden escapar dentro de una cadena. Hay dos razones para usar caracteres de escape:

1. Para permitir usar caracteres, es posible que no puede escribir, como un retorno de carro.

2. Para permitir representar varias comillas en un cadena sin que JavaScript malinterprete lo que quiere decir.

Aprendimos esto en el desafío anterior.

Code | Output
-- | --
``\'`` | single quote
`` \"``| double quote
``\\ `` | backslash
`` \n`` | newline
`` \r`` | carriage return
``\t `` | tab
`` \b`` | word boundary
``\f `` | form feed 

Nota: Tenga en cuenta que la barra invertida en sí misma debe escaparse para que se muestre como una barra invertida.

Asigne las siguientes tres líneas de texto en la variable única myStr usando secuencias de escape.

```
FirstLine
    \SecondLine
ThirdLine
```

Deberá usar secuencias de escape para insertar caracteres especiales correctamente. También deberá seguir el espacio como se ve arriba, sin espacios entre las secuencias de escape o palabras.

Aquí está el texto con las secuencias de escape escritas.

" FirstLine``newline`` ``tab`` ``backslash``SecondLine``newline``ThirdLine"

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/escape-sequences-in-strings.js)

### Concatenating Strings with Plus Operator

En JavaScript, cuando el operador ``+`` se usa con un valor de cadena, se llama operador de concatenación. Puede construir una nueva cadena a partir de otras cadenas concatenándolas juntas.

Ejemplo:

```
'My name is Alan,' + ' I concatenate.'
```

Nota: Cuidado con los espacios. La concatenación no agrega espacios entre cadenas concatenadas, por lo que deberá agregarlas usted mismo.

Construya ``myStr`` a partir de las cadenas ``"This is the start. "`` y ``"This is the end."`` usando el operador ``+``.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/concatenating-strings-with-plus-operator.js)

### Concatenating Strings with the Plus Equals Operator

También podemos usar el operador ``+=`` para concatenar una cadena al final de una variable de cadena existente. Esto puede ser muy útil para romper una cadena larga en varias líneas.

Nota:
Cuidado con los espacios. La concatenación no agregara espacios entre cadenas concatenadas, por lo que deberá agregarlas usted mismo.

Construya ``myStr`` sobre varias líneas concatenadas estas dos cadenas: ``"This is the first sentence. " y "This is the second sentence." usando el operador ``+=``. Use el operador ``+=`` de forma similar a como se muestra en el editor. Comience asignando la primera cadena a myStr, luego agregue la segunda cadena.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/concatenating-strings-with-the-plus-equals-operator.js)

### Constructing Strings with Variables

A veces necesitarás construir un string, estilo Mad Libs. Al usar el operador de concatenación (+), puede insertar una o más variables en una cadena que está construyendo.

Establezca ``myName`` en una cadena igual a su nombre y cree ``myStr`` con ``myName`` entre las cadenas ``My name is`` y `` and I am well!".

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_Basic_JavaScript/constructing-strings-with-variables.js)
















