# Organizaciones básicas de archivos
Es la forma en que los registros de datos se estructuran físicamente dentro de un archivo. Es la forma en que se guardan los registros dentro de un archivo.
Un registro es un conjunto de datos relacionados. 
Por ejemplo, en un archivo de estudiantes:

| Carné | Nombre | Carrera    |
| ----- | ------ | ---------- |
| 1001  | Ana    | Sistemas   |
| 1002  | Luis   | Civil      |
| 1003  | María  | Industrial |

Cada fila es un **registro**.

La **organización del archivo** indica **cómo están acomodados esos registros en el disco**.

| Organización           | Cómo Funciona                                                                                            | Ventaja                                                             | Desventaja                                                             |
| ---------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Apilados               | Los registros se agregan simplemente al final, sin ningún orden                                          | Inserción rapidísima.                                               | Búsqueda lentísima, porque hay que revisar todo, uno por uno.          |
| Secuenciales           | Los registros se guardan ordenados según una clave, por ejemplo ID                                       | Búsqueda más eficiente que apilados si usas búsqueda binara.        | Insertar un registro nuevo en medio requiere reordenar/desplazar todo. |
| Secuenciales indexados | Igual que secuencial, pero además se mantiene un índice aparte que apunta a bloques específicos          | Reduce el tiempo de búsqueda sin perder orden físico.               | Hay que mantener el índice actualizado con cada cambio.                |
| Indexados              | Se crea un índice por cada atributo que se quiera consultar (no solo por clave principal)                | Permite búsquedas rápidas por cualquier campo, no solo uno.         | Mucho espacio extra - un índice completo por cada atributo.            |
| Multillave             | Permite tener varias claves de acceso distintas al mismo archivo, por ejemplo buscar por ID o por nombre | Flexibilidad de búsqueda por distintos criterios.                   | Más complejidad para mantener consistentes todas las llaves.           |
| Directos (Hash)        | Una una función hash sobre la clave para calcular directamente la posición física del registro.          | Acceso casi instantáneo (no hay que buscar, se calcula la posición) | Colisiones, dos claves distintas que calculan la misma posición.       |
# Sistemas de Archivos Reales
Son las implementaciones concretas que usan los sistemas operativos para organizar archivos en el disco

| Sistema | Usado en                   | Características Clave                                                                                                                                                   |
| ------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FAT     | Sistemas antiguos, USB, SD | El más simple y compatible, pero con limitaciones de tamaño de archivo/partición y si funciones avanzadas.                                                              |
| NTFS    | Windows Moderno            | Soporta archivos y particiones muy grandes, permisos de seguridad detallados por archivos/carpetas, journaling (tecnicas para proteger archivos por si ocurre un fallo) |
| EXT     | Linux                      | Similar en robustez a NTFS - journaling,  buen manejo de permisos, optimizado para el kernel de linux.                                                                  |
# Atributos, Indexación y Optimización
## Atributos de un archivo.
Son los metadatos que describen al archivo, más allá de solo su contenido:
- Nombre
- Tamaño
- Fecha de creación
- Permisos
## Indexación
Crear una estructura auxiliar que permite localizar datos sin recorrer todo el archivo. Se puede indexar por uno o varios campos, y es la base de por qué las búsquedas en sistemas reales son rápidas.

## Almacenamiento distribuido
Los datos se reparten entre **varios discos/servidores** en vez de vivir en un solo lugar — mismo concepto que ya vimos con Bases de Datos Distribuidas, aplicado ahora a nivel de archivos.
## Serialización
Convertir una estructura de datos en memoria (ej. un objeto) a un formato que se pueda **guardar en disco o enviar por red** (como una secuencia de bytes o texto), y luego reconstruirla de vuelta (deserialización).
# Operaciones básicas sobre un archivo
Son las acciones fundamentales que cualquier sistema puede realizar sobre un archivo, sin importar su organización interna.

| Operación    | Qué hace?                                                                             |
| ------------ | ------------------------------------------------------------------------------------- |
| **Crear**    | Genera un archivo nuevo                                                               |
| **Abrir**    | Prepara el archivo para ser usado                                                     |
| **Leer**     | recupera datos del archivo hacia la memoria del programa                              |
| **Escribir** | Envia datos desde el programa hacia el archivo                                        |
| Posicionar   | Mueve el "puntero" de lectura/escritura a una posicion especifica dentro del archivo. |
| Cerrar       | Libera los recursos que se utilizaron                                                 |
| **Eliminar** | Borra el archivo del sistema                                                          |
| Renombrar    | Cambia el nombre o la ubicacion del archivo                                           |
| Truncar      | Reduce el tamaño del archivo.                                                         |
