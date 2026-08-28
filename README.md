<div align="center">

# ⚡ SKILLS CLAUDE // CYBERSECURITY VAULT ⚡
### *The Ultimate Cyberpunk Knowledge Base for Autonomous Agents & Security Researchers*

![SkillsClaude Cyberpunk Banner](assets/images/banner.jpg)

[![Cyberpunk Aesthetic](https://img.shields.io/badge/Aesthetic-Cyberpunk%20%2F%20Neon-ff007f?style=for-the-badge&logo=cyberdefenders&logoColor=white)](https://github.com/murdok1982/SkillsClaude)
[![Security Level](https://img.shields.io/badge/Security-Red%20%26%20Blue%20%26%20Purple%20Team-00f0ff?style=for-the-badge&logo=target&logoColor=black)](https://github.com/murdok1982/SkillsClaude)
[![MITRE ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK%20%2F%20NIST-ffb800?style=for-the-badge&logo=shield&logoColor=black)](https://attack.mitre.org/)
[![Claude Skills](https://img.shields.io/badge/Claude-Agentic%20Skills%20(19)-7928ca?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/murdok1982/SkillsClaude)
[![License: MIT](https://img.shields.io/badge/License-MIT-39ff14?style=for-the-badge)](LICENSE)

<br/>

> 🧠 *"Wake up, Samurai. We have prompts to burn."*  
> **SkillsClaude** es un arsenal de **19 módulos de conocimiento especializado (Skills)** sobre ciberseguridad ofensiva, defensiva, emulación de adversarios bajo MITRE ATT&CK, ingeniería social, auditorías de Active Directory, infraestructura C2, ingeniería de detección, análisis forense (DFIR), ciberinteligencia (CTI), ingeniería inversa y redes industriales IT/OT, diseñados para ser indexados y consultados por **Claude**, **Antigravity** y agentes autónomos de IA.

</div>

---

## 📑 ÍNDICE DE NAVEGACIÓN

- [🌐 1. Protocol & Network Warfare](#-1-protocol--network-warfare)
- [📱 2. Mobile & Android Exploitation](#-2-mobile--android-exploitation)
- [🐧 3. Ring 0, Kernel Hooking & Malware Lab](#-3-ring-0-kernel-hooking--malware-lab)
- [🕵️‍♂️ 4. OSINT, Dark Web & Threat Intelligence](#-4-osint-dark-web--threat-intelligence)
- [🎭 5. Social Engineering & Human Risk Operations](#-5-social-engineering--human-risk-operations)
- [🐺 6. Active Directory & Enterprise Identity Security](#-6-active-directory--enterprise-identity-security)
- [📡 7. Command & Control (C2) Infrastructure & Red Team Governance](#-7-command--control-c2-infrastructure--red-team-governance)
- [🎯 8. Adversary Emulation & MITRE ATT&CK](#-8-adversary-emulation--mitre-attck)
- [🦉 9. Detection Engineering & Threat Hunting](#-9-detection-engineering--threat-hunting)
- [🔍 10. Digital Forensics & Incident Response (DFIR)](#-10-digital-forensics--incident-response-dfir)
- [🧪 11. Cyber Ranges & Sandbox Architecture](#-11-cyber-ranges--sandbox-architecture)
- [🏭 12. Industrial IT/OT & SCADA Defense](#-12-industrial-itot--scada-defense)
- [🐉 13. Offensive Pentesting & Kali Arsenal](#-13-offensive-pentesting--kali-arsenal)
- [📊 Matriz Completa de Habilidades (19 Módulos)](#-matriz-completa-de-habilidades-19-módulos)
- [📐 Plantilla para Nuevos Skills (`SKILL_TEMPLATE.md`)](#-plantilla-para-nuevos-skills)
- [🚀 Cómo Utilizar estos Skills con Claude / AI Agents](#-cómo-utilizar-estos-skills-con-claude--ai-agents)
- [⚠️ Manifiesto Ético & Disclaimer](#-manifiesto-ético--disclaimer)

---

## 🌐 1. PROTOCOL & NETWORK WARFARE

![Cyberpunk Network Hacker](assets/images/network_hacker.jpg)

### 🔹 [tcp-attacks-es-skill.md](tcp-attacks-es-skill.md)
* **Nombre de la Habilidad**: `tcp-attacks-es-skill`
* **Dominio**: Ataques y Vulnerabilidades en el Protocolo TCP/IP (SEED Labs).
* **Descripción Detallada**:
  Laboratorio integral paso a paso basado en SEED Labs para experimentar y auditar debilidades estructurales en la pila TCP/IP. Cubre la manipulación y forjado de paquetes a bajo nivel:
  - **SYN Flood Attack**: Saturación de la cola de conexiones semiabiertas (*half-opened backlog*) e implementación/análisis de mitigaciones con **SYN Cookies** y optimización de retries (`tcp_synack_retries`).
  - **TCP Reset (RST) Attack**: Inyección de paquetes `RST` con secuencia calculada para derribar sesiones TCP activas (ej. Telnet/SSH) en la misma LAN.
  - **TCP Session Hijacking**: Secuestro de sesiones TCP en vivo mediante inyección de payloads no autenticados en el flujo de datos.
  - **Reverse Shell Injection**: Técnicas de redirección de descriptores (`0<&1 2>&1`) y establecimiento de túneles bidireccionales con `nc` (Netcat) y scripts automatizados en **Python / Scapy**.

### 🔹 [aspectos-avanzados-de-seguridad-en-redes-modulo1-ataques-con-skill.md](aspectos-avanzados-de-seguridad-en-redes-modulo1-ataques-con-skill.md)
* **Nombre de la Habilidad**: `aspectos-avanzados-de-seguridad-en-redes-modulo1-ataques-con-skill`
* **Dominio**: Seguridad Avanzada en Redes y Ataques contra la Pila TCP/IP.
* **Descripción Detallada**:
  Tratado exhaustivo de vectores de ataque en las capas de red, transporte y aplicación:
  - **DNS Cache Poisoning & Spoofing**: Envenenamiento de respuestas DNS y manipulación de resolución de nombres en internet.
  - **ARP Spoofing / Man-in-the-Middle (MitM)**: Interceptación y enrutamiento malicioso de tráfico en capa de enlace.
  - **Fragmentación IP y Evasión**: Explotación del MTU, solapamiento de fragmentos (*Teardrop attacks*) y evasión de NIDS/Firewalls.
  - **Ataques ICMP & Smurf**: Inundación masiva de ancho de banda y degradación de servicios perimetrales.
  - **Vulnerabilidades de Software en Red**: Análisis de *Buffer Overflows* en la pila de ejecución y explotación de vulnerabilidades de formato de cadena (*format strings* con `%n`).

---

## 📱 2. MOBILE & ANDROID EXPLOITATION

![Cyberpunk Mobile Android](assets/images/mobile_android.jpg)

### 🔹 [ataques-en-dispositivos-android-un-analisis-sistematico-de-v-skill.md](ataques-en-dispositivos-android-un-analisis-sistematico-de-v-skill.md)
* **Nombre de la Habilidad**: `ataques-en-dispositivos-android-un-analisis-sistematico-de-v-skill`
* **Dominio**: Análisis Sistemático de Vulnerabilidades Críticas en Ecosistemas Android (2020–2025).
* **Descripción Detallada**:
  Revisión sistemática basada en la metodología PRISMA (Web of Science, IEEE) sobre vectores de amenaza modernos en Android:
  - **Gestión Inadecuada de Permisos**: Análisis de sobreprivilegios solicitados por APKs y abuso de componentes expuestos (`Activities`, `Services`, `Broadcast Receivers`).
  - **Validación de Entradas e Inyecciones**: Fallos en componentes híbridos (Cordova/React Native), fugas de datos mediante el portapapeles (*clipboard snooping*) y almacenamiento inseguro (`SharedPreferences` sin cifrar).
  - **Mitigaciones y Hardening**: Aplicación de cifrado robusto (AES-GCM / Keystore), autenticación biométrica segura, pinning SSL/TLS y auditorías mediante pruebas de penetración continuas.

### 🔹 [1584-ataque-a-celulares-v3-compressed-skill.md](1584-ataque-a-celulares-v3-compressed-skill.md)
* **Nombre de la Habilidad**: `1584-ataque-a-celulares-v3-compressed-skill`
* **Dominio**: Vectores de Malware Móvil, Troyanos Bancarios y Seguridad del Usuario.
* **Descripción Detallada**:
  Estudio técnico sobre la evolución del malware móvil y el fraude cibernético en smartphones:
  - **Taxonomía de Amenazas Móviles**: Troyanos bancarios, *Spyware* de monitorización sigilosa (ej. Pegasus tradecraft), *Ransomware* para móviles y *Adware* intrusivo.
  - **Ingeniería Social y Phishing Móvil**: Vishing, smishing y clonación de aplicaciones legítimas en tiendas oficiales y repositorios de terceros (*sideloading*).
  - **Vulnerabilidades Zero-Day & Rooting/Jailbreaking**: Riesgos de elevación de privilegios administrativos y pérdida del aislamiento de sandbox por el SO.

---

## 🐧 3. RING 0, KERNEL HOOKING & MALWARE LAB

![Cyberpunk Linux Kernel Neo Penguin](assets/images/linux_kernel.jpg)

### 🔹 [earriolstfm0620memoria-skill.md](earriolstfm0620memoria-skill.md)
* **Nombre de la Habilidad**: `earriolstfm0620memoria-skill`
* **Dominio**: Red Teaming, Linux Kernel Hooking & Técnicas Avanzadas de Persistencia.
* **Descripción Detallada**:
  Investigación de nivel de maestría enfocada en la arquitectura interna del Kernel de Linux y operaciones ofensivas de Red Team:
  - **System Call Interface (SCI) & Hooking**: Modificación encubierta de la tabla `sys_call_table`, interceptación de llamadas del sistema (`sys_read`, `sys_write`, `sys_getdents`) para ocultar procesos, archivos y conexiones de red.
  - **Rootkits en Espacio de Kernel (LKM)**: Carga y ejecución de módulos maliciosos en memoria protegida (Ring 0) evadiendo herramientas como `lsmod` y `/proc`.
  - **Escalada de Privilegios**: Explotación de comodines (*wildcards* en tareas cron), desbordamientos de búfer, binarios SUID y configuración indebida de `capabilities`.
  - **Persistencia Sigilosa**: Creación de backdoors residentes, manipulación de scripts de inicio (`systemd`, `rc.local`, cron jobs encubiertos).

### 🔹 [rafaherrerotfm1218memoria-skill.md](rafaherrerotfm1218memoria-skill.md)
* **Nombre de la Habilidad**: `rafaherrerotfm1218memoria-skill`
* **Dominio**: Análisis Dinámico y Emulación de Malware con Unicorn Engine.
* **Descripción Detallada**:
  Diseño e implementación de un entorno seguro de emulación de instrucciones de CPU para disección de binarios hostiles:
  - **Emulación con Unicorn Engine**: Ejecución controlada de código máquina x86/ARM sin permitir que el malware interactúe directamente con el hardware real o el SO anfitrión.
  - **Inspección de Registros y Memoria**: Monitoreo en tiempo real de registros (`EAX`, `EBX`, `RIP`, `EIP`), seguimiento del flujo de control y detección de técnicas de ofuscación/desempaquetado (*unpacking*).
  - **Análisis de Ransomware y Criptomineros**: Detección de patrones criptográficos y bucles matemáticos intensivos (cálculos de Fibonacci y hashing pesado).

### 🔹 [clase-60-windows-laboratoriodemalwarei-skill.md](clase-60-windows-laboratoriodemalwarei-skill.md)
* **Nombre de la Habilidad**: `clase-60-windows-laboratoriodemalwarei-skill`
* **Dominio**: Laboratorio Práctico de Desarrollo y Persistencia de Malware en Windows.
* **Descripción Detallada**:
  Práctica formativa para comprender el ciclo de vida de un artefacto malicioso en entornos Windows:
  - **Bombas Fork en C y Batch**: Agotamiento de memoria RAM y descriptores de procesos mediante bucles continuos de spawning (`system("start ...")`).
  - **Persistencia en el Registro**: Modificación forzada de `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` para autoarranque tras reinicio.
  - **Técnicas de Evasión y Atributos**: Camuflaje de ejecutables como `.bak`, auto-replicación cruzada y asignación de atributos de sistema y solo lectura (`+h +r +s`) para dificultar su eliminación manual.

---

## 🕵️‍♂️ 4. OSINT, DARK WEB & THREAT INTELLIGENCE

![Cyberpunk OSINT Investigator Raccoon](assets/images/osint_investigator.jpg)

### 🔹 [ebook-metodologia-osint-para-investigar-en-internet-skill.md](ebook-metodologia-osint-para-investigar-en-internet-skill.md)
* **Nombre de la Habilidad**: `ebook-metodologia-osint-para-investigar-en-internet-skill`
* **Dominio**: Metodología Profesional de Inteligencia en Fuentes Abiertas (OSINT).
* **Descripción Detallada**:
  Manual completo para investigadores digitales, analistas de ciberinteligencia y peritos informáticos:
  - **Capas de la Red**: Estrategias de investigación en Surface Web (5%), Deep Web (90%) y Dark Web (redes .onion/Tor, I2P).
  - **Entorno Seguro de Investigación**: Uso de VPNs multicapa, perfiles ficticios (*sockpuppets*), máquinas virtuales aisladas y gestión de identidades encubiertas.
  - **Técnicas Avanzadas de Búsqueda (Google Dorking)**: Operadores booleanos avanzados, búsqueda semántica, búsqueda por voz y búsqueda inversa de imágenes.
  - **Extracción de Evidencias Digitales**: Análisis de metadatos EXIF en fotografías, trazado y geolocalización IP (herramientas como Grabify/IPlogger) y estructuración de **Informes de Inteligencia** de valor pericial.

### 🔹 [black-hat-hacking-in-a-foreign-language-a-skill.md](black-hat-hacking-in-a-foreign-language-a-skill.md)
* **Nombre de la Habilidad**: `black-hat-hacking-in-a-foreign-language-a-skill`
* **Dominio**: Threat Intelligence & Guía del Ecosistema Hacker Ruso (Black Hat Briefings).
* **Descripción Detallada**:
  Investigación de inteligencia sobre el cibercrimen organizado y foros underground:
  - **Terminología y Glosario Cyber Underground**: Análisis del vocabulario utilizado en foros rusos (*кардеры* / carders, cracking boards, sitios de distribución de 0-days).
  - **Extraterritorialidad y Desafíos Legales**: Análisis de jurisdicciones, anonimato en la red y dificultades forenses en la cooperación policial internacional.
  - **Casos de Estudio**: El caso Dmitry Sklyarov (DMCA / Advanced eBook Processor), laboratorios antivirus (Kaspersky R&D) y evolución de herramientas ofensivas rusas.

### 🔹 [cyber-threat-intelligence-cti-skill.md](cyber-threat-intelligence-cti-skill.md)
* **Nombre de la Habilidad**: `cyber-threat-intelligence-cti-skill`
* **Dominio**: Ciberinteligencia de Amenazas (CTI), Modelado de Amenazas y Estándares STIX/TAXII.
* **Descripción Detallada**:
  Metodología analítica para transformar datos dispersos en inteligencia accionable:
  - **Niveles de Inteligencia**: Inteligencia Táctica (IoCs), Operacional (TTPs) y Estratégica (tendencias geopolíticas y riesgo ejecutivo).
  - **Modelos de Intrusión**: Comparativa entre la *Cyber Kill Chain* de Lockheed Martin y el *Diamond Model of Intrusion Analysis* (Adversario, Capacidad, Infraestructura, Víctima).
  - **Estándares STIX 2.1 y TAXII 2.1**: Estructuración de objetos SDO/SRO JSON para intercambio automatizado de inteligencia.
  - **Plataformas de CTI**: Despliegue e integración de repositorios comunitarios como **MISP** y plataformas de grafo como **OpenCTI**.

---

## 🎭 5. SOCIAL ENGINEERING & HUMAN RISK OPERATIONS

![Cyberpunk Social Engineering Chameleon](assets/images/social_engineering.jpg)

### 🔹 [social-engineering-operations-skill.md](social-engineering-operations-skill.md)
* **Nombre de la Habilidad**: `social-engineering-operations-skill`
* **Dominio**: Ingeniería Social, Evaluación del Factor Humano y Simulación Controlada.
* **Descripción Detallada**:
  Metodología formal para evaluar la susceptibilidad y cultura de reporte del personal corporativo bajo estándares OSSTMM y NIST SP 800-115:
  - **Principios Psicológicos de Robert Cialdini**: Autoridad, Urgencia/Escasez, Compromiso, Prueba Social, Simpatía y Reciprocidad en la construcción de pretextos.
  - **Vectores de Simulación**: Campañas de phishing simulado sin recolección de contraseñas, vishing telefónico de auditoría, smishing y pruebas de acceso físico (tailgating / baiting con USBs seguros).
  - **Gobernanza y RoE**: Autorización escrita de la dirección (*Get Out of Jail Free Card*), límites éticos estrictos y protocolos de desescalada inmediata.
  - **Métricas de Aprendizaje**: Medición de Tasa de Clic (*Click Rate*) y Tasa de Reporte al SOC (*Report Rate*) junto a retroalimentación formativa (*Teachable Moments*).

---

## 🐺 6. ACTIVE DIRECTORY & ENTERPRISE IDENTITY SECURITY

![Cyberpunk Active Directory Wolf](assets/images/active_directory_c2.jpg)

### 🔹 [active-directory-red-team-assessment-skill.md](active-directory-red-team-assessment-skill.md)
* **Nombre de la Habilidad**: `active-directory-red-team-assessment-skill`
* **Dominio**: Auditoría de Active Directory (AD), Protocolo Kerberos y Rutas de Privilegios.
* **Descripción Detallada**:
  Evaluación profunda de la arquitectura de identidades corporativas en Windows:
  - **Mecánica de Kerberos y Vulnerabilidades Conceptuales**: AS-REP Roasting (cuentas sin preautenticación), Kerberoasting (cuentas SPN), DCSync (replicación no autorizada de hashes) y forjado de Tickets (Golden & Silver Tickets).
  - **Teoría de Grafos con BloodHound**: Modelado de relaciones de control implícitas (ACLs `GenericAll`, `WriteDacl`, membresías transitivas y sesiones activas en memoria).
  - **Configuraciones Erróneas en AD CS**: Vulnerabilidades en plantillas de certificados (ESC1-ESC8) y ataques de NTLM Relay sobre interfaces de registro web.
  - **Arquitectura Defensiva (Tiering Model / ESAE)**: Aislamiento estricto de credenciales en Tier 0 (Domain Controllers/PKI), Tier 1 (Servidores) y Tier 2 (Estaciones de trabajo).

---

## 📡 7. COMMAND & CONTROL (C2) INFRASTRUCTURE & RED TEAM GOVERNANCE

### 🔹 [c2-infrastructure-red-team-operations-skill.md](c2-infrastructure-red-team-operations-skill.md)
* **Nombre de la Habilidad**: `c2-infrastructure-red-team-operations-skill`
* **Dominio**: Infraestructura C2 Multicapa, Reglas de Compromiso y Metodología Purple Team.
* **Descripción Detallada**:
  Diseño arquitectónico y gobernanza formal de operaciones de simulación de adversarios:
  - **Topología Multicapa**: Backend Teamservers aislados, frontend redirectors con filtrado inverso de User-Agents y separación de dominios (Staging, Interactive y Long-Haul).
  - **Modulación de Tráfico (Malleable C2)**: Configuración de perfiles de tráfico para emular comunicaciones legítimas y evaluar la visibilidad del NIDS/EDR.
  - **Gobernanza y Desconflicción**: Estructura de Célula Roja, Célula Azul y Célula Blanca (*White Cell*), gestión de incidentes con *White Cards* y protocolo de desconflicción en tiempo real.
  - **Cierre y Purple Teaming**: Sesiones conjuntas de debriefing, correlación de logs temporales y elaboración de matrices de remediación priorizadas.

---

## 🎯 8. ADVERSARY EMULATION & MITRE ATT&CK

### 🔹 [mitre-attack-adversary-emulation-skill.md](mitre-attack-adversary-emulation-skill.md)
* **Nombre de la Habilidad**: `mitre-attack-adversary-emulation-skill`
* **Dominio**: Emulación de Adversarios, Modelado de Amenazas y Framework MITRE ATT&CK.
* **Descripción Detallada**:
  Guía formal para mapear y simular el comportamiento de grupos de amenazas avanzadas (APTs) en laboratorios de prueba:
  - **Taxonomía de Tácticas**: Las 14 tácticas Enterprise (Reconocimiento, Acceso Inicial, Ejecución, Persistencia, Evasión de Defensas, Escalada de Privilegios, etc.).
  - **Living off the Land (LoLBins & GTFOBins)**: Uso no convencional de binarios nativos de Windows (`certutil`, `wmic`, `mshta`, `rundll32`, `powershell`) y Linux (binarios SUID).
  - **Frameworks de Automatización**: Ejecución de pruebas atómicas repetibles con **Atomic Red Team**, **MITRE Caldera** y seguimiento en **Vectr**.

---

## 🦉 9. DETECTION ENGINEERING & THREAT HUNTING

![Cyberpunk SOC Threat Hunting](assets/images/threat_hunting.jpg)

### 🔹 [detection-engineering-threat-hunting-skill.md](detection-engineering-threat-hunting-skill.md)
* **Nombre de la Habilidad**: `detection-engineering-threat-hunting-skill`
* **Dominio**: Ingeniería de Detección, Reglas Sigma/YARA y Telemetría Defensiva.
* **Descripción Detallada**:
  Construcción de defensas analíticas y búsqueda proactiva de anomalías en entornos corporativos:
  - **La Pirámide del Dolor**: Focalización en la detección de TTPs y comportamientos por encima de hashes e IPs efímeras.
  - **Telemetría con Microsoft Sysmon y Linux Auditd**: Monitorización de Event IDs críticos (creación de procesos, conexiones de red, inyección en memoria).
  - **Reglas Sigma Interoperables**: Estandarización de firmas YAML para conversión automática a Splunk, Elastic, Sentinel y QRadar.
  - **Firmas YARA**: Reglas para detección en disco y memoria RAM mediante cadenas, regex y cabeceras PE/ELF.
  - **Threat Hunting**: Formulación de hipótesis, análisis de desviaciones de línea base y detección de balizado (*beaconing*) C2 con jitter.

---

## 🔍 10. DIGITAL FORENSICS & INCIDENT RESPONSE (DFIR)

![Cyberpunk Forensics Lab](assets/images/forensics_lab.jpg)

### 🔹 [dfir-digital-forensics-incident-response-skill.md](dfir-digital-forensics-incident-response-skill.md)
* **Nombre de la Habilidad**: `dfir-digital-forensics-incident-response-skill`
* **Dominio**: Análisis Forense Digital, Triaje y Respuesta a Incidentes (DFIR).
* **Descripción Detallada**:
  Metodologías rigurosas para la investigación y reconstrucción de compromisos de seguridad:
  - **Estándares NIST SP 800-61 y Cadena de Custodia**: Orden de volatilidad (RFC 3227) y preservación de evidencia con hashes SHA-256.
  - **Forense de Memoria Volátil (Volatility 3)**: Extracción de volcados de RAM, análisis de árbol de procesos (`pslist`, `pstree`, `psscan`), detección de inyecciones (`malfind`) y sockets de red (`netscan`).
  - **Artefactos Forenses en Windows**: Análisis de *Prefetch* (`.pf`), *Amcache.hve*, *Shimcache* y la *Master File Table ($MFT)* para detección de ejecución y timestomping.
  - **Triaje y Super Timelines**: Recolección acelerada con KAPE / Velociraptor y correlación temporal con Plaso/Log2Timeline.

---

## 🧪 11. CYBER RANGES & SANDBOX ARCHITECTURE

### 🔹 [cyber-ranges-sandbox-architecture-skill.md](cyber-ranges-sandbox-architecture-skill.md)
* **Nombre de la Habilidad**: `cyber-ranges-sandbox-architecture-skill`
* **Dominio**: Diseño de Ciberrangos, Entornos de Laboratorio Aislados y Sandboxing de Malware.
* **Descripción Detallada**:
  Arquitectura de entornos controlados y estériles para la experimentación segura:
  - **Diseño de Redes Air-Gapped**: Segmentación con switches virtuales Host-Only, VLANs aisladas y gestión de snapshots automáticos.
  - **Simulación WAN con INetSim & FakeNet-NG**: Emulación completa de servicios DNS, HTTP, HTTPS, SMTP y FTP falsos para contener tráfico malicioso sin alertar al software.
  - **Sandboxing Automatizado con CAPE / Cuckoo**: Detonación dinámica, monitoreo de llamadas a la API de Windows mediante hooks e informes JSON con telemetría PCAP.
  - **Evasión de Sandbox y Contramedidas**: Técnicas anti-VM, anti-debugging y mitigación de pausas temporales (*sleep acceleration*).

---

## 🏭 12. INDUSTRIAL IT/OT & SCADA DEFENSE

![Cyberpunk Industrial SCADA](assets/images/industrial_scada.jpg)

### 🔹 [tfg-g7718-skill.md](tfg-g7718-skill.md)
* **Nombre de la Habilidad**: `tfg-g7718-skill`
* **Dominio**: Ciberseguridad Industrial IT/OT, Modelo Purdue y Despliegue de Honeypots.
* **Descripción Detallada**:
  Proyecto integral de ingeniería en telecomunicaciones sobre la convergencia y protección de infraestructuras críticas en la Industria 4.0:
  - **Arquitectura de Red y Modelo Purdue**: Segmentación de redes corporativas IT y redes de operaciones industriales OT (Nivel 0 al Nivel 5), zonas DMZ y firewalls perimetrales.
  - **Explotación de Protocolos Industriales**: Vulnerabilidades inherentes (falta de cifrado/autenticación) en **Modbus TCP**, **Siemens S7-200/300**, **EtherNet/IP**, **SNMP** y **ASF-RMCP**.
  - **Escenario de Ataque Completo**: Reconocimiento (Nmap/Gobuster), explotación de CMS web perimetral (RCE mediante subida de PHP camuflado), elevación de privilegios con binarios `sudo git`, movimiento lateral vía SSH y alcance a PLCs industriales.
  - **Defensa Activa con Honeypots**: Despliegue de honeypots de baja interacción (**Conpot** en Docker) para señuelo, captura de telemetría de atacantes y adopción de paradigmas **Zero Trust**.

---

## 🐉 13. OFFENSIVE PENTESTING & KALI ARSENAL

![Cyberpunk Kali Arsenal Dragon](assets/images/kali_arsenal.jpg)

### 🔹 [kali-linux-skill.md](kali-linux-skill.md)
* **Nombre de la Habilidad**: `kali-linux-skill`
* **Dominio**: Pentesting Profesional, Auditoría de Seguridad Ofensiva y Suite Kali Linux.
* **Descripción Detallada**:
  Compendio maestro sobre la distribución por excelencia en seguridad ofensiva:
  - **Recolección de Información**: Enumeración DNS (`dnsenum`, `fierce`), foot-printing y escaneo avanzado de puertos y servicios con `nmap`.
  - **Ataques a Infraestructura de Red**: Manipulación de protocolos de nivel 2 y 3 con **Yersinia** (STP, CDP, DTP, DHCP starvation).
  - **Auditorías Inalámbricas (Wi-Fi)**: Captura de handshakes WPA/WPA2, ataques de desautenticación y cracking con la suite **Aircrack-ng**.
  - **Cracking de Credenciales & Ataques a Contraseñas**: Ataques basados en diccionarios, tablas rainbow y fuerza bruta con **Hydra** y **John the Ripper**.
  - **Auditoría Web & Metasploit Framework**: Detección de vulnerabilidades OWASP Top 10, búsqueda de exploits en sitios CMS (WordPress/Joomla) y orquestación de post-explotación con **Metasploit**.
  - **Marco Legal y Forense**: Delimitación de límites legales del pentesting ético (Código Penal, autorizaciones de auditoría y análisis de evidencias).

---

## 📊 MATRIZ COMPLETA DE HABILIDADES (19 MÓDULOS)

| # | Archivo de Skill | Dominio Temático | Tecnologías / Estándares Clave | Nivel |
|---|---|---|---|---|
| 1 | [`social-engineering-operations-skill.md`](social-engineering-operations-skill.md) | Factor Humano / Social Eng | Cialdini, OSSTMM, NIST SP 800-115, Phishing/Vishing, RoE | 🟡 Intermedio |
| 2 | [`active-directory-red-team-assessment-skill.md`](active-directory-red-team-assessment-skill.md) | Active Directory / Identidad | Kerberos, BloodHound, DCSync, AD CS ESC1-8, Tiering | 🟣 Experto |
| 3 | [`c2-infrastructure-red-team-operations-skill.md`](c2-infrastructure-red-team-operations-skill.md) | C2 & Gobernanza Red Team | Redirectors, Malleable C2, White Cards, Deconfliction | 🔴 Avanzado |
| 4 | [`mitre-attack-adversary-emulation-skill.md`](mitre-attack-adversary-emulation-skill.md) | Emulación / APTs | MITRE ATT&CK, Atomic Red Team, Caldera, LoLBins | 🔴 Avanzado |
| 5 | [`detection-engineering-threat-hunting-skill.md`](detection-engineering-threat-hunting-skill.md) | Detección / SOC | Sigma Rules, YARA, Sysmon, Auditd, SIEM | 🔴 Avanzado |
| 6 | [`dfir-digital-forensics-incident-response-skill.md`](dfir-digital-forensics-incident-response-skill.md) | Forense / DFIR | Volatility 3, Prefetch, Amcache, $MFT, KAPE | 🟣 Experto |
| 7 | [`cyber-threat-intelligence-cti-skill.md`](cyber-threat-intelligence-cti-skill.md) | CTI / Threat Intel | Diamond Model, STIX 2.1, TAXII, MISP, OpenCTI | 🟡 Intermedio |
| 8 | [`cyber-ranges-sandbox-architecture-skill.md`](cyber-ranges-sandbox-architecture-skill.md) | Labs / Sandboxing | CAPE Sandbox, INetSim, FakeNet-NG, Airgap | 🔴 Avanzado |
| 9 | [`tcp-attacks-es-skill.md`](tcp-attacks-es-skill.md) | Redes / Protocolos | TCP/IP, Scapy, Netcat, SYN Cookies, Docker | 🔴 Avanzado |
| 10 | [`aspectos-avanzados-de-seguridad-en-redes-modulo1-ataques-con-skill.md`](aspectos-avanzados-de-seguridad-en-redes-modulo1-ataques-con-skill.md) | Redes / Infraestructura | DNS Poisoning, ARP Spoofing, MTU, ICMP | 🔴 Avanzado |
| 11 | [`ataques-en-dispositivos-android-un-analisis-sistematico-de-v-skill.md`](ataques-en-dispositivos-android-un-analisis-sistematico-de-v-skill.md) | Seguridad Móvil | Android OS, PRISMA, Permissions, Hardening | 🟡 Intermedio |
| 12 | [`1584-ataque-a-celulares-v3-compressed-skill.md`](1584-ataque-a-celulares-v3-compressed-skill.md) | Malware Móvil | Banking Trojans, Pegasus, Spyware, Rooting | 🟡 Intermedio |
| 13 | [`earriolstfm0620memoria-skill.md`](earriolstfm0620memoria-skill.md) | Linux Kernel / Red Team | `sys_call_table`, LKM Rootkits, Ring 0, SUID | 🟣 Experto |
| 14 | [`rafaherrerotfm1218memoria-skill.md`](rafaherrerotfm1218memoria-skill.md) | Reversing / Emulación | Unicorn Engine, CPU Registers, Dynamic Analysis | 🟣 Experto |
| 15 | [`clase-60-windows-laboratoriodemalwarei-skill.md`](clase-60-windows-laboratoriodemalwarei-skill.md) | Malware Lab | C, Batch, Windows Registry, Fork Bombs, Stealth | 🟢 Básico/Medio |
| 16 | [`ebook-metodologia-osint-para-investigar-en-internet-skill.md`](ebook-metodologia-osint-para-investigar-en-internet-skill.md) | Ciberinteligencia / OSINT | Google Dorks, EXIF, Tor, Sockpuppets, Grabify | 🟡 Intermedio |
| 17 | [`black-hat-hacking-in-a-foreign-language-a-skill.md`](black-hat-hacking-in-a-foreign-language-a-skill.md) | Threat Intel / Forense | Russian Undergound, Carding, DMCA, Kaspersky | 🟡 Intermedio |
| 18 | [`tfg-g7718-skill.md`](tfg-g7718-skill.md) | Industrial IT/OT & SCADA | Modbus, Siemens S7, Conpot Honeypot, Purdue | 🔴 Avanzado |
| 19 | [`kali-linux-skill.md`](kali-linux-skill.md) | Pentesting Ofensivo | Metasploit, Nmap, Aircrack-ng, Yersinia, Hydra | 🔴 Avanzado |

---

## 📐 PLANTILLA PARA NUEVOS SKILLS

Si deseas agregar nuevos módulos de conocimiento al repositorio, puedes guiarte por el archivo [`SKILL_TEMPLATE.md`](SKILL_TEMPLATE.md), el cual contiene la estructura estándar optimizada para agentes de IA:

```yaml
---
name: nombre-del-skill
description: >
  Descripción corta y palabras clave para indexación por el agente de IA.
---
```

---

## 🚀 CÓMO UTILIZAR ESTOS SKILLS CON CLAUDE / AI AGENTS

Cada archivo de este repositorio está empaquetado bajo el estándar de **Skills para Asistentes de IA**. Contienen:
1. **Encabezado YAML Frontmatter** con el `name` y `description` resumida.
2. **Índice de capítulos y resúmenes estructurados**.
3. **Tabla de búsqueda por palabra clave** para indexación rápida por parte del modelo.
4. **Contenido completo bajo demanda** para consultas profundas.

### Integración en Claude Desktop / Claude Code / Antigravity:
1. Clona este repositorio en tu equipo local:
   ```bash
   git clone https://github.com/murdok1982/SkillsClaude.git
   ```
2. Agrega la ruta de la carpeta o los archivos individuales a tu configuración de proyectos de Claude o de tu agente de desarrollo.
3. Puedes solicitarle a Claude que adopte cualquiera de las habilidades simplemente mencionando el nombre del archivo o tema:
   > *"Claude, consulta `active-directory-red-team-assessment-skill.md` y asísteme en modelar las rutas de privilegios transitivas identificadas con BloodHound para proponer una estrategia de mitigación bajo el modelo de Tiering."*

---

## ⚠️ MANIFIESTO ÉTICO & DISCLAIMER

> [!CAUTION]
> **Aviso de Uso Ético y Legal:**  
> La información contenida en este repositorio tiene fines **estrictamente educativos, académicos, defensivos y de investigación en ciberseguridad dentro de entornos de laboratorio controlados y auditorías autorizadas**.
> El acceso no autorizado a sistemas informáticos o redes de comunicación es ilegal. Ni los autores de las memorias académicas ni los mantenedores de este repositorio se hacen responsables del uso indebido de los conceptos o herramientas aquí descritos.  
> **Hack with ethics. Protect the net. 🌐🛡️**

---

<div align="center">

Hecho con 💜, neón y sintetizadores por [murdok1982](https://github.com/murdok1982)  
*Cyberpunk Knowledge Matrix © 2026*

</div>
