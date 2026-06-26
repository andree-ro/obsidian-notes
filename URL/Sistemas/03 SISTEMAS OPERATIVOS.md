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
El scheduler o planificador decide qué proceso usa el procesador y cuándo. 