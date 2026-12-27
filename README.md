# Tablero de Telemetría Crítica Industrial en Tiempo Real

Sistema de comunicación entre procesos (IPC) en C para un tablero de
telemetría industrial. Utiliza **memoria compartida POSIX**
(`shm_open` + `mmap`) y **semáforos POSIX** para transmitir métricas de
un compresor desde un **Sensor** (emisor) hacia un **Monitor**
(receptor), eliminando el overhead de llamadas al sistema y
transferencias de red.

## Arquitectura

Dos procesos independientes se comunican a través de un segmento de
memoria compartida POSIX (`/shm_telemetria_compresor`):

- **Sensor** (emisor): genera mediciones periódicas (temperatura,
  presión, vibración, RPM), las escribe en la memoria compartida y
  actualiza el estado.
- **Monitor** (receptor): mapea la misma memoria, lee los datos en
  tiempo real, valida su consistencia y muestra alertas de peligro.

+----------+ escribe (LOCK/UNLOCK) +-----------------------------+ lee (LOCK/UNLOCK) +----------+
| SENSOR | ------------------------> | Memoria compartida POSIX | --------------------> | MONITOR |
| (Emisor) | | /shm_telemetria_compresor | |(Receptor)|
+----------+ | struct TelemetriaCompresor | +----------+
| + sem_t mutex (pshared=1) |
+-----------------------------+


Aunque ambos procesos tienen espacios de direcciones virtuales
separados, el kernel mapea las mismas páginas físicas en ambos mediante
`mmap(MAP_SHARED)`. La escritura del sensor es visible de inmediato por
el monitor, sin copias intermedias ni syscalls de I/O por cada lectura.

## Métricas monitoreadas

Definidas en `include/common.h`:

| Campo | Tipo | Descripción |
|---|---|---|
| `numero_secuencia` | `uint64_t` | Contador monotónico de mediciones |
| `timestamp` | `time_t` | Marca temporal (epoch) |
| `anio`, `mes`, `dia` | `int` | Fecha desglosada |
| `hora`, `minuto`, `segundo` | `int` | Hora desglosada |
| `temperatura_cojinetes` | `float` | Temperatura de cojinetes (°C) |
| `presion_descarga` | `float` | Presión de descarga (bar) |
| `vibracion_axial` | `float` | Vibración axial (µm) |
| `velocidad_rpm` | `float` | Velocidad de giro (RPM) |
| `estado_alerta` | `int` | `0` = normal, `!= 0` = alerta |

Umbrales críticos (`include/common.h`):

| Constante | Valor | Significado |
|---|---|---|
| `TEMP_CRITICA` | 90.0 °C | Temperatura máxima antes de alerta |
| `PRESION_CRITICA` | 25.0 bar | Presión máxima antes de alerta |
| `VIBRACION_CRITICA` | 60.0 µm | Vibración máxima antes de alerta |
| `RPM_MINIMA` | 6000 | Velocidad mínima de operación |
| `RPM_MAXIMA` | 13000 | Velocidad máxima de operación |

## Sincronización

El acceso a la estructura compartida está protegido por un semáforo
POSIX binario *process-shared* embebido en el propio struct
(`sem_t mutex`, inicializado con `sem_init(&mutex, 1, 1)`).

En `include/common.h`:

```c
#define LOCK(t)   sem_wait(&(t)->mutex)
#define UNLOCK(t) sem_post(&(t)->mutex)

El emisor escribe todos los campos dentro de la sección crítica.

El monitor copia el struct completo dentro de la sección crítica y
luego procesa los datos fuera de ella.

Esto garantiza que el receptor siempre obtiene un snapshot consistente y
evita lecturas a medio escribir.

Modo sin sincronización
Definiendo SIN_SYNC en tiempo de compilación, LOCK/UNLOCK se
convierten en no-ops. Útil para comparar rendimiento o para tests que
no requieren consistencia:
cmake -DCMAKE_C_FLAGS="-DSIN_SYNC" ..


Validación en el monitor
El monitor realiza tres comprobaciones sobre cada snapshot:

Consistencia matemática: presion_descarga == 2 * temperatura_cojinetes
y vibracion_axial == 3 * temperatura_cojinetes. Si no se cumple, la
lectura se marca como corrupta.

Alertas críticas: si temperatura_cojinetes > TEMP_CRITICA o
estado_alerta != 0, se cuenta como alerta.

Mediciones únicas: se detectan por numero_secuencia para no
contar dos veces la misma lectura.

Requisitos
Linux (usa shm_open, mmap, sem_init, sigaction).

gcc o clang (C11).

cmake (>= 3.12) y make.

Bibliotecas librt y libpthread.

En Debian/Ubuntu:
sudo apt install build-essential cmake

Compilación
mkdir -p build && cd build
cmake ..
make
Genera dos ejecutables en build/:

sensor — proceso emisor

monitor — proceso receptor

Ejecución
Se necesitan dos terminales. Se recomienda lanzar primero el sensor, que
crea el segmento de memoria.

Terminal 1 — Sensor:
./build/sensor o ./sensor

Terminal 2 — Monitor:
./build/monitor o ./monitor



Ambos procesos finalizan ordenadamente con Ctrl+C (SIGINT). Al
salir, el monitor imprime un resumen de auditoría y el sensor libera el
segmento con shm_unlink.

<!-- TODO: verificar con sensor.c que el orden de limpieza sea exactamente sem_destroy -> munmap -> close -> shm_unlink, y que el sensor imprima el mensaje de inicio que se muestra abajo. -->
Salida esperada
Sensor (inicio):
[SENSOR] Iniciando proceso emisor de telemetría...
Monitor (al presionar Ctrl+C):
================================================================================================
RESUMEN DE MONITORIZACIÓN Y AUDITORÍA:
  Lecturas totales realizadas:     N
  Mediciones distintas capturadas: M
  Lecturas inconsistentes:         0 (0.0000%)
  Mediciones corruptas únicas:     0 de M
  Alertas de peligro detectadas:   0
================================================================================================


Limpieza de recursos
Ctrl+C en el sensor: sem_destroy, munmap, close, shm_unlink.

Ctrl+C en el monitor: munmap y close.

Si un proceso muere abruptamente, el segmento puede quedar en
/dev/shm. Se elimina con:
rm /dev/shm/shm_telemetria_compresor


Estructura del proyecto:
.
├── CMakeLists.txt
├── README.md
├── include/
│   └── common.h          # struct TelemetriaCompresor, umbrales, LOCK/UNLOCK
└── src/
    ├── sensor.c          # productor: escribe telemetría en la SHM
    └── monitor.c         # consumidor: lee, valida y reporta



Licencia
Uso académico / educativo.
