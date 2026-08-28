---
name: mitre-attack-adversary-emulation-skill
description: >
  Skill de emulación de adversarios, modelado de amenazas avanzadas y mapeo de tácticas, técnicas y procedimientos (TTPs) bajo el framework MITRE ATT&CK para entornos de laboratorio y ciberrangos. Temas principales: mitre, attack, ttps, emulation, lolbins, persistence, privilege escalation, defense evasion.
---

# MITRE ATT&CK & Adversary Emulation Framework

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Fundamentos del Modelo MITRE ATT&CK | Estructura de matrices (Enterprise, Cloud, ICS/Mobile), taxonomía de tácticas (TA0001 a TA0040), técnicas y subtécnicas. Diferenciación entre emulación de adversarios y simulaciones genéricas. |
| 2 | Modelado de TTPs de Grupos Avanzados | Análisis del ciclo de vida de intrusiones complejas: Acceso Inicial, Ejecución, Persistencia, Evasión de Defensas, Acceso a Credenciales, Descubrimiento y Movimiento Lateral. |
| 3 | Living off the Land (LoLBins & GTFOBins) | Explotación conceptual y auditoría de binarios legítimos preinstalados en Windows (`certutil`, `wmic`, `powershell`, `mshta`, `rundll32`) y Linux (`find`, `awk`, `python`, `sudo`) para evasión. |
| 4 | Frameworks de Emulación Automatizada | Metodología de ejecución de pruebas atómicas en entornos controlados mediante Atomic Red Team, MITRE Caldera y Vectr para la validación de controles defensivos. |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| mitre | 1, 2, 4 |
| attack | 1, 2, 4 |
| ttps | 1, 2 |
| lolbins | 3 |
| gtfobins | 3 |
| caldera | 4 |
| atomic | 4 |
| persistence | 2 |
| evasion | 2, 3 |
| matrix | 1 |

---

# Contenido completo

## Capítulo 1: Fundamentos del Modelo MITRE ATT&CK

El framework **MITRE ATT&CK** (Adversarial Tactics, Techniques, and Common Knowledge) es la base de conocimiento curada globalmente sobre el comportamiento real de adversarios cibernéticos.

### Matrices Principales:
- **Enterprise**: Entornos tradicionales Windows, Linux, macOS, Active Directory, Redes y Cloud (AWS, Azure, GCP, Office 365).
- **ICS / OT**: Tecnologías operativas, sistemas de control industrial y protocolos SCADA.
- **Mobile**: Vectores dirigidos a plataformas Android e iOS.

### Taxonomía de Tácticas (Enterprise):
1. **Reconnaissance (TA0043)**: Recolección de información sobre el objetivo.
2. **Resource Development (TA0042)**: Infraestructura, cuentas y capacidades.
3. **Initial Access (TA0001)**: Vectores para ganar presencia en la red.
4. **Execution (TA0002)**: Ejecución de código malicioso o scripts.
5. **Persistence (TA0003)**: Mantenimiento del acceso ante reinicios y cambios de credenciales.
6. **Privilege Escalation (TA0004)**: Obtención de permisos de nivel superior (SYSTEM, root).
7. **Defense Evasion (TA0005)**: Evasión de mecanismos de detección (antivirus, EDR, SIEM).
8. **Credential Access (TA0006)**: Robo de contraseñas, hashes y tickets Kerberos.
9. **Discovery (TA0007)**: Exploración del entorno interno y servicios.
10. **Lateral Movement (TA0008)**: Salto de un sistema a otro dentro de la red corporativa.
11. **Collection (TA0009)**: Identificación y agrupamiento de datos de interés.
12. **Command and Control (TA0011)**: Comunicación remota con sistemas comprometidos.
13. **Exfiltration (TA0010)**: Extracción encubierta de datos fuera del perímetro.
14. **Impact (TA0040)**: Alteración, interrupción o destrucción de sistemas y datos.

---

## Capítulo 2: Modelado de TTPs de Grupos Avanzados

El modelado formal de amenazas complejas se basa en comprender no solo las herramientas aisladas, sino los procedimientos secuenciales de los grupos:

### Cadena de Fases en Entornos Controlados:
- **Spearphishing con Payload / Link (T1566.001/.002)**: Simulación de correos dirigidos con documentos que contienen macros o hipervínculos a páginas de clonación.
- **Inyección de Procesos (T1055)**: Inserción de código en el espacio de memoria de procesos legítimos (`svchost.exe`, `explorer.exe`) para enmascarar la ejecución.
- **Persistencia en Registro y Tareas Programadas (T1547 / T1053)**: Claves `Run`, servicios de Windows y `cron jobs` en Linux.
- **Dumping de Credenciales (T1003)**: Extracción de credenciales en memoria LSASS (`T1003.001`), Shadow Copies del archivo SAM/NTDS.dit (`T1003.002`) y credenciales guardadas en navegadores.

---

## Capítulo 3: Living off the Land (LoLBins & GTFOBins)

Las técnicas "Living off the Land" aprovechan utilidades binarias nativas firmadas por el fabricante del sistema operativo para evadir listas blancas de software y firmas antivíricas.

### LoLBins en Windows:
- **`certutil.exe`**: Diseñado para gestión de certificados, a menudo desviado conceptualmente para descargar archivos mediante parámetros como `-urlcache -split -f`.
- **`mshta.exe`**: Ejecutor de aplicaciones HTML (HTA) de Microsoft que permite procesar scripts embebidos en VBScript o JScript.
- **`rundll32.exe`**: Carga de funciones exportadas dentro de bibliotecas dinámicas (DLLs).
- **`wmic.exe` / `powershell.exe`**: Interacción profunda con WMI y ejecución sin interfaz gráfica (`-ExecutionPolicy Bypass -NoProfile -WindowStyle Hidden`).

### GTFOBins en Linux:
- **Binarios SUID**: Binarios legítimos configurados con permisos de ejecución como root (`find -exec`, `vim`, `less`, `awk`).
- **Capacidades de red nativas**: Uso de `curl`, `wget` y descriptores `/dev/tcp` para movimiento y exfiltración de telemetría.

---

## Capítulo 4: Frameworks de Emulación Automatizada

Para validar de forma cuantitativa y reproducible la postura defensiva, se utilizan frameworks en laboratorios aislados:

1. **Atomic Red Team**:
   - Biblioteca de pruebas atómicas mapeadas 1:1 con cada técnica de MITRE ATT&CK.
   - Scripts en PowerShell, Bash y Python diseñados para generar la telemetría exacta requerida por los analistas defensivos.
2. **MITRE Caldera**:
   - Plataforma de emulación automatizada de adversarios construida sobre el framework ATT&CK.
   - Ejecución de cadenas de operaciones complejas con agentes de prueba para medir el tiempo de detección (MTTD) y respuesta (MTTR).
3. **Vectr**:
   - Plataforma de seguimiento y reporte de ejercicios Purple Team para comparar las capacidades de detección reales frente a las técnicas evaluadas.
