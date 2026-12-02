# Avances de Persona 2 — JetCobot 280

Este directorio concentra el avance técnico de Persona 2 del equipo 07 — CapyTown, centrado en el JetCobot 280, la cámara USB, la detección de cubos y la preparación de la integración con las estaciones.

Fecha de consolidación: **2 de diciembre de 2026**.

## Estado general

| Área | Estado |
|---|---|
| Conexión y lectura del JetCobot | Probado en hardware |
| HOME personalizada | Definida como referencia |
| Calibración intrínseca de cámara 640×480 | Completada para esa configuración |
| Detección de cubos AprilTag 36h11 | Implementada para A, B, C y D |
| Localización 3D respecto a la cámara | Implementada; falta transformar a base del robot |
| Validación de escala del tag de 20 mm | Prueba dentro del criterio de 5 mm |
| Pose OBSERVACIÓN y lectura del tablero | Detección de 54/54 esquinas en una pose candidata |
| Eye-in-Hand | No validada; las capturas no tienen diversidad suficiente y el tablero se movió |
| Pick/place y gripper | Pendientes de validación física |
| Integración MQTT con supervisor/Race Control | Pendiente |

## Documentos

- [Visión y calibración del JetCobot](vision-jetcobot.md): entorno, poses, matriz de cámara, AprilTags, scripts y resultados.
- [Estaciones y flujo del reto](integracion-estaciones.md): disposición física, secuencia E1–E4 y estado de integración.
- [Pendientes y criterios de validación](pendientes-y-validaciones.md): próximos hitos y precauciones antes de mover o manipular.

## Código y evidencias originales

Los scripts de trabajo están actualmente en la Jetson, en `~/Grupo7 - S004/vision_p2/`, con subcarpetas `scripts/`, `config/` y `evidencias/`. Esta primera carga incorpora la documentación consolidada; **no reemplaza ni simula los archivos fuente**.

Para completar la publicación del código real deben copiarse desde la Jetson los scripts existentes, `config/cubos_apriltag.json`, `config/camara_calibracion.npz` y las evidencias seleccionadas. No se han creado versiones incompletas de esos archivos en este repositorio.

## Alcance y separación de responsabilidades

Esta carpeta documenta el trabajo de JetCobot/visión de Persona 2. No incorpora como propios los nodos del ROSCar ni modifica `pc-race/`, el contrato MQTT o el supervisor del curso. La integración entre esos componentes se describe como pendiente cuando aún no existe una prueba de extremo a extremo.