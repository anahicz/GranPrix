# Estaciones — disposición física e integración

## 1. Disposición de trabajo

La disposición física de referencia registrada para el montaje es:

- Base del JetCobot: cuadrado rojo.
- Almacén: zona celeste.
- ROSCar: zona rosada.

Las poses `OBS_CARRO` y `OBS_ALMACEN` siguen pendientes de definir y validar físicamente. No deben tratarse como coordenadas listas para ejecutar.

## 2. Secuencia de piezas

La secuencia funcional acordada para las cuatro estaciones es:

| Estación | Operación esperada |
|---|---|
| E1 | Tomar la pieza A del almacén y cargarla en el carrito |
| E2 | Descargar A y cargar B |
| E3 | Descargar B y cargar C |
| E4 | Descargar C |

La secuencia requiere que el brazo y el carrito coordinen la pieza presente, la pieza entregada y el resultado de cada operación. La secuencia completa todavía no está validada de extremo a extremo.

## 3. Arquitectura del repositorio y contrato

El repositorio ya contiene:

- `pc-race/`: Race Control.
- `estacion/`: herramienta de AprilTag de laboratorio.
- `docs/arquitectura/00-contrato-mqtt.md`: contrato MQTT.
- `docs/arquitectura/02-jetcobot-estacion.md`: diseño del supervisor de estación y la aplicación del equipo.

Según la arquitectura documentada, el equipo implementa la estrategia de cambio en `app_equipo`; el supervisor del curso valida las solicitudes, gestiona estados y congela el brazo ante condiciones de seguridad. La estrategia no debe sustituir ni modificar el supervisor o el contrato del curso.

## 4. Diferencia entre diseño documentado y prototipo de laboratorio

El documento `docs/arquitectura/02-jetcobot-estacion.md` describe una decisión de diseño en la que el brazo no utiliza cámara. El trabajo experimental de Persona 2, en cambio, utiliza una cámara USB montada en el extremo del JetCobot para observar cubos.

Esta diferencia debe resolverse con el equipo y el responsable del contrato antes de integrar el prototipo. Esta documentación registra ambos hechos; no modifica silenciosamente la arquitectura aprobada.

## 5. Estado de comunicación

- La detección y localización de cubos en la Jetson son funciones locales.
- La transformación a coordenadas de la base del JetCobot todavía no está validada.
- La lógica de agarre, traslado y liberación no está validada físicamente.
- La integración de la estrategia del equipo con el supervisor y el flujo MQTT está pendiente.
- No se afirma que una solicitud de pit, una autorización de turno o una secuencia completa E1→E4 hayan sido ejecutadas con éxito.

## 6. Criterio de cierre de integración

La integración se considerará demostrada cuando se pueda repetir, con evidencias, el flujo de identificación de estación, localización de la pieza, autorización de la operación, agarre, traslado, liberación y confirmación de resultado, respetando el contrato y las protecciones del curso.