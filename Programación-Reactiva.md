# Qué es la Programación Reactiva?
Es un paradigma de la programación centrado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona, es decir, que trabaja con flujos de datos que pueden varias a lo largo del tiempo debido a eventos, interacciones del usuario u otras fuentes.

Debido a esto, la programación reactiva se caracteriza por ser no bloqueante, lo que significa que las operaciones no esperan activamente a que se completen antes de pasar a la siguiente tarea. En cambio, aprovecha la asincronía para permitir que la aplicación continúe ejecutándose y respondiendo a eventos mientras se procesan otras operaciones en segundo plano.

La Programación Reactiva utiliza conceptos como observables y observadores, donde los observables representan secuencias de eventos o valores que pueden ocurrir en el tiempo, y los observadores reaccionan a estos eventos. 

***

# Manifiesto Reactivo
El Manifiesto Reactivo es un documento que establece los principios fundamentales de los Sistemas Reactivos y describe las características que definen a estos sistemas. Según el manifiesto, los Sistemas Reactivos son:

## Responsivos: 
Implica la capacidad de responder de manera rápida y consistente a las solicitudes y eventos, además de manejar cambios y proporcionar una experiencia de usuario eficiente.

## Resilientes: 
Se refiere a la capacidad de un sistema para recuperarse de fallos y errores de manera robusta, deben ser diseñados para anticipar y gestionar fallos de manera efectiva, permitiendo al sistema funcionar en condiciones adversas.

## Elásticos: 
Se refiere a la capacidad de escalar y adaptarse a la carga de trabajo, facilitando la capacidad de aprovechar recursos adicionales cuando la carga aumenta y liberar recursos cuando la carga disminuye.

***

# Patrón Observer
Es un patrón de diseño que se utiliza en la Programación Reactiva, este patrón se basa en dos tipos de objetos: el sujeto observable y los observadores.
El sujeto observable mantiene una lista de suscriptores mientras que los observadores, por otro lado, son los que se suscriben y desuscriben al sujeto que tenga información de su interés.
                                                 
Este patrón es fundamental en la programación reactiva, ya que el flujo de datos está en constante cambio, y los observadores necesitan reaccionar a estos cambios.
***

# Ventajas / Desventajas

## Ventajas:

* **Eficiencia y escalabilidad:** La programación reactiva permite aprovechar eficientemente los recursos y escalar fácilmente, lo que facilita el crecimiento de las aplicaciones, evitando el desperdicio de recursos y reduciendo los costos de computación.

* **Alta disponibilidad:** Los sistemas basados en la programación reactiva son más propensos a minimizar el tiempo de respuesta y mejorar el rendimiento, lo que resulta en una mejor experiencia para los usuarios

* **Respuesta rápida:** La programación reactiva se diseña para responder rápidamente a las solicitudes del usuario, lo que mejora la satisfacción del usuario

* **Simplificación de la programación de aplicaciones concurrentes:** La programación reactiva facilita la creación de aplicaciones concurrentes, lo que puede mejorar el rendimiento y la experiencia del usuario

## Desventajas:

* **Mayor complejidad:** La programación reactiva puede ser más complicada que otras formas de programación, lo que puede dificultar la comprensión y el mantenimiento del código, generando en los desarrolladores un desafío para aprender y maestrear este enfoque

* **Falta de soporte:** Menos librerías reactivas están disponibles en comparación con otras tecnologías más establecidas, lo que puede dificultar la integración de la programación reactiva en ciertos proyectos

* **Complejidad y legibilidad del código:** El enfoque de programación reactiva puede hacer que el código sea menos legible y más difícil de mantener y depurar

***

# Frameworks Reactivos

## Qué es un framework?

Es un conjunto de herramientas, bibliotecas y convenciones que proporciona una estructura organizativa y funcional para facilitar el desarrollo de software. Ofrece abstracciones para tareas comunes, promueve la reutilización de código, establece convenciones sobre configuración, proporciona una estructura organizativa y facilita el desarrollo rápido de aplicaciones.

## Ejemplos de frameworks reactivos:

* **React:** Es una librería de JavaScript para construir interfaces de usuario. Se centra en componentes y busca crear interfaces declarativas y escalables.

* **Angular:** Es un framework de JavaScript para construir aplicaciones web y móviles. Utiliza el patrón de diseño de componentes y se enfoca en crear aplicaciones escalables y mantenibles.

* **Vue.js:** Es un framework de JavaScript para construir interfaces de usuario. Utiliza el patrón de diseño de componentes y se enfoca en la creación de interfaces reactivas y escalables.

* **Cycle.js:** Es un framework reactivo para construir aplicaciones de interfaz de usuario en JavaScript. Se centra en la arquitectura basada en componentes y en la reactividad para gestionar flujos de datos en la interfaz de usuario.

* **RxJS:** Es una librería de JavaScript para programación reactiva. Se especializa en la creación de flujos de datos asíncronos y reactivos, permitiendo aplicaciones escalables y eficientes.

* **Spring Reactor:** Es un framework de Java para programación reactiva. Se centra en la creación de aplicaciones escalables y eficientes mediante el uso de flujos de datos reactivos.

* **Akka:** Akka es un framework para la construcción de sistemas distribuidos y concurrentes en Scala y Java. Incluye Akka Streams, que es una implementación reactiva para manejar flujos de datos de manera eficiente.

***

# Operadores

Los operadores permiten realizar diversas operaciones como mapeo de datos, filtrado, combinación de flujos, entre otros, de manera declarativa y funcional, lo que facilita el manejo de flujos de datos asíncronos de manera más sencilla y legible.

Algunos de los operadores más comunes en la programación reactiva son:

* **map:** Transforma cada elemento del flujo de entrada mediante una función dada.

* **filter:** Filtra los elementos del flujo de entrada que cumplan con un cierto condición.

* **reduce:** Reduce el flujo de entrada a un único valor mediante una función reductora.

* **merge:** Combina dos flujos de datos, combinando sus elementos en un único flujo.

* **flatMap:** Mapea cada elemento del flujo de entrada a un flujo de datos, flatiendo una secuencia de valores.

* **Do-on-next:** Ejecuta una acción cuando ocurre un cambio en el flujo de datos.

* **Tap:** Muestra por consola cada elemento del flujo de datos.

* **Delay:** Introduce un retraso en el flujo de datos.

* **Distinct Until:** Emite cada valor único del flujo de entrada hasta que ocurra un cambio.

* **Sample:** Muestra un porcentaje aleatorio de los elementos del flujo de entrada.
