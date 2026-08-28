---
name: active-directory-red-team-assessment-skill
description: >
  Skill de auditoría y evaluación de seguridad en entornos Active Directory (AD) para Red Team. Mecánica de Kerberos (AS-REP Roasting, Kerberoasting, Golden/Silver Tickets), teoría de grafos con BloodHound, configuraciones indebidas en AD CS (Certificates) y modelos de arquitectura segura (Tiering Model / ESAE). Temas principales: active directory, kerberos, bloodhound, kerberoasting, adcs, dcsync, golden ticket, tiering, ldap.
---

# Active Directory Assessment & Enterprise Identity Security

## Índice de capítulos

| # | Capítulo | Resumen |
|---|---|---|
| 1 | Arquitectura de Active Directory y Protocolo Kerberos | Estructura de dominios, bosques, relaciones de confianza, protocolo Kerberos (KDC, AS, TGS, TGT, Service Tickets) y mecanismos de autenticación NTLMv2. |
| 2 | Vectores de Explotación Conceptual en Kerberos | Análisis teórico de ataques a la identidad: AS-REP Roasting (cuentas sin preautenticación), Kerberoasting (cuentas de servicio SPN), DCSync (replicación no autorizada de hashes) y forjado de Tickets (Golden y Silver Tickets). |
| 3 | Teoría de Grafos y Rutas de Privilegios con BloodHound | Modelado de relaciones de control en AD mediante teoría de grafos (ACLs, membresías de grupos transitivas, sesiones activas) para identificar el camino más corto hacia Domain Admins. |
| 4 | Vulnerabilidades en AD CS y Modelo de Tiering Defensivo | Fallos en plantillas de certificados Active Directory (AD CS ESC1-ESC8) y mitigación estructural mediante el modelo de segmentación administrativa (Tier 0, Tier 1, Tier 2 / Microsoft ESAE). |

## Tabla de búsqueda por palabra clave

| Palabra clave | Capítulos |
|---|---|
| directory | 1, 3, 4 |
| kerberos | 1, 2 |
| bloodhound | 3 |
| kerberoasting | 2 |
| adcs | 4 |
| dcsync | 2 |
| ticket | 1, 2 |
| tiering | 4 |
| domain | 1, 3 |

---

# Contenido completo

## Capítulo 1: Arquitectura de Active Directory y Protocolo Kerberos

Active Directory Domain Services (AD DS) es el servicio de directorio central que gestiona identidades, equipos y permisos en la inmensa mayoría de redes corporativas.

### Componentes de Kerberos en Windows:
1. **Authentication Service (AS)**: El cliente solicita un Ticket Granting Ticket (TGT) enviando una marca temporal cifrada con el hash de su contraseña (`KRB_AS_REQ`).
2. **Ticket Granting Service (TGS)**: El cliente presenta el TGT recibido para solicitar un Ticket de Servicio (`KRB_TGS_REQ`) para acceder a un recurso específico (ej. un servidor de base de datos o carpeta compartida).
3. **Key Distribution Center (KDC)**: Servicio residente en los Domain Controllers que alberga la cuenta especial `krbtgt`, cuya clave secreta cifra todos los TGTs del dominio.

---

## Capítulo 2: Vectores de Explotación Conceptual en Kerberos

En una auditoría de seguridad de AD, se examinan configuraciones que permiten la elevación o movimiento lateral:

### 1. AS-REP Roasting:
- **Causa**: Cuentas de usuario configuradas con el atributo `DONT_REQ_PREAUTH` (no requieren preautenticación Kerberos).
- **Mecanismo**: Cualquier usuario del dominio puede solicitar un AS-REP para esa cuenta sin conocer la contraseña. El mensaje devuelto contiene datos cifrados con el hash de la cuenta vulnerable, permitiendo ataques de diccionario fuera de línea (*offline brute force*).

### 2. Kerberoasting:
- **Causa**: Cuentas de usuario convencionales vinculadas a un Service Principal Name (SPN).
- **Mecanismo**: Cualquier usuario autenticado en el dominio puede solicitar un Ticket TGS para cualquier SPN válido. La porción del ticket está cifrada con el hash NTLM de la cuenta de servicio propietaria del SPN, lo que permite intentar descifrarlo fuera de línea sin generar tráfico sospechoso hacia el servidor objetivo.

### 3. DCSync (Directory Replication Service Remote Protocol):
- **Causa**: Cuentas que poseen permisos `DS-Replication-Get-Changes` y `DS-Replication-Get-Changes-All`.
- **Mecanismo**: Simulación del protocolo de replicación entre Controladores de Dominio para solicitar la sincronización y extracción de los hashes de contraseñas de todos los usuarios del dominio (incluido `krbtgt`).

### 4. Golden Ticket y Silver Ticket:
- **Golden Ticket**: Forjado completo de un TGT utilizando el hash de la cuenta `krbtgt` comprometida, permitiendo generar accesos arbitrarios con vigencia de años y membresías a cualquier grupo de privilegios.
- **Silver Ticket**: Forjado de un Ticket de Servicio (TGS) utilizando el hash de la cuenta del servicio objetivo, limitando el acceso a ese servicio específico sin consultar al KDC.

---

## Capítulo 3: Teoría de Grafos y Rutas de Privilegios con BloodHound

BloodHound utiliza bases de datos de grafos (Neo4j) para mapear de manera relacional todas las conexiones implícitas y permisos en el directorio activo:

### Tipos de Relaciones (Edges) en el Grafo:
- **Membresías Transitivas**: Usuario A pertenece al Grupo B, que pertenece al Grupo C, que tiene permisos sobre el Grupo Domain Admins.
- **Listas de Control de Acceso (ACLs / ACEs)**:
  - `GenericAll`: Control total sobre el objeto (permite cambiar contraseñas o membresías de grupo).
  - `GenericWrite` / `WriteDacl`: Capacidad de reescribir permisos para otorgarse privilegios de control total.
  - `ForceChangePassword`: Permite reiniciar la contraseña de una cuenta sin conocer la anterior.
- **Sesiones Activas (Hashes en Memoria)**: Identificación de equipos donde usuarios con privilegios elevados han iniciado sesión, convirtiéndolos en objetivos prioritarios para movimiento lateral.

---

## Capítulo 4: Vulnerabilidades en AD CS y Modelo de Tiering Defensivo

### 1. Active Directory Certificate Services (AD CS):
Infraestructura de clave pública (PKI) interna. Ciertas configuraciones erróneas en plantillas de certificados (*Certificate Templates*) permiten la suplantación de identidades de alto privilegio:
- **ESC1**: Plantillas que permiten a usuarios normales especificar un nombre de entidad principal alternativo (*Subject Alternative Name - SAN*) con propósitos de autenticación cliente.
- **ESC8**: Servidores de registro web de AD CS (`/certsrv`) con autenticación NTLM vulnerable a ataques de retransmisión (*NTLM Relay*).

### 2. Modelo de Segmentación Administrativa (Tiering Model):

```
+-------------------------------------------------------------+
|  TIER 0: Controladores de Dominio, AD CS, krbtgt, PKI       |
|  (Aislamiento total, solo administradores Tier 0)           |
+-------------------------------------------------------------+
                              |
+-------------------------------------------------------------+
|  TIER 1: Servidores de aplicaciones, Bases de Datos, Web    |
|  (Administrado exclusivamente por credenciales Tier 1)      |
+-------------------------------------------------------------+
                              |
+-------------------------------------------------------------+
|  TIER 2: Estaciones de trabajo de usuarios finales          |
|  (Ninguna credencial Tier 0/1 debe iniciar sesión aquí)     |
+-------------------------------------------------------------+
```

**Regla de Oro del Tiering**: Las credenciales de un nivel superior jamás deben almacenarse ni iniciar sesión en un nivel inferior para evitar que el compromiso de una estación de trabajo (Tier 2) exponga credenciales de Domain Admin (Tier 0).
