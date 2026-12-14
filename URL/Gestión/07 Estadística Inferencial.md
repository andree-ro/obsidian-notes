Cómo sacar conclusiones sobre una población completa, usando solo una muestra, porque casi nunca podemos medir a todos, así que trabajamos con una parte y "inferimos" el resto.
# Pronósticos
## Qué son y para qué sirven
Un pronóstico es una estimación de un valor futuro (ventas, demanda, inventario necesario) basada en datos históricos o en relaciones con otras variables. Sirve para planear con anticipación - comprar la materia prima correcta, contratar personal, decidir cuánto producir - en vez de reaccionar cuando ya es tarde.
## Tipos de Pronósticos
**Cualitativos** Se basan en el juicio, experiencia, opinión de expertos. Se usan cuando no hay suficientes datos históricos por ejemplo el lanzar un producto totalmente nuevo.
**Cuantitativos** Se basan en datos numéricos históricos y modelos matemáticos, se dividen en dos grandes familiar:
- Series de tiempo
- Modelos asociados/causales
## Descomposición de una serie temporal
Piensa que una **serie temporal** es simplemente un dato que vamos observando a través del tiempo, por ejemplo, **las ventas de una empresa cada mes**. Cualquier dato que se repite en el tiempo (por ejemplo ventas mensuales) se puede "descomponer" en 4 componentes, para entender por qué se mueve como se mueve.:
- **Tendencia** El movimiento general de largo plazo, las ventas suben o bajan con el tiempo?
- **Estacionalidad** Patrones que se repiten en periodos fijos y conocidos, por ejemplo más ventas de paraguas en invierno, todos los años.
- **Ciclos** Subidas y bajadas que duran varios años y **no siguen un patrón fijo** por ejemplo: una crisis económica o .
- **Variación aleatoria** Cambios inesperados que no podemos predecir. Factores impredecibles. por ejemplo una noticia inesperada que afecta las ventas.
**Tendencia = largo plazo** 📈  
**Estacionalidad = se repite** 🔄  
**Ciclo = sube y baja durante años** 📊  
**Aleatorio = inesperado** 🎲
_Para qué te sirve saber esto:_ si ves que las ventas de diciembre siempre suben, eso es **estacionalidad** (predecible, se repite cada año) — no confundirlo con una "tendencia real de crecimiento", porque llevaría a decisiones equivocadas (ej. contratar personal permanente basado en un pico que solo dura un mes).
## Modelos de Series de tiempo
Sirven para analizar datos que cambian a través del tiempo y hacer pronósticos sobre lo que podría pasar después.
**Enfoque simple** el pronóstico del próximo periodo es igual al último dato real. Sirve como punto de comparación minima. El próximo dato será igual al último. Si en abril vendiste **Q10,000**, pronosticas que en mayo venderás **Q10,000**.
**Medias Móviles** Promedia los últimos "n" periodos, paraa suavizar el ruido y ver la tendencia real más clara. Útil cuando los datos no tienen mucha estacionalidad. 

> **"Voy a sacar un promedio de los últimos datos."**

Si vendiste:

- Enero: Q8,000
- Febrero: Q10,000
- Marzo: Q12,000

Promedio = **Q10,000**

👉 Pronosticas abril con ese promedio.

Sirve para **suavizar las variaciones** y ver mejor el comportamiento general.

**Alisado exponencial simple**  "Los datos recientes importan más que los antiguos."

Si vendiste Q8,000 hace varios meses pero el último mes vendiste Q12,000, el modelo le dará **más importancia a esos Q12,000**.

👉 Sirve cuando los datos son relativamente estables y quieres que el pronóstico **reaccione a los cambios recientes**.

---

**Alisado exponencial doble** Es como el anterior, pero además toma en cuenta:

> **"¿La variable está subiendo o bajando?"**

Por ejemplo, si las ventas vienen:

Q8,000 → Q10,000 → Q12,000 → Q14,000

El modelo detecta una **tendencia ascendente**.

👉 Sirve cuando hay **tendencia**.

---

**Alisado exponencial triple** Toma en cuenta:

**Datos recientes + tendencia + estacionalidad.**

Por ejemplo, una tienda vende más cada **diciembre** y menos en enero.

👉 Sirve cuando los datos tienen **tendencia y patrones que se repiten**.
## Modelos asociativos (o causales)
En vez de solo mirar el patrón histórico de una variable, buscan qué otra variable explica o predice el comportamiento de la que nos interesa.
En vez de pronosticar ventas de helado solo viendo ventas pasadas, un modelo causal las relaciona con la **temperatura** — porque el calor "causa" (o al menos se asocia con) más ventas.
## Diagrama de Dispersión
es un gráfico que sirve para **ver si existe una relación entre dos variables**. El diagrama de dispersión representa gráficamente la relación entre dos variables mediante puntos.
## Regresión lineal 
La regresión lineal encuentra la línea que mejor se ajuste a la relación entre dos variables, y nos sirve para predecir una variable a partir de la otra. Las piezas que la accompañan, y para qué sirve cada una.
**Coeficiente Correlativo** Te dice qué tan fuerte es la relación entre las dos variables, y en qué dirección (positiva o negativa). Va de -1 a 1.
**Coeficiente de determinación** te dice que porcentaje de la variación de una variable se explica por la otra.
**Error estándar de la estimulación** nos dice que tan dispersos están los datos reales alrededor de la línea de predicción, entre más pequeño, más confiable es tu pronósitico.
**Residuos** La diferencia entre lo que el modelo predijo y lo que realmente ocurrió, sirven para revisar si el modelo está funcionando bien o si se le está escapando algo.
# Conceptos Básicos de la Estadística y Muestreo
## Población vs. Muestra
**Población** el conjunto completo de elementos que nos interesa estudiar, por ejemplo todos los clientes de una empresa.
**Muestra** Un subconjunto de esa población, que se selecciona para estudiar y sacar conclusiones sobre toda la población sin tener que medir a todos (medir millones es carisimo)
## Parámetro vs. Estadístico
**Parámetro** Un valor que describe a la población completa (por ejemplo, el promedio real de ingresos de todos los guatemaltencos). Casi nunca se conoce con exactitud, porque medir a toda la población es poco práctico.
**Estadístico** Un valor que describe a la muestra, por ejemplo el promedio de ingresos de los 500 guatemaltecos que sí entrevistamos. Se usa para estimar el parámetro desconocido.
Toda la estadística inferencial existe justamente porque casi nunca conocemos el parámetro real, solo podemos calcular el estadístico de nuestra muestra y usarlo para inferir (adivinar con cierto nivel de confianza) cuál sería el parámetro real.
## Estadística Descriptiva vs. Inferencial
**Descriptiva** Solo describe y resume los datos que ya tenemos (promedios, gráficas), no intenta generalizar más allá de esos datos.
**Inferencial** Usa los datos de una muestra para sacar conclusiones o predicciones sobre la población completa, aquí es donde entran los intervalos de confianza y las pruebas de hipótesis.
## Componentes de una Investigación Estadística
El proceso tipico:
1. Definir el problema/objetivo
2. Definir la población
3. Diseñar cómo se va a recolectar la información
4. Recolectar los datos
5. Analizarlos
6. Interpretar y comunicar los resultados.
## Estadística Paramétrica
Se refiera a los métodos estadísticos que asumen ciertas condiciones sobre cómo se distribuyen los datos de la población. Las herramientas paramétricas parten solamente de supuestos.
## Muestreo Probabilístivo vs. No Probabilístico.
**Probabilístico** cada elemento de la población tiene una probabilidad conocida (normalmente igual) de ser elegido. Permite calcular con rigor qué tan confiables son nuestros resultados, y es el que se usa en una investigación seria.
**No Probabilístico** Los elementos se eligen por convivencia, criterio del investigador, o accesibilidad. Más rápido y barato, pero no permite generalizar los resultados con el mismo rigor estadístico.
## Tipos de Muestreo Probabilístico - para qué sirve cada uno
**Aleatorio simple** Cada elemento tiene la misma probabilidad de ser elegido, como una rifa. Sirve cuando la población es relativamente homogénea y tenemos un listado completo de ella.
**Sistemático** Eliges elementos a intervalos fijos (cada 10mo cliente que entra a la tienda). Útil cuando es más práctico que el aleatorio simple, pero sigue dando buena representatividad.
**Estratificado** Dividimos la población en subgrupos (estratos) que comparten una característica (por edad, por región), y tomas muestra de cada subgrupo o estrato. Sirve cuando quieres asegurarte de que grupos minoritarios importantes sí queden representados, y no se pierdan en una muestra aleatoria simple.
**Por conglomerados** Divides la población en grupos naturales ya existentes (por colonia, por sucursal), eliges algunos grupos completos al azar, y encuestas a todos dentro de esos grupos elegidos. Útil cuando la población está dispersa geográficamente y sería carísimo hacer un muestreo aleatorio simple en todo el territorio.
_Ejemplo simple para diferenciar estratificado vs. conglomerados (es lo que más se confunde):_ Si quieres estudiar a estudiantes de una universidad y te aseguras de tomar muestra de **cada** facultad (para que ninguna quede fuera), eso es **estratificado**. Si en cambio eliges 5 facultades al azar de las 15 que hay, y encuestas a **todos** los estudiantes de esas 5, eso es por **conglomerados**.

_Caso conceptual típico:_ Te dan un escenario de investigación (ej. "una empresa quiere estudiar la satisfacción de sus clientes en todo el país, pero tiene presupuesto limitado para viajar") y te piden identificar qué tipo de muestreo sería más adecuado y por qué — normalmente la respuesta busca que reconozcas las ventajas prácticas (costo, tiempo) de cada método según el contexto dado, no solo la definición.
# Distribución de Muestreo
## Qué es una distribución muestral y para qué sirve?
En lugar de tomar una muestra de la población, tomamos muchísimas muestras distintas (todas del mismo tamaño), y calculas el promedio de cada una. Esos promedios van a variar un poco de muestra a muestra. La distribución muestral es cómo se distribuyen todos esos posibles promedios.
Esto nos sirve para decir qué tan confiable es nuestra única muestra real, nos dice qué tanto podría variar tu resultado si hubieras tomado una muestra distinta, y eso es lo que necesitamos para construir los intervalos de confianza y pruebas de hipotesis.
## Teorema del Límite Central 
Nos dice que: sin importar cómo se distribuyan los datos de nuestra población original, si tomamos muestras sufientemente grandes (n>30) el promedio de esas muestras va a distribuirse de forma normal (la clásica campana)
Esto importa porque la mayoría de las herramientas estadísticas (intervalos de confianza, pruebas de hipótesis) están construidas asumiendo una distribución normal. Gracias a este teorema, podemos utilizar esas herramientas con confianza aunque no sepamos nada sobre cómo se distribuyen los datos originales de mi población, solo necesitamos una muestra suficientemente grande.
## Distribución muestral de medias, proporciones y diferencias.
**De Medias** cuando te interesa el promedio de algo, por ejemplo el salario promedio.
**De Proporciones** cuando nos interesa un porcentaje, por ejemplo que % de clientes está satisfecho.
**De diferencia de medias / proporciones** cuando queremos comparar dos grupos, por ejemplo, el salario promedio de hombres es distinto al de mujeres? ¿la satisfacción de clientes de la sucursal A es distinto a la de la sucursal B?
_Para qué sirve saber cuál usar:_ dependiendo de qué tipo de pregunta te estén haciendo (¿un promedio? ¿un porcentaje? ¿comparar dos grupos?), usas la distribución muestral correspondiente como base para tu análisis.
## Distribución Chi-cuadrado y distribución F
- **Chi-cuadrado** se usa cuando lo que te interesa estudiar es la variabilidad/varianza (indica **qué tan dispersos están los datos respecto a su media (promedio)**) 
- **F** se usa cuando quieres comparar la variabilidad entre dos poblaciones, por ejemplo un proceso es más variable/inconsistente que otro?
_Ejemplo simple de para qué sirve esto:_ Una fábrica quiere saber si una máquina nueva es más **consistente** (produce piezas más uniformes) que la máquina vieja — no le interesa tanto el promedio de tamaño de la pieza, sino qué tanto varía. Ahí es donde usarías estas distribuciones, en vez de las de medias.
## Estimación Puntual
Es usar un solo número de nuestra muestra como la mejor estimación del parámetro poblacional, por ejemplo, usar el promedio de nuestra muestra como estimación del promedio poblacional. El problema de la estimación puntual es que es "un solo número", sin decir qué tan segura es esa estimación. Por eso en la práctica, casi siempre se prefiere la **Estimación por intervalo** porque te nos da un rango y un nivel de confianza, en vez de un número seco que podría estar equivocado sin que lo sepamos.
# Intervalos de Confianza
## Qué es y para qué sirve?
En vez de dar un solo número como estimación (estimación puntual), un intervalo de confianza nos da un rango (el valor real probablemente está entre X y Y), junto con un nivel de confianza (tipicamente del 90%, 95 o 99%)
En vez de decir "el salario promedio de los empleados es Q5,000" (estimación puntual, seca y posiblemente errada), dices "estamos 95% seguros de que el salario promedio real está entre Q4,800 y Q5,200" — esto es mucho más honesto, porque reconoce que tu muestra tiene margen de error.
## Para qué sirve cada Intervalo

| Situación                                 | Para qué se usa                                                                                                                              |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Intervalo para la media                   | Cuando quieres estimar un promedio poblacional, por ejemplo el gasto promedio de los clientes                                                |
| Intervalo para proporción                 | Cuando quieres estimar un porcentaje poblacional, por ejemplo qué % de la población votaría por X candidato.                                 |
| Intervalo para la Varianza                | Cuando nos interesa estimar qué tan variable/consistente es algo en la población, por ejemplo qué tan consistente es el peso de un producto. |
| Intervalo para diferencia de medias       | Cuando quieres comparar los promedios de dos poblaciones/grupos, por ejemplo el ingreso promedio de dos ciudades es distinto?                |
| Intervalo para diferencia de proporciones | Cuando quieres comparar dos proporciones, por ejemplo, la tasa de aprobación de un producto es distinta entre hombres y mujeres.             |
## Qué factores afectan qué tan "ancho" o "angosto" es un intervalo
- **Nivel de Confianza más alto (99%)** Intervalo más ancho. Si queremos estar más seguros, entonces tenemos que dar un rango más amplio para cubrir esa mayor certeza.
- **Tamaño de muestra grande** Intervalo más angosto (más precioso). Con más datos, nuestra estimación es más confiable y necesitamos menos margen de error.
- **Mayor variabilidad en los datos (mayor desviación estándar)** Intervalo más ancho. Si los datos de tu muestra son dispersos entre sí, es más dificil "apuntar" con precisión el valor real.
Te dan dos intervalos de confianza calculados con la misma muestra, pero uno al 90% y otro al 99%, y te preguntan cuál es más ancho y por qué — la respuesta es que el del 99% es más ancho, porque exige mayor certeza de que el valor real esté adentro del rango.
## Distribución Z vs. Distribución t
- Se usa la **z** (normal) cuando conoces la desviación estándar de la población (raro en la practica), o cuandoo tu muestra es grande n>29.
- Se usa la distribución **t** (de Student) cuando no conocemos la desviación estándar de la población y nuestra muestra es pequeña. Esta distribuvión es un poco "mas ancha" que la Z, para compensar la incertidumbre extra de trabajar con poca información.
_Para qué te sirve saber esto:_ si te dan un caso con una muestra chica (ej. 15 personas) y no te dan la desviación estándar poblacional, ya sabes que corresponde usar t, no Z — es una pregunta de criterio, no de cálculo.
## Determinación del Tamaño de la Muestra
Antes de hacer un estudio, podemos calcular de antemano cuántos elementos necesitamos en nuestra muestra para lograr cierto nivel de preisión (cierto margen de error) con cierto nivel de confianza. Sive para planear el estudio de forma eficiente, ni gastar de más encuestando a muche gente innecesariamente, ni quedarte corto con una muestra insuficiente para ser confiable.
Si una empresa quiere reducir el margen de error de su estudio de mercado (quiere un intervalo más angosto/preciso), sin cambiar el nivel de confianza, la única forma es **aumentar el tamaño de la muestra** — esa relación (muestra más grande = mayor precisión) es la idea clave detrás del cálculo de tamaño de muestra.
# Prueba de Hipótesis y Análisis de Varianza
## Qué es una prueba de hipótesis y para qué sirve?
Es un método para decidir, con evidencia estadística, si una afirmación sobre la población es probablemente cierta o no, usando los datos de una muestra. Es la herramienta que usamos cuando queremos comprobar algo, a diferencia del intervalo de confianza que solo estima un valor.
Un intervalo de confianza te dice "el promedio está probablemente entre X y Y". Una prueba de hipótesis responde una pregunta más directa: "¿Es cierto que el nuevo proceso de producción redujo el tiempo promedio, o el cambio que vimos fue pura casualidad de la muestra?"
## Las hipótesis estadísticas y sus elementos
Toda prueba de hipótesis parte de dos afirmaciones contrarias:
- **Hipótesis nula H0** la afirmación "conservadora" o de status quo. Normalmente nos dice que no hay cambio o no hay diferencia, por ejemplo: el nuevo proceso no cambió el tiempo promedio.
- **Hipótesis Alterna H1** lo que realmente quieres comprobar, que sí hay un efecto o diferencia, por ejemplo: el nuevo proceso sí redujo el tiempo promedio.
La prueba estadística busca evidencia suficiente para **rechazar** H₀ a favor de H₁. Si no hay evidencia suficiente, simplemente "no se rechaza" H₀ — no significa que H₀ sea verdadera con certeza, solo que no hay evidencia suficiente para descartarla.
## Error tipo I y error Tipo II
- **Error tipo I:** rechazar H0, cuando en realidad era falsa, es un falso positivo. Por ejemplo, concluir que el nuevo proceso sí mejora las cosas, cuando en realidad no mejoró nada, solo fue casualidad de la muestra.
- **Error tipo II:** No rechazar H0 cuando en realidad era falsa, es un falso negativo. Por ejemplo, concluir que el nuevo proceso no cambió nada, cuando en realidad sí mejoró, pero nuestra muestra no lo detectó)
En la vida real, hay que decidir qué error es "menos peligroso" para el contexto. Por ejemplo, en pruebas médicas, un error tipo II (decir que alguien está sano cuando está enfermo) suele ser mucho más grave que un error tipo I (decir que está enfermo cuando está sano) — este tipo de razonamiento es justo lo que te pueden preguntar.
## Nivel de Significancia
Es la probabilidad de cometer un error tipo I que estás dispuesto a aceptar, normalmente 5% a=0.05. Es una decisión que se toma antes de hacer la prueba, no después.
## Potencia de Una prueba Estadística
Es la capacidad de la prueba para detectar correctamente un efecto real cuando sí existe (es decir, la probabilidad de evitar el error tipo II). Una prueba con más potencia es más confiable para detectar diferencias verdaderas.
## Hipótesis Unilaterales y Bilaterales
- **Bilaterales** solo nos interesa si hay una diferencia, sin importar la dirección, por ejemplo: el promedio cambio?, pudo subir o bajar
- **Unilaterales** Nos interesa una dirección específica, por ejemplo: el promedio aumentó?, solo nos importa si subió, no si bajó.
depende de cómo esté formulada la pregunta de investigación. Si un gerente pregunta "¿el nuevo proceso es **más rápido**?" (dirección específica), es unilateral. Si pregunta "¿el nuevo proceso **cambió** el tiempo?" (sin importar si fue más rápido o más lento), es bilateral.
## Los distintos tipos de Prueba

| Prueba                          | Para qué se usa                                                     |
| ------------------------------- | ------------------------------------------------------------------- |
| Para la media                   | Comprobar una afirmación sobre un promedio poblacional              |
| Para una proporcion             | Comprobar una afirmación sobre un porcentaje poblacional            |
| Para la varianza                | Comprobar una afirmación sobre qué tan variable/consistente es algo |
| Para diferencia de medias       | para comparar los promedios de dos grupos                           |
| Para diferencia de Proporciones | Para comparar dos porcentajes de dos grupos                         |
| Para relación de varianzas      | Comparar la variabilidad (consistencia) entre dos grupos.           |
## El valor P
Es la probabilidad de haber obtenido un resultado tan extremo que el de nuestra muestra, si la hiótesis nula fuera realmente cierta:
- Si valor p < nivel de significancia -> rechazamos H0, hay evidencia suficiente de que si hay efecto/diferencia
- Si valor p> nivel de significancia -> no rechazamos H0, no hay evidencia suficiente 
Si tu nivel de significancia es 5% y el valor p que te da la prueba es 0.02 (2%), como 0.02 < 0.05, **rechazas H₀** — hay evidencia de que sí hay un efecto real. Si el valor p hubiera sido 0.30, no rechazarías H₀.
## ANOVA (Análisis de Varianza)
Se usa cuando quieres comparar los promedios de más de dos gurpos al mismo tiempo (con solo 2 grupos se usa la prueba de diferencia de medias). En vez de hacer muchas comparaciones de dos en dos, ANOVA compara todos los grupos a la vez.
Si quieres comparar el rendimiento promedio de 4 máquinas distintas en una fábrica, usarías ANOVA, te dice que si al menos una de las máquinas es diferente a las demás, aunque no te dice específicamente cual.
## Prueba de Bondad de ajuste
Sirve para comprobar si un conjunto de datos se ajuta a una distribución esperada, por ejemplo: los datos realmente siguen una distribución normal? ¿los resultados de un dado son realmente equiprobables?

**Unidad 1 — Pronósticos**

1. ¿Cuál es la diferencia entre un pronóstico cualitativo y uno cuantitativo, y cuándo usarías cada uno?
2. Si ves que las ventas de una tienda suben cada diciembre, año tras año, ¿ese patrón es tendencia o estacionalidad? ¿Por qué importa la diferencia?
3. ¿Para qué sirve el coeficiente de determinación (R²) en una regresión?

**Unidad 2 — Conceptos básicos y muestreo**

4. ¿Cuál es la diferencia entre un parámetro y un estadístico?
5. Una empresa quiere estudiar la satisfacción de sus clientes en 20 sucursales distintas, pero solo tiene presupuesto para visitar unas pocas. ¿Qué tipo de muestreo le conviene y por qué?
6. ¿Cuál es la diferencia entre muestreo estratificado y muestreo por conglomerados?

**Unidad 3 — Distribuciones de muestreo**

7. ¿Qué dice el Teorema del Límite Central, y por qué es tan importante para el resto del curso?
8. ¿Por qué la estimación por intervalo es preferible a la estimación puntual?

**Unidad 4 — Intervalos de confianza**

9. Si aumentas el nivel de confianza de 90% a 99%, ¿el intervalo se vuelve más ancho o más angosto? ¿Por qué?
10. ¿Qué efecto tiene aumentar el tamaño de la muestra sobre la precisión del intervalo?
11. ¿Cuándo se usa la distribución t en vez de la Z?

**Unidad 5 — Pruebas de hipótesis y ANOVA**

12. ¿Cuál es la diferencia entre la hipótesis nula y la hipótesis alterna?
13. Explica con un ejemplo la diferencia entre error tipo I y error tipo II.
14. Si el valor p de una prueba es 0.03 y tu nivel de significancia es 0.05, ¿rechazas o no rechazas la hipótesis nula?
15. ¿Cuándo usarías ANOVA en vez de una prueba de diferencia de medias normal?

---

**Respuestas**

1. Cualitativo: se basa en juicio/experiencia, se usa cuando no hay suficientes datos históricos (ej. producto nuevo). Cuantitativo: se basa en datos numéricos históricos, se usa cuando sí tienes ese historial.
2. Es estacionalidad (se repite en un periodo fijo y conocido, cada año). Importa porque si lo confundes con tendencia, podrías tomar decisiones de largo plazo (como contratar personal permanente) basadas en un pico que en realidad es temporal.
3. Te dice qué porcentaje de la variación de una variable se explica por la otra variable del modelo — entre más alto, más confiable es el modelo para predecir.
4. El parámetro describe a la población completa (casi nunca se conoce). El estadístico describe a la muestra, y se usa para estimar el parámetro.
5. Muestreo por conglomerados — porque el problema es de costo/dispersión geográfica, y este método permite elegir solo algunas sucursales al azar y estudiarlas a fondo, en vez de tener que llegar a todas.
6. Estratificado: tomas un poco de cada subgrupo (necesitas llegar a todos los grupos). Conglomerados: tomas todo de algunos subgrupos elegidos al azar (no necesitas llegar a todos).
7. Dice que, sin importar cómo se distribuya la población original, el promedio de muestras suficientemente grandes (n≥30) se distribuye de forma normal. Es importante porque permite usar herramientas basadas en la distribución normal (intervalos, pruebas de hipótesis) sin necesitar saber cómo se distribuye la población real.
8. Porque un solo número (puntual) no te dice qué tan confiable es esa estimación, mientras que el intervalo te da un rango junto con un nivel de confianza — es más honesto sobre el margen de error.
9. Se vuelve más ancho — porque exigir mayor certeza (99% vs 90%) requiere un rango más amplio para cubrir esa mayor confianza.
10. Lo vuelve más angosto (más preciso) — con más datos, la estimación es más confiable y necesita menos margen de error.
11. Cuando no conoces la desviación estándar de la población y tu muestra es pequeña (n<30).
12. La nula (H₀) normalmente dice que no hay cambio/diferencia (status quo). La alterna (H₁) es lo que realmente quieres comprobar — que sí hay un efecto o diferencia.
13. Error tipo I: rechazar H₀ siendo cierta (falso positivo) — ej. decir que un proceso mejoró cuando en realidad no cambió nada. Error tipo II: no rechazar H₀ siendo falsa (falso negativo) — ej. decir que un proceso no cambió, cuando en realidad sí mejoró pero la muestra no lo detectó.
14. Rechazas H₀, porque 0.03 < 0.05 — hay evidencia suficiente de que sí hay un efecto/diferencia real.
15. Cuando quieres comparar los promedios de más de dos grupos al mismo tiempo (con solo 2 grupos, se usa la prueba de diferencia de medias normal).