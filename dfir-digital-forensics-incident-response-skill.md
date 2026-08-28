---
name: dfir-digital-forensics-incident-response-skill
description: >
  Skill de análisis forense digital y respuesta a incidentes (DFIR). Análisis de memoria volátil con Volatility, artefactos de Windows (Prefetch, Amcache, MFT, Event Logs), triaje forense en Linux y reconstrucción de líneas temporales de intrusión. Temas principales: dfir, forensics, volatility, prefetch, amcache, memory, timeline, artifacts.
---

# Digital Forensics & Incident Response (DFIR)

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Ciclo de Vida de Respuesta a Incidentes (NIST SP 800-61) | Fases de Preparación, Detección y Análisis, Contención, Erradicación, Recuperación y Lecciones Aprendidas. Cadena de custodia y orden de volatilidad. |
| 2 | Forense de Memoria Volátil con Volatility 3 | Técnicas de análisis de volcados de RAM: inspección de árbol de procesos (`pslist`, `pstree`), detección de inyección de código (`malfind`), sockets de red (`netscan`) y extracción de módulos (`dlllist`). |
| 3 | Artefactos de Ejecución y Persistencia en Windows | Análisis de artefactos clave: Prefetch files (`.pf`), Amcache.hve, Shimcache (AppCompatCache), Master File Table ($MFT), USN Journal y registros del visor de eventos. |
| 4 | Triaje Forense y Líneas de Tiempo (Super Timelines) | Recolección rápida de evidencias en endpoints en vivo (KAPE, Velociraptor), creación de super-timelines con Plaso/Log2Timeline y correlación temporal de intrusiones. |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| dfir | 1, 4 |
| forensics | 1, 2, 3 |
| volatility | 2 |
| memory | 2 |
| prefetch | 3 |
| amcache | 3 |
| timeline | 4 |
| kape | 4 |
| nist | 1 |

---

# Contenido completo

## Capítulo 1: Ciclo de Vida de Respuesta a Incidentes

El análisis forense digital y la respuesta a incidentes siguen estándares rigurosos (como NIST SP 800-61 r2 e ISO/IEC 27037) para garantizar la validez legal y técnica de los hallazgos.

### Orden de Volatilidad (RFC 3227):
1. Registros de CPU y memoria caché.
2. Memoria RAM (tablas de enrutamiento, conexiones activas, procesos en memoria).
3. Estado de la red y almacenamiento temporal.
4. Medios de almacenamiento no volátil (discos duros, SSD).
5. Medios extraíbles y copias de seguridad remotas.

### Cadena de Custodia:
Documentación continua de quién recolectó la evidencia, fecha/hora exacta, hash criptográfico inicial (SHA-256) antes y después de cualquier procedimiento, y control estricto de acceso.

---

## Capítulo 2: Forense de Memoria Volátil con Volatility 3

El análisis de memoria RAM permite identificar artefactos que no tocan el disco o que se ocultan a nivel de sistema de archivos.

### Plugins Esenciales de Volatility 3:
- **`windows.pslist` / `windows.pstree`**: Lista de procesos y relaciones padre-hijo (PPID/PID) para identificar spawnings anómalos.
- **`windows.psscan`**: Escaneo de bloques `EPROCESS` desvinculados de la lista doblemente enlazada para detectar procesos ocultos por rootkits.
- **`windows.malfind`**: Localización de regiones de memoria con permisos de lectura, escritura y ejecución (`PAGE_EXECUTE_READWRITE`) que contengan cabeceras PE o shellcodes inyectados.
- **`windows.netscan`**: Enumeración de sockets TCP/UDP abiertos y conexiones de red activas en el momento de la adquisición.
- **`windows.cmdline`**: Extracción de argumentos de línea de comandos de los procesos en ejecución.

---

## Capítulo 3: Artefactos de Ejecución y Persistencia en Windows

Los sistemas Windows almacenan múltiples artefactos que evidencian la presencia y ejecución de ejecutables, incluso si estos fueron eliminados del disco:

1. **Prefetch Files (`C:\Windows\Prefetch\*.pf`)**:
   - Registra el nombre del ejecutable, fecha/hora de las últimas 8 ejecuciones, contador de ejecuciones y lista de archivos/DLLs cargados en los primeros 10 segundos.
2. **Amcache (`C:\Windows\appcompat\Programs\Amcache.hve`)**:
   - Registro con información exhaustiva sobre ejecutables instalados o ejecutados, incluyendo SHA-1 del binario, fecha de compilación y ruta original.
3. **Shimcache (Application Compatibility Cache)**:
   - Almacenado en el Registro de Windows; rastrea la ruta completa del archivo, tamaño y timestamp de modificación de archivos binarios para propósitos de compatibilidad.
4. **Master File Table ($MFT) y USN Journal**:
   - Registra atributos `$STANDARD_INFORMATION` y `$FILE_NAME` (útil para detectar *timestomping* o manipulación de marcas de tiempo).

---

## Capítulo 4: Triaje Forense y Líneas de Tiempo

En incidentes de gran escala, el triaje rápido permite recolectar los artefactos más críticos en minutos antes de decidir la clonación completa bit a bit:

- **Herramientas de Triaje**:
  - **KAPE (Kroll Artifact Parser and Extractor)**: Automatización de recolección y parseo de artefactos forenses.
  - **Velociraptor**: Plataforma de respuesta a incidentes en tiempo real para consultas distribuidas mediante lenguaje VQL.
- **Construcción de Super Timelines**:
  - Integración cronológica de logs de eventos, timestamps de archivos ($MFT), registros web y actividad de usuario en una única línea temporal unificada con **Plaso / Log2Timeline** para reconstruir con precisión el punto de entrada y los movimientos laterales del adversario.
