Para este curso armaremos un caso general o básico para después ir moldeandolo dependiendo de nuestras situaciones...en este caso tenemos lo siguiente: 
- **Sede A:** 3 departamentos — Administración (30 hosts), TI (20 hosts), Ventas (25 hosts)
- **Sede B:** 3 departamentos — Administración (15 hosts), TI (10 hosts), Ventas (20 hosts)
- **Sede C:** 3 departamentos — Administración (10 hosts), TI (8 hosts), Ventas (12 hosts)
Aparte hay que saber que la sede A y la sede B están cerca y se pueden conectar por fibra, mientras que la cede C está muy lejos y no se puede conectar por medios físicos.
# Modelo OSI
Es un marco de referencia que divide la comunicación en la red en 7 capas. Cada capa tiene una responsabilidad específica y se comunica con la capa de arriba y la de abajo. 
En si es un marco de referencia donde nos explica como funcionan las redes en 7 capas. 


| Número | Capa            | Qué hace?                                                                                              | Unidad de Datos | Protocolos                                                                                                                                                                                                                       |
| ------ | --------------- | ------------------------------------------------------------------------------------------------------ | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 7      | Aplicación      | servicios que usan las aplicaciones del usuario (Gmail, navegador, WhatsApp).                          | Mensaje         | HTTP: Navegación web<br>HTTPS: Web segura<br>DHCP: asigna ip automáticamente.<br>SMTP: envío de correos electrónicos.<br>DNS: convierte nombres en IP                                                                            |
| 6      | Presentación    | Se encarga de que los datos se codifiquen, se compriman y cumplan un formato.                          | Mensaje         |                                                                                                                                                                                                                                  |
| 5      | Sesión          | Mantiene la comunicación entre dispositivos, abre, mantiene y cierra la sesión como una llamada.       | Mensajes        |                                                                                                                                                                                                                                  |
| 4      | Transporte      | Es como viajan los datos.<br><br>Correo electrónico: TCP<br><br>Stream: UDP                            | Segmentos       | TCP: Verifica que lleguen segmentos, los reordena si llegan desordenados.<br>UDP: envía datos, no verifica si llegaron, es más rápido.                                                                                           |
| 3      | Red             | ¿Cómo llego desde mi red hasta una red lejana? Direccionamiento ip y rutas. Aquí trabajan los routers. | paquetes        | IP: Direccionamiento lógico.<br>ICMP: es un diagnóstico que nos dice si dos dispositivos tienen comunicación ping<br>RIP: Protocolo de enrutamiento<br>OSPF: protocolo de enrutamiento moderno<br>EIFRP: enrutamiento con cisco. |
| 2      | Enlace de datos | Se encarga de la comunicación entre dispositivos conectados al mismo medio físico.                     | tramas          | Ethernet: tecnología LAN más utilizada.<br>ARP: convierte ip a MAC. <br>PPP: comunica punto a punto.                                                                                                                             |
| 1      | Física          | ¿Cómo represento físicamente los 0 y 1?Cables, señales electricas/opticas                              | Bits            |                                                                                                                                                                                                                                  |
#### Ejemplos

Cuando escribís `google.com` en tu navegador y presionás Enter:

- **Capa 7 (Aplicación):** Tu navegador genera una solicitud HTTP
- **Capa 6 (Presentación):** Se cifra con HTTPS/TLS
- **Capa 5 (Sesión):** Se abre una sesión entre tu PC y el servidor de Google
- **Capa 4 (Transporte):** TCP divide la solicitud en segmentos y asigna puertos (tu PC usa puerto aleatorio, Google usa puerto 443)
- **Capa 3 (Red):** Se agrega la IP de destino (Google) y la IP de origen (la tuya)
- **Capa 2 (Enlace):** Se agrega la dirección MAC de tu router
- **Capa 1 (Física):** Se convierte todo en señales eléctricas o luz y viaja por el cable/WiFi

En el servidor de Google el proceso es **inverso**: recibe bits → reconstruye la trama → extrae el paquete → etc., hasta que la aplicación recibe tu solicitud.

> **Escenario:** Un analista detecta que los usuarios de la empresa no pueden acceder al servidor web interno. El servidor está encendido y con IP asignada. ¿Cómo usás el modelo OSI para diagnosticar?

Se diagnostica **de abajo hacia arriba**:

- **Capa 1:** ¿Hay cable conectado? ¿Las luces del switch parpadean? → Sí ✔
- **Capa 2:** ¿El switch tiene la MAC del servidor en su tabla? → `show mac address-table` ✔
- **Capa 3:** ¿El servidor tiene IP correcta y el router sabe llegar a esa red? → `ping` y `show ip route` ✔
- **Capa 4:** ¿El puerto 80/443 está abierto y escuchando? → `netstat -an` ✗ ← **aquí está el problema**
- Resultado: el servicio web (Apache/Nginx) no está corriendo. No es problema de red, es de la aplicación.

Esto es exactamente lo que te pueden preguntar en el privado: _"Tenés este problema, ¿en qué capa está y cómo lo resolvés?"_

### 📝 Caso práctico integrador

> Una empresa tiene 3 sucursales conectadas por internet. Los usuarios de la sucursal A no pueden acceder al sistema ERP que está en la sucursal C. Los usuarios de la sucursal B sí pueden acceder sin problema.
> 
> **Preguntas:**
> 
> 1. ¿En qué capas del modelo OSI buscarías el problema?
> 2. ¿Qué herramientas usarías en cada capa?
> 3. ¿Qué diferencia el caso de la sucursal A vs la sucursal B te dice sobre dónde está el fallo?

Hay una pista clave que el caso te da y que no usaste del todo:

> _"La sucursal B sí puede acceder, la sucursal A no."_

Eso te dice que el servidor ERP **sí funciona**, porque B llega sin problema. Entonces el problema **no está en la sucursal C ni en el servidor**. El problema está **en el camino entre A y C**, o en la **configuración de la sucursal A**.

Eso elimina casi todo y te lleva directo a:

- **Capa 3 (Red):** ¿La sucursal A tiene la ruta correcta para llegar a C? ¿El router de A sabe a dónde mandar los paquetes? Aquí haría `traceroute` para ver dónde se corta el camino.
- **Capa 4 (Transporte):** ¿Hay un firewall o ACL bloqueando el puerto del ERP específicamente para la IP de la sucursal A?

**La respuesta completa sería:**

|Capa|Herramienta|¿Qué verificás?|
|---|---|---|
|Física|Vista física|Cables, luces del switch|
|Enlace|`show mac address-table`|MACs aprendidas en el switch|
|Red|`ping` + `traceroute`|¿Llegan paquetes de A a C?|
|Transporte|`telnet IP puerto`|¿El puerto del ERP responde?|
|Sesión/App|Logs del ERP|¿La sesión se rechaza por permisos?|

---

**La clave de nivel privado** es esa: usar las pistas del enunciado para **eliminar capas rápido** en vez de revisar todo. Como B funciona, ya sabés que el servidor está bien. Eso es pensamiento diagnóstico.

# Modelo TCP/IP

Este modelo se compone solamente de 4 capas, y aquí es como en realidad funcionan las redes, la diferencia con el modelo OSI es que el OSI es un marco de referencia teórico. 

| TCP/IP       | OSI                                    |
| ------------ | -------------------------------------- |
| Aplicación   | Capa aplicación, presentación y sesión |
| Transporte   | Transporte, 4                          |
| Internet     | Red, 3                                 |
| Acceso a red | enlace de datos y fisica, 2 y 1        |
La diferencia clave es:
- OSI: modelo teórico, sirve para diagnosticar y entender.
- TCP/IP: modelo real, es lo que realmente implementan los dispositivos.

# Protocolos de Red
Un protocolo es un conjunto de reglas que dos dispositivos acuerdan seguir para comunicarse. Es como un idioma en común.
Los más importantes son:

| Protocolo  | Capa | Qué hace?                                     |
| ---------- | ---- | --------------------------------------------- |
| HTTP/HTTPS | 7    | Navegación web. HTTPS es HTTP con cifrado TLS |
| DNS        | 7    | Traduce nombres a IPS. Google = 142.250.80.46 |
| DHCP       | 7    | Asigna IP´s automáticamente                   |
| FTP        | 7    | Transferencia de archivos                     |
| SSH        | 7    | Acceso remoto seguro a dispositivos.          |
| TCP        | 4    | Entrega confiable, verifica que todo llegue.  |
| UDP        | 4    | Entrega rápido, no verifica. Para streams.    |
| IP         | 3    | Direccionamiento y enrutamiento de paquetes.  |
| ICMP       | 3    | Mensajes de error y diagnostico. Es el píng   |
| ARP        | 2    | Traduce IP a dirección MAC                    |
### Handshake
Son son 3 pasos que siempre preguntan, esto es en la capa de transporte.
1. El cliente le dice al servidor que se quiere conectar
2. El servidor le dice al cliente acepto y confirmado
3. Cliente le dice al servidor, entendido, arrancamos.

# IPv4 vs IPv6
El IPv4 es el sistema de direcciones que usamos desde los 80s.
- Formato: 4 numeros separados por puntos 192.168.1.1
- Cada numero va de 0 a 255
- Da un total de 4,300 millones de direcciones
- El problema es que ya se agotó. El mundo tiene mas de 4 mil millones de dispositivos.
IPv6 está para resolver ese agotamiento.
- Formato: 8 grupos de 4 dígitos hexadecimales. 2001:0db8:85a3:0000:0000:8a2e:0370:7334
- Da 340 sextillones de direcciones, es infinito.
- Trae mejoras de seguriddad y eficiencia de enrutamiento.
## Clases de IPv4

| Clase | Rango del primer octeto | Uso                      |
| ----- | ----------------------- | ------------------------ |
| A     | 1 - 126                 | Redes muy grandes        |
| B     | 128 - 191               | Redes medianas           |
| C     | 192 - 223               | Redes pequeñas           |
| D     | 224 - 239               | Multicast                |
| E     | 240 - 255               | Reservado / experimental |
## Direcciones privadas
Estas no salen al internet, son para redes internas.

| Clase | Rango Privado                     |
| ----- | --------------------------------- |
| A     | `10.0.0.0` – `10.255.255.255`     |
| B     | `172.16.0.0` – `172.31.255.255`   |
| C     | `192.168.0.0` – `192.168.255.255` |

# Subneteo Fijo
**El subneteo se trabaja en la capa de red, o sea la capa 3**
Subnetear es dividir una red grande en redes más pequeñas. Esto sirve para:
- Organizar mejor los dispositivos
- Reducir el tráfico innecesario
- Aplicar seguridad por segmento (segmento es un subred)

Una dirección IPv4 tiene 32 bits divididos en dos partes:
- Parte de red: identifica la red
- Parte del host: identifica el dispositivo dentro de esa red.

**Mascara de subred** es la que define dónde termina la red y dónde empiezan los hosts.

| Máscara         | Notación CIDR | Hosts útiles |
| --------------- | ------------- | ------------ |
| 255.0.0.0       | /8            | + 16000000   |
| 255.255.0.0     | /16           | + 65000      |
| 255.255.255.0   | /24           | 254          |
| 255.255.255.128 | /25           | 126          |
| 255.255.255.192 | /26           | 62           |
| 255.255.255.224 | /27           | 30           |
| 255.255.255.240 | /28           | 14           |
| 255.255.255.248 | /29           | 6            |
| 255.255.255.252 | /30           | 2            |
**Fórmula**
Hosts útiles = 2ⁿ - 2    donde n = bits de host disponibles, Se restan 2 porque la primera IP es la **dirección de red** y la última es el **broadcast**

### Técnica para Subnetear:
1. Cuantos hosts necesito? Pues busco la potencia de 2 que lo cubra.
2. Calculo máscara: 32 menos los bits del host.
3. Identifico las 4 cosas importantes de cada subred:
	1. Dirección de red
	2. Primer host útil
	3. último host útil
	4. Broadcast

#### Ejemplo
Tengo la red 192.168.1.0 y necesito subnetear para 50 hosts.
1. Para 50 hosts necesito 6 bits porque 2⁶ = 64, y 64-2 = 62 hosts útiles. 
2. Ahora vemos la mascara: 32 - 6 = /26. Entonces la mascara es 255.255.255.192
3. Ahora identifico las 4 cosas importantes
	1. Red: 192.168.1.0
	2. Primer host: 192.168.1.1
	3. Último host: 192.168.1.62
	4. Broadcast: 192.169.1.63

#### Ejemplo complicado
- **Sede A:** 3 departamentos — Administración (30 hosts), TI (20 hosts), Ventas (25 hosts)
- **Sede B:** 3 departamentos — Administración (15 hosts), TI (10 hosts), Ventas (20 hosts)
- **Sede C:** 3 departamentos — Administración (10 hosts), TI (8 hosts), Ventas (12 hosts)

Vamos a usar la red `192.168.0.0/24` y subnetearla con **subneteo fijo**.

En subneteo fijo todas las subredes tienen el **mismo tamaño**, entonces buscamos el departamento más grande: **Administración Sede A con 30 hosts**.

**Paso 1:** 30 hosts → necesito 5 bits → 2⁵ = 32, y 32 - 2 = **30 hosts útiles** ✅ (justo)

**Paso 2:** Máscara → 32 - 5 = **/27** → `255.255.255.224`

**Paso 3:** Cada subred tiene bloques de **32 direcciones**. Entonces:

| Subred | Departamento    | Red           | Primer host   | Último host   | Broadcast     |
| ------ | --------------- | ------------- | ------------- | ------------- | ------------- |
| 1      | Sede A — Admin  | 192.168.0.0   | 192.168.0.1   | 192.168.0.30  | 192.168.0.31  |
| 2      | Sede A — TI     | 192.168.0.32  | 192.168.0.33  | 192.168.0.62  | 192.168.0.63  |
| 3      | Sede A — Ventas | 192.168.0.64  | 192.168.0.65  | 192.168.0.94  | 192.168.0.95  |
| 4      | Sede B — Admin  | 192.168.0.96  | 192.168.0.97  | 192.168.0.126 | 192.168.0.127 |
| 5      | Sede B — TI     | 192.168.0.128 | 192.168.0.129 | 192.168.0.158 | 192.168.0.159 |
| 6      | Sede B — Ventas | 192.168.0.160 | 192.168.0.161 | 192.168.0.190 | 192.168.0.191 |
| 7      | Sede C — Admin  | 192.168.0.192 | 192.168.0.193 | 192.168.0.222 | 192.168.0.223 |
| 8      | Sede C — TI     | 192.168.0.224 | 192.168.0.225 | 192.168.0.254 | 192.168.0.255 |
⚠️ **Problema:** nos quedamos sin espacio para la subred 9 (Sede C — Ventas). Aquí es donde el subneteo fijo muestra su debilidad: **desperdicia direcciones** porque todas las subredes son del mismo tamaño aunque tengan pocos hosts.

Eso nos lleva directo al siguiente tema: **VLSM** que resuelve exactamente ese problema.
# Subneteo Variable
Es que igual dividimos la red en subredes, con la diferencia de que ahora a cada subred le damos exactamente el tamaño necesario, ni más ni menos.
Aquí siempre comenzamos con la subred más grande y terminará con la más pequeña.
#### Ejemplo
### Aplicado a Empresa GT con VLSM

Primero ordenamos los departamentos de mayor a menor:

| #   | Departamento    | Hosts reales | Bits necesarios | Hosts útiles | Máscara |
| --- | --------------- | ------------ | --------------- | ------------ | ------- |
| 1   | Sede A — Admin  | 30           | 5 bits          | 30           | /27     |
| 2   | Sede A — Ventas | 25           | 5 bits          | 30           | /27     |
| 3   | Sede B — Ventas | 20           | 5 bits          | 30           | /27     |
| 4   | Sede A — TI     | 20           | 5 bits          | 30           | /27     |
| 5   | Sede B — Admin  | 15           | 4 bits          | 14           | /28     |
| 6   | Sede C — Ventas | 12           | 4 bits          | 14           | /28     |
| 7   | Sede B — TI     | 10           | 4 bits          | 14           | /28     |
| 8   | Sede C — Admin  | 10           | 4 bits          | 14           | /28     |
| 9   | Sede C — TI     | 8            | 4 bits          | 14           | /28     |

Ahora asignamos desde `192.168.0.0`:

| Subred | Departamento    | Red           | Primer host   | Último host   | Broadcast     | Máscara |
| ------ | --------------- | ------------- | ------------- | ------------- | ------------- | ------- |
| 1      | Sede A — Admin  | 192.168.0.0   | 192.168.0.1   | 192.168.0.30  | 192.168.0.31  | /27     |
| 2      | Sede A — Ventas | 192.168.0.32  | 192.168.0.33  | 192.168.0.62  | 192.168.0.63  | /27     |
| 3      | Sede B — Ventas | 192.168.0.64  | 192.168.0.65  | 192.168.0.94  | 192.168.0.95  | /27     |
| 4      | Sede A — TI     | 192.168.0.96  | 192.168.0.97  | 192.168.0.126 | 192.168.0.127 | /27     |
| 5      | Sede B — Admin  | 192.168.0.128 | 192.168.0.129 | 192.168.0.142 | 192.168.0.143 | /28     |
| 6      | Sede C — Ventas | 192.168.0.144 | 192.168.0.145 | 192.168.0.158 | 192.168.0.159 | /28     |
| 7      | Sede B — TI     | 192.168.0.160 | 192.168.0.161 | 192.168.0.174 | 192.168.0.175 | /28     |
| 8      | Sede C — Admin  | 192.168.0.176 | 192.168.0.177 | 192.168.0.190 | 192.168.0.191 | /28     |
| 9      | Sede C — TI     | 192.168.0.192 | 192.168.0.193 | 192.168.0.206 | 192.168.0.207 | /28     |

Y nos sobra desde `192.168.0.208` hasta `192.168.0.255` para futuras subredes o enlaces entre routers.
# VLAN´s
**Las VLAN se trabajan en la capa 2 que es enlace de datos**
Una VLAN significa Virtual Local Área Network. Es una forma de dividir lógicamente una red física en varias redes separadas. Sin necesidad de comprar hardware adicional. 
## Problemas que resuelve:
Sin las VLAN, todos los dispositivos conectados a un switch están en la misma red y se "escuchan" entre sí. Eso es un problema de:
- Seguridad, porque ventas puede ver el tráfico de administración.
- Rendimiento, porque el broadcast llega a todos aunque no lo necesiten
- Organización, porque no hay separación lógica por departamento. 
## Cómo funciona
Un switch normal conecta dispositivos físicamente. Un Switch con VLANs permite decirle "Los puertos 1 al 8 pertenecen a la VLAN 10, los puertos 9 al 16 a la VLAN 20, y los puertos 17 al 24 a la VLAN 30". Aunque todos estén en el mismo switch físico, no se pueden comunicar entre sí a menos que haya un router o switch de capa 3 en medio.
## Conceptos Clave

| Concepto                   | ¿Qué es?                                                                                            |
| -------------------------- | --------------------------------------------------------------------------------------------------- |
| **VLAN ID**                | Número que identifica la VLAN (1-4094)                                                              |
| **Puerto de acceso**       | Puerto que pertenece a una sola VLAN. Conecta dispositivos finales                                  |
| **Puerto troncal (trunk)** | Puerto que transporta tráfico de **múltiples VLANs**. Conecta switches entre sí o switch con router |
| **Etiquetado 802.1Q**      | Estándar que agrega una etiqueta a la trama para identificar a qué VLAN pertenece                   |
## Inter VLAN routing
Es el que decide si una VLAN puede hablar o no con otra VLAN.
Con VLANs → el ping **no llega**. Son redes separadas. Para que llegue, el paquete tiene que salir por el trunk al router, el router decide si lo permite, y lo devuelve por el trunk a la VLAN correcta.
### Router on a Stick
Es un solo cable físico entre el switch y el router, pero ese cable es un trunk que carga toda las VLANS.
El router crear subinterfaces, una por cada VLAN, cada subinterfaz tiene una IP que es el gateway (puerta de enlace) de esa vlan. Cuando un PC de VLAN 10 quiere hablar con VLAN 20, manda el paquete a su gateway, el router lo recibe, decide si lo permite, y lo reenvía a la subinterfaz de VLAN 20. 
Una ventaja es que solo necesitamos el cable y el router, una desventaja es que tenemos un cuello de botella.
### Switch Capa 3
Usamos un switch que tiene la capacidad de routing. Este switch puede enrutar entre VLANs internamente sin salir del router. 
Se configurar interfaces virtuales SVI
es más rápido porque el routing es interno o sea no sale del switch. La desventaja es que los switches de capa 3 son más caros.
# Enrutamiento
Es decir por dónde mando un paquete para que llegue a su destino. El router revisa la IP destino del paquete y consulta su tabla de enrutamiento para saber por cual interfaz mandarlo. 
## Enrutamiento estático ip route
El administrador manualmente le dice al router cada ruta.
**Ventajas**
- Simple de configurar en redes pequeñas
- Predecible, siempre usa la ruta que uno definió
- Menos consumo de recursos.
**Desventajas**
- Si una ruta cae, el router no busca alternativa automáticamente.
- En redes grandes es imposible de mantener manualmente.
## Enrutamiento Dinámico
Los routers se hablan entre sí y se comparten sus tablas de enrutamiento automáticamente. Si una ruta  cae entonces buscan otra automáticamente.

| Protocolo | Tipo            | ¿Cómo encuentra la mejor ruta?      |
| --------- | --------------- | ----------------------------------- |
| **RIP**   | Distance Vector | Cuenta saltos (máximo 15)           |
| **OSPF**  | Link State      | Calcula el costo por ancho de banda |
| **EIGRP** | Híbrido         | Combina velocidad, carga, delay     |

## RIP VS OSPF

|               | RIP                   | OSPF                     |
| ------------- | --------------------- | ------------------------ |
| Métrica       | Saltos                | Costo (ancho de banda)   |
| Límite        | 15 saltos máximo      | Sin límite práctico      |
| Velocidad     | Lento en convergencia | Rápido en convergencia   |
| Uso           | Redes pequeñas        | Redes medianas y grandes |
| Actualización | Cada 30 segundos      | solo cuando hay cambios  |
**Convergencia** = el tiempo que tardan todos los routers en tener la misma tabla de enrutamiento actualizada. OSPF converge mucho más rápido que RIP.
# ACL´s
Una ACL es básicamente un filtro de tráfico. Le decís al router "Este tráfico lo dejás pasar, este lo bloqueas". Esto se aplica en las interfaces del router y revisan cada paquete que pasa.
## ACL Estándar
- Solo revisa la IP de origen.
- No le importa destino, protocolo ni puerto.
- Numeración: 1 al 99
- Se aplica cerca del destino porque no sabe a dónde va el tráfico.
## ACL Extendida
- Revisa IP origen, IP destino, protocolo y puertos
- Mucho más especifica.
- Numeración del 100 al 199
- Se aplica cerca del origen para no desperdiciar ancho de banda.
## Regla de Oro
Todo lo que no esté explícitamente permitido, se bloquea. Eso es crítico porque si te olvidas de permitir algo entonces se bloquea.


Supongamos estas reglas de seguridad de la empresa:

1. Ventas **no puede** acceder a los servidores de TI
2. Administración **puede** acceder a todo
3. TI **puede** acceder a todo
4. Sede C **solo puede** acceder al ERP, nada más
