# Transacciones y Concurrencia
## Transacciones
Una transacción es un conjunto de operaciones que se tratan como una sola unidad indivisible. O se ejecutan todas o ninguna.
## Propiedades ACID

| Propiedad    | Qué garantiza                                                                    | Ejemplo                                                                                                                                                    |
| ------------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atomicidad   | Todo o nada                                                                      | Al reservar una habitación y corar el pago, si el cobro falla, la reserva también se cancela. No puede reservar sin pago.                                  |
| Consistencia | La BD pasa de un estado válido a otro estado válido                              | No puede quedar una habitación marcada como "disponible" y "ocupada" al mismo tiempo tras la transacción.                                                  |
| Asilamiento  | Transacciones simultáneas no se interfieren entre sí.                            | Si dos recepcionistas intentan reservar la misma habitación al mismo tiempo, el sistema procesa una primero sin que la otra vea datos a medio actualizar.+ |
| Durabilidad  | Una vez confirmada (commit), el cambio persiste aunque el sistema falle después. | Si el servidor se apaga un segundo después de confirmar una reserva, esa reserva no se pierde.                                                             |
## Recuperación de transacciones
Si una transacción falla a la mitad, el sistema debe poder deshacer (rollback) los cambios parciales para regresar a un estado consistente.
## Concurrencia
Ocurre cuando varios usuarios/procesos acceden a la BD al mismo tiempo. Sin control, esto genera problemas:
- Lectura sucia: Un proceso lee datos que otro proceso modificó pero aún no ha confirmado con commit. Si ese segundo proceso hace rollback, el primero trabajó con datos que nunca existieron realmente.
- Lectura no repetible: un proceso lee el mismo dato dos veces dentro de la misma transacción, y obtiene valores distintos porque otro proceso lo modifico en medio.
- Lectura fantasma: Un proceso ejecuta la misma consulta dos veces y la segunda vez aparecen filas nuevas que no estaban antes (otro proceso insertó datos en medio).
## Bloqueos
Mecanismo para evitar que dos transacciones modifiquen el mismo dato al mismo tiempo - una transacción "bloquea" el recurso mientras lo usa, y las demás deben esperar.
- Bloqueo compartido: varios pueden leer al mismo tiempo, nadie puede escribir.
- Bloqueo exclusivo: Solo uno puede leer/escribir, nadie más puede tocar el dato mientras tanto.
# Programación en Base de Datos
Es la capacidad de escribir lógica de negocio dentro del propio motor de base de datos, en vez de que esa lógica viva únicamente en la aplicación externa. 
## Procedimientos almacenados
Un bloque de lógica guardado dentro de la BD que ejecuta una serie de operaciones cuando se le llama. Este puede recibir parámetros y ejecutar múltiples pasos:
- validar
- insertar
- actualizar
## Funciones
Similar a un procedimiento, pero siempre retorna un valor y típicamente se usa dentro de una consulta, no como una acción independiente.
## Triggers
Un bloque de lógica que se ejecuta automáticamente cuando ocurre un evento específico en una tabla (INSERT, UPDATE, DELETE). El usuario no lo llama, más bien se dispara solo.
# Recuperación y Alta disponibilidad
## Tipos de fallos
- Hardware: disco dañado, corte de luz
- Software: bug, corrupción de datos.
## Respaldos
- Copias periodicas de la BD según una política de respaldos
## Recuperación basada en bitácora
El sistema guarda un registro de cada operación antes de ejecutarla; si algo falla, se usa ese log para reconstruir el estado correcto.
## Alta disponibilidad
Técnica para que el sistema esté funcionando el mayor tiempo posible.
- Redundancia: tener componentes duplicados. SI uno falla el otro toma su lugar.
- Replicación: Mantener copias sincronizadas de la BD en distintos servidores.
- Nube: Los proveedores cloud ofrecen alta disponibilidad.
