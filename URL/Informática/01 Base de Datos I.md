Son un sistema que permite almacenar, organizar, gestionar y consultar información de manera eficiente. Las bases de datos son como una biblioteca digital donde los datos están ordenados para que sea fácil encontrarlos, modificarlos o analizarlos. 
Las bases de datos se manejan en la arquitectura **ANSI/SPARC** que tiene tres niveles (más adelante se hablara de esto)
# SGBD
Sistema de gestor de Bases de Datos, **Database Management System**. Es el Software encargado de administrar la base de datos, no es la base de datos...más bien es el programa que permite crear datos, guardar información, buscar datos, etc.
## Ejemplos de SGBD
Los más conocidos son:
- MySQL: Structured Query Language
- PostgreSQL
- Microsoft SQL Server
- Oracle Database
- SQLite
# Modelos de Base de Datos
Un modelo define cómo se almacenan y relacionan los datos.
## Modelo Jerárquico
Es el modelo más antiguo. Organiza la información como un árbol, existe el nodo principal llamado padre, cada padre tiene sus hijos, pero cada hijo solamente puede tener un padre. Es como se distribuyen las carpetas de Windows.

![[Pasted image 20260701170441.png]]
## Modelo de Red
El registro puede tener varios padres, por ejemplo el mismo empleado puede participar en varios proyectos.
![[Pasted image 20260701170532.png]]
Este es más flexible y permite relaciones muchos a muchos, pero es más complejo de diseñar y mantener.
## Modelo Relacional
Organiza la información mediante tablas (que es donde se almacenan los datos) y relaciones entre sí. 
### Elementos
- Tabla: es donde se almacena la información
- Fila/registro/tupla: Cada fila representa un registro completo
- Columna/atributo: Cada columna representa una característica.
- Llave Primaria: Es el campo que identifica de manera única cada fila.
- Llave Foránea: Es un campo que hace referencia a la clave primaria de otra tabla.
## Modelo Orientado a Objetos
Guarda información como objeto, similar al POO
## Modelo NoSQL
No utiliza únicamente tablas, este guarda información en formato tipo JSON. 
Es muy utilizado para Big Data y aplicaciones con grandes volúmenes de información.

# Arquitectura ANSI/SPARC

| Nivel      | Qué es                                                                                                                                 | Ejempo                                                                                                                       |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Externo    | Lo que ve el usuario según el rol que tiene dentro del sistema. Es como la interfaz para que el usuario final vea los datos.           | El mesero solo ve las órdenes de sus mesas asignadas; la cocina solo ve el nombre del platillo y su estado (pendiente/listo) |
| Conceptual | El modelo lógico completo, con todas las entidades y relaciones, sin pensar como se guardaran físicamente, aquí entra el diagrama E-R. | En la BD: Mesa, orden, plato, empleado, turno, cliente, relacionados entre si, con sus atributos.                            |
| Interno    | Cómo se guarda físicamente: archivos, índices, particiones, estructuras del disco.                                                     | El índice físico sobre NoOrden para buscar rápido una orden activa .                                                         |
# Modelo Entidad-Relación 
Es una herramienta utilizada para diseñar una base de datos antes de crearla. Su objetivo es representar de forma gráfica cómo se relacionan los datos del mundo real. Es un plano o dibujo de la base de datos antes de implementarla.
## Componentes
### Entidad
Es cualquier objeto, persona, lugar o cosa sobre la cual queremos almacenar información.
Su simbolo es un rectángulo.
+---------------+
|  ESTUDIANTE   |
+---------------+
### Atributo
Son características o propiedades de una entidad.
Se prepresenta mediante un óvalo.
        (Nombre)
            |
            |
+-------------------+
|   ESTUDIANTE      |
+-------------------+
## Atributos
- Simple: no puede dividirse, por ejemplo: sexo, salario.
- Compuesto: Puede dividirse en varias partes. Se puede dividir en sub-atributos, cada uno con significado propio.: Dirección(calle, zona, ciudad, país), nombre completo (primer nombre + apellido).
- multivaluado: Puede tener varios valores, por ejemplo una persona puede tener varios números de teléfono. Se representa con un óvalo doble.
- Derivado: Su valor se obtiene a partir de otro atributo. Por ejemplo la fecha de nacimiento -> edad, no es necesario guardar edad, ya que puede calcularse. El símbolo es un óvalo con línea punteada.

| Símbolo                        | Significado           |
| ------------------------------ | --------------------- |
| ▭ Rectángulo                   | Entidad               |
| ◇ Rombo                        | Relación              |
| ⭕ Óvalo                        | Atributo              |
| ◎ Óvalo doble                  | Atributo multivaluado |
| ⭕ (línea punteada)             | Atributo derivado     |
| Óvalo conectado a otros óvalos | Atributo compuesto    |
![[Pasted image 20260819172714.png]]
![[Pasted image 20260819172938.png]]
## Relaciones
Indican como interactúan las entidades. Por ejemplo un estudiante se inscribe en un curso, existen dos entidades:
- Estudiante
- Curso
La relación se representa mediante un rombo 
![[Pasted image 20260701172655.png]]
# Cardinalidad (Tipos de Relaciones)
La cardinalidad indica cuántos registros/filas/tuplas de una entidad pueden relacionarse con otra.
## Tipos de cardinalidad
### Uno a Uno (1:1)
Cada registro se relaciona únicamente con otro registro. Por ejemplo persona <-> pasaporte, cada pasaporte pertenece a una sola persona.
### Uno a muchos (1:N)
Una entidad puede relacionarse con muchas de otra. **Pero la segunda solo pertenece a una.**
Docente → Cursos, un docente puede impartir varios cursos.

DOCENTE -------- CURSO
1                               N

**En una relación 1:N, la clave foránea (FK) siempre va del lado de "muchos" (el hijo), apuntando a la clave primaria del lado de "uno" (el padre).**

**Ejemplo (hotel):** `Hotel (1) — Habitacion (N)` → un hotel tiene muchas habitaciones, pero cada habitación pertenece a un solo hotel.

- **Hotel** (el "1"): `HotelID (PK), Nombre, Direccion`
- **Habitacion** (el "N"): `HabitacionID (PK), NumeroHabitacion, HotelID (FK)` ← aquí va la llave foránea
### Muchos a Muchos (N:M)
Ambas entidades pueden tener muchas relaciones.
Estudiantes ↔ Cursos
Un estudiante puede recibir varios cursos y un curso puede tener varios estudiantes.
En bases de datos relacionales, esta relación **no se implementa directamente**. Se resuelve creando una **tabla intermedia** (por ejemplo, `Inscripción`).

ESTUDIANTE -------- CURSO
N                                   M

![[Pasted image 20260819174000.png]]

![[Pasted image 20260819174025.png]]

![[Pasted image 20260819174234.png]]

# Normalización
Es un proceso que se utiliza para organizar correctamente los datos de la base de datos, su objetivo es dividir la información en tablas bien estructuradas para evitar problemas y mejorar la organización de los datos.
Sirve para:
- Evitar la duplicación de información (redundancia)
- Evitar inconsistencias: es cuando un mismo dato tiene diferentes valores.
- Facilita las actualizaciones: Cuando está bien organizada los datos solo se modifican una vez
- Evitar pérdida de información: La normalización evita que al eliminar un dato no provoque la pérdida de otra información.
- Mejora el mantenimiento: Cada dato se almacena una sola vez, esto hace que la base de datos sea más sencilla de administrar y menos propensa a errores.
## Ejemplo

### Estado inicial (sin normalizar)

| NoOrden | Mesero | Mesa | Platillos   |
| ------- | ------ | ---- | ----------- |
| 101     | Ana    | 5    | Sopa, Pollo |
| 102     | Luis   | 3    | Ensalada    |
El problema es que la columna "platillos" guarda varios valores en una sola celda.
### 1FN — cada valor debe ser atómico y no tiene que haber grupos repetidos

| NoOrden | Mesero | Mesa | Platillo | precio |
| ------- | ------ | ---- | -------- | ------ |
| 101     | Ana    | 5    | Sopa     | 25     |
| 101     | Ana    | 5    | Pollo    | 45     |
| 102     | Luis   | 3    | Ensalada | 30     |
![[Pasted image 20260819180658.png]]


![[Pasted image 20260819180723.png]]

### 2FN — eliminar dependencia parcial de la clave
ahora cada dato debe depender de **toda la llave**, no solo de una parte de ella.
Aquí la clave es compuesta: `(NoOrden, Platillo)`. El precio **no depende de la orden**, depende solo del platillo. Eso es una dependencia parcial (depende de una parte de la clave, no de toda). Se separa:

**Orden_Detalle** (clave: NoOrden + Platillo)

| NoOrden | Mesero | Mesa | id_platillo |
| ------- | ------ | ---- | ----------- |
| 101     | Ana    | 5    | 1           |
| 101     | Ana    | 5    | 2           |
| 102     | Luis   | 3    | 3           |
**Plato** (clave: Platillo)

| id  | Platillo | Precio | CodCategoría | TipoImpuesto |
| --- | -------- | ------ | ------------ | ------------ |
| 1   | Sopa     | Q25    | ENT          | Exento       |
| 2   | Pollo    | Q45    | FUE          | Gravado      |
| 3   | Ensalada | Q30    | ENT          | Exento       |
Ahora si cambia el precio del Pollo, lo cambias **una sola vez**, en una sola fila.
### 3FN — eliminar dependencia transitiva
cada dato debe depender **directamente** de la llave, no depender de otro dato que a su vez depende de la llave.
Si a la tabla `Plato` tiene `CodCategoria` y `TipoImpuesto`depende de `CodCategoria` (no directamente del platillo), tengo una dependencia transitiva: `Platillo → CodCategoria → TipoImpuesto`. Se separa otra vez:
**Plato**

| id  | Platillo | Precio | id_CodCategoría |
| --- | -------- | ------ | --------------- |
| 1   | Sopa     | Q25    | 1               |
| 2   | Pollo    | Q45    | 2               |
| 3   | Ensalada | Q30    | 1               |


**Categoría**


| id  | NombreCategoría | TipoImpuesto | CodCategoría |
| --- | --------------- | ------------ | ------------ |
| 1   | Entrada         | Exento       | ENT          |
| 2   | Plato Fuerte    | Gravado      | FUE          |


Ahora `TipoImpuesto` vive en un solo lugar y no depende indirectamente de cada platillo individual.
### BCNF
toda columna que determine el valor de otra columna debe ser, ella misma, una llave candidata completa
Todo atributo que determina a otro debe ser clave candidata, por ejemplo si Mesero -> mesa (cada mesero tiene mesa fija en ese turno) pero Mesero no es la clave completa, hay que separar esa relacion en su propia tabla.
### 4FN
**se eliminan todas las dependencias multivaluadas** 
una tabla no puede contener **más de una dependencia multivaluada independiente** sobre la misma llave — es decir, dos conjuntos de valores que varían de forma independiente entre sí no deben convivir en la misma tabla.
Ningún atributo debe depender de forma independiente y multivaluada de la clave. Por ejemplo: Un `Empleado` tiene varios `Turnos` Y varios `Idiomas` — son hechos independientes; van en dos tablas separadas (`Empleado_Turno`, `Empleado_Idioma`), no combinados
![[Pasted image 20260819181240.png]]

![[Pasted image 20260819181403.png]]
### 5FN
Debe de estar en 4 y toda dependencia join viene implicada por llaves primarias, esto para que sea más fácil de hacer consultas y nuestras consultas sean optimas.
