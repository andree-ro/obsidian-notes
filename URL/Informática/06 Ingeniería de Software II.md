# Factores de calidad de Software - Modelo de McCall
Lo descomponemos en 11 factores 
## Operación del producto
### Qué tan bien funciona hoy, en el día a día?
Esto nos da a entender de como está la experiencia de usar el software, tal como está:
-  Corrección: hace lo que se supone que debe hacer? por ejemplo el sistema calcula bien el precio de la reserva según las noches?
- Confiabilidad: Falla seguido o es estable? Por ejemplo el sistema de check-in no se cae en temporada alta?
- Eficiencia: usa bien los recursos? por ejemplo la búsqueda de habitaciones no consume recursos innecesarios del servidor?
- Integridad: Protege los datos de accesos no autorizados? solo el gerente puede modificar precios?
- Usabilidad: es fácil de aprender a usar? el huésped no necesita instrucciones para reservar?
## Revisión del Producto 
### Qué tan fácil es cambiarlo o corregirlo?
Esto ya no es sobre usarlo, es sobre modificarlo cuando algo necesita ajustarse:
- Mantenibilidad: Qué tan fácil es corregir un error o hacer un ajuste? por ejemplo cambiar la política de cancelación es rápido porque el código está bien organizado. Esto va de la mano con cohesión y acoplamiento.
- Flexibilidad: qué tan fácil es modificarlo para agregar nuevas funciones? por ejemplo agregar un nuevo tipo de habitación no rompe el resto del sistema.
- Capacidad de prueba: Qué tan fácil es probar que un cambio no rompió nada? por ejemplo: existen pruebas unitarias que puedes correr rápido después de cualquier cambio
## Transición del Producto
### Qué tan fácil es moverlo a otro contexto?
Esto es sobre portarlo a un entorno distinto del actual:
- Portabilidad: Se puede mover a otro sistema operativo/servidor sin reescribir todo? por ejemplo migrar de windows a linux.
- Reusabilidad: Se pueden reutilizar partes del sistema en otro proyecto? por ejemplo el módulo de facturación del hotel sirve también para el restaurante del mismo hotel.
- Interoperabilidad: Se puede conectar/comunicar con otros sistemas distintos? El sistema de reservas se puede conectar con un sistema externo de reservas?

La forma más fácil de recordar es lo siguiente: **Estoy hablando de que si funciona, cambiarlo o moverlo?** 
# Factores de Calidad - Boehm
A diferencia de McCall, Boehm no solo se pregunta "qué tan bien funciona?" sino que también se pregunta "Qué tan útil es este software en términos generales para quien lo usa?" a esto se le llama **Utilidad general** esta se apoya de 3 pilares:
1. **Portabilidad** Se puede usar en distintos entornos? como McCall que dice que si se puede mover a distintos contextos
2. **Confiabilidad** Al igual que McCall se pregunta si: es estable, no falla constantemente?
3. **Eficiencia** Usa bien los recursos disponibles?
Pero Boehm también agrega estas tres cuestiones más:
### Comprensibilidad
Qué tan fácil es entender el código o el sistema para alguien que lo ve por primera vez?
### Capacidad de prueba
Es fácil verificar que un cambio no rompió nada? al igual que McCall
### Modificabilidad
Qué tan fácil es hacer cambios sin romper otras partes? Muy similar a lo de mantenibilidad y flexibilidad de McCall


- **McCall y Boehm** → miden factores de calidad **del software en sí** (mantenibilidad, portabilidad, eficiencia, etc.)
- **ISO** → certificación **externa** reconocida internacionalmente. ISO 9001 (sistemas de gestión de calidad) **ISO/IEC** (relaciona seguridad, fiabilidad, usabilidad, mantenibilidad)
- **Six Sigma** → metodología que va a mejorar procesos y reducir defectos y variabilidad, apoyandonos muchísimo por datos y estadística.
- **CMMI** → madurez de procesos **internos** de la empresa.
		1. Inicial: procesos improvisados
		2. Gestionado: Los procesos empiezan a administrarse
		3. Definido: ya existen procesos establecidos.
		4. Gestionado Cuantitativamente: se utilizan métricas y datos para controlar los procesos.
		5. Optimización: existe mejora continua de los procesos
# DevOps
Tradicionalmente en una empresa de software había dos equipos separados y con objetivos que chocaban entre sí:
- **Desarrollo Dev** Su trabajo es agregar funciones nuevas rápido. Su métrica de éxito es: Cuánto código nuevo entregamos?
- **Operaciones Ops** Su trabajo es mantener el sistema estable y funcionando sin caídas. Su métrica es: Cuánto tiempo estuvo todo arriba sin problemas?
El conflicto es que los devs quieren alcanzar cambios constantemente. Ops quiere lanzar cambios lo menos posible porque cada cambio nuevo es un riesgo para que se caiga la app. Son objetivos opuestos, y en la práctica esto genera fricción real...los devs aventaban código que los ops desplegaban meses despues y esto creaba un cuello de botella.

DevOps viene a solucionar eso, DevOps no es una herramienta ni un puesto de trabajo, es una cultura y un conjunto de prácticas que unen desarrollo y Operaciones en un solo flujo continuo, donde el mismo equipo o equipos integrados son los responsables de programar, probar, desplegar y mantener lo que construyó. Ahora hay responsabilidad compartida de principio a fin.
## Prácticas Concretas de DevOps
### 1. Integración Continua (CI)
Cada vez que un desarrollador termina un cambio pequeño, lo integra al código principal de inmediato (no acumula cambios grandes durante semanas), y automáticamente se ejecutan pruebas para verificar que nada se rompió. 
### 2. Entrega / Despliegue Continuo (CD)
Una vez que el código pasó todas las pruebas automáticas, se despliega automáticamente a producción, en vez de un proceso manual se semanas. 

- **Entrega continua CI:** El código queda listo para desplegarse en cualquier comento, pero un humano decide cuánto apretar el botón.
- **Despliegue Continuo** Va un paso más allá - si pasa todas las pruebas, se despliega automáticamente, sin intervención humana.
### 3. Infraestructura como Código (IaC)
En vez de que alguien configure servidores manualmente haciendo clic en pantallas, la infraestructura completa (servidores, redes, bases de datos) se define en archivos de configuración versionables, igual que el código de la aplicación. Por ejemplo si necesitamos levantar un servidor identico para x cosa entonces no configuramos todo a mano, más bien corremos un "script" de infraestructura y queda igual, sin errores.
### 4. Monitoreo y retroalimentación continua
El sistema de producción se vigila constantemente (métricas de rendimiento, errores, uso), y esa información regresa al equipo de desarrollo para mejorar el sistema, cerrando el ciclo completo.
_Ejemplo (hotel):_ si el monitoreo detecta que el sistema se vuelve lento cada Semana Santa (recuerdas el caso de rendimiento/eficiencia que vimos con McCall), esa información llega directo al equipo de desarrollo para que lo optimicen antes de la siguiente temporada alta — no esperan a que un huésped se queje.
## Simbolo del "Infinito" de DevOps
Normalmente se representa como un ciclo infinito: 
- Planificar 
- Programar
- Construir
- Probar
- Liberar
- Desplegar
- Operar
- Monitorear
- Y vuelve a planificar con lo aprendido en el monitoreo.
DevOps rompe el muro que hay entre desarrolladores y Operaciones, reemplazando procesos manuales y lentos por automatización, integración frecuente, retroalimentación constante, con el objetivo de entregar valor al cliente más rápido y con menos riesgo.
# Implementación del Sistema
Este es el proceso de poner en funcionamiento real un sistema ya construido, dentro del ambiente donde lo van a usar de verdad
## Etapas de la Implementación
1. **Codificación y Pruebas finales** El sistema ya paso todas las pruebas que vimos (unitarias, integración, sistema, carga) y está técnicamente listo.
2. **Preparación del sitio:** Se prepara el ambiente donde va a correr, servidores, redes, permisos de acceso...esto conceta con IaC.
3. **Capacitación el Usuario:** Se entrena a las personas que van a usar el sistema en su día a día.
4. **Conversión de Datos:** Se migran los datos del sistema anterior (si existía uno) al sistema nuevo.
5. **Conversión del Sistema** Aquí vemos la transición del sistema viejo al nuevo.
	1. Directa: Se apaga el sistema viejo y se enciende el nuevo de un día para otro. Es riesgosa pero rápida.
	2. Paralela: El sistema viejo y el nuevo corren al mismo tiempo por un periodo, comparando resultados, antes de apagar el viejo. Más segura, pero cuesta más recursos mientras dura.
	3. Por fases (gradual): Se implementa el sistema nuevo poco a poco, módulo por módulo en vez de todo de golpe.
	4. Piloto: Se prueba el sistema nuevo primero en una sola área pequeña y si funciona bien entonces se expande al resto.
## Resistencia al Cambio
Los usuarios se resisten a adoptar el sistema nuevo, por miedo a lo desconocido, sensación de perder el control, o porque se sienten cómodos en el proceso anterior. 
Esto se suele manejar con: buena capacitación, comunicación clara de los beneficios, involucrar a los usuarios desde etapas tempranas, y también una conversión gradual/piloto en vez de un cambio abrupto que genere pánico. 
# Mantenimiento de Sistema y sus Tipos
Una vez el sistema está en "producción" no se "termina", más bien entra a una fase continua de mantenimiento, que se clasifica en 4 tipos:
1. **Mantenimiento Correctivo** se corrigen errores/bugs que aparecen ya en producción, que no se detectaron antes del lanzamiento.
2. **Mantenimiento adaptativo** Ajusta el sistema para que siga funcionando ante cambios en el entorno externo. Esto porque algo fuera del sistema cambio.
3. **Mantenimiento Perfecto** Mejora el sistema agregando funcionalidades o mejorando las existentes, aunque no haya ningún error ni cambio externo forzándolo.
4. **Mantenimiento Preventivo** Se anticipa a problemas futuros, haciendo cambios antes de que algo falle.
# ITIL / Administración de Servicios de TI
ITIL es un marco de referencia de mejores prácticas para gestionar servicios de TI, no es una metodología de desarrollo de software, sino específicamente sobre cómo operar y dar soporte a los sistemas que ya están en producción, día a día.
#### Los dos grandes bloques clásicos

| Bloque                   | Enfoque                             | Qué incluye                                                       |
| ------------------------ | ----------------------------------- | ----------------------------------------------------------------- |
| **Soporte de Servicios** | Reactivo, del día a día             | Incidentes, problemas, cambios, liberaciones, configuraciones     |
| **Entrega de Servicios** | Planificación a mediano/largo plazo | Capacidad, disponibilidad, niveles de servicio (SLA), continuidad |

Nos enfocamos en **Soporte de Servicios**, que es lo que detalla tu programa.
## Soporte de Servicios
### Administración de Incidentes
Como objetivo tenemos restaurar el servicio lo más rápido posible, sin necesariamente enteder que paso. 
### Administración de problemas 
Encontrar la causa raíz de incidentes, para que no vuelvan a ocurrir. 

**La diferencia clave que preguntan siempre:** **Incidente = apagar el fuego ahora** (síntoma). **Problema = encontrar por qué se prendió el fuego** (causa raíz), para prevenir que se repita.
### Administración de Cambios
ITIL nos dice que cualquier cambio a un sistema en producción debe documentarse, evaluar su impacto y aprobar formalmente antes de aplicarse.
### Administración de Liberaciones
Agrupa varios cambios ya aprobados y los despliega juntos, de forma planificada, en vez de aplicar cambios sueltos al azar cada vez que algo está listo.
### Administración de Configuraciones
Mantiene un registro centralizado (llamado **CMDB** — Base de Datos de Gestión de Configuraciones) de **todos los componentes de TI que existen** (servidores, versiones de software, configuraciones) y cómo se relacionan entre sí.
# Métricas de Software
Son mediciones cuantitativas para evaluar objetivamente el software y el proceso de desarrollo. En vez de decir "el código está bien" de forma subjetiva, se mide con números. 
## Tipos principales:
- Métricas de tamaño: líneas de código, puntos de función, 
- Métricas de calidad: Densidad de defectos.
- Métricas de proceso: Tiempo promedio de resolución de incidentes.

# Manuales y Trabajo en Equipo (mención breve)

- **Manual técnico:** documentación dirigida al equipo de TI/desarrolladores — cómo está construido el sistema, arquitectura, cómo darle mantenimiento.
- **Manual de usuario:** documentación dirigida al usuario final — cómo usar el sistema, sin detalles técnicos internos.
- **Trabajo en equipo:** colaboración efectiva entre roles (desarrolladores, QA, arquitectos, gerencia) — más un tema de habilidades blandas que de contenido técnico específico para examen.