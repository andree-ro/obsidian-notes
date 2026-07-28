**Modelar** es crear una representación simplificada de un sistema real.
**Simular** Es ejecutar ese modelo para estudiar el comportamiento del sistema sin tocarlo en la realidad.
Un arquitecto hace una maqueta de un edificio antes de construirlo. La maqueta es el modelo. Probar cómo se vería con diferentes materiales es la simulación.
# Fundamentos Teóricos
**Sistema** Conjunto de elementos que interactúan entre si para lograr un todo.
**Modelo** Representación simplificada de un sistema real.
**Simulación** Ejecución del modelo en el tiempo para observar su comportamiento
**Variable** Elemento que cambia dentro del sistema.
**Parámetro** Valor fijo que define las características del sistema
**Estado** Condición del sistema en un momento dado.
## Por qué modelar y simular?
Simular un accidente de auto es más barato que chocar uno real. También probar un reactor nuclear en simulación antes de construirlo es más seguro. Simular 10 años de crecimiento de una empresa en minutos. Tampoco podemos experimentar con el clima real del planeta...entonces es bueno modelar y simular por:
- Costo
- Seguridad
- Tiempo
- Imposibilidad
# Proceso de Modelación
1. Definimos el problema -> qué queremos estudiar? Cuales son los límites del sistema?
2. Construimos el modelo -> Identificar variables, parámetros y relaciones entre ellos. 
3. Validar el modelo -> Verificar que el modelo se comporta como el sistema real.
4. Experimentar -> Correr la simulación con diferentes escenarios.
5. Analizar -> Interpretar resultados y tomar decisiones.
# Simulación de Eventos discretos
En una simulación de eventos discretos, el sistema cambio de estado solo en momentos específicos cuando ocurre un evento. 
Entre eventos NADA CAMBIA
**Ejemplos de eventos**
- Un cliente llega a la fila.
- Un servidor termina de atender
- Un paquete de red llega al router.
## Componentes clave

| Componente          | Qué es?                                                           |
| ------------------- | ----------------------------------------------------------------- |
| Entidad             | El objeto que influye por el sistema: cliente, paquete o proceso. |
| Evento              | Algo que ocurre en un momento específico y cambia de estado.      |
| Reloj de Simulación | Lleva el tiempo virtual de la simulación                          |
| Cola                | Donde las entidad esperan cuando el servidor está ocupado         |
| Servidor            | El recurso que atiende a las entidades.                           |
# Teoría de Colas
Estudia matemáticamente los sistemas donde hay espera. Es la base de la simulación de eventos discretos.
**Notación Kendall** Se usa para describir un sistema de colas:
![[Pasted image 20260629192542.png]]
**M/M/1** Es el más común
- M: Llegadas con una distribución aleatoria
- M: Servicio con distribución exponencial
- 1: Un solo servidor
# Simulación en Sistemas informáticos
En sistemas informáticos la simulación se usa para:
1. Simular el rendimiento/tráfico de red de una empresa antes de implementarlo.
2. Planificación de capacidad: Cuantos servidores necesito para atender X usuarios?
3. Análisis de cuellos de botella: Dónde se satura mi sistema primero?
4. Pruebas de estrés: Simular 10000 usuarios simultáneos en el ERP
## Herramientas de simulación

| Herramienta         | Para qué?                           |
| ------------------- | ----------------------------------- |
| Cisco Packet Tracer | Simular redes                       |
| GNS3                | Simular redes más complejas         |
| Arena               | Simular eventos discretos           |
| MATLAB/Simulink     | Simulación matemática y de sistemas |
### Aplicado a Empresa GT

> El administrador quiere saber si el servidor DHCP de Sede A puede manejar la carga de las 3 sedes.

**Modelación:**

- **Sistema:** Servidor DHCP
- **Entidades:** Solicitudes DHCP de hosts
- **λ (llegadas):** 10 solicitudes por minuto (estimado)
- **μ (servicio):** 15 solicitudes por minuto (capacidad del servidor)
- **Modelo:** M/M/1

**Cálculo:**

```
ρ = λ/μ = 10/15 = 0.67
```

Como ρ = 0.67 < 1 → el sistema es **estable** ✅

El servidor está al 67% de capacidad, tiene margen para crecer.

**¿Qué pasa si conectamos 50 dispositivos más en Sede C?**

```
λ = 15 solicitudes por minuto
ρ = 15/15 = 1.0
```

¡El sistema llega al límite! Habría que agregar otro servidor DHCP o aumentar la capacidad.