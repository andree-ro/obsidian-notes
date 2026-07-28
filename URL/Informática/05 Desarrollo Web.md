#### Frontend vs. Backend

- **Frontend:** todo lo que el usuario ve e interactúa directamente en el navegador (la interfaz).
- **Backend:** la lógica que corre en el servidor, procesa datos y se comunica con la base de datos — invisible para el usuario.
#### DOM (Document Object Model)

Es la forma en que el navegador **representa el HTML como una estructura de objetos manipulable**. Gracias al DOM, JavaScript puede cambiar contenido, estilos o estructura de la página **sin recargarla**.

_Ejemplo:_ al hacer clic en "Agregar habitación al carrito", el DOM permite que aparezca esa habitación en la lista visualmente, sin refrescar toda la página.
#### Modelo de eventos

Mecanismo por el cual el navegador **reacciona a acciones del usuario** (clic, escribir, enviar formulario) ejecutando código específico para cada una.

_Ejemplo:_ al hacer clic en "Confirmar reserva", se dispara un evento que ejecuta la función de envío del formulario.

#### Modelo de cajas (Box Model)

Cómo CSS calcula el espacio real que ocupa un elemento: **contenido → padding → border → margin**, de adentro hacia afuera.

#### HTTP: métodos y códigos de estado

|Método|Para qué sirve|
|---|---|
|**GET**|Obtener/consultar información (ej. ver habitaciones disponibles)|
|**POST**|Crear algo nuevo (ej. crear una nueva reserva)|
|**PUT**|Actualizar algo existente por completo (ej. modificar todos los datos de una reserva)|
|**DELETE**|Eliminar algo (ej. cancelar una reserva)|

| Código        | Significa                                 |
| ------------- | ----------------------------------------- |
| **200**       | Éxito                                     |
| **201**       | Creado exitosamente                       |
| **400**       | Solicitud mal formada (error del cliente) |
| **401 / 403** | No autenticado / no autorizado            |
| **404**       | No encontrado                             |
| **500**       | Error del servidor                        |