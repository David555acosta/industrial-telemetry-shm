# Tablero de Telemetría Crítica Industrial en Tiempo Real

Sistema de comunicación entre procesos (IPC) en C para un tablero de telemetría industrial. Utiliza **memoria compartida POSIX** (`shm_open` + `mmap`) y **semáforos POSIX** para transmitir métricas de un compresor desde un **Sensor (Emisor)** hacia un **Monitor (Receptor)**, eliminando el overhead de llamadas al sistema y transferencias de red.

## 🏗️ Arquitectura

El sistema se compone de dos procesos independientes que se comunican a través de un segmento de memoria compartida POSIX (`/shm_telemetria_compresor`):

- **Sensor (Emisor)**: genera mediciones periódicas (temperatura, presión, vibración, RPM), las escribe en la memoria compartida y actualiza el estado.
- **Monitor (Receptor)**: mapea la misma memoria, lee los datos en tiempo real, valida su consistencia y muestra alertas de peligro.
┌────────────────┐ escribe (LOCK/UNLOCK) ┌────────────────────────────────┐ lee (LOCK/UNLOCK) ┌────────────────┐
│ SENSOR │ ────────────────────────► │ Memoria Compartida POSIX │ ◄──────────────────── │ MONITOR │
│ (Emisor) │ │ /shm_telemetria_compresor │ │ (Receptor) │
│ │ │ struct TelemetriaCompresor │ │ │
└────────────────┘ │ + sem_t mutex (pshared=1) │ └────────────────┘

text

Aunque ambos procesos tienen espacios de direcciones virtuales separados, el kernel mapea las mismas páginas físicas en ambos mediante `mmap(MAP_SHARED)`. La escritura del sensor es visible de inmediato por el monitor, sin copias intermedias ni syscalls de I/O por cada lectura.

## 📊 Métricas monitoreadas

Definidas en `include/common.h`:

| Campo                    | Tipo     | Descripción                         |
|--------------------------|----------|-------------------------------------|
| `numero_secuencia`       | uint64_t | Contador monotónico de mediciones   |
| `timestamp`              | time_t   | Marca temporal (epoch)              |
| `anio, mes, dia, ...`    | int      | Fecha/hora desglosada               |
| `temperatura_cojinetes`  | float    | Temperatura de cojinetes (°C)       |
| `presion_descarga`       | float    | Presión de descarga (Bar)           |
| `vibracion_axial`        | float    | Vibración axial (µm)                |
| `velocidad_rpm`          | float    | Velocidad de giro (RPM)             |
| `estado_alerta`          | int      | `0` = normal, `≠0` = alerta         |

Umbrales críticos:

```c
#define TEMP_CRITICA       90.0f
#define PRESION_CRITICA    25.0f
#define VIBRACION_CRITICA  60.0f
#define RPM_MINIMA         6000.0f
#define RPM_MAXIMA         13000.0f
🔐 Sincronización
El acceso a la estructura compartida está protegido por un semáforo POSIX binario process-shared embebido en el propio struct (sem_t mutex, inicializado con sem_init(&mutex, 1, 1)).

En include/common.h:

c
#define LOCK(t)   sem_wait(&(t)->mutex)
#define UNLOCK(t) sem_post(&(t)->mutex)
El emisor escribe todos los campos dentro de la sección crítica.

El monitor copia el struct completo dentro de la sección crítica y luego procesa los datos fuera de ella.

Esto garantiza que el receptor siempre obtiene un snapshot consistente y evita lecturas a medio escribir.

🧰 Requisitos
Linux (usa shm_open, mmap, sem_init, sigaction).

gcc o clang (C11).

make y cmake (≥ 3.12).

Bibliotecas librt y libpthread.

En Debian/Ubuntu:

bash
sudo apt install build-essential cmake
🔨 Compilación
bash
make
Genera dos ejecutables:

sensor → proceso emisor

monitor → proceso receptor

Para limpiar los binarios:

bash
make clean
▶️ Ejecución
Se necesitan dos terminales. Se recomienda lanzar primero el sensor, que crea el segmento de memoria.

Terminal 1 — Sensor (Emisor):

bash
make run-sensor
# o directamente:
./sensor
Terminal 2 — Monitor (Receptor):

bash
make run-monitor
# o directamente:
./monitor
Ambos procesos finalizan ordenadamente con Ctrl+C (SIGINT). Al salir, el monitor imprime un resumen de auditoría y el sensor libera el segmento con shm_unlink.

📈 Salida esperada
Sensor:

text
[SENSOR] Iniciando proceso emisor de telemetría...
Sensor iniciado. Memoria mapeada en la dirección virtual 0x7f...
------------------------------------------------------------------------------------------------
 SECUENCIA | FECHA Y HORA         | TEMP (°C) | PRES (Bar) | VIB (µm) | RPM   | ESTADO
------------------------------------------------------------------------------------------------
         1 | 2025-XX-XX XX:XX:XX  |       0.0 |        0.0 |      0.0 |  9500 | NORMAL
         2 | 2025-XX-XX XX:XX:XX  |       1.0 |        2.0 |      3.0 |  9500 | NORMAL
...
Monitor (al presionar Ctrl+C):

text
================================================================================================
RESUMEN DE MONITORIZACIÓN Y AUDITORÍA:
  Lecturas totales realizadas:     N
  Mediciones distintas capturadas: M
  Lecturas inconsistentes:         0 (0.0000%)
  Mediciones corruptas únicas:     0 de M
  Alertas de peligro detectadas:   0
================================================================================================
🧹 Limpieza de recursos
Ctrl+C en el sensor: sem_destroy, munmap, close, shm_unlink → segmento eliminado del kernel.

Ctrl+C en el monitor: solo munmap y close.

Si un proceso muere abruptamente, el segmento puede quedar en /dev/shm. Se elimina con:

bash
rm /dev/shm/shm_telemetria_compresor
📂 Estructura del proyecto
text
.
├── Makefile
├── CMakeLists.txt
├── include/
│   └── common.h          # struct TelemetriaCompresor, umbrales, macros LOCK/UNLOCK
└── src/
    ├── sensor.c          # productor: escribe telemetría en la SHM
    └── monitor.c         # consumidor: lee, valida y reporta
