Para entrar tengo que abrirlo desde 

> http://localhost:8069

Primero entramos a lo que es el modulo de conversaciones, lo que tenemos que hacer es ir al "home" que es lo que esta arriba a la izquierda que parece wafle. Ahi estan todos lo modulos que tenemos disponibles por el momento

![[Pasted image 20260623180017.png]]

Cuando lleguemos con un cliente de primero lo que tenemos que hacer es entrar a **contactos** para crear sus clientes, luego vamos a inventario para cargar sus productos y finalmente a **ventas** para hacer la primera cotizacion. Este es el flujo basico de toda implementacion.

# Contactos
En home presionamos contactos y nos desplegara una lista completa de todos los clientes que tenemos.

De primero nos muestra las vistas en formato "Kanvan" que muestra los registros como tarjetas visuales. Tambien estan las listas que muestra los registros en filas y columnas como una tabla. Tambien tenemos la vista de formulario, que nos muestra todos los datos de un solo registro en detalle. 
# Primer Cliente
Este es el primer paso con clientes reales, sentarnos con el duenio del negocio, y cargar todos sus clientes en el sistema.
Estando en "Contactos"
1. Precionar en nuevo. Llenamos los compas con la informacion del cliente. Los campos de abajo (contactos y direcciones, ventas y compras, facturacion, notas internas) son pestanas de informacion extra.
![[Pasted image 20260623181444.png]]
2. Guardamos los datos en la nube de arriba con una flechita.
# Productos e Inventario
Vamos a crear productos para venderlos a los clientes.
Para ingresar igual nos vamos a home y precionamos inventario, nos despliega la siguiente pagina: 
![[Pasted image 20260623182525.png]]
Hay 3 recuadros los cuales son:
1. Recepciones: mercadería que está por llegar de proveedores
2. Órdenes de entrega: productos que hay que enviar a clientes
3. Órdenes PDV: movimientos del punto de venta.
## Crear Productos
1. Le damos click a productos
2. En la ventana emergente le damos click a productos.
3. Clic en botón "nuevo" que está arriba a la izquierda
4. Llenamos los datos que tengamos que llenar
5. Guardamos
![[Pasted image 20260623183256.png]]

Ahi ya tenemos el producto creado, lo que tenemos que hacer ahora es lo siguiente y es agregarle stock a ese producto.
1. Le damos a "Actualizar cantidad"
2. Nos sale una ventana emergente que donde ingresaremos el stock. 
3. Le damos click a aplicar.
4. Verificar que en "a la mano" y "pronosticado" tengan la cantidad de stock que ingresamos
# Cotización
Ahora vamos a realizar una venta real.
1. Clic en Home
2. clic en ventas.
3. Clic en nuevo.
4. Se nos abre un formulario y llenamos con los datos que tenemos, al poner el nombre en automatico se llenan datos.
5. En vencimiento regularmente se pone 15 días despues o sea que la cotizacion esta habil por 15 días y los terminos de pago normalmente se pone 30 días, esto nos indica que nuestro cliente tiene 30 días para pagar después de recibir la factura.
6. Más abajo en "líneas de la orden" podremos agregar los productos que vamos a cotizar.
7. Clic en confirmar
8. Nos enviará a Orden de Venta
9. ahí le damos a crear factura y seleccionamos en "factura normal"
10. también podemos mostrar uns vista previa para ver como está la factura 
11. retrocedemos si es que nos metimos a vista previa 
12. clic en confirmar
13. Clic en registrar pago, me saltará una ventana donde 
14. ![[Pasted image 20260623190105.png]]
15. 