# HISTORIA
Los sistemas operativos evolucionan en 4 generaciones.

| Generación | Época     | Caracterísitca                                                                                                                                       |
| ---------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1ra        | 1940-1955 | SIn SO. Se programaba directo en hardware con tarjetas perforadas. Las computadoras solo ejecutaban una tarea a la vez y eran dificiles de utilizar. |
| 2da        | 1955-1965 | Aparecen los sistemas batch o por lotes. Los trabajos o programas se agrupaban y ejecutaban en secuencia sin interacción del usuario.                |
| 3ra        | 1965-1980 | Multiprogramación y tiempo compartido. Varios usuarios podían usar el sistema simultáneamente en diferentes terminales. Nace UNIX                    |
| 4ta        | 1980-Hoy  | SO personales. Nace DOS, Windows, Mac OS, Linux. Interfaz gráfica, redes, móviles                                                                    |
# Clasificación
Los SO se clasifican por varios criterios.
### Por cantidad de Usuarios

| Tipo         | Descripción                 | Ejemplo                 |
| ------------ | --------------------------- | ----------------------- |
| Monousuario  | Un solo usuario a la vez    | MS-DOS, Windows antiguo |
| Multiusuario | Varios usuarios simultáneos | Linux, Windows Server   |
### Por cantidad de tareas

| Tipo       | Descripción               | Ejemplos            |
| ---------- | ------------------------- | ------------------- |
| Monotarea  | Una sola tarea a la vez   | MS-DOS              |
| Multitarea | Varias tareas simultáneas | Windows, linux, Mac |
### Por Tipo de Procesamiento

| Tipo        | Descripción                              | Ejemplo                      |
| ----------- | ---------------------------------------- | ---------------------------- |
| Batch       | Procesa trabajos en lote sin interacción | Sistemas bancarios nocturnos |
| Tiempo real | Responde en tiempo definido y crítico    | Sistemas médicos, aviones    |
| Distribuído | Varios equipos trabajan como uno         | Clusters, Google             |
| Embebido    | SO dentro de un dispositivo específico   | Arduino, cajeros, smart TV   |
# Procesos
Un proceso es un programa en ejecución. No es lo mismo que un programa
- Programa: código guardado en disco, está estático.
- Proceso: ese programa cargado en memoria y ejecutándose.
Cada proceso tiene:
- Su propio espacio de memoria
- Su PID que lo identifica que es un id
- Un estado en todo momento.
	- Nuevo: El proceso acaba de crearse
	- Listo: Está esperando que el CPU lo atienda
	- Ejecutando: El CPU lo está procesando ahora mismo.
	- En espera: Espera un evento externo (disco, red, input)
	- Terminado: Finalizó su ejecución

![[Pasted image 20260625181309.png]]
# Hilos (Threads)
Un hilo es la unidad más pequeña en ejecución dentro de un proceso.
### Diferencias con el proceso

|              | Proceso                             | Hilo                                               |
| ------------ | ----------------------------------- | -------------------------------------------------- |
| Memoria      | Espacio propio e independiente      | Comparte memoria con otros hilos del mismo proceso |
| Comunicación | Compleja entre procesos             | Simple, comparten recursos entre hilos.            |
| Costo        | Más pesado de crear                 | Más liviano de crear                               |
| Fallo        | Si muere, no afecta otros procesos. | Si muere mal, puede afectar todo el proceso.       |
### Analogía
Un proceso es una fábrica. Los hilos son los obreros dentro de esa fábrica. Todos comparten el mismo espacio y herramientas, pero cada uno hace su tarea independiente. Por ejemplo nuestro navegador es un proceso. Cada pestaña abierta es un hilo. Por eso podemos cargar varias páginas al mismo tiempo sin que una bloquee a otra.
# Algoritmos de Planificación
El scheduler o planificador decide qué proceso usa el procesador y cuándo. Como el procesador solo puede ejecutar un proceso a la vez, necesita un algoritmo para organizarlos.
### FCFS - First Come First Served
El primero que llega, el primero se atienda. Como una fila del banco.

| Proceso | Llegada | Duración |
| ------- | ------- | -------- |
| p1      | 0       | 4 ms     |
| p2      | 1       | 3 ms     |
| p3      | 2       | 2 ms     |

![[Pasted image 20260626151956.png]]
 El problema es que si P1 es muy largo, p2 y p3 esperan aunque sean cortos. Se llama efecto convoy.
## SJF - Shortest Job First
Primero el proceso más corto. Minimiza el tiempo de espera promedio. 
![[Pasted image 20260626152123.png]]
El problema es que si llegan procesos cortos, los largos nunca se ejecutan. Esto se llama inanición.
## Round Robin
Cada proceso recibe un quantum de tiempo (lapso de tiempo que les toma ser atendidos). Si no termina vuelven a la cola. 
![[Pasted image 20260626152516.png]]
ventaja: que es justo para todos, ya que todos los procesos reciben el mismo tiempo.
Desventaja: Si el quantum es muy pequeño, el CPU pierde tiempo cambiando entre procesos.
## Priority Scheduling
Cada proceso tiene una prioridad. El de mayor prioridad va primero.
Problema: Inanición. Los de baja prioridad nunca se ejecutan siempre que llegan procesos de alta prioridad. 
Solución: Aging -> con el tiempo, los procesos que llevan mucho esperando aumentan su prioridad automáticamente.
# Interrupciones
Una interrupción es una señal que le dice al CPU (procesador) "Para lo que estás haciendo, atendeme a mí primero". Es el mecanismo que permite que el SO reaccione a eventos sin estar revisando constantemente si algo pasó.
## Tipos de Interrupciones

| Tipo      | Quien la genera?                   | Ejemplo                                        |
| --------- | ---------------------------------- | ---------------------------------------------- |
| Hardware  | Un dispositivo físico              | El teclado avisa que presionaste una tecla.    |
| Software  | Un programa en ejecución           | Un proceso pide acceso al disco                |
| Excepción | El propio CPU al detectar un error | División entre cero, acceso a memoria inválida |
## ISR (Interrupt Service Routine)
Es un pequeño programa o conjunto de instrucciones que el sistema operativo ejecuta automáticamente cuando ocurre una interrupción.
## ¿Cómo funciona una interrupción?
1. CPU ejecuta el Proceso A.
2. Llega interrupción, por ejemplo el teclado.
3. CPU guarda el estado de A (guarda el registro y contador de programa)
4. CPU salta a la rutina de manejo de interrupción ISR
5. ISR atiende el evento
6. CPU restaura el estado del proceso A
7. Proceso A continúa como si nada.
Ese "Guardar y restaurar estado" se llama cambio de contexto.
# Instrucciones
Una instrucción es la orden más básica que el CPU puede ejecutar. Cada instrucción tiene dos partes. 
1. OPCODE: Qué hacer?
2. OPERANDO: Con qué?
## Ciclo de Instrucción
Lo que hace el CPU con cada instrucción
Ejemplo:
![[Pasted image 20260626153925.png]]

| Paso | Nombre    | Qué hace?                       |
| ---- | --------- | ------------------------------- |
| 1    | Fetch     | Busca la instrucción en memoria |
| 2    | Decode    | Interpreta qué operación es     |
| 3    | Execute   | La ejecuta                      |
| 4    | Writeback | Guarda el resultado             |
A esto se le llama **Ciclo fetch-decode-execute**
# Sección Crítica y Exclusión Mutua
El problema que resuelven es que cuando varios procesos o hilos comparten un recurso (memoria, archivo, variable), puede pasar esto:
Dos procesos quieren modificar una variable saldo = 1000:
- Proceso A lee saldo: 1000
- Proceso B lee saldo: 1000
- Proceso A suma 500: saldo = 1500, guarda 1500
- Proceso B resta 200: saldo = 800, guarda 800
- Resultado final: 800 ❌
- Resultado correcto: 1300
Esto se llama condición de carrera. Dos procesos compiten por el mismo recurso y el resultado depende del orden de ejecución. 
## Sección Crítica
La sección crítica es la parte del código donde un proceso accede a un recurso compartido. La regla es: **Solo un proceso puede estar en su sección crítica a la vez**.
Para que una solución o mecanismo de sección critica (mutex, semáforos, etc) sea válida debe cumplir estas 3 condiciones:

| Condición       | Qué significa?                                                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Exclusión Mutua | Si un proceso está en su sección crítica, ningún otro puede entrar. **Solo un proceso puede entrar a la sección crítica**             |
| Progreso        | Si nadie está en la sección crítica, cualquier proceso que quiera entrar debe poder hacerlo.                                          |
| Espera limitada | Ningún proceso debe esperar indefinidamenta para entrar. No puede haber inanición. **Todos los procesos deben entrar en algún punto** |
### Exclusión Mutua
Es el mecanismo garantiza que solo un proceso esté en la sección critica a la vez. Funciona impidiendo que más de un proceso o hilo acceda al mismo recurso compartido al mismo tiempo.
La idea es muy simple:

- Si un proceso ya está usando el recurso, los demás deben esperar.
- Cuando termina, libera el recurso para que otro pueda usarlo.

#### Ejemplo con una impresora

Supongamos que hay una sola impresora y dos procesos:

- Proceso A quiere imprimir.
- Proceso B quiere imprimir.

Sin exclusión mutua:

- A y B envían datos al mismo tiempo.
- Las páginas pueden mezclarse y salir corruptas.

Con exclusión mutua:

1. A obtiene acceso a la impresora.
2. B intenta acceder, pero debe esperar.
3. A termina de imprimir.
4. A libera la impresora.
5. B obtiene acceso y comienza a imprimir.
# Algoritmo de Dekker
El algoritmo de Dekker fue la primera solución por software al problema de la exclusión mutua. Utiliza dos variables `flag` para indicar si cada proceso desea entrar a la sección crítica y una variable `turno` para decidir quién tiene prioridad cuando ambos procesos quieren entrar al mismo tiempo. Si existe conflicto, el proceso que no tiene el turno espera hasta que el otro termine, garantizando que solo uno acceda a la sección crítica a la vez.
Usan dos variables
- Turno: decide quién entra primero cuando ambos quieren entrar al mismo tiempo.
- `flag[0]` y `flag[1]`: indica que proceso quiere entrar.

Proceso 0:
Quiero entrar
Si el otro NO quiere entrar:
    Entro
Si el otro SÍ quiere entrar:
    Revisar de quién es el turno
    Si es mi turno:
        Entro
    Si es turno del otro:
        Espero
Cuando salgo:
    Le cedo el turno al otro

**Limitación** Solo funciona para 2 procesos.
# Semáforos
Es una variable entera que controla el acceso a recursos compartidos. Este resuelve la limitación de dekker, porque este es para multiples procesos.
## Operaciones básicas
Un semáforo solo tiene dos operaciones posibles

| Operación | Nombre      | Qué hace?                                                         |
| --------- | ----------- | ----------------------------------------------------------------- |
| Wait()    | P(proberen) | Decrementa el semáforo. Si vale 0, el proceso espera.             |
| Signal()  | V(verhogen) | Incrementa el semáforo. Si hay procesos esperando, despierta uno. |
## Tipos de semáforos

| Tipo     | Valor                     | Uso                                          |
| -------- | ------------------------- | -------------------------------------------- |
| Binario  | Solo 0 y 1                | Exclusión mutua, un solo proceso a la vez    |
| Contador | Cualquier entero positivo | Controla acceso a N recursos al mismo tiempo |
		Inicio:
		semáforo = 3
		
		A entra → 2
		B entra → 1
		C entra → 0
		
		D intenta entrar → espera
		
		A sale → signal()
		semáforo = 1
		
		D despierta → wait()
		semáforo = 0
## Semáforos vs Dekker

|                | Dekker              | Semáforos            |
| -------------- | ------------------- | -------------------- |
| Procesos       | Solo 2              | Múltiples            |
| Complejidad    | Alta                | Simple               |
| Implementación | Software puro       | SO y hardware        |
| Uso hoy        | Histórico / teórico | Usado en la practica |
# Colas
En SO, una cola es la estructura que usa el SO para organizar los procesos que esperan algo. Es literal como una cola en el banco.
## Tipos de colas

| Cola                 | Qué contiene?                                                     |
| -------------------- | ----------------------------------------------------------------- |
| Cola de listos       | Procesos que están listos para ejecutarse y esperan el procesador |
| Cola de espera       | Procesos que esperan un evento externo (disco, red, input)        |
| COla de dispositivos | Procesos esperando un dispositivo específico (impresora, disco)   |
# Interbloqueo - Deadlock
Ocurre cuando dos o más procesos se bloquean entre si esperando recursos que el otro tiene, y ninguno puede continuar. 
**Ejemplo**
- Proceso A tiene el archivo C y necesita la impresora
- Proceso B tiene la impresora y necesita el archivo X
- Ninguno suelta lo que tiene, ambos esperan para siempre.
## 4 Condiciones de Coffman
Para que ocurra el deadlock deben cumplirse las 4 condiciones al mismo tiempo.

| Condición          | Qué significa                                                 |
| ------------------ | ------------------------------------------------------------- |
| Exclusión mutua    | El recurso solo lo puede usar un proceso a la vez             |
| Retención y espera | Un proceso retiene recursos mientras espera otros recursos    |
| Sin desalojo       | No se le puede quitar un recurso a un proceso a la fuerza     |
| Espera circular    | Existe una cadena circular de procesos esperándose mutuamente |
Un truco es para recordar: **ERSE** -> Exclusión, Retención, Sin desalojo, Espera Circular.
### Cómo se maneja el deadlock?
1. Eliminar al menos una de las 4 condiciones de coffman.
2. Usar el algoritmo del banquero para nunca entrar en deadlock 
3. Podemos dejar que ocurra, detectarlo y matar procesos para liberarlo.
4. El SO ignora el deadlock. Lo usa Windows y Linux en algunos casos, para esto se reincia el proceso o incluso el SO.
## Algoritmo del Banquero
Es el algoritmo de evasión más famoso. La idea es la siguiente:
- Antes de asignar un recurso, el SO verifica si el sistema quedaría en un estado seguro. Si no, el proceso espera.
- Entonces funciona como un banco real: “Solo te presto dinero si estoy seguro de que después podré pagarle a todos.”
Estado seguro = existe al menos un orden en que todos los procesos pueden terminar.
### Analogía
Imagina un banco:

- Tiene solo $10
- Clientes piden préstamos

El banco pregunta:

> “Si te doy este dinero, ¿todavía podré pagar a todos los demás clientes?”

Si la respuesta es NO → no presta.

### Función
- Proceso pide recursos
- Sistema simula que se los da
- Verifica si todos pueden terminar
- Si sí → se asigna
- Si no → se rechaza
# Inanición (Starvation)
La inanición ocurre cuando un proceso espera indefinidamente porque otros procesos siempre tienen prioridad sobre él.

|                        | Deadlock                    | Inanición                               |
| ---------------------- | --------------------------- | --------------------------------------- |
| Causa                  | Espera circular de recursos | Simpre hay procesos con más prioridad   |
| Puede resolverse solo? | No                          | Si, con aging                           |
| El proceso avanza?     | No                          | No, pero podría si cambia la situación. |
# Herramientas de medición y evaluación
Cómo sé si mi sistema operativo está funcionando bien o mal?
## Métricas principales
Antes de ver las herramientas, necesitas saber qué mide:

| Métrica             | Qué mide?                                                 |
| ------------------- | --------------------------------------------------------- |
| Throughput          | Cuántos procesos completa el sistema por unidad de tiempo |
| Tiempo de respuesta | Cuánto tarda el sistema en responde una solicitud.        |
| Utilización del CPU | Qué porcentaje del CPU está trabajando                    |
| Tiempo de espera    | Cuánto tiempo un proceso espera en cola de listos         |
| Latencia            | Tiempo que se hace una solicitud y empieza a atenderse    |
## Benchmarking
Es el proceso de medir el rendimiento de un sistema bajo condiciones controladas para compararlo contra un estándar o contra sí mismo en el tiempo.
Por ejemplo esto lo usaríamos para: 
- Medir cuántas solicitudes por segundo aguanta el ERP
- Comparar el rendimiento antes y después de agregar más RAM
- Decidir si necesitan un servidor más potente.
