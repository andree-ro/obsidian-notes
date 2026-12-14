# Jerarquía de Chomsky
Es una clasificación que organiza todos los lenguajes formales posibles en 4 niveles, según que tan restringidas son las reglas (gramática) que los generan, qué tipo de "maquina" se necesita para reconocerlos. Va de más simple a menos complejo.

| Tipo   | Nombre                                | Gramática                                 | Máquina que lo reconoce                                                                         |
| ------ | ------------------------------------- | ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Tipo 3 | Lenguajes regualares                  | Gramáticas regulares (reglas muy simples) | Autómata finito. Número finito de estados.                                                      |
| Tipo 2 | Lenguajes independientes del contexto | Gramáticas independientes del contexto    | Autómata de pila. Además de sus estados tiene una pila dónde puede apilar y desapilar simbolos. |
| Tipo 1 | Lenguajes sensibles al contexto       | Gramáticas sensibles al contexto          | Autómata linealmente acotado                                                                    |
| Tipo 0 | Lenguajes recursivamente enumerables  | Gramáticas sin restricciones              | Máquina de turing                                                                               |
Lo que hay que entender es que cada nivel es más potente y menos restringido que el anterior - todo lenguaje regular (tipo 3) también es independiente del contexto (tipo 2), pero no al revés. Es como círculos concéntricos: Tipo 3 está dentro de Tipo 2, que está dentro de Tipo 1, que está dentro de Tipo 0.
_Ejemplo para anclarlo:_ un lenguaje que solo verifica "esta palabra empieza con A y termina con B" es **regular** (Tipo 3) — un autómata finito simple lo reconoce sin problema. Pero un lenguaje que verifica "esta expresión tiene el mismo número de paréntesis que abren y que cierran, y pueden anidarse" **ya no es regular** — necesitas algo con "memoria" de cuántos paréntesis llevas abiertos (un autómata de pila, Tipo 2), porque un autómata finito no tiene forma de "contar" cuántos paréntesis van abiertos.
Esto es importante porque cada lenguaje de programación usan varios niveles a la vez.
# Lenguajes Regulares
Es el que necesita revisar la entrada de izquierda a derecha con un número fijo de estados.
## Expresiones Regulares (ER)
Son una notación compacta para describir patrones de texto, es un lenguaje corto para decir "qué cadenas son válidas".
### Operadores básicos
- **Concatenación** Unir símbolos en secuencia.
- **Unión** Una opción u otra. a | b significa "una a O un b"
- **Cerradura de Kleene** Cero o más repeticiones a*
## Autómata Finito Determinista AFD
Es una máquina que reconoce si una cadena pertenece a un lenguaje regular, revisándola símbolo por símbolo
## Autómata Finito No Determinista AFND
Igual que AFD, pero permite varias transiciones posibles para el mismo estado y símbolo. Es más flexible para diseñar, pero más "confuso" de ejecutar literalmente porque en un momento dado podrías estar en varios estados posibles a la vez.
# Estructura y Fases de un Compilador
Un compilador traduce código escrito en un lenguaje de alto nivel a código de bajo nivel, pasando por varias fases secuenciales, cada una con una responsabilidad específica. 
- **Análisis Léxico** divide el código fuente en tokens (unidades mínimas con significado).
- **Análisis Sintáctico** Verifica que esos tokens tengan la estructura correcta según el lenguaje.
- **Análisis Semántico** Verifica que la estructura tenga sentido lógico, tipos de datos correctos, variables declaradas antes de usarse etc.
- **Generación de código intermedio/final** traduce todo a instrucciones que la máquina puede ejecutar.
## Análisis Léxico
Es la primera fase, toma el código fuente como una simple secuencia de caracteres y la agrupa en unidades con significado.
- Lexema: Secuencia de caracteres: total, 123, +, if
- Token: Categoria a la que pertenece el lexema:
	- Identificador
	- Número
	- Operador
	- Palabra reservada
	- por ejemplo el lexema total corresponde al token "identificador", el lexema 123 pertenece al token "numero", el lexema if pertenece a "palabra reservada"
- Lookahead: mirar el siguiente carácter antes de decidir que token es. Es como leer una palabra y necesita ver la siguiente letra para saber que palabra es.
Imagine que el lexer está leyendo el código:

```
a < b
```

Lee este carácter:

```
<
```

En ese momento se pregunta:

> "¿Este símbolo es `<` o será `<=`?"

No puede saberlo todavía.

Entonces **mira el siguiente carácter**.
# Lenguajes Independientes del Contexto Tipo 2
Ya vimos que este nivel tiene una pila, porque maneja anidamiento, es exactamente el tipo de lenguajes que describe la estructura sintáctica de un lenguaje de programación.
## Gramáticas Independientes del Contexto GIC
Una gramática es un conjunto de reglas de producción que definen cómo se pueden construir cadenas válidas del lenguaje, a partir de símbolos.
### Componentes de una gramática
- **Simbolos terminales** Los elementos finales, reales, que aparecen en la cadena, +, id, (, ).
- **Símbolos no terminales** categorías abstractas que se pueden "expandir".
- **Reglas de producción** Cómo un no terminal se convierte en una combinación de terminales y o no terminales. 
## Análisis Sintáctico
Es la segunda fase de un compilador - toma la secuencia de tokens que entregó el análisis léxico, y verifica que estén organizados según las reglas del lenguaje de programación. El resultado es construir una secuencia de tokens.
## Análisis Semántico
Es la tercer fase, una vez que la estructura gramatical ya es correcta, el análisis semántico verifica que esa estructura tenga sentido lógico real.

_Ejemplo:_ `total = "hotel" + 5;` — gramaticalmente esto puede estar bien estructurado (identificador = texto + número), pero semánticamente es un error: no tiene sentido sumar un texto con un número directamente (según las reglas del lenguaje).

Vamos con algo mínimo — la expresión: `x = 5 + 3;`

### Fase 1 — Léxico (identifica las piezas)

| Lexema | Token         |
| ------ | ------------- |
| `x`    | IDENTIFICADOR |
| `=`    | ASIGNACIÓN    |
| `5`    | NÚMERO        |
| `+`    | SUMA          |
| `3`    | NÚMERO        |
| `;`    | FIN           |

**Qué hizo:** solo cortó el texto en piezas y les puso etiqueta. No sabe si esto tiene sentido, solo identificó qué es cada cosa.

### Fase 2 — Sintáctico (verifica el orden)

Revisa si la secuencia de tokens sigue el patrón esperado: `IDENTIFICADOR = NÚMERO + NÚMERO ;`

✅ **Aprueba**, porque ese es exactamente el orden válido de una asignación: identificador, igual, algo que sume dos números, punto y coma.

_Si la cadena fuera_ `x = + 5 3;` _(orden distinto), esta fase la **rechazaría** — aunque los tokens individuales sean válidos, el orden no respeta la gramática._

### Fase 3 — Semántico (verifica que tenga sentido lógico)

Consulta: ¿existe `x`? ¿de qué tipo es? Supongamos que `x` fue declarado antes como número (`int`).

✅ **Aprueba**, porque `5 + 3` da como resultado un número, y `x` también es un número — son compatibles.

_Si `x` hubiera sido declarado como texto, esta fase marcaría el error: "no puedes guardar un número en una variable de texto sin conversión"._
# Máquinas de turing
Es el modelo computacional más potente y menos restringido de toda la jerarquía - puede reconocer cualquier lenguaje que sea "computable" en absoluto. Tiene una cinta infinita de memoria donde puede leer, escribir, y moverse en ambas direcciones 
**Por qué importa conceptualmente:** es el modelo teórico que define **los límites de lo que una computadora puede calcular** — si algo no lo puede resolver ni una Máquina de Turing, no lo puede resolver ninguna computadora real tampoco (esto es la base de la teoría de la computabilidad).