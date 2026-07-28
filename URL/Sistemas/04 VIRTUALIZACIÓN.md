Virtualización es la tecnología que permite crear versiones virtuales de recursos físicos como servidores, almacenamiento, redes o SO.
**Idea central** En lugar de tener un servidor físico para cada cosa, un solo servidor físico puede comportarse como muchos servidores independientes
# Servidores Físicos vs Virtuales
## Servidores físicos (bare metal)
- Un servidor dedicado con su propio hardware.
- Un solo SO corre directamente sobre el hardware
- Si el servidor falla, todo lo que corre en él falla.
Con estos servidores el problema es que si una empresa tiene 5 servidores físicos pero cada uno usa solo el 15% de su capacidad. El 85% del hardware se está desperdiciando. La solución a esto es la virtualización...en ese mismo servidor poder correr los 5 servidores virtuales, aprovechando mucho más el hardware que tenemos. 
# Máquinas Virtuales VMs
Una máquina virtual es un software que emula un computador completo. Tiene su propio CPU virtual, RAM virtual, disco duro virtual y SO, pero todo corre sobre el hardware físico del servidor real.
## Componentes
**Hipervisor** Software que crea y gestiona las VMs. Es el corazón de la virtualización.
**Host** El servidor físico real que tiene el hardware.
**Guest** Cada máquina virtual que corre sobre el host.
## Tipos de Hipervisor

| Tipo              | Cómo funcionan?                                                      | Ejemplo            |
| ----------------- | -------------------------------------------------------------------- | ------------------ |
| Tipo 1 - Nativo   | Corre directamente sobre el hardware, sin SO base. Es más eficiente  | VMware, Hyper - V. |
| Tipo 2 - Hosteado | Corre sobre un SO existente. Menos eficiente pero más fácil de usar. | VirtualBox         |
**Analogía** El hipervisor es como un edificio de apartamentos. El edificio es el servidor físico, el administrador del edificio es el hipervisor, y cada apartamento es un VM independiente con sus propios muebles y reglas.
# Servidores en la Nube
La nube es vitualización a gran escala, ofrecida como servicio por terceros.

| Modelo                            | Qué dan?                                                       | Ejemplo                   | Analogía                                 |
| --------------------------------- | -------------------------------------------------------------- | ------------------------- | ---------------------------------------- |
| IaaS - Infrastucture as a service | Hardware virtual: servidores, almacenamiento, red.             | AWS                       | Te dan el territorio, uno construye.     |
| PaaS - Platform as a Service      | Plataforma para desarrollar apps sin gestionar Infraestructura | Google App Engine, Heroku | Nos dan la casa, uno la decora.          |
| SaaS - Softwere as a Service      | Software listo para usar                                       | Gmail, office.            | Me dan todo amueblado y listo para vivir |
## Tipos de Nube

| Tipo    | Qué es?                                                                                                                                                                                                       |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pública | Infraestructura compartida con otros clientes, cualquier persona o usuario puede usar el servicio pagando. AWS, Azure, Google cloud                                                                           |
| Privada | Infraestructura dedicada solo para la empresa, los servidores son exclusivos para la empresa y no se comparten con nadie más. La desventaja es que la empresa tiene que velar por el mantenimiento del mismo. |
| Híbrida | Combinación de pública y privada. Un banco guarda los datos de sus clientes en una nube privada por seguridad, pero su página web está en una nube pública para atender a miles de usuarios.                  |
# SO Virtualizados
Un SO virtualizado es un sistema operativo que corre dentro de una VM. No sabe que está virtualizado, se comporta exactamente igual que si corriera hardware real.
## Ventajas
- Podemos correr dos SO operativos diferentes en un mismo servidor físico.
- Si el SO se daña, solo afecta esa VM, no el resto.
- Podemos hacer snapshots: son fotografías del estado de la VM en un momento dado. Si algo sale mal, regresamos al snapshot anterior.
# Virtualización de Software y Hardware
## Virtualización de hardware
El hípervisor virtualiza los componente físicos: CPU, RAM, disco, red. Cada VM cree que tiene su propio hardware dedicado.

| Recurso Físico | Recurso Virtualizado         |
| -------------- | ---------------------------- |
| CPU físico     | vCPU - CPU virtual           |
| RAM física     | vRAM                         |
| Disco Físico   | vDisk (archivo .vmdk o .vhd) |
| Tarjeta de red | vNIC                         |
## Virtualización de Software
Se virtualiza solo una aplicación o entorno, no todo el SO. El ejemplo más moderno son los contenedores.

|              | Maquina Virtual    | Contenedor                     |
| ------------ | ------------------ | ------------------------------ |
| Qué incluye? | SO completo + app  | Solo la app y sus dependencias |
| Peso         | GB                 | Megabytes                      |
| Inicio       | Minutos            | Segundos                       |
| Aislamiento  | Total              | Parcial                        |
| Ejemplo      | VMware, VirtualBox | Docker, Kubernetes             |
# Escalamiento Vertical y Horizontal
## Vertical
Consiste en hacer más potente una sola maquina. Por ejemplo tengo un servidor con 2 cpu, 4 ram, 100 gb en disco...como ya no se da abasto, lo actualizamos con 4 cpu, 16 ram y 500 gb de disco. Es hacerle un upgrade al servidor/maquina que ya tenemos.
Las desventajas son:
- Tiene un límite. Llega un momento en que ya no puedes seguir agregando CPU o RAM.
- Si esa máquina falla, todo el servicio deja de funcionar.
## Escalamiento Horizontal
Consiste en agregar más máquinas para repartir el trabajo. Por ejemplo, al inicio tenemos 1 máquina virtual con 4 vCPU y 8 de RAM...Cuando aumenta la demanda en lugar de hacerla más potente agregamos otras maquinas virtuales:
- Máquina virtual 2
- Máquina virtual 3
- Máquina virtual 4
Ahora las cuatro trabajan al mismo tiempo....Normalmente se utiliza un balanceador de carga, que distribuye las solicitudes entre las maquinas.
# Aplicación a Empresa GT
SERVIDOR FÍSICO SEDE A
├── Hipervisor Tipo 1 (VMware ESXi)
│       ├── VM 1 → Servidor ERP (Linux)
│       ├── VM 2 → Servidor DHCP (Linux)
│       ├── VM 3 → Servidor de archivos (Windows Server)
│       └── VM 4 → Servidor de backup (Linux)

**Ventajas para Empresa GT:**

- Si el servidor ERP falla, solo esa VM se reinicia, las demás siguen funcionando
- Podés hacer snapshot del ERP antes de una actualización. Si algo sale mal, revertís en segundos
- Si necesitás más capacidad, agregás más RAM o vCPUs a la VM sin tocar el hardware
- 