# Estilos Arquitectónicos de Software
Es un patrón general que define cómo se organizan los componentes de un sistema y cómo se comunican entre sí. Un estilo arquitectónico es un modelo o una guía que indica cómo debe estructurarse un sistema para que sea ordenado, fácil de mantener y de ampliar.
## Arquitectura en Capas
El sistema se divide en capas horizontales, cada una con una responsabilidad, y cada capa solo se comunica con la superior o inferior.
Ejemplo: Hotel:
1. Capa presentación: App de reservas que ve el huésped
2. Capa de lógica del negocio: reglas: "no se puede reservar una habitación ocupada"
3. Capa de Datos: (acceso a la BD de reservas.)
+-------------------------+
| Presentación                 |
+-------------------------+
| Lógica de negocio        |
+-------------------------+
| Acceso a datos              |
+-------------------------+
| Base de datos                |
+-------------------------+

## Cliente - Servidor
Un cliente solicita servicios, un servidor los provee. Puede evolucionar:
- 2 capas: desktop(cliente), database (server)
- 3 capas: buscador, servidor web, servidor bd
**Ejemplo (restaurante):** la app del mesero (cliente) envía la orden a un servidor central que la guarda y la muestra en la pantalla de cocina.
## Microservicios
El sistema se descompone en servicios más pequeños e independientes, cada uno con su propia base de datos, que se comunica por red (APIs).
- **Ejemplo (hotel):** un microservicio de `Reservas`, otro de `Facturación`, otro de `Notificaciones` — cada uno se puede actualizar o caer sin tumbar todo el sistema del hotel.
- **Ventaja:** escalabilidad independiente, tecnologías distintas por servicio.
- **Desventaja:** complejidad de comunicación entre servicios, más difícil de depurar.
# Modularidad - Cohesión y Acoplamiento
## Cohesión
Qué tan relacionadas están las responsabilidades dentro de un mismo módulo. Se busca siempre alta cohesión: que haga una sola cosa bien definida.
- **Ejemplo de alta cohesión (hotel):** un módulo `GestionReservas` que solo maneja crear, modificar y cancelar reservas. Todo lo que contiene está relacionado con ese único propósito.
- **Ejemplo de baja cohesión (mal diseño):** un módulo `Utilidades` que hace de todo — calcula el precio de una habitación, envía correos de confirmación, genera reportes de ventas, y valida el login del empleado. No hay relación clara entre esas funciones, están ahí "por conveniencia".
## Acoplamiento
Qué tan dependiente es un módulo de otro módulo. Se busca bajo acoplamiento: que los módulos sean lo más independientes posibles entre sí.
- **Ejemplo de bajo acoplamiento (restaurante):** el módulo `Facturación` se comunica con el módulo `Órdenes` únicamente a través de una interfaz clara (le pide "dame el total de la orden X"), sin conocer los detalles internos de cómo `Órdenes` guarda o calcula sus datos.
- **Ejemplo de alto acoplamiento (mal diseño):** el módulo `Facturación` accede directamente a las variables internas y a la base de datos específica del módulo `Órdenes`, conociendo su estructura interna. Si `Órdenes` cambia su estructura, `Facturación` se rompe también.
#### La regla de oro (la que siempre preguntan)

> **El objetivo del buen diseño modular es: alta cohesión + bajo acoplamiento.**

#### Métricas relacionadas (mención breve, por si preguntan el nombre)

- **Fan-in / Fan-out:** cuántos módulos llaman a este módulo (fan-in) y a cuántos módulos llama este módulo (fan-out). Un módulo con fan-out muy alto suele indicar baja cohesión (está haciendo demasiadas cosas).
# Patrones vs Antipatrones
## Patrón de diseño
Es una solución probada y reutilizable a un problema común de arquitectura.
## Antipatrón
Es  una "solución" que parece razonable a primera vista, pero que en la práctica genera más problemas de los que resuelve. Es literalmente lo opuesto a un patrón. 
## Patrones de topología

| Patrón                    | Descripción                                                                    | Ejemplo                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Unitary                   | Toda la aplicación corre en un solo proceso cliente/servidor                   | Una app de escritorio para manejar el inventario de un restaurante pequeño, sin conexión a red.                 |
| Cliente-servidor          | Cliente pide, servidor responde                                                | App móvil del hotel conectándose a un servidor central.                                                         |
| Desktop + database server | Una app de escritorio se conecta directo a un servidor de base de datos        | El sistema de facturación del hotel corre en las computadoras de recepción, conectado a un servidor BD central. |
| Browser +  webserver      | El cliente es un navegador, se conecta a un servidor web                       | El sistema de reservas online del hotel, accesible desde cualquier navegador                                    |
| Three-tier                | Presentación, lógica de negocio y datos en tres niveles separados físicamente. | Capas físicas distribuidas.                                                                                     |
#### Antipatrones de diseño (los más preguntados)

- **God Object (objeto Dios):** una sola clase/módulo que hace absolutamente todo el trabajo del sistema. _Ejemplo: una clase `Hotel` que maneja reservas, facturación, inventario, y notificaciones — todo junto._ Es la versión extrema de la baja cohesión que ya vimos.
- **Spaghetti code:** código sin estructura clara, con dependencias cruzadas por todos lados, difícil de seguir. _Ejemplo: el caso del restaurante que vimos antes, donde Facturación tocaba directamente las tablas de Órdenes._
- **Golden Hammer (martillo de oro):** usar la misma solución/tecnología para todos los problemas, sin importar si es la adecuada. _Ejemplo: usar microservicios para absolutamente todos los proyectos del hotel, hasta para el pequeño sistema de control de llaves de 3 habitaciones._
- **Vendor lock-in:** diseñar el sistema tan dependiente de un proveedor específico (nube, base de datos) que migrar a otro proveedor resulta carísimo o casi imposible.
- **Big Ball of Mud (bola de lodo):** sistema sin arquitectura reconocible, crecido de forma orgánica y desordenada con el tiempo, sin ningún patrón aplicado.
# Modelos de desarrollo de software
## Metodología tradicional vs Ágil

|                    | Trandicional                                                                                                                               | Ágil                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Enfoque            | Secuencial, por fases: primero se definen TODOS los requerimientos, luego se diseña todo, luego se programa todo, luego se prueba todo.    | Interativo e incremental: se construye en sprints, entregando partes funcionales del sistema una y otra vez.        |
| Cambios            | Muy costoso - si el cliente cambia de opinión a la mitad del proyecto, hay que retroceder fases ya cerradas.                               | Se esperan los cambios y se adaptan, cada sprint puede ajustar el rumbo según retroalimentación.                    |
| Entrega al cliente | Una sola entrega, se documenta cada fase a detalle antes de avanzar.                                                                       | Mínima indispensable - se prioriza software funcionando sobre documentación exhaustiva.                             |
| Documentación      | Extensa y formal, se documenta cada fase a detalle antes de avanzar                                                                        | Mínima indispensable - se prioriza software funcionando sobre documentación exhaustiva.                             |
| Cuando conviene    | Requerimientos claros y estables dese el inicio, proyectos regulados, por ejemplo sistemas bancarios y gubernamentales con normativa fija. | Requerimientos que pueden evolucionar, proyectos donde el cliente no tiene 100% claro lo que quiere desde el día 1. |
**Ejemplo (hotel):** Si construyes el sistema de **facturación fiscal** de un hotel (con reglas tributarias fijas por ley), conviene **cascada** — los requerimientos legales no van a cambiar a medio proyecto, tiene sentido definir todo antes de programar.

Si construyes la **app de reservas para huéspedes**, conviene **ágil** — quieres lanzar una versión básica rápido, ver cómo la usan los huéspedes reales, y ajustar funciones (agregar chat, cambiar el flujo de pago) según lo que pida el mercado.

**La pregunta clásica de examen:** _"dame un caso y dime qué metodología usarías"_ — la clave para responder bien es preguntarte: **¿los requerimientos están 100% claros y no van a cambiar?** → cascada. **¿Hay incertidumbre o el cliente quiere iterar?** → ágil.
## Modelo tradicional - Cascada
Fases secuenciales, cada una se cierra antes de pasar a la siguiente. 
- Requerimientos
- Diseño
- Implementación
- Pruebas
- Despliegue
- Mantenimiento.
La desventaja es que el cliente no ve nada funcionando hasta el final; un error de requerimientos detectado tarde es carísimo de corregir.
## Modelos Evolutivos
### Prototipos
Se construye una versión rápida y desechable o evolutiva del sistema para que el cliente la pruebe y valide requerimientos antes de construir la versión real. Ejemplo: mockup navegable de la app de reservas del hotel, sin lógica real, solo para validar el flujo con usuarios.
### Espiral
Combina cascada con iteración, agregando un fuerte análisis de riesgos en cada vuelta de la espiral antes de seguir avanzando. Se usa en proyectos grandes y de alto riesgo. Ejemplo: un sistema central que integra la reservación, pagos y check-in de una cadena hotelera completa — cada ciclo evalúa riesgos (seguridad de pagos, integración) antes de seguir.
### Basado en Componentes
Se ensambla el sistema reutilizando componentes de software ya existentes y probados, en vez de construir todo desde 0.
## Modelos ágiles
### Scrum
Organiza el trabajo en sprints de 2 a 4 semanas, con roles definidos:
- Product Owner: quien es la persona intermediaria entre el cliente y el equipo de trabajo,.
- Scrum Master: Quien lidera al equipo de desarrollo.
- Equipo de desarrollo: los que hacen codigo y dependen del scrum master.
Y tienen "eventos":
- Daily
- Sprint
# Diagramas UML
## Casos de Uso
Describe una interacción entre un actor que es usuario o sistema externo y el sistma, para lograr un objetivo en específico.
### Elementos clave
- Actor: Quien interactúa con el sistema, puede ser una persona o incluso otro sistema.
- Flujo básico: La secuencia "ideal", cuando todo sale bien.
- Flujo alterno: validaciones o excepciones del flujo básico, por ejemplo errores, validaciones fallidas.
- Escenario: Una ejecución específica de un caso de uso (una combinación concreta de flujo básico + alguno de los alternos)
### Relaciones entre casos de uso

|               | include                                                                                                             | extend                                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Qué significa | El caso de uso A siempre necesita ejecutar al caso de uso b como parte de su flujo                                  | El caso b opcionalmente puede extender/completar a A bajo ciertas condiciones.                                                          |
| Obligatorio   | Obligatorio, siempre ocurre.                                                                                        | Condicional, solo ocurre a veces                                                                                                        |
| Ejemplo       | Hacer reserva include validar disponibilidad, no puedes hacer una reserva sin validar disponibilidad, siempre pasa. | Hacer reserva puede ser extendida por aplicar descuento promocional, solo ocurre si el huésped tiene un código promocional, no siempre. |
**Truco para recordarlo:** _include_ = "esto es parte obligatoria del proceso" (como un ingrediente que siempre lleva la receta). _extend_ = "esto es un extra que se agrega solo a veces" (como un topping opcional).
![[Pasted image 20260702173107.png]]
## Diagrama de Clases
Es tipo estructural, muestra las clases del sistema y sus atributos, métodos y relaciones. Ejemplo
![[Pasted image 20260702173738.png]]
## Diagrama de objetos
 Es la "foto" de instancias reales y concretas de esas mismas clases, con valores específicos.
 ![[Pasted image 20260702174151.png]]
## Máquina de estados
Muestra los estados posibles de un objeto (en este caso, una reserva) y qué evento dispara cada transición.
![[Pasted image 20260702174636.png]]
## Diagrama de secuencia
Muestra el orden temporal exacto de mensajes entre objetos (eje vertical = tiempo, va de arriba hacia abajo):
![[Pasted image 20260702173848.png]]
# Atributos de calidad del software
Son las caracterísiticas que definen qué tan bueno es un sistema, más allá de si "funciona o no". Se dividen en dos grandes grupos:
## Atributos externos (visibles para el usuario)

| Atributos      | qué mide                                     | Ejemplo                                                               |
| -------------- | -------------------------------------------- | --------------------------------------------------------------------- |
| Usabilidad     | Que tan fácil es de usar                     | La app de reservas es intuitiva, sin pasos confusos.                  |
| Confiabilidad  | Qué tan seguido falla                        | El sistema de check-in no se cae durante temporada allta.             |
| Rendimiento    | Que tan rápido responde                      | La búsqueda de habitaciones disponibles carga en menos de 2 segundos. |
| Disponibilidad | Qué tanto tiempo está funcionando            | El sistema de reservas online está activo 99.9% del tiempo            |
| Seguridad      | Qué tan protegido está de accesos indebidos. | Los datos de tarjetas de crédito están encriptados.                   |
## Atributos internos (relevantes para el equipo de desarrollo)

| Atributo       | Qué mide                                          | Ejemplo                                                                                                 |
| -------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Mantenibilidad | Qué tan fácil es modificar el código              | Gracias a una buena modularidad (cohesión/acoplamiento), agregar un nuevo tipo de habitación es rápido. |
| Portabilidad   | Qué tan fácil es mover el sistema a otro entorno. | El sistema puede migrarse de un servidor windows a linux sin reescribir todo.                           |
| Reusabilidad   | Qué tan reutilizables son los componentes         | El módulo de facturación se reutiliza igual en el sistema del restaurante del hotel                     |
| Escalabilidad  | Qué tan bien crece ante más carga                 | El sistema soporta 10x más reservas en Semana Santa sin caerse.                                         |
# Diseño de interfaz de usuario
Se organiza en 3 procesos principales:
- Diseño de navegación: cómo se mueve el usuario entre pantallas/funciones del sistema. 
- Diseño de entradas: cómo el usuario introduce datos al sistema. Formularios, validaciones, campos obligatorios.
- Diseño de salidas: como el sistema le presenta información al usuario. Reportes, confirmaciones, pantallas de resultados. 
Principios generales de diseño de interfaz:
- Consistencia: Los mismos elementos se comportan igual en toda la app (un botón "confirmar" siempre confirma xd)
- Retroalimentación: El sistema siempre le confirma al usuario que su acción se registro.
- Prevención de errores: El diseño evita que el usuario cometa errores antes de que ocurran.
- Minimizar la carga de memoria al usuario: No obligar al usuario a recordar información de una pantalla a otra.
## Validación y Verificación
- **Validación** Estamos construyendo el producto correcto? esto es lo que el usuario realmente necesita?
- **Verificación** Estamos construyendo el producto correctamente? el sistema cumple con las especificaciones tal como se definieron?
_Frase clásica para recordarlo:_ **Validación = "¿es el producto correcto?"** vs. **Verificación = "¿el producto está bien construido?"**