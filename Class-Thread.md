**Introducción**

La clase Thread proporciona constructores y métodos para crear y realizar operaciones sobre subprocesos o también llamados hilos. La clase Thread extiende a la clase de Objeto e implementa la Interface Runnable.

Los tipos de constructores soportados son:
1. Thread()
2. Thread(String name)
3. Thread(Runnable r)
4. Thread(Runnable r,String name)

**Métodos**

1. public void start(): Comienza la ejecución del subproceso. La Java Virtual Machine (JVM) llama al método run() sobre el subproceso.
2. public void join(): Espera hasta que el subproceso termine, por ejemplo, que un subproceso padre desee esperar hasta que un subproceso hijo termine su ejecución para proseguir.
3. public void sleep(long miliseconds): Causa que el hilo que se está ejecutando se duerma (cese temporalmente la ejecución) durante el número especificado de milisegundos.