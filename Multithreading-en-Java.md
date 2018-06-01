**Introducción**

Java es un lenguaje de programación multihilo (Multithread) que significa que podemos desarrollar un programa de subprocesos múltiples utilizando Java. Un programa de subprocesos múltiples contiene dos o más partes que pueden ejecutarse al mismo tiempo y cada parte puede manejar una tarea diferente al mismo tiempo, haciendo un uso óptimo de los recursos disponibles, ya que todos los hilos comparten la memoria, especialmente cuando un computador tiene varias CPU.

**Ciclo de vida**

Un hilo pasa por varias etapas en su ciclo de vida. Por ejemplo, un hilo nace, comienza, se ejecuta y luego muere. El siguiente diagrama muestra el ciclo de vida completo de un hilo.

![CicloVida](https://www.tutorialspoint.com/java/images/Thread_Life_Cycle.jpg)

***
**1. Nuevo (New)**: Un nuevo hilo comienza su ciclo de vida en el nuevo estado. Permanece en este estado hasta que el programa inicia el hilo. 
***
**2. Ejecutable (Runnable)**: Una vez que se inicia un hilo recién nacido, el hilo se vuelve ejecutable. Se considera que un hilo en este estado está ejecutando su tarea.
***
**3. Esperando (Waiting)**: A veces, un hilo pasa al estado de espera mientras el hilo espera a otro para realizar una tarea. Se devuelve al estado ejecutable solo cuando este otro subproceso señala que puede continuar la ejecución.
***
**4. Espera temporal (Timed Waiting)**: Un hilo ejecutable puede ingresar al estado de espera temporizada durante un intervalo de tiempo específico. Un hilo en este estado pasa al estado ejecutable cuando ese intervalo de tiempo termina o cuando ocurre el evento que está esperando.
***
**5. Terminado/Muerto (Terminated/Dead) (Dead)**: Un hilo ejecutable ingresa al estado terminado cuando completa su tarea o termina de otra manera.
***
