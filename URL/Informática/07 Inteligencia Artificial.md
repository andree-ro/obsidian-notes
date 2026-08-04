# Agentes Inteligentes
Un agente es algo que percibe su entorno a través de sensores y actúa sobre ese entorno mediante actuadores.
**Ciclo básico** Percibir -> razonar/decidir -> actuar.
Por ejemplo, retomando lo del hotel, un sistema de recomendación de habitaciones "percibe" las preferencias del huésped (búsquedas anteriores, presupuesto), "razona" cuál habitación se ajusta mejor, y "actúa" mostrándole esa recomendación específica.
## Tipos de Agentes
- **Agente reactivo simple** actúa solo según la percepción actual, sin memoria del pasado. Por ejemplo un chatbot básico que responde "si" o "no" según la última pregunta, sin recordar el contexto de la conversación anterior.
- **Agente basado en modelo** es un agente inteligente que no toma decisiones solo con lo que está viendo en este momento, sino que guarda información de lo que ya sabe en una especie de memoria llamada estado interno. Por ejemplo el sistema de reservas recuerda que ya validó la disponibilidad de una habitación hace 2 minutos, sin tener que volver a consultar constantemente. **ROBOT ASPIRADORA**
- **Agente basado en objetivos** además del estado, considera qué meta quiere lograr y elige acciones que lo acerquen a esa meta. Por ejemplo un agente que planifica la ruta óptima de limpieza de habitaciones para que todas estén listas antes del mediodía.
- **Agente basado en utilidad** no solo busca lograr la meta, sino la mejor forma posible de lograrla, comparando distintas opciones. Por ejemplo un sistema que no solo busca llenar habitaciones, sino maximizar los ingresos totales del hotel, eligiendo a qué huéspedes ofrecer qué tarifas.
- **Agente de aprendizaje** Mejora su desempeño con el tiempo, basado en experiencia pasada (retroalimentación de sus aciertos/errores). Por ejemplo un sistema de recomendación que aprende qué tipos de habitaciones prefieren distintos perfiles de huéspedes, mejorando sus sugerencias con cada nueva reserva.

**La forma de recordar la progresión:** cada tipo agrega algo al anterior — reactivo (sin memoria) → modelo (con memoria) → objetivos (con meta) → utilidad (con comparación de qué tan bien logra la meta) → aprendizaje (mejora solo con el tiempo).
# Redes Neuronales
## El Perceptrón
Es el modelo más simple de neurona artificial. Toma varias entradas, les asigna un peso a cada una o dictamina que tan importante es cada entrada, las combina, y produce una salida. Normalmente la salida es "si/no o una clasificación"
El proceso:
1. **Entradas** Son los datos que recibe, por ejemplo para predecir si un huesped cancelará su reserva, las entradas podrían ser: días de anticipación de la reserva, si pagó por adelantado, historial de cancelaciones previas.
2. **Pesos** Cada entrada tiene un peso que indica que tan relevante es para la decisión. Por ejemplo el historial de cancelaciones previas puede tener un peso muy alto, mientras que días de anticipación de reserva...ese no tanto.
3. **Suma ponderada** Se multiplica cada entrada por su peso, y se suman todos esos resultados.
4. **Sesgo** Un valor adicional que ajusta el resultado, independientemente de las entradas, es como un punto de partida antes de evaluar algo.
5. **Función de activación** Toma esa suma total y decide la salida final. Por ejemplo si va a cancelar o no cancelara.
**Analogía simple:** imagina que decides si aceptar una reserva de último minuto. Consideras varios factores (cuánto pagan, qué tan confiable es el cliente, si hay disponibilidad), les das más o menos peso mentalmente a cada uno, sumas tu evaluación general, y al final tomas una decisión binaria: aceptar o no. Eso es literalmente lo que hace un perceptrón, solo que con números.
### Funciones de activación
Son las que convierten la suma ponderada en la salida real. Las funciones más comunes son:
- Función escalón: si la suma supera cierto umbral, la salida es 1; si no, es 0.
- Sigmoide: Convierte cualquier valor en un número entre 0 y 1, como una probabilidad. Este por ejemplo nos dice que hay un 0.8 o 80% de probabilidad de cancelar.
- ReLU: Si el valor es negativo, lo convierte en 0; si es positivo, lo deja igual.
## Redes Neuronales Multicapa
Un solo perceptrón solo puede resolver problemas muy simples. Para problemas complejos (reconocer una cara, predecir cancelaciones con muchos factores interrelacionados), se concetan muchos perceptrones en capas.
### Estructura de una red multicapa
- **Capa de entrada** recibe los datos crudos (las entradas que vimos, días de anticipación, historial, etc)
- **Capas ocultas** Una o más capas intermedias donde curre el procesamiento real - cada neurona de una capa se conecta con las de la siguiente, combinando y transformando la información progresivamente. 
- **Capa de salida** Produce el resultado final, por ejemplo "probabilidad de cancelación de un 80%"
_Ejemplo (hotel):_ la capa de entrada recibe los datos del huésped. Las capas ocultas van combinando esos datos de formas cada vez más complejas (una capa podría "aprender" a detectar patrones como "reservas de última hora + sin pago adelantado = alto riesgo"). La capa de salida entrega la predicción final.
## Mecanismos de propagación 
Aquí vemos como es que la red aprende (ajusta sus pesos para mejorar):
- Propagación hacia adelante: los datos entran por la capa de entrada, pasan por las capas ocultas, y salen por la capa de salida como una predicción.
- Cálculo del error: Se compara esa predicción con el resultado real/esperado. Ejemplo la red predijo 60% de probabilidad de cancelar, pero el huésped sí canceló. Hay un error que corregir.
- Propagación hacia atrás: ese error se propaga de regreso, desde la capa de salida hacia las capas ocultas y de entrada, ajustando los pesos de cada conexión para que, la próxima vez, el error sea un poco menor.