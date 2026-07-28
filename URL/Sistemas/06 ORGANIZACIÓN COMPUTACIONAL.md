Estudia cómo están construidos físicamente los componentes electrónicos que forman un computador. Es la base física de todo lo que hemos visto.
# Circuitos
Un circuito es un camino cerrado donde fluye una corriente eléctrica.
## Tipos
### Circuito en Serie
Todos los componentes están conectados uno tras otro en una sola línea.
**Características**
- La corrientes es la misma para todos los interruptores
- El voltaje se divide entre los componentes
- Si uno falla, todo el circuito falla.
### Circuito en Paralelo
Todos los componentes están conectados entre los mismos dos puntos.
**Características**
- El voltaje es el mismo en todos los componentes
- La corriente se divide entre los componentes
- SI uno falla, los demás siguen funcionando.
### Circuito Mixto
Combinación de serie y paralelo.
# Capacitores
Un capacitor es un componente que almacena energía eléctrica temporalmente en un campo eléctrico.
Un capacitor es como un pequeño tanque de agua. Se llena cuando hay corriente y libera cuando se necesita.
- Almacena energía temporalmente
- En RAM cada bit es un capacitor que se carga o descarga.
# Transistores
Es el componente más importante de la electrónica moderna. Es un interruptor electríco controlado por corriente y voltaje
- Amplifica señales eléctricas 
- Actúa como interruptor, tiene abierto y cerrado.
Es importante porque un procesador moderno tiene miles de millones de transistores en un chip del tamaño de una uña. Cada transistor representa un bit: encendido = 1, apagado = 0.
## Tipos Principales

| TIpo                              | Cómo funciona?                                        |
| --------------------------------- | ----------------------------------------------------- |
| BJT (Bipolar Junction Transistor) | Controlado por corriente                              |
| MOSFET                            | Controlado por voltaje. El más usado en procesadores. |
# Compuertas Lógicas
Las compuertas lógicas son circuitos electrónicos que implementan operaciones del álgebra de Boole. Son los bloques básicos de toda la electrónica digital.

| Compuerta | Símbolo | Operación | Descripción                             |
| --------- | ------- | --------- | --------------------------------------- |
| AND       | A·B     | A AND B   | Salida 1 solo si AMBAS entradas son 1   |
| OR        | A+B     | A OR B    | Salida 2 si AL MENOS UNA entrada es 1   |
| NOT       | Ā       | NOT A     | Invierte la entrada                     |
| NAND      | !(A·B)  | NOT AND   | Contrario de AND                        |
| NOR       | !(A+B)  | NOT OR    | Contrario de OR                         |
| XOR       | A⊕B     | A XOR B   | Salida 1 si las entradas son DIFERENTES |
# Comparadores
Un comparador compara dos valores y produce una salida según el resultado.
- <
- >
- =
Se usa para compara valores en el procesador como if(A>B)
# Multiplexores y Demultiplexores
## Multiplexor (MUX)
Muchas entradas -> Una salida
Selecciona una de varias entradas y envía a una sola salida según una señal de selección. Es como un control remoto que selecciona qué canal ver en el televisor.
![[Pasted image 20260629190601.png]]
## Demultiplexor (DEMUX)
Una entrada -> Muchas salidas
Toma una entrada y la dirige a una de varias salidas según una señal de selección. Es el proceso inverso del MUX. Es como un clasificador de correo que toma cartas y las manda al buzón correcto.
# Dispositivos de Control de Potencia
## Relay
Es un interruptor electromecánico. Una pequeña corriente controla un circuito de mayor potencia.  Puede controlar motores, luces industriales, electrodomésticos desde un microcontrolador como arduino.
## SCR Silicon Controlled Rectifier
Semiconductor que actúa como interruptor unidireccional. Una vez activaado, sigue conduciendo hasta que la corriente cae a cero. El uso es el control de motores DC, cargadores de batería.
## DIAC
Dispositio semiconductor bidireccional que conduce en ambas direcciones cuando el voltaje supera un umbral. Se usa para disparar TRIACs.
## TRIAC
Similar al SCR pero bidireccional. Controla corriente alterna en ambas direcicones. 