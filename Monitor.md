## Introducción

Un monitor es un mecanismo para controlar el acceso concurrente a un objeto.

Esto le permite hacer:

**Thread 1:**
`public void a()`
`{`
    `synchronized(someObject) {`
        `// do something (1)`
    `}`
`}`

**Thread 2:**
`public void b()`
`{`
    `synchronized(someObject) {`
        `// do something else (2)`
    `}`
`}`

Esto evita que los hilos 1 y 2 accedan a la sección monitorizada (sincronizada) al mismo tiempo. Uno comenzará y el monitor evitará que el otro acceda a la región antes de que termine el primero.

No es un objeto especial. Es un mecanismo de sincronización ubicado en la raíz de la jerarquía de clases: java.lang.Object, es decir, la clase Object.

También hay métodos de espera y notificación que también usarán el monitor del objeto para la comunicación entre diferentes hilos.