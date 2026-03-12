Diagrama de componentes [Draw.io](https://app.diagrams.net/#G19OpPb8h2Dn6BESm3f6r1kALnF0ZUehbz#%7B"pageId"%3A"cEJ-7TEfRxiCH4weYGy3"%7D)

![Sem 5 Component Diagram final](https://github.com/user-attachments/assets/95f0d752-f313-4266-8263-6bc18a47b918)


---

# Descripción del diagrama actualizado

El diagrama representa la arquitectura de alto nivel del sistema, mostrando la separación por capas (Canales, Exposición, Identidad, Microservicios Core, Persistencia e Integraciones externas) y la forma en que se coordinan los flujos críticos de negocio, especialmente el proceso de reservas.

## Estructura General

La arquitectura mantiene una organización por capas:

* **Canales Front**

  * Portal Web Partners
  * Portal Web Clientes
  * App Mobile Clientes

* **Capa de Exposición (Edge)**

  * WAF con rate limiting
  * API Gateway general

* **Identidad y Acceso**

  * IdentityAccessService
  * Integración con IdP externo (SSO/OAuth)

* **Microservicios Core**

  * SearchService (búsqueda)
  * BookingService (reservas)
  * PartnerManagementService (gestión partners)
  * PaymentsService (pagos)
  * NotificationService (notificaciones)
  * AuditTraceService (auditoría y trazabilidad)
  * SyncService (sincronización PMS)

El flujo principal es:
Canal → WAF → API Gateway → Microservicios → Persistencia / Eventos.

---

# Actualización 1: Unificación de los BFF en un API Gateway único

En la versión anterior se plantearon dos BFF:

* BFF para Partners
* BFF para Clientes

En esta entrega se tomó la decisión de: **unificar ambos en un único API Gateway general.**

### ¿Qué cambió?

| Antes | Ahora |
| --- | --- |
| ``` Clientes → BFF Clientes / Partners → BFF Partners ```| ``` Clientes → API Gateway / Partners → API Gateway``` |

La distinción Partners - Clientes queda arriba, en los canales de entrada, y se controla con:

* El **canal de entrada** (Portal Partners vs Portal Clientes).
* Las **rutas expuestas en el API Gateway**.
* Las **políticas de autorización (RBAC / claims)**.
* La segmentación lógica de endpoints.

Esto reduce reduce complejidad operativa, evita duplicación de lógica, centraliza autenticación, rate limiting y políticas y mantiene separación por dominio en los microservicios, no en la capa edge.

---

# Actualización 2: Inclusión explícita del patrón Saga de Orquestación

En esta entrega el diagrama deja explícito el patrón **Saga por orquestación** dentro del **BookingService**, usando el componente **BookingService ProcessManager**.

### ¿Por qué Booking?

Booking es el bounded context que “posee” el proceso de crear/formalizar/cancelar reserva, y necesita coordinar pasos largos con otros servicios (Availability, Payments, Notifications, PostSales, auditoría).

Se plantea una **Saga de Orquestación**. El ProcessManager mantiene el estado del flujo (pending/confirmed/failed/cancelled), dispara comandos/eventos hacia otros servicios, y ejecuta compensaciones cuando algo falla (rollback lógico).

Esto permite consistencia de eventos, manejo explícito de errores, mejor trazabilidad del proceso y evitar transacciones distribuidas.

[Diseño de flujos principales en patrón SAGA](https://github.com/santi8194/202611-MISW4501-proyecto-final-grupo12/wiki/Consistencia-Transaccional-Diseno-Detallado-Patron-SAGA)

---

# Impacto arquitectónico

Las dos actualizaciones nos permiten:

* Reducir complejidad en el edge (Gateway general).
* Aumentar claridad en la coordinación de procesos críticos (Saga).
* Fortalecer el alineamiento con DDD (Saga dentro del bounded context Booking).
* Hacer visible el manejo de procesos largos y compensaciones.