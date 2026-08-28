---
name: detection-engineering-threat-hunting-skill
description: >
  Skill de ingeniería de detección, threat hunting y telemetría defensiva. Creación de reglas Sigma, firmas YARA, monitorización con Sysmon/Auditd y análisis de anomalías en SIEM/EDR. Temas principales: sigma, yara, sysmon, auditd, hunting, siem, edr, telemetry, detection.
---

# Detection Engineering & Threat Hunting

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Fundamentos de Ingeniería de Detección | La Pirámide del Dolor (Pyramid of Pain) de David Bianco. Fuentes de telemetría: Sysmon, Windows Event Logs (4688, 4624, 7045), Linux auditd y logs de red (Zeek/Suricata). |
| 2 | Estandarización de Detecciones con Reglas Sigma | Sintaxis y estructura de reglas Sigma genéricas: campos de selección, modificadores, lógica booleana y conversión a plataformas SIEM (Splunk, Elastic, QRadar, Sentinel). |
| 3 | Firmas YARA para Detección de Patrones Binarios | Creación y optimización de reglas YARA para identificación de artefactos en memoria y disco: cadenas de texto, expresiones regulares, hashes y módulos PE/ELF. |
| 4 | Metodología de Threat Hunting Proactivo | Hipótesis de caza, análisis de desviaciones de línea base, detección de balizado C2 en tráfico de red y técnicas de living-off-the-land. |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| sigma | 1, 2 |
| yara | 3 |
| sysmon | 1, 2 |
| hunting | 4 |
| auditd | 1 |
| siem | 1, 2 |
| telemetry | 1 |
| edr | 1, 4 |

---

# Contenido completo

## Capítulo 1: Fundamentos de Ingeniería de Detección

La ingeniería de detección moderna traslada el foco desde los indicadores efímeros (como hashes de archivos o direcciones IP) hacia el análisis del comportamiento persistente.

### La Pirámide del Dolor (Pyramid of Pain):
- **TTPs (Tácticas, Técnicas y Procedimientos)**: El nivel más doloroso para el adversario si se detecta y mitiga.
- **Tools**: Herramientas y utilidades de software.
- **Network / Host Artifacts**: Nombres de servicios, llamadas a RPC, patrones de URI.
- **Domain Names**: Nombres de dominio dinámicos.
- **IP Addresses**: Direcciones IP (fácilmente intercambiables mediante proxys/VPNs).
- **Hash Values**: Hashes criptográficos (SHA256, MD5).

### Fuentes de Telemetría Clave:
- **Microsoft Sysmon**:
  - `Event ID 1`: Creación de procesos con línea de comandos completa y hashes.
  - `Event ID 3`: Conexión de red iniciada por un proceso.
  - `Event ID 7`: Módulo/DLL cargada en memoria.
  - `Event ID 8`: Creación de subprocesos remotos (`CreateRemoteThread`).
  - `Event ID 10`: Acceso a procesos (`ProcessAccess` hacia LSASS).
  - `Event ID 11 / 15`: Creación de archivos y creación de Alternate Data Streams (ADS).
- **Linux Auditd**: Monitoreo de llamadas al sistema (`execve`, `ptrace`, `setuid`), modificación de archivos críticos (`/etc/passwd`, `/etc/shadow`, `/etc/sudoers`).

---

## Capítulo 2: Estandarización de Detecciones con Reglas Sigma

Sigma es el estándar abierto de firmas de detección genéricas e interoperables para sistemas SIEM.

### Estructura de una Regla Sigma:
```yaml
title: Detección de Ejecución Sospechosa de Certutil con Descarga Remota
id: 5a7e6e78-9844-4861-b4f0-ec5e5a96f184
status: test
description: Detecta el uso de certutil.exe con flags de descarga (-urlcache / -split)
author: Security Team
references:
    - https://attack.mitre.org/techniques/T1105/
logsource:
    category: process_creation
    product: windows
detection:
    selection:
        Image|endswith: '\certutil.exe'
        CommandLine|contains:
            - '-urlcache'
            - '-split'
    condition: selection
falsepositives:
    - Tareas legítimas de validación de certificados por administradores.
level: high
tags:
    - attack.ingress_tool_transfer
    - attack.t1105
```

---

## Capítulo 3: Firmas YARA para Detección de Patrones Binarios

YARA permite describir patrones textuales y binarios en archivos o memoria RAM para clasificar artefactos y detectar código compilado hostil.

### Estructura Típica de Regla YARA:
```yara
rule Detection_Suspicious_Webshell_PHP {
    meta:
        description = "Identifica webshells PHP mediante patrones de ejecución dinámica de comandos"
        author = "SkillsClaude SOC"
        date = "2026-08-28"
        severity = "Critical"
    strings:
        $p1 = "<?php" nocase
        $f1 = "passthru(" nocase
        $f2 = "shell_exec(" nocase
        $f3 = "system(" nocase
        $f4 = "eval(base64_decode(" nocase
    condition:
        $p1 and (1 of ($f1, $f2, $f3, $f4)) and filesize < 500KB
}
```

---

## Capítulo 4: Metodología de Threat Hunting Proactivo

El *Threat Hunting* parte de la hipótesis de que las defensas preventivas han sido superadas y busca anomalías estadísticas en los registros de actividad:

1. **Definición de Hipótesis**:
   - *"¿Existen procesos hijos inusuales generados por servidores web (`w3wp.exe`, `httpd`, `nginx`)?"*
2. **Análisis de Desviaciones (Baselines)**:
   - Detección de procesos `powershell.exe` ejecutados por cuentas de servicio no interactivas.
   - Procesos que se ejecutan desde directorios temporales (`C:\Users\*\AppData\Local\Temp` o `/tmp`).
3. **Caza de Canales de Comando y Control (C2)**:
   - Análisis de entropía en peticiones DNS (detección de túneles DNS / DGA - Domain Generation Algorithms).
   - Detección de balizas (*beaconing*) periódicas mediante análisis de frecuencia de intervalos temporales (*jitter analysis*).
