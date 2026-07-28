# Calidad del Software
Es el grado en que un programa cumple con los requisitos para los que fue creado y satisface las necesidades del usuario, funcionando correctamente, de forma segura y eficiente. Para ver la calidad del software hay diferentes tipos de pruebas:

## Pruebas

| TIpo de prueba          | Qué verifica                                                                | Ejemplo                                                                                                                   |
| ----------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Pruebas unitarias       | Una función o módulo de forma aislada                                       | Probar que la función `calcularTotalReserva()` calcula bien el precio para 3 noches, sin depender de nada más del sistema |
| Pruebas de integración  | Que varios módulos ya unidos funcionen bien juntos.                         | Verificar que el módulo `Reservas` y el módulo `Facturación` se comuniquen correctamente al generar una factura           |
| Pruebas de sistema      | El sistema completo, de principio a fin, como lo que usaría un usuario real | Simular el flujo completo: buscar habitación → reservar → pagar → recibir confirmación                                    |
| Pruebas de carga/estrés | Cómo se comporta el sistema bajo mucho volumen de uso simultáneo.           | Simular 5,000 personas reservando al mismo tiempo en semana santa, para ver si el sistema aguanta.                        |
## Revisiones formales
Reuniones estructuradas donde el equipo revisa el código o diseño antes de que llegue a producción, buscando errores de forma proactiva. 
## Aseguramiento de Calidad
Conjunto de actividades planificadas para garantizar que el software cumple estándares de calidad durante todo el desarrollo, no solo al final. Incluye las revisiones formales, las pruebas, y el seguimiento de métricas de calidad.
# Administración de la configuración
Es el proceso que controla y gestiona los cambios que ocurre en el software a lo largo de su vida - código, documentación, versiones - de forma ordenada y rastreable.
## Control de versiones
Sistema que guarda un historial de cambios de código, permitiendo saber quién cambió qué, cuándo, y poder regresar a versiones anteriores si algo sale mal.
## Control del cambio
Proceso formal para evaluar, aprobar y documentar cualquier modificación al sistema antes de aplicarla.

La diferencia entre ambas es que el control de versiones es una herramienta por ejemplo gitHub. El control de cambio es el proceso de gobernanza(decidir si un cambio se aprueba y cómo se gestiona su impacto)