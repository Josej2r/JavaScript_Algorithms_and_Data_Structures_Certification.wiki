# Intermediate Algorithm Scripting

## Introduction to the Intermediate Algorithm Scripting Challenges

### Sum All Numbers in a Range

Los siguientes desafíos son parte de los desafíos de secuencias de comandos de algoritmos intermedios de FCC. Estos deben prepararlo para completar los desafíos finales para la Certificación de Algoritmos y Estructuras de Datos de JavaScript.

Estos desafíos le permiten probar cuánto ha aprendido y qué partes puede necesitar revisar nuevamente antes de comenzar los proyectos.

Con eso dicho, divierteté y recuerda usar el método Leer-buscar-preguntar si te quedas atascado.

¡ Buena Suerte !

__Upcoming Lessons__

* [Sum All Number in a Range](#sum_range)
* [Diff Two Arrays](#diff_arr)
* [Seek and Destroy](#seek_dest)
* [Wherefore art thou](#wherefore)
* [Spinal Tap Case](#spinal)
* [Pig Latin](#pig)
* [Search and Replace](#search_replace)
* [DNA Pairing](#DNA)

<a name="sum_range"></a>
### Sum All Numbers in a Range

Le pasaremos una serie de dos números. Devuelve la suma de esos dos números más la suma de todos los números entre ellos. El número más bajo no siempre vendrá primero.

Por ejemplo, sumAll([4,1]) debería devolver 10 porque la suma de todos los números entre 1 y 4 ambos inclusive es 10.

El código con la solución se encuentra aquí:[Download]()

<a name="diff_arr"></a>
### Diff Two Arrays

Compare dos matrices y devuelva una nueva matriz con cualquier elemento que solo se encuentre en una de las dos matrices dadas, pero no en amabas. En otras palabras, devuelve la diferencia simétrica de las dos matrices.

Nota: Puede devolver la matriz con sus elementos en cualquier orden.

El código con la solución se encuentra aquí:[Download]()

<a name="seek_dest"></a>
### Seek and Destroy

Se le proporcionará una matriz inicial ( el primer argumento en la función destroyer), seguida de uno o más argumentos. Elimine todos los elementos de la matriz inicial que tengan el mismo valor que estos argumentos.

Nota: Tienes que usar el objeto arguments.

El código con la solución encuentra aquí:[Download]()

<a name="wherefore"></a>
### Wherefore art thou

Realice una función que mire a través de una matriz de objetos (primer argumento) y devuelva una matriz de todos los objetos que tengan pares de nombre y valor coincidentes (segundo argumento). Cada par de nombre y valor del objeto fuente debe estar presente en el código de la colección si se va a incluir en la matriz devuelta.

Por ejemplo, si el primer argumento es ``[{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }],`` y el segundo argumento es `` {last: "Capulet"},`` luego debe devolver el tercer objeto de la matriz (el primer argumento), porque contiene el nombre y su valor, que se pasó como el segundo argumento.

El código con la solución se encuentra aquí:[Download]()

<a name="spinal"></a>
### Spinal Tap Case

Convierta una cadena a columna vertebral. El caso de la columna vertebral es todo-minúsculas-palabras-unidas-por-guiones.

El código con la solución se encuentra aquí:[Download]()

<a name="pig"></a>
### Pig Latin

Traduzca la cadena proporcionada al latín. 

Pig Latin toma la primera consonante (o grupo de consonantes) de una palabra en ingles, la mueve al final de la palabra y sufija un "ay".

Si una palabra comienza con un vocal, simplemente agrega "way" al final.

Si una palabra no contiene una vocal, simplemente agregue "ay" al final.

Se garantiza que las cadenas de entrada serán palabras en inglés en minúsculas.

El código con la solución se encuentra aquí:[Download]()

<a name="search_replace"></a>
### Search and Replace

Realice una búsqueda y reemplace en la oración usando los argumentos proporcionados y devuelva la  nueva oración. 

El primer argumento es la oración para realizar la búsqueda y reemplazar.

El segundo argumento es la palabra que reemplazará (antes).

El tercer argumento es lo que reemplazará el segundo argumento con (después).

Nota: Preserve el caso del primer carácter en la palabra original cuando lo reemplace. Por ejemplo , si quiere reemplazar la palabra "Book" con la palabra "dog", debe reemplazarse como "Perro".

El código con la solución se encuentra aquí:[Download]()

<a name="DNA"></a>
### DNA Pairing

A la cadena ADN le falta el elemento de emparejamiento. Tome cada personaje, obtenga su par y devuelva los resultados como una matriz 2d.

Los pares de bases son un par de AT y CG. Haga coincidir el elemento que falta con el carácter proporcionado.

Devuelve el carácter proporcionado como primer elemento en cada matriz.

Por ejemplo, para la entra de GCG, devuelva ``[["G", "C"], ["C", "G"], ["G", "C"]]`` .

El personaje y su par se emparejan en una matriz, y todas las matrices se agrupan en una matriz encapsuladora.

El código con la solución se encuentra aquí:[Download]()


### 


