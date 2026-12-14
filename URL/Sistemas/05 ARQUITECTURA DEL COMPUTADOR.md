La arquitectura del computador define como está organizado y cómo funciona internamente un sistema computacional.
# Tipos de Arquitectura
## Von Neumann

La arquitectura más famosa y base de todo es la Arquitectura Von Neumann:
![[Pasted image 20260627225631.png]]
### Componentes

| Componentes                    | Qué hace?                                 |
| ------------------------------ | ----------------------------------------- |
| ALU (Unidad aritmética lógica) | Realiza operaciones matemáticas y lógicas |
| CU (Unidad de Control)         | Controla y coordina todos los componentes |
| Memoria                        | Almacena datos e instrucciones            |
| Bus                            | Canal de comunicación entre componentes   |
| E/S                            | Entrada y salida de datos.                |
Los datos y las instrucciones comparten el mismo bus y la misma memoria. Eso puede crear un cuello de botella llamado "cuello de botella de Von Neumann"
## Harvard 
Es un modelo en el que los datos y las instrucciones se almacenan en memorias separadas. Esto hace que sea más rápido que von neumann porque puede leer instrucciones y un dato al mismo tiempo. 
![[Pasted image 20260627225520.png]]
Esta arquitectura se usa más en microcontroladores, sistemas embebidos, procesadores de señales digitales.

## Diferencia con Von Neumann

| Harvard                                       | Von Neumann                       |
| --------------------------------------------- | --------------------------------- |
| Memorias separadas para datos e instrucciones | Una sola memoria para ambos       |
| Dos buses independientes                      | Un solo bus                       |
| Reduce cuello de botella                      | Puede sufrir el cuello de botella |
# CISC vs RISC
Estas son las dos filosofías principales de diseño de CPU 

|                        | CISC                             | RISC                             |
| ---------------------- | -------------------------------- | -------------------------------- |
| Nombre                 | Complex instrucción set computer | Reduced Instruction Set Computer |
| Instrucciones          | Muchas y complejas               | Pocas y simples                  |
| Ciclos por instrucción | Varios ciclos                    | 1 Ciclo                          |
| Hardware               | Más complejo                     | Más simple                       |
| Memoria                | Menos uso                        | Más uso                          |
| Ejemplos               | Intel x86, AMD                   | ARM, MIPS                        |
| Uso                    | PC, Laptops                      | Celulares, tablets, raspberry pi |
**Analogía** CISC es como un chef que sabe hacer platillos muy elaborados pero tarda más. RISC es como un chef que solo hace platillos simples pero los hace rapidísimo y en paralelo
# Registros
Los registros son pequeñas memorias dentro del CPU , extremadamente rápidas. Son donde el CPU guarda temporalmente los datos que está procesando ahora mismo.
## Tipos de registros

| Registro                     | Qué almacena?                                  |
| ---------------------------- | ---------------------------------------------- |
| PC - Program Counter         | Dirección de la próxima instrucción a ejecutar |
| IR - Instruction Register    | La instrucción que se está ejecutando ahora    |
| MAR - Memory Addres Register | Dirección de memoria a leer o escribir         |
| MDR - Memory Data Register   | Dato que viene o va a memoria                  |
| ACC - Acumulador             | Resultado de operaciones de la ALU             |
| SP - Strack Pointer          | Apunta al tope de la pila                      |
# Lenguaje Maquina y Lenguaje de Alto Nivel
## Lenguaje Máquina
- El único lenguaje que el CPU entiende directamente.
- Todo son 0 y 1
- Es imposible o casi imposible de programar directamente para humanos.
## Lenguaje Ensamblador
- Representación Simbólica del lenguaje máquina
- Cada instrucción corresponde a una instrucción de máquina.
- Muy eficiente pero dificil.
## Lenguajes de alto Nivel
- Más cercanos al lenguaje humano.
- Necesitan compilador o intérprete para traducirse a lenguaje maquina.

Código C → Compilador → Lenguaje máquina → CPU lo ejecuta
# PIC´s
Peripheral Interface Controller, es un microcontrolador de la familia Microchip. Se programa en assembler o C. 
Se usa para el control de dispositivos físicos: semáforos, sensonres, motores, alarmas.
# Microcontroladores
Es un circuito integrado que tiene CPU, memoria y periféricos en un solo chip. Es como una computadora miniatura para controlar dispositivos.
## Arduino vs Raspberry PI

|              | Arduino                       | Raspberry PI                       |
| ------------ | ----------------------------- | ---------------------------------- |
| Tipo         | Microcontrolador              | Microcomputador                    |
| SO           | No tiene                      | Corre Linux                        |
| Programación | C/C++                         | Python, C, Java, etc.              |
| Uso          | Control de hardware, sensores | Proyectos complejos, IA, servidor. |
| Procesador   | ATmega328                     | ARM cortex                         |
| Precio       | 5  - 10 dolares               | 35 - 75 dolares                    |
| Consumo      | Muy bajo 5 voltios            | medio                              |
Arduino es como un interruptor inteligente, simple y dedicado a una tarea (control de hardware). Raspberry PI es como una computadora pequeña que puede hacer muchas cosas a la vez.
# Paralelización
Es ejecutar múltiples tareas simultáneamente para reducir tiempo total de procesamiento.significa que **el computador hace varias tareas al mismo tiempo**, en lugar de hacer una por una 
### Tipos

| Tipo                  | Qué paraleliza                                      | Ejemplo                                                    |
| --------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| Paralelismo de datos  | Divide los datos entre múltiples procesadores       | Procesador 1 millón de registros dividiéndolos en 4 grupos |
| Paralelismo de tareas | Diferentes tareas corren simultáneamente            | Un hilo descarga, otro procesa, otro guarda.               |
| Pipeline              | Las instrucciones se procesan en etapas simultáneas | Como una línea de ensamblaje                               |

- **Varios núcleos (Multicore)**
    - Si un procesador tiene 8 núcleos, puede ejecutar varias tareas simultáneamente.
    - Ejemplo:
        - Núcleo 1: reproduce música.
        - Núcleo 2: ejecuta un juego.
        - Núcleo 3: descarga un archivo.
        - Núcleo 4: ejecuta el antivirus.
- **Pipeline (Segmentación)**
    - Una instrucción se divide en etapas (buscar, decodificar, ejecutar, etc.).
    - Mientras una instrucción se está ejecutando, otra ya se está decodificando y otra ya se está buscando.
    - Es como una línea de ensamblaje en una fábrica.
- **Ejecución en paralelo de instrucciones**
    - Algunos procesadores pueden ejecutar varias instrucciones al mismo tiempo si no dependen unas de otras.
    - Esto se conoce como **paralelismo a nivel de instrucciones (ILP)**.
- **GPU**
    - Las tarjetas gráficas tienen cientos o miles de núcleos pequeños que realizan muchos cálculos en paralelo.
    - Por eso son muy buenas para videojuegos e inteligencia artificial.