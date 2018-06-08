## Introducción

Los hilos se comunican principalmente compartiendo el acceso a los objetos con los que interactúan. Esta forma de comunicación es extremadamente eficiente, pero hace posible dos tipos de errores: interferencia de hilo y errores de consistencia de memoria. La herramienta necesaria para evitar estos errores es la sincronización.

Sin embargo, la sincronización puede introducir contención de subprocesos, que ocurre cuando dos o más subprocesos intentan acceder al mismo recurso simultáneamente y hacen que el tiempo de ejecución de Java ejecute uno o más subprocesos más lentamente, o incluso suspenda su ejecución. La inanición y el bloqueo en vivo son formas de contención de hilos. 

## Métodos sincronizados (Synchronized Methods)

Describe un modismo simple que puede prevenir efectivamente la interferencia de hilos y los errores de consistencia de la memoria.
Para sincronizar un método, simplemente agregue la palabra clave sincronizada a su declaración:

> public class SynchronizedCounter {
>     
>     private int c = 0;

>     public synchronized void increment() {
>         c++;
>     }

>     public synchronized void decrement() {
>         c--;
>     }

>     public synchronized int value() {
>         return c;
>     }

> }