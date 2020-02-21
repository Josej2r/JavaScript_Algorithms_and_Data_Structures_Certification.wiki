# Object Oriented Programming

## Introduction to the Object Oriented Programming Challenges

En esencia, el desarrollo de software resuelve un problema o logra un resultado con la computación. El proceso de desarrollo de software primero define un problema, luego presenta una solución. La programación orientada a objetos es no de varios enfoques importantes para el proceso de desarrollo de software.

Como su nombre lo indica, la programación orientada a objetos organiza el código en definiciones de objetos. A veces se denominan clases y agrupan datos como comportamientos relacionados. Los datos son los atributos de un objeto, y el comportamiento (o funciones) son métodos.

La estructura del objeto lo hace flexible dentro de un programa. Los objetos pueden transferir información llamando y pasando datos a los métodos de otro objeto. Además, las nuevas clases pueden recibir o heredar todas las características de una clase base o primaria. Esto ayuda a reducir el código repetido.

Su elección del enfoque de programación depende de algunos factores. Estos incluyen el tipo de problema, así como también cómo desea estructurar sus datos y algoritmos. Esta sección cubre los principios de programación orientada a objetos en JavaScript.

__Upcoming Lessons__

* [Create a Basic JavaScript Object](#basic_JO)
* [Use Dot Notation to Access the Properties of an Object](#dotNotation)

<a name= "basic_JO"></a>
### Create a Basic JavaScript Object

Piense en cosas que la gente ve todos los días, como automóviles, tiendas y pájaros. Todos estos son objetos: cosas tangibles con las que las personas pueden observar e interactuar.

¿Cuáles son algunas cualidades de esto objetos?. Un auto tiene ruedas. Las tiendas venden artículos. Las aves tienen alas.

Estas cualidades o propiedades definen lo que constituye un objeto. Tenga en cuenta que los objetos similares comparten las mismas propiedades, pero pueden tener valores diferentes para esas propiedades. Por ejemplo, todos los automóviles tienen ruedas, pero no todos tienen la misma cantidad de ruedas. 

Los objetos en JavaScript se usan para modelar objetos del mundo real, dándoles propiedades y comportamiento al igual que sus contrapartes del mundo real. Aquí hay un ejemplo usando estos conceptos para crear un objeto de ``duck``.

```
let duck = {
  name: "Aflac",
  numLegs: 2
};
```
Este objeto ``duck`` tiene dos pares de propiedad/valor un ``name`` de "Aflac" y un ```numLegs`` de 2.

Cree un objeto dog con las propiedades name y numLegs y configúrelos en una cadena y un número, respectivamente.

El código con la solución se encuentra aquí:[Download](https://github.com/Josej2r/JavaScript_Algorithms_and_Data_Structures_Certification/blob/master/Codes_OO_Programming/create-a-basic-javascript-object.js)

<a name="dotNotation"></a>
### Use Dot Notation to Access the Properties of an Object
