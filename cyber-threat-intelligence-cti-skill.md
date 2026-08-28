---
name: cyber-threat-intelligence-cti-skill
description: >
  Skill de ciberinteligencia de amenazas (CTI). Modelos analíticos (Diamond Model, Cyber Kill Chain), estándares de intercambio STIX 2.1 / TAXII, gestión de IoCs y plataformas de inteligencia de amenazas (MISP, OpenCTI). Temas principales: cti, threat intelligence, diamond model, kill chain, stix, taxii, misp, iocs.
---

# Cyber Threat Intelligence (CTI) & Threat Modeling

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Niveles y Ciclo de Inteligencia de Amenazas | Inteligencia Estratégica, Operacional y Táctica. Ciclo de CTI: Planificación, Recolección, Procesamiento, Análisis, Producción y Difusión. |
| 2 | Modelos Analíticos de Intrusión | Cyber Kill Chain de Lockheed Martin vs Diamond Model of Intrusion Analysis (Adversario, Capacidad, Infraestructura, Víctima). |
| 3 | Estándares de Datos y Modelado STIX / TAXII | Estructura de objetos SDO/SRO en STIX 2.1 (Attack Pattern, Campaign, Indicator, Malware, Threat Actor) y transporte sobre TAXII 2.1. |
| 4 | Plataformas de CTI e Integración de Feeds | Configuración y gestión de eventos en plataformas abiertas como MISP (Malware Information Sharing Platform) y OpenCTI para correlación de amenazas. |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| cti | 1, 4 |
| intelligence | 1, 2 |
| diamond | 2 |
| killchain | 2 |
| stix | 3 |
| taxii | 3 |
| misp | 4 |
| opencti | 4 |
| iocs | 1, 3 |

---

# Contenido completo

## Capítulo 1: Niveles y Ciclo de Inteligencia de Amenazas

La Ciberinteligencia de Amenazas (CTI) transforma datos dispersos y telemetría no estructurada en conocimiento accionable para la toma de decisiones.

### Tres Niveles de CTI:
1. **Inteligencia Táctica**: Indicadores técnicos directos (IoCs: direcciones IP maliciosas, hashes de archivos, dominios C2, reglas de firma). Orientada a analistas de SOC y sistemas de defensa perimetral.
2. **Inteligencia Operacional**: TTPs, metodologías de ataque, vectores de acceso y herramientas empleadas por actores específicos. Orientada a equipos de Threat Hunting e Incident Response.
3. **Inteligencia Estratégica**: Tendencias geopolíticas, motivaciones financieras o ideológicas de actores estatales y criminales, y riesgos para la organización a largo plazo. Orientada a directivos (CISO, Junta Directiva).

---

## Capítulo 2: Modelos Analíticos de Intrusión

### 1. Cyber Kill Chain (Lockheed Martin):
Modelo lineal que describe las fases que un atacante debe completar secuencialmente:
- *Reconnaissance ➔ Weaponization ➔ Delivery ➔ Exploitation ➔ Installation ➔ Command & Control (C2) ➔ Actions on Objectives*.

### 2. Diamond Model of Intrusion Analysis:
Modela cualquier evento de intrusión como una relación entre cuatro nodos interconectados con dos ejes clave (Técnico y Sociopolítico):
- **Adversario (Adversary)**: El actor o grupo detrás de la actividad.
- **Capacidad (Capability)**: Las herramientas, exploits o malware utilizados.
- **Infraestructura (Infrastructure)**: Los servidores, dominios, IPs y canales de comunicación.
- **Víctima (Victim)**: La organización, activo, usuario o infraestructura atacada.

---

## Capítulo 3: Estándares de Datos y Modelado STIX / TAXII

Para automatizar la distribución e ingesta de inteligencia entre organizaciones y plataformas de seguridad se utilizan estándares globales mantenidos por OASIS:

### STIX 2.1 (Structured Threat Information Expression):
Lenguaje JSON estructurado compuesto por Objetos de Dominio (SDOs) y Objetos de Relación (SROs):
- `attack-pattern`: Técnicas de ataque.
- `threat-actor`: Grupos adversarios reconocidos.
- `malware`: Familias de software malicioso.
- `indicator`: Reglas o patrones para detectar la presencia de una amenaza (hashes, patrones de red).
- `relationship`: Conexiones lógicas entre objetos (ej. *Threat Actor X uses Malware Y*).

### TAXII 2.1 (Trusted Automated Exchange of Intelligence Information):
Protocolo de capa de aplicación basado en HTTPS REST para compartir colecciones de objetos STIX mediante canales de suscripción (*Channels*) y colecciones de consulta (*Collections*).

---

## Capítulo 4: Plataformas de CTI e Integración de Feeds

1. **MISP (Malware Information Sharing Platform)**:
   - Plataforma comunitaria de compartición de IoCs, atributos y eventos correlacionados.
   - Sincronización automática entre instancias (nodos gubernamentales, sectoriales y corporativos).
2. **OpenCTI (Open Cyber Threat Intelligence)**:
   - Plataforma moderna basada en grafos de conocimiento para organizar y visualizar relaciones complejas entre actores de amenazas, infraestructuras y víctimas.
   - Integración nativa con matrices MITRE ATT&CK y feeds de inteligencia comercial y pública.
