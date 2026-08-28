---
name: cyber-ranges-sandbox-architecture-skill
description: >
  Skill de diseño y arquitectura de ciberrangos, entornos de laboratorio aislados y sandboxing para análisis seguro de malware y ejercicios de simulación. Temas principales: cyber ranges, sandbox, inetsim, fakenet, cuckoo, cape, airgap, virtualization, containment.
---

# Cyber Ranges & Sandbox Architecture

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Principios de Diseño de Ciberrangos Seguros | Arquitectura de redes virtuales de prueba, segmentación física vs lógica (VLANs aisladas), entornos Air-Gapped y mecanismos de restablecimiento rápido (Snapshots). |
| 2 | Simulación de Servicios de Internet (INetSim & FakeNet-NG) | Interceptación y emulación de tráfico WAN: DNS falso, servidores HTTP/HTTPS simulados, respuestas SMTP/FTP automáticas para evitar que las muestras alcancen la red externa. |
| 3 | Sandboxing Automatizado (CAPE / Cuckoo Sandbox) | Despliegue de sistemas de detonación y análisis dinámico automatizado: monitoreo de llamadas a la API de Windows con hooks a nivel de usuario/kernel y generación de reportes JSON/PCAP. |
| 4 | Protocolos de Seguridad y Prevención de Evasión de Sandbox | Detección y mitigación de técnicas anti-análisis de malware (anti-VM, anti-debugging, delays temporales de sueño) y contención estricta de fugas de tráfico. |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| cyberrange | 1 |
| sandbox | 1, 3, 4 |
| inetsim | 2 |
| fakenet | 2 |
| cuckoo | 3 |
| cape | 3 |
| airgap | 1 |
| evasion | 4 |

---

# Contenido completo

## Capítulo 1: Principios de Diseño de Ciberrangos Seguros

Un **Cyber Range** (Ciberrango) es un entorno controlado, virtualizado y representativo de infraestructuras corporativas o industriales diseñado para la formación, evaluación de herramientas y ejercicios de simulación Red vs Blue Team.

### Arquitectura de Red Típica:
- **Red de Simulación (Target Network)**: Sistemas operativos de clientes (Windows 10/11) y servidores (Active Directory, Web, BD) que simulan la red de la organización.
- **Red de Control & Monitorización**: Servidores de telemetría (SIEM, EDR servers, Packet Sniffers) para registrar toda la actividad generada.
- **Segmentación Estricta**: Aislamiento completo de la red corporativa del operador o de internet mediante switches virtuales *Host-Only* o routers virtuales dedicados (ej. pfSense/VyOS).
- **Gestión de Estados (Snapshots)**: Capacidad de revertir instantáneamente cualquier máquina virtual a su estado limpio original tras la ejecución de una prueba.

---

## Capítulo 2: Simulación de Servicios de Internet (INetSim & FakeNet-NG)

Cuando se analizan artefactos o se ejecutan pruebas de adversarios en un entorno aislado, es crucial evitar que las conexiones salgan a la red pública pero permitir que el software crea que está conectado a internet.

### 1. INetSim:
- Suite de simulación de servicios de red en Linux (Debian/Ubuntu).
- Emula protocolos estándar: DNS (resolviendo cualquier consulta hacia la IP de la máquina de análisis), HTTP, HTTPS, FTP, SMTP, NTP, IRC y TFTP.
- Permite configurar respuestas HTTP personalizadas (archivos descargables, códigos 200 OK) para observar etapas de descarga secundarias.

### 2. FakeNet-NG:
- Herramienta orientada a sistemas Windows que redirige automáticamente todo el tráfico de red de la máquina huésped hacia un proxy local transparente sin alterar la configuración del adaptador.

---

## Capítulo 3: Sandboxing Automatizado (CAPE / Cuckoo Sandbox)

El análisis automatizado permite procesar cientos de artefactos sospechosos y extraer telemetría estructurada sin intervención manual constante.

### Flujo de Trabajo en CAPE Sandbox:
1. **Envío de Muestra (Submission)**: El analista o pipeline envía un ejecutable, script, macro o URL.
2. **Reversión y Restauración**: El hipervisor (KVM/QEMU o VirtualBox) restaura la máquina virtual de análisis a su snapshot limpio.
3. **Inyección de Agente y Detonación**: El monitor de CAPE inyecta ganchos en el proceso objetivo para registrar todas las llamadas a la API de Windows (`VirtualAllocEx`, `WriteProcessMemory`, `RegSetValueEx`).
4. **Captura de Red y Volcado de Memoria**: Se genera un archivo PCAP de todo el tráfico simulado y se extraen los binarios desempaquetados de la memoria RAM.
5. **Generación de Reporte**: Consolidación de IoCs, cadenas de texto, capturas de pantalla, reglas YARA coincidentes y mapeo directo con MITRE ATT&CK.

---

## Capítulo 4: Protocolos de Seguridad y Prevención de Evasión de Sandbox

El malware moderno incorpora mecanismos para detectar si se está ejecutando dentro de un entorno virtualizado o sandbox y abortar su ejecución:

### Técnicas Anti-Análisis Comunes:
- **Chequeo de Artefactos de VM**: Búsqueda de controladores de VMware/VirtualBox (`vboxguest.sys`, resoluciones de pantalla estándar, direcciones MAC de proveedores de virtualización).
- **Comprobación de Interacción Humana**: Verificación de movimientos de ratón, clicks o apertura de documentos recientes.
- **Sleep Timers Prolongados**: Pausas de ejecución de horas para agotar el tiempo límite del sandbox automatizado.

### Contramedidas en el Laboratorio:
- Configuración de hipervisores endurecidos con parches anti-detección (ocultación de marcas ACPI y CPUID).
- Aceleración temporal de llamadas a APIs de retardo (`Sleep`, `NtDelayExecution`) en el monitor del sandbox.
- Simulación de interacción mediante scripts de movimiento de ratón y apertura aleatoria de ventanas.
