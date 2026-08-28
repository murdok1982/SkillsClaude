---
name: social-engineering-operations-skill
description: >
  Skill de ingeniería social y evaluación del factor humano en auditorías de Red Team. Metodologías formales (NIST SP 800-115, OSSTMM), principios psicológicos de influencia (Cialdini), vectores de simulación (pretexting, phishing, vishing), métricas de concienciación y protocolos de desescalada en entornos controlados. Temas principales: social engineering, phishing, vishing, pretexting, osstmm, roe, awareness, human factor.
---

# Social Engineering Operations & Human Risk Assessment

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Fundamentos y Marco Metodológico (OSSTMM & NIST) | Metodología de auditoría del factor humano según OSSTMM (Human Security) y NIST SP 800-115. Reglas de compromiso (RoE), límites éticos y autorizaciones directivas. |
| 2 | Vectores y Técnicas de Simulación Controlada | Vectores principales: Phishing simulado por correo electrónico, Vishing (ingeniería social por voz), Smishing y ejercicios de intrusión física/acceso a instalaciones. |
| 3 | Principios Psicológicos de Influencia y Pretexting | Aplicación de los 6 principios de Robert Cialdini (Autoridad, Urgencia/Escasez, Compromiso, Prueba Social, Simpatía y Reciprocidad) en la construcción de pretextos creíbles. |
| 4 | Métricas de Concienciación y Cultura de Reporte | Medición de la resiliencia organizacional: Tasa de Apertura (*Open Rate*), Tasa de Clic (*Click Rate*), Tasa de Envío de Credenciales y Tasa de Reporte al SOC (*Report Rate*). |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| engineering | 1, 2, 3 |
| phishing | 1, 2, 4 |
| vishing | 2, 3 |
| pretexting | 2, 3 |
| cialdini | 3 |
| osstmm | 1 |
| roe | 1 |
| awareness | 4 |

---

# Contenido completo

## Capítulo 1: Fundamentos y Marco Metodológico (OSSTMM & NIST)

La evaluación de ingeniería social en el marco de un ejercicio de Red Team tiene como objetivo medir la resistencia y capacidad de respuesta del personal ante intentos de manipulación, validando los protocolos de seguridad física y lógica.

### Estándares de Referencia:
- **OSSTMM (Open Source Security Testing Methodology Manual)**: Sección de *Human Security Testing*, evaluando la susceptibilidad del personal ante solicitudes engañosas y la eficacia de los canales de verificación interna.
- **NIST SP 800-115**: Guía de evaluación de seguridad de la información, destacando la importancia de simular escenarios de ingeniería social sin interrumpir la operatividad del negocio.

### Requisitos Mandatarios de Reglas de Compromiso (RoE):
1. **Autorización Escrita (Get Out of Jail Free Card)**: Documento formal firmado por el C-Level (CEO, CISO) que detalla el alcance exacto, los objetivos permitidos y los números de contacto de emergencia.
2. **Límites Éticos Estrictos**: Prohibición de explotar temas de salud personal, beneficios laborales críticos, despidos o tragedias personales.
3. **Protocolo de Desescalada Inmediata**: Si un empleado reacciona con angustia extrema o si interviene seguridad física/policía, el ejercicio se suspende de inmediato mediante la presentación de la credencial de auditoría autorizada.

---

## Capítulo 2: Vectores y Técnicas de Simulación Controlada

1. **Phishing Simulado (Email)**:
   - Uso de dominios similares (*typosquatting* controlado registrado exclusivamente para el ejercicio).
   - Plantillas contextualizadas que imitan comunicaciones internas habituales (actualizaciones de políticas, sincronización de contraseñas de portal interno) sin recolectar ni almacenar credenciales reales.
2. **Vishing (Voice Phishing)**:
   - Llamadas telefónicas donde el auditor adopta el rol de soporte técnico, proveedor de servicios o departamento de auditoría para solicitar la confirmación de datos no confidenciales o verificar si el empleado sigue el protocolo de validación.
3. **Evaluación de Seguridad Física (Tailgating / Piggybacking)**:
   - Prueba de acceso a zonas restringidas acompañando a empleados autorizados sin presentar acreditación para medir si el personal desafía la presencia de desconocidos.
4. **Baiting Físico (Dispositivos USB de Prueba)**:
   - Distribución controlada de dispositivos USB en áreas comunes de la empresa conteniendo archivos inofensivos que únicamente registran una petición web al servidor de auditoría si son abiertos.

---

## Capítulo 3: Principios Psicológicos de Influencia y Pretexting

El diseño de un pretexto efectivo se fundamenta en los principios de persuasión humana analizados por el Dr. Robert Cialdini:

| Principio | Mecanismo Psicológico | Ejemplo en Escenario Controlado |
|---|---|---|
| **Autoridad** | Tendencia a obedecer a figuras de poder o jerarquía. | Supuesto requerimiento urgente de la Dirección General o CISO. |
| **Urgencia / Escasez** | Miedo a perder una oportunidad o sufrir una sanción inmediata. | *"Su cuenta será suspendida en 15 minutos si no confirma acceso."* |
| **Compromiso y Consistencia** | Deseo de parecer coherente con acuerdos o hábitos previos. | *"Como acordamos en la reunión de la semana pasada..."* |
| **Prueba Social** | Imitar el comportamiento de compañeros de trabajo. | *"El 90% del departamento ya completó la actualización obligatoria."* |
| **Simpatía** | Mayor disposición a colaborar con personas amables o familiares. | Auditor mostrando tono cordial y solicitando ayuda puntual para una tarea administrativa. |
| **Reciprocidad** | Deseo de devolver favores o gestos de cortesía. | *"Te he solucionado el ticket pendiente, ¿me ayudas revisando este enlace?"* |

---

## Capítulo 4: Métricas de Concienciación y Cultura de Reporte

El éxito de una evaluación de ingeniería social no se mide por la cantidad de personas que caen en el señuelo, sino por el aprendizaje y la mejora de la cultura de seguridad:

### Métricas Clave (KPIs):
- **Tasa de Apertura (*Open Rate*)**: Porcentaje de empleados que abrieron el correo de simulación.
- **Tasa de Interacción (*Click Rate*)**: Porcentaje de empleados que hicieron clic en el enlace de prueba.
- **Tasa de Compromiso (*Action Rate*)**: Porcentaje de usuarios que completaron la acción simulada.
- **Tasa de Reporte (*Report Rate*)**: **La métrica más crítica**. Porcentaje de usuarios que alertaron al equipo de seguridad (SOC) a través del botón de reporte o canal oficial dentro de los primeros 10 minutos.

### Retroalimentación Formativa (*Teachable Moments*):
Inmediatamente después de que un usuario interactúa con un enlace de simulación, se le redirige a una página formativa no punitiva que explica los indicadores visuales que revelaban el engaño (dominio falso, remitente no oficial, sentido artificial de urgencia).
