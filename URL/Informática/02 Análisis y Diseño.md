# Ciclo de vida del desarrollo de software

Son las etapas por las que pasa un software desde que surge la necesidad
hasta que se mantiene después de entregarlo.

Una forma sencilla de recordarlo:

1.  **Requerimientos:** ¿qué necesita el usuario?
2.  **Análisis:** ¿qué problema debemos resolver?
3.  **Diseño:** ¿cómo construiremos la solución?
4.  **Implementación:** programar la solución.
5.  **Pruebas:** comprobar que funciona.
6.  **Despliegue:** ponerlo a disposición del usuario.
7.  **Mantenimiento:** corregirlo y mejorarlo con el tiempo.
# Actividades Sombrilla

Son actividades que **acompañan varias o todas las etapas del desarrollo
de software**, en lugar de realizarse una sola vez.

**Analogía:** si desarrollar software fuera un viaje en carro, las fases
del proyecto son los lugares por los que pasas; las actividades
sombrilla son cosas que haces durante todo el viaje, como revisar el
combustible, controlar el tiempo, cuidar el carro y verificar que sigues
la ruta correcta.

Las principales son:

-   **Seguimiento y control:** revisar si el proyecto avanza según lo
    planeado.
-   **Administración de riesgos:** identificar problemas que podrían
    ocurrir y prepararse.
-   **Aseguramiento de calidad:** procurar que el proceso y el producto
    cumplan los niveles de calidad esperados.
-   **Revisiones técnicas:** revisar requerimientos, diseños, código y
    otros productos para encontrar errores.
-   **Medición:** usar métricas para conocer el avance, esfuerzo o
    calidad.
-   **Administración de configuración:** controlar versiones y cambios
    del software.
-   **Administración de reutilización:** identificar elementos que
    pueden utilizarse nuevamente.
-   **Preparación de productos de trabajo:** organizar documentos,
    modelos, manuales, reportes y demás artefactos del proyecto.
# Estilos Arquitectónicos de Software
Es un patrón general que define cómo se organizan los componentes de un sistema y cómo se comunican entre sí. Un estilo arquitectónico es un modelo o una guía que indica cómo debe estructurarse un sistema para que sea ordenado, fácil de mantener y de ampliar.
## Arquitectura en Capas
El sistema se divide en capas horizontales, cada una con una responsabilidad, y cada capa solo se comunica con la superior o inferior.
Ejemplo: Hotel:
1. Capa presentación: App de reservas que ve el huésped
2. Capa de lógica del negocio: reglas: "no se puede reservar una habitación ocupada"
3. Capa de Datos: (acceso a la BD de reservas.)
+-------------------------+
| Presentación                 |   Lo que ve el usuario
+-------------------------+
| Aplicación                     |   Reglas, lógica del negocio.
+-------------------------+
| Acceso a datos              |   Es quien hablo con la bd, por ejemplo querys, ORM
+-------------------------+
| Base de datos                |   Donde vive la información
+-------------------------+

## Cliente - Servidor
Un cliente solicita servicios, un servidor los provee. Puede evolucionar:
- 2 capas: desktop(cliente), database (server): el cliente tiene toda la lógica de negocio y solo usa el servidor para guardar datos. Ejemplo: una app de escritorio vieja tipo Visual Basic que se conecta directo a un SQL Server.
- 3 capas: presentación (cliente/interfaz), backend/servidor y base de datos: ya se separa la lógica de negocio del cliente y vive en el servidor web. Ejemplo: cualquier página web moderna. Hidrocolon
**Ejemplo (restaurante):** la app del mesero (cliente) envía la orden a un servidor central que la guarda y la muestra en la pantalla de cocina.
## MVC - Modelo Vista Controlador
- **Modelo** datos y la lógica.
- **Vista** la interfaz
- **Controlador** parte del backend que recibe una petición y decide que hacer con ella.
## Microservicios
El sistema se descompone en servicios más pequeños e independientes, cada uno con su propia base de datos, que se comunica por red (APIs).
- **Ejemplo (hotel):** un microservicio de `Reservas`, otro de `Facturación`, otro de `Notificaciones` — cada uno se puede actualizar o caer sin tumbar todo el sistema del hotel.
- **Ventaja:** escalabilidad independiente, tecnologías distintas por servicio.
- **Desventaja:** complejidad de comunicación entre servicios, más difícil de depurar.
## SOA (arquitectura basada en servicios)
como microservicios pero con servicios más grandes que comparten infraestructura común (un bus de mensajes central, el ESB). Ejemplo: un solo servicio "Gestión de Huéspedes" que hace reservas, facturación y perfil todo junto, en vez de tenerlos separados. En lugar de que cada servicio haga todo por su cuenta, creamos servicios que realizan tareas específicas y que diferentes módulos la puedan reutilizar.
## Microkernel
Un núcleo chiquito con lo esencial, y todo lo demás se agrega como plugins que se concetan a ese núcleo. Por ejemplo VS Code, el editor base es el núcleo, y despues python, y temas visuales son los plugins que le instalamos. Nosotros creamos un programa super general y básico, y le vamos agregando nuevas funcioanlidades mediante plugins.
# Modularidad - Cohesión y Acoplamiento
## Cohesión
Qué tan definidas están las responsabilidades dentro de un mismo módulo. Se busca siempre alta cohesión: que haga una sola cosa bien definida.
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
FAN IN
![[Pasted image 20260819184622.png]]

![[Pasted image 20260819184649.png]]
# Patrones vs Antipatrones
## Patrón de diseño
Es una solución probada y reutilizable a un problema común de arquitectura.
## Antipatrón
Es  una "solución" que parece razonable a primera vista, pero que en la práctica genera más problemas de los que resuelve. Es literalmente lo opuesto a un patrón. 
## Patrones de topología

### Creacionales 
Cómo creo el objeto de forma inteligente? resuelven problemas relacionados con la creación de objetos, evitando que el código sea repetitivo y rigido.
- **Singlenton** garantiza que nuestra clase tenga una sola instancia en toda la aplicación. Por ejemplo una base de datos no requiere 50 conexiones abiertas al mismo tiempo.
- **Factory Method** es un patrón donde delegamos la creación de objetos a un método, en lugar de crearlos directamente con `new` en el código que los va a utilizar.

class Perro:
    def hablar(self):
        print("Guau")
class Gato:
    def hablar(self):
        print("Miau")
# Factory Method
def crear_animal(tipo):
    if tipo == "perro":
        return Perro()
    elif tipo == "gato":
        return Gato()
# Usamos el Factory
animal = crear_animal("perro")
animal.hablar()

- **Builder** Construye un objeto complejo paso a paso, en vez de un costructor con muchos parámetros. El **Builder** es un patrón que sirve para **crear objetos complejos paso a paso**, en lugar de tener que poner todos sus datos de una sola vez en el constructor. Por ejemplo, imagina que quieres crear una computadora: algunas tendrán procesador, memoria RAM, tarjeta gráfica, almacenamiento, etc., pero no todas necesitan los mismos componentes. En lugar de hacer algo como `Computadora(procesador, ram, grafica, almacenamiento, ...)`, utilizas un `Builder` y vas indicando lo que quieres: `builder.procesador("Intel").ram(16).almacenamiento(1TB).crear()`. Así puedes construir diferentes tipos de computadoras de manera ordenada y flexible, agregando solo las características que necesitas.
### Estructurales
¿Cómo conecto piezas que no encajan bien entre sí? resuelven cómo organizar y relacionar clases y objetos entre sí, para que trabajen juntos sin volverse un caos.
- **Adapter** es un patrón de diseño que sirve para hacer que dos clases que no son compatibles puedan trabajar juntas, sin tener que modificar su codigo original. Por ejemplo, imagina que tu sistema de pagos espera que todos los procesadores tengan un método llamado `pagar()`, pero quieres integrar PayPal y su librería utiliza un método llamado `realizarPago()`. Como tu sistema no sabe utilizar `realizarPago()`, creas un `AdaptadorPayPal` que recibe la llamada `pagar()` de tu sistema y por dentro llama a `realizarPago()` de PayPal. Así, el Adapter funciona como un **traductor** entre ambos: tu sistema sigue trabajando como siempre y PayPal tampoco necesita ser modificado.
- **Decorator** es un patrón de diseño que sirve para agregar nuevas funcionalidades a un objeto sin modifcar su clase original. Imagina que tienes una clase `Vehiculo`. Cuando creas un objeto, inicialmente solo tiene las funciones básicas. Pero dependiendo de lo que necesites, puedes "decorarlo" agregándole extras como aire acondicionado, GPS o sistema de sonido premium. Así no tienes que crear clases como `VehiculoConGPS`, `VehiculoConGPSYAire`, `VehiculoConGPSYAireYSonido`, etc. Simplemente creas el vehículo y le vas agregando características adicionales mediante decoradores.
- **Facade** digamos que tenemos que hacer muchisimos pasos para realizar una tarea, entonces el patrón facade nos dice que va a crear una clase que haga todos los pasos por nosotors. Por ejemplo, para realizar una compra quizá tienes que usar `Inventario`, `Pago`, `Factura` y `Envio`. En lugar de llamar a cada clase por separado, creas una clase `CompraFacade` con un método `realizarCompra()`, y esta se encarga internamente de llamar a todas las demás.
### De comportamiento
Cómo hago que los objetos se comuniquen bien? este resuelve como se comunican y reparten responsabilidades los objetos entre sí.
- **Observer** un objeto notifica automáticamente a todos los que están "suscritos" o "enlazados" al objeto cuando cambia algo. Por ejemplo cuando nos suscribimos a un canal de youtube de alguien, y cuando sube video, todos sus suscriptores reciben la notificación de que subió video, sin que el creador tenga que notificarle uno a uno.
- **Strategy** permite cambiar el algoritmo/comportamiento de un objeto en tiempo de ejecución. Ejemplo: una app de mapas que puede calcular ruta "más rápida", "más corta" o "evitando peajes" — cambias la estrategia sin cambiar el resto del código.
- **Command** convierte una acción en un objeto que podemos guardar, pasar y ejecutar después. Por ejemplo ctrl + z, cada acción quedó guardada como un comando que se puede revertir.
### Antipatrones de diseño 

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
## Modelo tradicional 
### Cascada
Fases secuenciales, cada una se cierra antes de pasar a la siguiente. 
- Requerimientos
- Diseño
- Implementación
- Pruebas
- Despliegue
- Mantenimiento.
La desventaja es que el cliente no ve nada funcionando hasta el final; un error de requerimientos detectado tarde es carísimo de corregir.
### Modelo en V
Parecido al de cascada, pero cada etapa de desarrollo tiene asociada una etapa de prueba. Por ejemplo los requisitos luego se comprueban con pruebas de aceptación, 
## Modelos Evolutivos
desarrolla el software poco a poco mediante versiones que se van mejorando conforme se entienden mejor las necesidades. **Analogía:** como plantar un árbol: comienza pequeño y va creciendo y tomando forma con el tiempo.
### Prototipos
Se construye una versión rápida y desechable o evolutiva del sistema para que el cliente la pruebe y valide requerimientos antes de construir la versión real. Ejemplo: mockup navegable de la app de reservas del hotel, sin lógica real, solo para validar el flujo con usuarios.
### Espiral
Combina cascada con iteración, agregando un fuerte análisis de riesgos en cada vuelta de la espiral antes de seguir avanzando. Se usa en proyectos grandes y de alto riesgo. Ejemplo: un sistema central que integra la reservación, pagos y check-in de una cadena hotelera completa — cada ciclo evalúa riesgos (seguridad de pagos, integración) antes de seguir.
### Basado en Componentes
Se ensambla el sistema reutilizando componentes de software ya existentes y probados, en vez de construir todo desde 0.
## Modelos ágiles
desarrolla el software en ciclos cortos, con comunicación constante y capacidad de adaptarse rápidamente a cambios. **Analogía:** como conducir hacia un destino: sabes a dónde quieres llegar, pero puedes cambiar de ruta si aparece tráfico o encuentras un camino mejor.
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
es un diagrama UML que muestra **cómo diferentes elementos de un sistema se comunican entre sí y en qué orden ocurren las acciones**.
![[Pasted image 20260820184827.png]]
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

# Requerimientos

Un requerimiento es una necesidad o condición que el sistema debe
cumplir.

## Requerimientos funcionales

Indican **qué debe hacer el sistema**.

Ejemplos: - El sistema debe permitir registrar una reserva. - El sistema
debe permitir cancelar una reserva. - El sistema debe generar una
factura.

**Truco:** funcional = **FUNCIÓN**.

## Requerimientos no funcionales

Indican **cómo debe comportarse el sistema o qué calidad debe tener**.

Ejemplos: - La búsqueda debe responder en menos de 2 segundos. - El
sistema debe estar disponible el 99.9% del tiempo. - Las contraseñas
deben almacenarse de forma segura.

**Truco:** no funcional = no agrega una función nueva; establece una
**condición de calidad o restricción**.