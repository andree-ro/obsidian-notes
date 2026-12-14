# Teoría de Colas
## Qué es la Investigación de Operaciones?
Es una rama de la ingeniería que usa matemáticas y modelos para tomar la mejor decisión posible cuando tenemos recursos limitados y queremos optimizar algo (minimizar costo, minimizar tiempo de espera, maximizar ganancia). Todo este curso, en el fondo, es un conjunto de herramientas distintas para resolver ese tipo de problemas de optimización.
## Qué es la teoría de Colas?
Las líneas de espera, cualquier situación donde algo (personas, productos, llamadas) llega a un punto, tiene que esperar su turno, y luego es atendido por un "servidor". El objetivo es encontrar el balance correcto entre no hacer esperar demasiado a los clientes, y no gastar de más en tener demasiados servidores/cajeros/máquinas atendiendo.
Las cajas de un supermercado, la ventanilla de un banco, la fila para pagar un peaje, una central telefónica de atención al cliente-todos son sistemas de colas.
## Elementos básicos de un sistema de colas
- **Población/fuente** de dónde vienen los que llegan (todos los clientes potenciales del supermercado).
- **Llegadas** Cómo y qué tan seguido llega la gente/cosas a la fila (normalmente es aleatorio, no llega toda la gente exactamente cada 5 minutos).
- **La cola en sí** Dónde esperan los que no han sido atendidos todavía.
- **El servidor** quien atiende (una caja, un cajero, una máquina)
- **La disciplina de la cola** El orden en que se atiende, lo más común es "el primero que llega, es el primero en ser atendido"(FIFO).
## Modelos de colas - para qué sirve cada uno
Vamos a ver cuando se usa cada uno según cuantos servidores hay y qué tan predecibles son las llegadas y el tiempo de atención.
- **Modelo M/M/1** el más simple: un solo servidor, con llegadas y tiempos de servicio que se comportan de forma aleatoria pero con un patrón estadístico conocido  (distribución exponencial/poisson).
	- Ejemplo, una caja registradora atendiendo a todos los clientes de una tienda pequeña.
- **Modelo M/M/S** igual que el anterior, pero con varios servidores trabajando en paralelo, todos atendiendo la misma fila.
	- Ejemplo, un banco con 4 ventanillas, pero una sola fila que todos comparten y quien se desocupa primero atiende al siguiente de la fila.
- **M/G/1/ y M/M/1/F:** variantes para situaciones más específicas — por ejemplo, cuando el tiempo de servicio no sigue el patrón "típico" (M/G/1), o cuando la fila tiene un límite máximo de capacidad, como un estacionamiento con espacios limitados (M/M/1/F, la "F" es de "finito").
## Costos de Espera, de servicios totales
Esta es la ídea de para qué sirve toda la teoría en la practica: es un balance entre dos costos que se mueven en direcciones opuestas:
- Costos de espera: lo que le cuesta a la empresa que los clientes esperen mucho (clientes insatisfechos, que se van, mala reputación)
- Costos de servicio: lo que le cuesta a la empresa tener más servidores/cajeros disponibles (sueldo y equipo).
Entre más servidores agreguemos, baja el tiempo de espera pero sube el costo del servicio. El objetivo de la teoría de colas es encontrar el número de servidores que minimiza el costo total, no el que minimiza solo uno de los dos.
Un banco decide cuántas ventanillas abrir un viernes de quincena (día de mucha afluencia). Si abre muy pocas ventanillas, ahorra en sueldos, pero los clientes esperan horas y se quejan (o se van a otro banco) — alto costo de espera. Si abre demasiadas ventanillas "por si acaso", tiene cajeros pagados sin hacer nada la mayor parte del tiempo — alto costo de servicio. La teoría de colas ayuda a calcular el punto óptimo: cuántas ventanillas abrir para que el costo total (both) sea el más bajo posible.
Te dan un escenario donde una empresa agregó más servidores (ej. más cajas en un supermercado) y, aunque el tiempo de espera bajó, las ganancias de la empresa también bajaron. Te piden explicar por qué esto puede pasar — la respuesta esperada es que el costo adicional de servicio (sueldos de los nuevos cajeros) superó el ahorro/beneficio de reducir el costo de espera, así que aunque el servicio "se sintiera mejor" para el cliente, no fue la decisión óptima desde el punto de vista de costo total.
# Programación Lineal
## Qué es la Programación Lineal?
La **programación lineal** es un método matemático que permite **encontrar la mejor solución posible a un problema**, buscando maximizar o minimizar algo, como **ganancias, costos, tiempo o recursos**, bajo ciertas **restricciones**.
Es una técnica matemática para encontrar la **mejor combinación posible** de decisiones (ej. cuánto producir de cada producto), cuando tienes **recursos limitados** (materia prima, horas de trabajo, presupuesto) y quieres **maximizar algo** (ganancia) o **minimizar algo** (costo).
## Elementos de un Modelo de Programación Lineal
- **Variables de decisión** lo que realmente estás decidiendo, por ejemplo cuántas mesas produzco? y ¿cuántas sillas produzco?
- **Función Objetivo** La fórmula de lo que queremos maximizar o minimizar, en términos de esa variable (ej. "Ganancia = 50×(mesas) + 30×(sillas)").
- **Restricciones Funcionales** los límites reales que tenemos (ej. "no puedo usar más de 100 horas de carpintería a la semana", "no puedo usar más de 200 metros de madera").
- **Restricciones de no negatividad** no podemos producir cantidades negativas de la nada.
Una carpintería en Guatemala produce mesas y sillas. Gana Q50 por mesa y Q30 por silla. Cada mesa necesita 4 horas de trabajo y cada silla 2 horas, y solo tiene 40 horas de trabajo disponibles a la semana. Además, cada mesa necesita 10 metros de madera y cada silla 5 metros, y solo tiene 100 metros de madera disponibles.

- **Variables de decisión:** X = cantidad de mesas, Y = cantidad de sillas.
- **Función objetivo:** Maximizar Ganancia = 50X + 30Y
- **Restricciones:** 4X + 2Y ≤ 40 (horas de trabajo), 10X + 5Y ≤ 100 (madera), X≥0, Y≥0
## Método Gráfico
Es una forma de resolver visualmente un problema de programación lineal cuando hay solo 2 variables de decisión (mesas y sillas), se dibujan las restricciones como líneas en una gráfica, y el área donde se cumplen todas al mismo tiempo se llama **región factible** 
**Lo único que necesitas saber:**

- La mejor solución (la que da más ganancia o menos costo) **siempre está en una esquina** de la región factible, nunca en medio del área.
- **Z** es el nombre que se le da a la función objetivo — "el valor de Z óptimo" es simplemente el resultado (la ganancia máxima o costo mínimo) en esa esquina ganadora.
Te dan una tabla con 3 o 4 "esquinas" ya calculadas (ej. Esquina A: 5 mesas y 10 sillas; Esquina B: 8 mesas y 2 sillas), y la función objetivo (Ganancia = 50X + 30Y). Solo tienes que **sustituir** cada esquina en la fórmula y comparar cuál da el número más alto — eso es todo, no hay que graficar ni resolver el sistema.

ZA=50(5)+30(10)=Q550ZB=50(8)+30(2)=Q460Z_A = 50(5) + 30(10) = Q550 \qquad Z_B = 50(8) + 30(2) = Q460ZA​=50(5)+30(10)=Q550ZB​=50(8)+30(2)=Q460

La esquina A gana, porque da más ganancia.
# Método Tabular (Simplex)
Es otra forma de resolver problemas de programación lineal, pero usando una tabla de números en vez de una gráfica, se usa cuando hay más de 2 variables. Es un proceso de ir mejorando la solución paso a paso, tablas tras tabla, hasta llegar al mismo tipo de resultado que buscarías con el método grafico: la combinación optima y valor de z óptimo.
Términos que podríamos escuchar y su significado en una frase:
- **Variables de Holgura** "sobrante" de un recurso que no se usó completamente
- **La gran M** un truco matemático para forzar que ciertas soluciones no válidas quedes descartadas.
- **Análisis de Sensibilidad** ver qué tanto puede cambiar un dato (precio, recurso disponible) sin que cambio la solución óptima.
Simple resuelve exactamente el mismo tipo de problema que el método gráfico (maximizar/minimizar con restricciones), solo que con tablas en vez de dibujo, y sirve para problemas con muchas variables.
# Programación Lineal con Software
En el mundo real nadie resuelve programación lineal a mano, se usa Solver (en excel), POM, WinQSB. Nosotros les damos las variables, la función objetivo y las restricciones, y el programa calcula la solución óptima automáticamente.
El software nos da los mismos resultados que el método gráfico/tabular (mezcla optima, valor de z), más un extra útil llamado análisis de sensibilidad, que nos dice por ejemplo, cuánto podría subir el costo de un recurso antes de que te convenga cambiar nuestra decisión.
# Redes y CPM-PERT
## Modelos de Optimización de Redes 
Estos modelos resuelven problemas donde tienes una "red" pensemos en un mapa de puntos conectados por líneas, cada línea con un costo, distancia o capacidad)

| Modelo                    | Para qué sirve                                                                                                                               |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Ruta más corta            | Encontrar el camino más corto (distancia, tiempo, costo) entre dos puntos de una red.                                                        |
| Árbol de expansión mínima | Conectar todos los puntos de una red entre sí, gastando lo menos posible en total (sin necesariamente ir directo de un punto a otro)         |
| Flujo máximo              | Averiguar la mayor cantidad de "algo" (agua, tráfico, datos) que puede pasar por una red, dado que cada conexión tiene una capacidad límite. |
| Flujo de costo mínimo     | Combina los anteriores, mover algo de un punto a otro, a través de una red, gastando lo menos posible.                                       |
| Simplex de redes          | Una versión del método simplex especializada en resolver problemas de redes.                                                                 |
Una empresa de reparto en Guatemala quiere saber la ruta más rápida para llevar un paquete de su bodega en zona 1 hasta un cliente en zona 15, considerando que hay varias calles/rutas posibles, cada una con su propio tiempo estimado — el modelo de ruta más corta calcula matemáticamente cuál combinación de calles da el menor tiempo total, en vez de "adivinar" o ir por la ruta que parece más directa a simple vista (que no siempre es la más rápida, por tráfico o distancia real).
_Ejemplo simple de Árbol de expansión mínima:_ Una empresa quiere instalar cable de red entre 5 sucursales, conectándolas todas entre sí de alguna forma, gastando el mínimo de cable posible — no necesariamente conectando cada sucursal directamente con todas las demás, sino encontrando la combinación de conexiones más barata que igual las mantenga todas conectadas (aunque sea indirectamente, pasando por otra sucursal).
## CPM y PERT
### Qué problemas resuelven?
Cuando un proyecto tiene muchas actividades, algunas de las cuales dependen de que otras terminen primero (no podemos pintar una pared antes de connstruirla), CPM y PERT nos ayudan a mapear esas dependencias y calcular cuánto tiempo mínimo tomará todo el proyecto completo.
### Método CPM (Ruta Crítica) - determinístico
Se usa cuando conoces con certeza cuánto tiempo tarda cada actividad (no hay incertidumbre).
- **Ruta Crítica** es la secuencia de actividades que, sumadas, determinan la duración total mínima del proyecto, es el "camino más largo" dentro de la red de actividades (es al revés de la ruta más corta)
- **Holgura** el tiempo que una actividad se puede atrasar sin afectar las fechas de finalización de todo el proyecto. Las actividades de la ruta crítica tienen holgura cero, si se atrasan aunque sea un día, todo el proyecto se atrasa.
Construir una casa: cimentación → paredes → techo → acabados. Si cada actividad depende de que la anterior termine, y no se pueden hacer en paralelo, la ruta crítica es la suma de los tiempos de las 4 — si "paredes" se atrasa 3 días, toda la casa se entrega 3 días tarde. Pero si "instalar jardín" se puede hacer en paralelo mientras se hace el techo, y tiene tiempo de sobra, esa actividad sí tiene holgura — puede atrasarse un poco sin afectar la fecha final.
### Método PERT - Probabilístico
Es lo mismo que CPM, pero se usa cuando no está 100% seguro de cuántoo va a tardar cada actividad, en vez de un solo tiempo fijo, usas 3 estimaciones (optimista, probable, pesimista) para calcular un tiempo promedio esperado de cada actividad, y con eso, un tiempo promedio esperado de todo el proyecto.
_Para qué te sirve distinguir CPM de PERT:_ si te dan un caso donde los tiempos de las actividades son **datos fijos y conocidos** (ej. "pintar la pared tarda exactamente 2 días"), es CPM (cuando nos dan un tiempo estandar). Si te dan un caso con **incertidumbre** (ej. "pintar la pared podría tardar entre 1 y 4 días, probablemente 2"), es PERT.
### Costos y Tiempos normales/intensivos, y Aceleración de Proyectos
Cada actividad se puede hacer a ritmo normal (más barato, más leto) o acelerada/intensiva (más cara, más rápida, por ejemplo pagando horas extra, más trabajadores, mejor equipo)
Acelerar un proyecto significa reducir el tiempo total, gastando más dinero en acelerar actividades específicas. Pero, siguiendo la misma lógica que ya vimos en restricciones (producción y operaciones), solo tiene sentido acelerar actividades que están en la ruta crítica. Acelerar una actividad que no es la que está "limitando" la fecha de entrega.
_Ejemplo simple aplicado:_ Si "instalar jardín" tiene holgura (no es crítica), pagarle horas extra al jardinero para que termine antes **no adelanta la entrega de la casa** — la casa se sigue entregando cuando termine la ruta crítica (cimentación-paredes-techo-acabados). En cambio, si pagas horas extra para acelerar "construir paredes" (que sí es parte de la ruta crítica), ahí sí reduces el tiempo total del proyecto — a cambio de un costo adicional.

_Caso complejo típico de examen (conceptual):_ Te dan un proyecto con varias actividades, su duración y cuáles dependen de cuáles, y te piden identificar la ruta crítica (la secuencia más larga de actividades dependientes) y explicar qué pasaría con la fecha de entrega si una actividad específica se atrasa — la respuesta depende de si esa actividad está en la ruta crítica (si se atrasa, todo el proyecto se atrasa) o tiene holgura (no afecta la fecha final, mientras el atraso no supere su holgura disponible).

**Unidad 1 — Teoría de Colas**

1. ¿Cuál es la diferencia entre un modelo M/M/1 y un modelo M/M/S?
2. Un banco agrega más ventanillas y el tiempo de espera baja, pero sus ganancias también bajan. ¿Por qué puede pasar esto?
3. ¿Cuáles son los dos costos que la teoría de colas busca balancear?

**Unidad 2 — Programación Lineal**

4. ¿Qué representa la "función objetivo" en un modelo de Programación Lineal?
5. En el método gráfico, ¿en qué parte de la región factible se encuentra siempre la mejor solución?

**Unidades 3 y 4 — Método Tabular y Software**

6. ¿Cuándo se usa el método Simplex (tabular) en vez del método gráfico?
7. Menciona dos programas de software mencionados que se usan para resolver Programación Lineal.

**Unidad 5 — Redes y CPM-PERT**

8. Una empresa de reparto quiere saber la ruta más rápida entre dos puntos considerando varias calles posibles. ¿Qué modelo de redes debería usar?
9. Una empresa quiere conectar 5 sucursales con cable de red, gastando el menor cable posible. ¿Qué modelo de redes debería usar?
10. ¿Qué es la "ruta crítica" en un proyecto?
11. ¿Qué significa que una actividad tenga "holgura cero"?
12. ¿Cuál es la diferencia entre usar CPM y usar PERT?
13. Si una actividad tiene holgura (no es crítica) y decides acelerarla pagando horas extra, ¿esto reduce el tiempo total del proyecto? ¿Por qué?