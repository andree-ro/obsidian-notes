# Tríada CIA
Todo en informática gira en torno a la tríada de la ciberseguridad.
**C - Confidencialidad** Solo accede la persona que debe y tiene permisos, por ejemplo los sueldos solamente los ve RRHH
**I - Integridad** La información no se altera sin autorización, por ejemplo un contrato no puede modificarse sin dejar rastro.
**A - Disponibilidad** La información está cuando se necesita, por ejemplo el ERP debe de estar disponible 24/7.
Todo ataque informático viola uno o más de estos principios. 
# Protección de datos
Proteger los datos significa garantizar que la información esté segura en todo momento, tanto cuando está almacenada como cuando viaja por la red.
Se divide en dos estados:
## Datos en reposo
Es cuando están almacenados en algún lugar, por ejemplo: disco, base de datos, USB. Y no se están transmitiendo en ese momento. Para proteger esto existen varias medidas:
- Se protegen con cifrado de disco, por ejemplo con BitLocker, VeraCrypt.
- Control de acceso a archivos y carpetas, esto protege los datos de usuarios que sí tienen acceso al equipo o a la red. Por ejemplo en una empresa hay una carpeta llamada "contabilidad" solo el departamento de contabilidad puede abrirla. Ventas y RRHH reciben un mensaje de "acceso de engado". Aquí no se está cifrando nada; simplemente se controla quién puede ver o modificar los archivos.
- Backups cifrados: Es una copia de seguridad, por ejemplo tenemos una base de datos importante, hacemos una copia de respaldo en un disco externo o en la nube. El problema es que si alguien roba el repaldo, podría leer toda la información. Por eso se recomienda que el backup también este cifrado.
## Datos en tránsito
Son los que están viajando por la red, el riesgo de esto es que alguien intercepte el tráfico mientras viaja.
Se protegen con lo siguiente:
- Con protocolos de cifrados: 
	- HTTPS: protege los datos entre nuestro navegador y un servidor web
	- SSH: Protege la administración remota de servidores y routers.
	- VPN: Protege todo el tráfico entre dos puntos de la red.
	- TLS: Es la tecnología de cifrado que utilizan HTTPS y muchos otros servicios.
## Técnicas de Protección de Datos

| Técnica            | Qué hace?                                                                   |
| ------------------ | --------------------------------------------------------------------------- |
| Cifrado simétrico  | Una sola llave para cifrar y descifrar. Por ejemplo AES                     |
| Cifrado Asimétrico | Llave pública para cifrar, llave privada para descifrar. Por ejemplo RSA    |
| Hashing            | Convierte datos en código irreversible. Para verificar integridad.          |
| Firma digital      | Verifica que un documento no fue alterado y también verifica quién lo firmó |
| Backup             | Copia de seguridad para recuperar datos ante pérdida o ataque.              |
# Control de Accesos
El control de accesos define quién puede hacer qué dentro de un sistema.
Se basa en 3 preguntas:
1. Quien sos? -> autenticación
2. Qué podes hacer? -> autorización
3. Qué hiciste? -> auditoría
A esto se le llama AAA
## Modelos de Control de Acceso

| Modelo             | Cómo funciona?                                               | Ejemplo                                                                                                                                       |
| ------------------ | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| DAC - Discrecional | EL dueño del recurso decide quién accede                     | El creador de un archivo define quien lo puede ver. Por ejemplo cuando creamos un word dentro de un drive, podemos decidir quién puede verlo. |
| MAC - Obligatorio  | El sistema define niveles de seguridad. El usuario no define | Sistemas militares, clasificado/secreto/top secret.                                                                                           |
| RBAC - Por roles   | El acceso depende del rol del usuario.                       | Un contador ve finanzas, un vendedor ve ventas...cada quién está en con su rol.                                                               |
**RBAC** Es el más usado en empresas y es el que se viene aplicando en el ejemplo que hemos venido viendo. Por ejemplo:
- Rol administración tiene acceso a RRHH y finanzas.
- Rol TI tiene acceso a servidores y configuración de red.
- ROl de ventas tiene solo acceso al CRM
## Factores de Autenticación
Hay tres factores 

| Factor           | Qué es?      | Ejemplo                 |
| ---------------- | ------------ | ----------------------- |
| Algo que sabemos | Conocimiento | Contraseña, PIN         |
| Algo que tenemos | Posesión     | Token, tarjeta, celular |
| Algo que somos   | Biometría    | Huella, cara, iris      |
**MFA - AUTENTICACIÓN MULTIFACTOR** Combina dos o más factores. Es lo más seguro y lo más usado hoy en empresas.
# Seguridad General de la Información
Tipos de amenazas más comunes:

| Amenaza           | Qué es?                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| Malware           | Software malicioso: virus, ransomware, spyware, troyanos                                                |
| Phishing          | Engaño para robar credenciales, generalmente por email                                                  |
| Man in the middle | El atacante intercepta comunicación entre dos partes                                                    |
| DoS/DDoS          | Saturar un servidor para dejarlo inaccesible                                                            |
| SQL Injection     | Insertar código malicioso en campos de entrada de una app                                               |
| Ransomware        | Es como secuestrar nuestra información, cifra nuestros datos/archivos y pide rescate para recuperarlos. |
Mecanismos de defensa

| Mecanismo                       | Qué hace?                                                                                                            |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Firewall                        | Filtra tráfico entrante y saliente según reglas                                                                      |
| IDS/IPS                         | Detecta, filtra y previere intrusiones de red. El IDS solamente detecta pero no actua. EL IPS si detecta y se actua. |
| Antivirus                       | Detecta y elimina malware                                                                                            |
| DMZ                             | Zona desmilitarizada, separa servidores públicos de la red interna.                                                  |
| Principios del menor Privilegio | Cada usuario solo tiene acceso a lo mínimo necesario                                                                 |
| Segmentación de Red             | VLAN´s para separar tráfico                                                                                          |
