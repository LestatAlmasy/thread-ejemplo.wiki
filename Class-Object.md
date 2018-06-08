## Introducción

La clase Object es la raíz de la jerarquía de clases. Cada clase tiene Object como una superclase. Todos los objetos, incluidas las matrices, implementan los métodos de esta clase. Es decir, todas las clases que se puedan crear tienen como padre la clase Object y pueden acceder a sus métodos.

## Métodos

Para entender los siguientes métodos, es importante repasar que es un [monitor](https://github.com/LestatAlmasy/thread-ejemplo/wiki/Monitor) dentro de un objeto 

**1. public final void notify():**

Activa un único hilo que está esperando en el monitor de este objeto. Si hay muchos hilos esperando en este objeto, uno de ellos se elige para ser despertado. La elección es arbitraria y ocurre a discreción de la implementación. Un hilo espera en el monitor de un objeto llamando a uno de los métodos de espera.

Este método solo debe invocarse mediante un hilo que sea el propietario del monitor de este objeto. Un hilo se convierte en el propietario del monitor del objeto de una de estas tres maneras:

* Ejecutando un método de instancia sincronizada de ese objeto.
* Ejecutando el cuerpo de una instrucción sincronizada que se sincroniza en el objeto.
* Para objetos de tipo Class, ejecutando un método estático sincronizado de esa clase.

Solo un hilo a la vez puede poseer el monitor de un objeto, por tanto se debe controlar la siguiente excepción: 

> IllegalMonitorStateException − si el hilo actual no es el propietario del monitor de este objeto.

2. public final void wait(long timeout) throws InterruptedException (Es necesario capturar la excepción):