# Estadística Descriptiva
Ya vimos población, muestra, parámetro, estadístico, descriptiva vs. inferencial. Ahora vamos a agregar:
**Variables y escalas de medición
- Nominal: categoría sin orden, por ejemplo genero, color fav.
- Ordinal: categorías con orden, pero sin distancia exacta entre ellas, por ejemplo nivel educativo: primaria, secundaria, universidad.
- De intervalo Calores númericos con distancias iguales, pero sin un "cero absoluto" real, por ejemplo: Temperatura en 0 grados centigrados no significa "ausencia total" de temperatura.
- De razón: igual que intervalo, pero sí tiene un cero absoluto real, por ejemplo: peso, ingresos, 0 significa nada.
el tipo de escala determina qué operaciones y qué gráficas/medidas tienen sentido usar. No puedes sacar un "promedio" de colores favoritos (nominal), pero sí de ingresos (razón).
## Presentación de datos y gráficos — para qué sirve cada uno

|Gráfico|Para qué se usa|
|---|---|
|**Gráfico de barras / pastel**|Comparar categorías (datos cualitativos o discretos)|
|**Histograma**|Ver la forma de distribución de datos numéricos continuos, agrupados en intervalos|
|**Ojiva**|Ver frecuencias **acumuladas** — útil para saber cuántos datos están por debajo (o arriba) de cierto valor|
|**Polígono de frecuencias**|Ver la tendencia/forma de la distribución con una línea, útil para comparar varias distribuciones en una misma gráfica|
|**Diagrama de caja y bigotes**|Ver de un vistazo la mediana, dispersión y valores atípicos (outliers) de los datos|
|**Diagrama de tallo y hojas**|Ver la distribución de datos numéricos sin perder el detalle de cada valor individual (a diferencia del histograma, que agrupa)|
## Medidas de tendencia central
**Media (promedio)** El valor típico, el promedio de algo, pero sensible a valores externos.
**Mediana** el valor de en medio (ordenando los datos), no le afecta los valores extremos, útil cuando hay datos atípicos, por ejemplo: salarios, donde unos pocos sueldos altisimos distorsionarían el promedio)
**Moda** el valor que más se repite, útil para datos categóricos.
Si en una empresa 9 empleados ganan Q4,000 y el dueño gana Q200,000, el **promedio** de sueldos sale altísimo (engañoso), pero la **mediana** (Q4,000) refleja mejor "lo típico" de esa empresa.
## Medidas de Dispersión
**Rango** diferencia entre el valor máximo y mínimo, simple, pero muy sensible a valores extremos.
**Varianza y Desviación estándar** miden qué tan dispersos están los datos respecto al promedio, mientras más alta, más "esparcidos"/inconsistentes son los datos.
Dos conjuntos de datos pueden tener el **mismo promedio**, pero uno muy disperso (inconsistente) y otro muy consistente — la desviación estándar es lo que te revela esa diferencia que el promedio solo no muestra.
## Medidas de asimetría y Curtosis
**Asimetría** Hacia qué lado se van los datos?, la asimetría responde: hacia qué lado está estirada mis datos?
	- Si se estiran hacia la **derecha** → asimetría positiva.
	- Si se estiran hacia la **izquierda** → asimetría negativa.
	- Si están más o menos igual a ambos lados → simétrica.
**Curtosis** se relaciona con qué tan frecuente son los valores extremos (colas) en comparación con la distribución normal.
> **¿Hay muchos valores muy alejados del centro?**

Si aparecen valores extremadamente alejados, hablamos de **colas más pesadas / mayor curtosis**.
# Probabilidades
## Experimento, espacio muestral y evento
- **Experimento** cualquier acción con un resultado incierto, por ejemplo lanzar una moneda, revisar si un producto sale defectuoso.
- **Espacio muestral** Todos los resultados posibles de ese experimento, por ejemplo, cara o cruz.
- **Evento** un resultado específico o un conjunto de resultados que nos interesa, por ejemplo: que salga cara.
## Enfoques de la teoría de Probabilidades
- **Clásico** cuando todos los resultados son iguales de probables y los podemos contar, por ejemplo dados. Probabilidad = casos favorables / casos posibles.
- **Empírico** cuando basas la probabilidad en datos históricos reales observados, por ejemplo 1000 productos fabricados, 20 salieron defectuosos, así que la probabilidad es del 2%
- **Subjetivo** cuando se basa en un juicio, experiencia o creencia personal, sin datos exactos ni resultados equiprobables, ejemplo: creo que hay 70% de probabilidad de que este proyecto se apruebe, basa en la experiencia de un gerente.
en examen, te suelen dar un escenario y pedirte identificar qué enfoque se está usando — la pista está en si te dan datos históricos (empírico), resultados equiprobables contables (clásico), o una opinión/estimación personal (subjetivo).
## Regla de la adición
Se usa cuando quieres la probabilidad de que ocurra este evento O este otro (unión de eventos)
- Si los eventos son mutuamente excluyentes (no pueden pasar los dos a la vez, por ejemplo sacar un 3 o un 5 en un solo dado), simplemente sumas sus probabilidades
- Si no son mutuamente excluyentes (si podrían pasar juntos, que una carta sea as o que sea de corazones), el as de corazones cumple ambas..sumas sus probabilidades y restas la parte que se cuenta doble.
## Regla de la multiplicación
Se usa cuando quieres la probabilidad de que ocurra este evento Y este otro (intersección de eventos.)
- Si los eventos son independientes (que ocurra uno no afecta la probabilidad del otro, por ejemplo dos lanzamientos de moneda separados): simplemente multiplicas sus probabilidades
- Si son dependientes (uno sí afecta al otro, por ejemplo: sacar dos cartas sin devolver la primera al mazo): tienes que ajustar la segunda probabilidad, porque las condicionales cambiaron despues del primer evento, esto se llama probabilidad condicional.
La probabilidad de que llueva mañana Y de que ganes la lotería son independientes (una no afecta a la otra). La probabilidad de sacar dos ases seguidos de un mazo, sin regresar la primera carta, son dependientes (sacar el primer as cambia cuántos ases quedan disponibles para el segundo)
## Teorema de Bayes
Sirve para actualizar la probabilidad de que algo sea cierto, cuando tienes nueva información/evidencia. Es especialmente útil cuando quieres invertir el orden de una probabilidad condicional, por ejemplo sabemos la probabilidad de un síntoma dado que alguien tiene una enfermedad, pero lo que realmente quieres saber es la probabilidad de tener la enfermedad dado que presenta el síntoma.
Un control de calidad detecta que cierta prueba identifica correctamente el 95% de los productos defectuosos. Si un producto **da positivo** en la prueba, la pregunta real que te interesa (y que responde Bayes) es: "¿cuál es realmente la probabilidad de que este producto sea defectuoso, dado que dio positivo?" — que no es lo mismo que el 95% original, porque también hay que considerar qué tan común es que un producto sea defectuoso en general, y la posibilidad de falsos positivos.
## Combinaciones y Permutaciones
Ambas cuentan de cuántas formas puedes agrupar o acomodar elementos, pero la diferencia vlace es si el orden importa.
- **Permutación** El orden sí importa, por ejemplo asignar el 1er, 2do y 3er lugar en una competencia, no es lo mismo que Juan gane el 1er lugar a que gane el 2do.
- **Combinación** el orden no importa (elegir un comité de 3 personas de un grupo de 10, da igual el orden en que elijas, el grupo al final es el mismo)
_:_ en examen, la pista está en la pregunta misma — si dice "de cuántas formas puedes **ordenar/asignar posiciones específicas**", es permutación. Si dice "de cuántas formas puedes **elegir un grupo/subconjunto**" sin importar el orden, es combinación.
## Circuitos
Se usa la probabilidad para calcular la confiabilidad de un sistema completo de varias partes, por ejemplo los componentes eléctricos conectados en serio o en paralelo, donde la probabilidad de que todo el sistema funcione depende de cómo están conectadas esas partes y la probabilidad de falla de cada una.

Si dos componentes están conectados **en serie** (uno depende del otro para funcionar), el sistema completo es **más frágil** — basta que uno falle para que todo el sistema falle. Si están en **paralelo** (cualquiera de los dos puede mantener el sistema funcionando), el sistema es **más confiable** — hay redundancia, así que hace falta que fallen ambos para que el sistema completo falle.
# Distribuciones de Probabilidad
## Qué es una distribución de Probabilidad
Es como una lista que te dice: "esto puede pasar con esta probabilidad, esto otro con esta otra probabilidad", para todos los resultados posibles de algo incierto.
## Variables discreatas vs continuas
- **Discreta** son las variables que se pueden contar con números exáctos
- **continua** puede tomar cualquier valor dentro de un rango, por ejemplo 1.5
## Distribuciones discretas y para qué sirve cada una

| Distribución                  | Para qué sirve                                                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Binomial                      | Contar cuantos éxitos obtienes en varios intentos iguales, por ejemplo de 10 productos cuantos salen defectuosos.                          |
| Poisson                       | Contar cuántas veces ocurre algo en un tiempo o espacio fijo, por ejemplo cuantas llamadas recibe un call center en una hora.              |
| Hipergeométricas              | Como la binomial, pero Sacas cosas de un grupo y NO las devuelves.                                                                         |
| Binomial Negativa/ geométrica | Cuentan cuántos intentos necesitas hasta lograr el primer éxito, por ejemplo cuántas llamdas de ventas hago hasta lograr la primera venta? |
| Multinominal                  | Como la binomial pero hay más de dos resultados posibles, no solo éxito o fracaso                                                          |
## Distribuciones Continuas

| Distribuciones Continuas | Para qué sirven                                                                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Uniforme                 | Cuando todos los valores dentro de un rango son iguales de probables, por ejemplo un número al azar entre 1 y 10 |
| Exponencial              | Mide el tiempo que pasa entre eventos, cuanto tiempo entre una llamada y la siguiente.                           |
| Normal                   | La famosa campana, la mayoría de fenómenos naturales y sociales                                                  |
## Regresión y Correlación
### Correlación
Nos dice qué tan relacionadas están dos cosas, y en qué dirección. Va de -1 a 1.
- Cerca de +1, cuando una sube, la otra también sube.
- Cerca de -1, cuando una sube la otra baja.
- Cerca de 0, no hay relación clara entre ellas.
Horas de estudio y nota del examen suelen tener correlación positiva. Horas de sueño y errores cometidos suelen tener correlación negativa.
### Regresión
Es usar esa relación para predecir un valor a partir de otro, encuentras la línea que mejor se ajusta a los datos, y la usas para adivinar valores que no tenemos.
Si sabes que hay relación entre temperatura y ventas de helado, puedes usar la regresión para predecir "si mañana hacen 30°C, probablemente vendamos X helados".

**La diferencia clave (para no confundirlas):** correlación solo te dice **qué tan fuerte** es la relación. Regresión te da una **fórmula para predecir**.

**Unidad 1 — Estadística Descriptiva**

1. Un jefe gana Q200,000 y sus 9 empleados ganan Q4,000 cada uno. ¿Por qué la mediana representa mejor "lo típico" que el promedio en este caso?
2. ¿Para qué sirve la desviación estándar?
3. ¿Qué tipo de escala de medición usarías para "nivel educativo" (primaria, secundaria, universidad)?

**Unidad 2 — Probabilidades**

4. Te dicen: "de 1,000 productos fabricados, 20 salieron defectuosos, así que la probabilidad de defecto es 2%". ¿Qué enfoque de probabilidad es este: clásico, empírico o subjetivo?
5. ¿Cuál es la diferencia entre permutación y combinación?
6. Dos componentes eléctricos están conectados en paralelo. ¿Es más confiable o menos confiable que si estuvieran en serie?

**Unidad 3 — Distribuciones de Probabilidad**

7. Quieres saber cuántas llamadas recibe un call center en una hora. ¿Qué distribución usarías: Binomial o Poisson?
8. ¿Cuál es la diferencia entre una variable discreta y una continua?

**Unidad 4 — Regresión y Correlación**

9. ¿Cuál es la diferencia entre correlación y regresión?
10. Si la correlación entre dos variables es -0.9, ¿qué significa?

---

**Respuestas**

1. Porque el sueldo del jefe es un valor extremo que "infla" el promedio, mientras que la mediana no le afecta y refleja mejor lo que gana la mayoría.
2. Para saber qué tan dispersos (consistentes o inconsistentes) están los datos respecto al promedio.
3. Ordinal (tiene orden, pero no una distancia exacta entre categorías).
4. Empírico (se basa en datos históricos observados).
5. Permutación: el orden importa. Combinación: el orden no importa.
6. Más confiable — con paralelo, basta que uno de los dos funcione para que el sistema completo funcione.
7. Poisson (cuenta cuántas veces ocurre algo en un tiempo fijo).
8. Discreta: se puede contar con números exactos. Continua: puede tomar cualquier valor dentro de un rango.
9. Correlación mide qué tan fuerte es la relación entre dos variables. Regresión usa esa relación para predecir un valor.
10. Que hay una relación fuerte y negativa: cuando una variable sube, la otra baja de forma bastante consistente.