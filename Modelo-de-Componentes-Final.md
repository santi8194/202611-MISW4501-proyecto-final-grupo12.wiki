![diagramas_proy_final-Sem 5 Component Diagram](https://github.com/user-attachments/assets/ac84b16c-b96e-453a-8423-204c4a808e11)


# Descripción del Diagrama de Componentes

El diagrama de componentes presenta la arquitectura lógica de alto nivel del sistema, mostrando la organización por capas, las responsabilidades de cada componente y la forma en que se coordinan los flujos críticos del negocio, particularmente el proceso de reservas. Se evidencia la separación de responsabilidades, el desacoplamiento entre dominios y el manejo de procesos distribuidos mediante patrones orientados a eventos.

## Estructura General

La arquitectura se organiza en capas claramente definidas, lo que permite aislar responsabilidades técnicas y de negocio, mejorar la mantenibilidad y facilitar la evolución del sistema.

### **1. Canales (Front Channels)**

Corresponden a los puntos de entrada del sistema:

- **Portal Web Partners**
- **Portal Web Clientes**
- **App Mobile Clientes**

Cada canal consume las capacidades del backend a través de APIs expuestas en la capa edge, manteniendo independencia respecto a los microservicios.

---

### **2. Capa de Exposición (Edge Layer)**

Esta capa centraliza las preocupaciones transversales de seguridad, control y exposición de servicios:

- **WAF con rate limiting**: protege contra amenazas comunes, controla tráfico y mitiga abusos.
- **API Gateway general**: punto de entrada

El flujo principal del sistema se estructura como:

**Canales → WAF → API Gateway → Microservicios → Persistencia/Eventos**

---

### **3. Identidad y Acceso**

La arquitectura incorpora una capa dedicada al control de identidad:

- **IdentityAccessService**
- **Integración con IdP externo (SSO/OAuth)**

Esta capa gestiona autenticación, emisión y validación de tokens y control de acceso basado en roles (RBAC), desacoplando la lógica de seguridad de los microservicios.

---

### **4. Microservicios Core**

El sistema se organiza en microservicios alineados a bounded contexts del dominio:

- **SearchService**.
- **BookingService**.
- **PartnerManagementService**.
- **PaymentsService**.
- **NotificationService**.
- **AuditTraceService**.
- **SyncService**.

Cada servicio mantiene autonomía lógica, despliegue independiente y comunicación mediante APIs síncronas y eventos asíncronos.

---

## Decisiones Arquitectónicas Evidenciadas en el Diagrama de Componentes

A continuación, se describen las principales decisiones adoptadas y cómo se manifiestan en la arquitectura.

---

### 1. Arquitectura por Capas con Separación Clara de Responsabilidades

El modelo adopta una organización por capas (Canales, Edge, Identidad, Microservicios Core, Persistencia e Integraciones externas), con el objetivo de:

- aislar responsabilidades técnicas y de negocio,
- facilitar evolución independiente de componentes,
- mejorar mantenibilidad y gobernanza.

---

## 2. API Gateway como Punto Único de Entrada

La arquitectura define un **API Gateway general** como punto único de acceso al backend. Esta decisión permite:

- centralizar autenticación y autorización,
- aplicar políticas transversales (rate limiting, validación, versionamiento),
- controlar exposición de APIs,
- simplificar gobierno de servicios.

El Gateway abstrae la complejidad interna del sistema y mantiene desacoplados los canales de los microservicios.

---

## 3. Protección en el Edge mediante WAF y Control de Tráfico

Se incorpora un **WAF con rate limiting** en la capa edge para:

- mitigar ataques comunes,
- controlar abuso de APIs,
- reforzar seguridad antes del ingreso al backend.

Esta decisión responde a principios de defensa.

---

## 4. Gestión Centralizada de Identidad y Acceso

La arquitectura desacopla la seguridad mediante:

- integración con un **IdP externo (SSO/OAuth)**,
- validación de tokens en el edge,
- autorización basada en claims y RBAC.

Esto evita duplicar lógica de seguridad en los microservicios y facilita escalabilidad organizacional.

---

## 5. Diseño Basado en Microservicios Alineados a DDD

Los microservicios reflejan bounded contexts del dominio:

- **BookingService**: gestión del ciclo de vida de reservas.
- **SearchService**: consultas y exploración de catálogo.
- **PartnerManagementService**: administración de partners.
- **PaymentsService**: integración con pagos.
- **NotificationService**: comunicaciones.
- **AuditTraceService**: auditoría y trazabilidad.
- **SyncService**: sincronización con PMS externos.

Cada servicio mantiene autonomía lógica, despliegue independiente y control sobre su propio modelo de datos.

---

## 6. Coordinación de Procesos Distribuidos mediante Saga de Orquestación

El sistema implementa el patrón **Saga por orquestación** dentro del **BookingService**, para coordinar procesos largos que involucran múltiples servicios.

Esta decisión responde a:

- necesidad de manejar fallos parciales,
- evitar transacciones distribuidas (2PC),
- mantener desacoplamiento entre servicios,
- soportar consistencia eventual.

La Saga coordina pasos mediante comandos y eventos, mantiene estado del proceso y ejecuta compensaciones cuando ocurre un fallo.

[Diseño detallado SAGA para consistencia transaccional](https://github.com/santi8194/202611-MISW4501-proyecto-final-grupo12/wiki/Consistencia-Transaccional-Diseno-Detallado-Patron-SAGA)

---

## 7. Comunicación Híbrida: Sincrónica y Basada en Eventos

La arquitectura combina:

- comunicación sincrónica (APIs REST) para operaciones inmediatas,
- comunicación asíncrona mediante eventos para procesos distribuidos.

Esto permite equilibrio entre consistencia operativa y escalabilidad del sistema.

---

## 8. Trazabilidad y Observabilidad

Se incorpora un servicio dedicado (**AuditTraceService**) que permite:

- trazabilidad de operaciones,
- monitoreo de flujos distribuidos,
- soporte a cumplimiento normativo.

Esto se complementa con la coordinación explícita de la Saga.

---

## 9. Integración con Sistemas Externos mediante Anticorruption Layer

Las integraciones con sistemas externos (pagos y PMS) se gestionan mediante servicios dedicados, evitando contaminar los modelos internos del dominio.

Esta decisión preserva la integridad del diseño y reduce acoplamiento.
