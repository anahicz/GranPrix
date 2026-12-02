# JetCobot 280 — visión y calibración

## 1. Entorno de trabajo

- Plataforma: Jetson Nano con JetCobot 280.
- Puerto serial: `/dev/ttyUSB0`.
- Velocidad serial: `1 000 000` baudios.
- Librería `pymycobot`: versión 3.4.6.
- Cámara USB montada en el extremo del brazo.
- Resolución de trabajo: `640×480`.
- Carpeta de trabajo en la Jetson: `~/Grupo7 - S004/vision_p2/`.

Estructura existente:

```text
vision_p2/
├── config/
├── evidencias/
│   ├── calibracion_camara/
│   └── eye_in_hand/
└── scripts/
```

## 2. Referencia HOME

La pose HOME personalizada acordada para el JetCobot (J1–J6, grados) es:

```python
HOME = [0.87, 0.35, -1.05, -1.58, 0.79, -44.12]
```

No debe sustituirse por una pose de seis articulaciones en cero.

## 3. Calibración intrínseca de la cámara

Calibración realizada con 20 fotografías válidas, tablero de ajedrez con patrón de 9×6 esquinas internas (54 esquinas), cuadrados de 20 mm y resolución de 640×480.

Matriz intrínseca:

```text
[[971.60578815,   0,           291.43856337],
 [  0,           981.15217602, 250.93917288],
 [  0,             0,             1         ]]
```

Coeficientes de distorsión:

```text
[-0.543416810, 0.691654233, -0.0155955798, -0.000365405830, -0.725227063]
```

- RMS de calibración: **0.1941744647 px**.
- Error medio reportado: **0.0256540446 px**.
- Archivo resultante: `config/camara_calibracion.npz`.

La calibración se considera válida para esta cámara y resolución. No se debe reutilizar directamente en otra cámara, resolución o configuración óptica.

## 4. Identificación de cubos

Familia: `DICT_APRILTAG_36h11`.

El lado negro exterior del marcador de cada cubo es de **20 mm (`0.02 m`)**.

| ID AprilTag | Pieza |
|---:|---|
| 2 | A |
| 3 | B |
| 1 | C |
| 4 | D |

Configuración: `config/cubos_apriltag.json`.

No confundir los marcadores de cubos de 20 mm con los marcadores de estación del ROSCar, cuyo tamaño y uso son distintos.

## 5. Localización y validación métrica

`localizar_cubos.py` detecta los marcadores y calcula centro en píxeles, orientación en imagen y posición X/Y/Z respecto a la cámara mediante la calibración intrínseca.

La validación de escala se realizó con el cubo A:

| Medida | Resultado |
|---|---:|
| Tamaño real del tag | 20 mm |
| Distancia real lente–centro del tag | 265.00 mm |
| Distancia calculada | 266.63 mm |
| Error absoluto | 1.63 mm |
| Error porcentual | 0.61 % |
| Desviación reportada | 0.39 mm |
| RMS del marcador | 0.137 px |

La prueba cumple el criterio de error absoluto menor o igual a 5 mm para esa distancia y configuración. Esto no equivale todavía a validar las coordenadas en la base del robot.

## 6. OBSERVACIÓN

Se obtuvo una pose candidata desde la que el tablero aparece completo y se detectan sus **54/54 esquinas**. La verificación se ejecutó sin interfaz gráfica por las limitaciones de OpenCV/GTK en la sesión de Jetson.

Hay dos referencias de ángulos de OBSERVACIÓN en los registros consultados:

```text
Referencia registrada en un contexto de calibración:
[16.25, -5.18, 1.05, -61.34, 1.40, -38.32]

Valores presentes en el volcado de scripts de observacion.py:
[15.20, -5.00, 2.02, -60.20, 0.70, -38.32]
```

Por esa diferencia, la pose debe tratarse como **candidata y pendiente de consolidación contra el script y la lectura física vigente**. No se debe asumir que ambas listas son intercambiables.

## 7. Estado de Eye-in-Hand

La cámara está montada rígidamente en el extremo del JetCobot. Se exploró la calibración Eye-in-Hand para obtener la transformación entre cámara y efector.

- La sesión `sesion_20261021_131027` no representa seis poses distintas: las lecturas articulares/cartesianas eran repetidas.
- La sesión `sesion_20261021_141015` conserva capturas, pero las poses tienen poca diversidad geométrica.
- El tablero se movió entre capturas, por lo que la sesión no constituye una calibración Eye-in-Hand válida.
- En registros previos de `141015` se reportaron capturas con RMS 0.5417 px y 0.5439 px; un RMS bajo por sí solo no demuestra que la transformación sea válida.

**Decisión de trabajo vigente:** no usar la transformación Eye-in-Hand actual para ordenar movimientos del brazo. Mantener la observación desde una pose fija y resolver la transformación cámara→base mediante una referencia espacial conocida y validada, o repetir la calibración con el tablero inmóvil si se decide retomar Eye-in-Hand.

## 8. Scripts existentes en la Jetson

| Script | Función | Estado / límite conocido |
|---|---|---|
| `calibrar_camara.py` | Calibración intrínseca | Ejecutado; resultado guardado en `config/camara_calibracion.npz` |
| `observacion.py` | Verifica pose, abre cámara, detecta y filtra cubos | No mueve brazo ni gripper |
| `identificar_cubos.py` | Identifica cubos por ID AprilTag | No envía órdenes al brazo |
| `localizar_cubos.py` | Calcula pose 3D relativa a cámara | Aún no transforma a base del robot |
| `validar_distancia.py` | Compara distancia estimada con medida real | Prueba del cubo A documentada arriba |
| `capturar_eye_in_hand.py` | Registra datos de poses e imágenes del tablero | Capturas existentes no bastan para validar la transformación |
| `mover_eye_in_hand.py` | Secuencia de movimientos de prueba entre poses | Requiere revisión de seguridad y verificación de llegada antes de cada movimiento |
| `verificar_tablero.py` | Comprueba detección del tablero | 54/54 esquinas en la pose candidata |

Los archivos fuente completos permanecen en la Jetson. Este documento no sustituye su publicación en GitHub.