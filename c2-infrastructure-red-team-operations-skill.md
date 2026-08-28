---
name: c2-infrastructure-red-team-operations-skill
description: >
  Skill de arquitectura de infraestructura Command and Control (C2) y gobernanza de operaciones de Red Team. Diseño de redirectores multicapa, canales Long-Haul vs Interactive, perfiles de tráfico Malleable C2, gestión de White Cards, procedimientos de desconflicción con el SOC y reporting Purple Team en entornos corporativos. Temas principales: c2, command and control, red team, redirector, roe, deconfliction, purple team, infrastructure.
---

# Command & Control (C2) Infrastructure & Red Team Operations

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Arquitectura de Infraestructura C2 Multicapa | Diseño de topologías resistentes y discretas para ejercicios de simulación: Teamservers backend, redirectores de tráfico (HTTP/S, DNS), proveedores CDN y separación de dominios. |
| 2 | Canales de Comunicación y Perfiles de Tráfico | Estrategias de comunicación: Canales interactivos de baja latencia vs Canales Long-Haul de persistencia con alto jitter. Modulación y ofuscación conceptual de tráfico (Malleable C2 profiles). |
| 3 | Gobernanza, Reglas de Compromiso y Desconflicción | Estructura organizativa del ejercicio: Célula Roja (Red Cell), Célula Azul (Blue Cell) y Célula Blanca (White Cell). Procedimientos de desconflicción en tiempo real y gestión de incidentes no planeados (*White Cards*). |
| 4 | Metodología Purple Team y Plan de Remediación | Transición de Red Teaming a Purple Teaming: sesiones de debriefing conjunto, correlación de marcas temporales con logs del SIEM/EDR y desarrollo de matrices de remediación priorizadas. |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| c2 | 1, 2 |
| redirector | 1 |
| redteam | 1, 3 |
| purpleteam | 4 |
| deconfliction | 3 |
| whitecard | 3 |
| roe | 3 |
| malleable | 2 |
| teamserver | 1 |

---

# Contenido completo

## Capítulo 1: Arquitectura de Infraestructura C2 Multicapa

La infraestructura de Comando y Control (C2) en un ejercicio de Red Team profesional debe diseñarse siguiendo el principio de compartimentación estricta para garantizar la disponibilidad, el anonimato del servidor central y la capacidad de desconexión inmediata si se requiere detener el ejercicio.

### Topología Multicapa Estándar:

```
[ Agente / Endpoint Simulado ]
              │ (Tráfico cifrado HTTPS / DNS)
              ▼
    ┌──────────────────┐
    │  CDN / Edge Node │ (Domain Fronting conceptual / SSL termination)
    └─────────┬────────┘
              ▼
    ┌──────────────────┐
    │ HTTP Redirector  │ (Apache / Nginx con filtrado de User-Agents y ProxyPass)
    └─────────┬────────┘
              ▼ (Túnel WireGuard / SSH aislado)
    ┌──────────────────┐
    │ Teamserver (C2)  │ (Servidor central de control - Red Team Operators)
    └──────────────────┘
```

### Componentes:
- **Redirectors de Frontend**: Servidores proxy reversos ligeros que reciben el tráfico entrante. Si la petición no cumple con los encabezados HTTP o claves acordadas para el ejercicio, se redirige a un sitio web legítimo, ocultando la existencia del backend.
- **Teamserver Backend**: Servidor central donde residen las bases de datos de sesión y las consolas de los operadores. Nunca expone su dirección IP pública directamente a los objetivos.
- **Separación de Dominios por Función**:
  - *Staging Domains*: Dominios utilizados únicamente para la fase de entrega inicial.
  - *Interactive C2 Domains*: Dominios para tareas que requieren interacción inmediata.
  - *Long-Haul Domains*: Dominios de baja frecuencia que actúan como seguro de persistencia.

---

## Capítulo 2: Canales de Comunicación y Perfiles de Tráfico

Para emular adversarios realistas sin saturar las redes auditadas, se utilizan diferentes cadencias de transmisión:

### 1. Interactive C2 vs. Long-Haul C2:
- **Interactive C2**: Intervalos de balizado (*sleep time*) cortos (0.5 a 5 segundos) utilizados durante fases activas de exploración y movimiento lateral.
- **Long-Haul C2**: Intervalos muy prolongados (ej. baliza cada 6 horas con 30% de *jitter* aleatorio). Su única función es mantener un canal de contingencia en caso de que los canales interactivos sean bloqueados por el SOC.

### 2. Modulación y Perfiles de Tráfico (Malleable C2):
Permite adaptar los atributos del tráfico de red (encabezados HTTP, URIs, métodos GET/POST, codificación en Base64 de metadatos en cookies o parámetros de consulta) para simular patrones de tráfico legítimo (ej. telemetría de aplicaciones móviles, tráfico de API REST estándar o navegación web normal) y evaluar si las firmas del NIDS/EDR detectan las anomalías.

---

## Capítulo 3: Gobernanza, Reglas de Compromiso y Desconflicción

Un ejercicio de simulación de adversarios requiere una estructura de gobernanza rigurosa para evitar afectaciones al negocio y coordinar de forma transparente:

### Los Tres Roles de la Operación:
1. **Red Cell (Equipo Ofensivo)**: Ejecuta las técnicas de emulación bajo los objetivos fijados.
2. **Blue Cell (Equipo Defensor)**: SOC, analistas de seguridad y administradores que monitorizan y defienden la red de forma habitual (sin conocimiento previo del calendario detallado del ejercicio).
3. **White Cell (Comité de Control / Árbitros)**: Directores de seguridad y líderes de proyecto que supervisan las reglas de compromiso (RoE), resuelven disputas y tienen autoridad de parada de emergencia (*Emergency Stop*).

### Protocolo de Desconflicción (*Deconfliction Process*):
Cuando el Blue Team detecta una anomalía crítica o sospecha de un incidente real en progreso, contacta a la Célula Blanca con la marca de tiempo, dirección IP y equipo afectado. La Célula Blanca consulta el registro de operaciones del Red Team (*OpLog*) para confirmar si la actividad corresponde al ejercicio controlado o si se trata de un incidente real ajeno a la prueba.

### Uso de *White Cards*:
Herramienta administrativa utilizada por la Célula Blanca para simular que una etapa específica se ha completado con éxito (por ejemplo, si un control de seguridad físico no pudo probarse por restricciones de acceso contractuales) y permitir que el ejercicio continúe evaluando las siguientes capas de seguridad.

---

## Capítulo 4: Metodología Purple Team y Plan de Remediación

La culminación de todo ejercicio de Red Team es la retroalimentación constructiva y la mejora medible de la postura defensiva:

### Fases del Cierre del Ejercicio:
1. **Desmontaje Seguro de Infraestructura**: Destrucción de servidores de prueba, eliminación de cuentas de auditoría creadas y revocación de certificados utilizados.
2. **Sesión Técnica Purple Team (Debriefing)**:
   - Revisión conjunta paso a paso de cada técnica ejecutada por el Red Team contrastada con los logs de eventos registrados por el Blue Team.
   - Identificación de brechas de visibilidad (técnicas no detectadas) y brechas de tiempo (retraso entre ejecución y alerta).
3. **Matriz de Remediación y Seguimiento**:
   - Elaboración de un plan de acción priorizado con recomendaciones concretas (endurecimiento de políticas de grupo GPO, implementación de nuevas reglas Sigma/EDR, segmentación de redes y capacitación a usuarios).
