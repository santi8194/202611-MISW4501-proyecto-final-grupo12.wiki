## Visión de Arquitectura - Modelo de Componentes

<img width="1526" height="101" alt="image" src="https://github.com/user-attachments/assets/0e67d8bb-1f01-4976-b076-64568a16b6b5" />

![Modelo Componentes](https://github.com/user-attachments/assets/f597282b-50ad-40ae-be5c-9f7098b915a6)

| Convención |
|--- |
| ![Convención Modelo Componentes](https://github.com/user-attachments/assets/9b9ddf51-337e-471a-81e5-71c64eeb1786) |

---

## Modelo de Componentes

Esta sección describe el modelo de componentes de TravelHub, el cual define cómo se organiza el sistema a nivel de servicios y canales para soportar el flujo transaccional de búsqueda, disponibilidad, reserva, postventa, pagos y analítica para clientes y partners.

### Alcance del Modelo

El modelo de componentes se centra en el flujo crítico end-to-end que incluye:

* Búsqueda y consulta de disponibilidad (cliente y partners)
* Creación y consulta de reservas
* Postventa (cambios, cancelaciones y reembolsos) con trazabilidad/auditoría
* Coordinación de procesos largos mediante orquestación (Saga)
* Publicación y consumo de eventos para analítica e integración desacoplada
* Autenticación/autorización transversal para canales cliente y partners

---

## Canales (Front)

Los canales representan las interfaces que consumen capacidades del sistema:

* **Web App (Cliente final):** canal principal para búsqueda y reserva.
* **Web Mobile (Cliente final):** experiencia móvil, consume las mismas capacidades transaccionales vía APIs.
* **Portal Partners (Agencias/Hoteles):** canal para gestión operativa (inventario/oferta) y consumo de analíticas e insights.

---

## Capa de Exposición

Esta capa centraliza el acceso a capacidades internas y desacopla los canales de los servicios de dominio:

* **API Gateway:** punto de entrada para APIs.
* **BFF Web:** adapta APIs a necesidades del canal cliente (Web/Mobile).
* **BFF Partners:** adapta APIs al canal partners.

---

## Identidad y Acceso

La seguridad es transversal y se aplica en el borde para evitar propagar complejidad de permisos a todos los servicios:

* **IdentityAccessService:** capa de autorización y control de roles/permisos. Emite decisiones de acceso y aplica políticas.
* **Identity Provider (Externo):** proveedor de identidad (SSO/OAuth) responsable de autenticación y emisión/validación de tokens.

---

## Servicios de Dominio (Microservicios)

Los servicios encapsulan responsabilidades del negocio y operan de forma independiente, comunicándose por HTTP (síncrono) y eventos (asíncrono):

* **SearchService:** resuelve búsquedas rápidas y consistentes; puede consultar disponibilidad en sistemas externos.
* **BookingService:** gestiona creación/consulta de reservas y su ciclo de vida transaccional. Inicia procesos largos mediante orquestación.
* **PostSalesService:** gestiona cambios, cancelaciones y postventa. Inicia procesos largos y garantiza trazabilidad/auditoría.
* **PartnerManagementService:** gestiona oferta y operación del partner (propiedades, tarifas, inventario, acceso partner). Emite eventos cuando cambia inventario o tarifas/planes.
* **PaymentsService (Adapter):** encapsula la integración con pasarelas de pago para autorizar, capturar y reembolsar.
* **NotificationService (Adapter):** encapsula el envío de notificaciones por canales externos (email/SMS/WhatsApp).
* **AuditTraceService:** registra auditoría funcional y trazabilidad relevante del negocio (acciones, actor, timestamp, cambios).
* **AnalyticsIngestionService:** consume eventos del bus y los transforma para alimentar almacenamiento analítico (data lake/warehouse).

---

## Orquestación de Procesos Largos (Saga)

Para flujos con múltiples pasos y compensaciones (reserva, cancelación con reembolso, cambios), se utiliza orquestación:

* **OrchestrationService (Saga / Orquestación):**

  * coordina secuencias de pasos entre proveedor (PMS), pagos, notificaciones y auditoría.
  * maneja fallos, reintentos, timeouts y compensaciones (por ejemplo, anular autorización de pago si el proveedor rechaza).
  * publica eventos de avance y cierre de proceso para desacoplar consumidores.

---

## Integraciones Externas

Componentes fuera del control directo del sistema:

* **Hotel PMS / Channel Manager:** fuente/validador de inventario y reservas del proveedor (confirmaciones, cambios, cancelaciones).
* **Payment Gateway:** procesa pagos y reembolsos (captura, autorización, devolución).
* **Notification Provider:** canal externo para comunicaciones (email/SMS/WhatsApp).

---

## Datos y Eventos

Los stores y el bus soportan desacople, escalabilidad y analítica:

* **Transactional DB:** persistencia OLTP para reservas, postventa, partners y auditoría (fuente transaccional).
* **Search Index:** índice para búsqueda y consultas rápidas; alimentado por SearchService y/o actualizaciones de partners.
* **Event Bus / Queue:** Bus asíncrono donde se publican “hechos” del negocio, habilitando unna distribución y consumo desacoplado (analítica, auditoría extendida, notificaciones, extensiones futuras).
* **Data Lake/Warehouse:** capa analítica alimentada por eventos (AnalyticsIngestionService), expone insights para partners.

---

## Conexiones y Colaboraciones Principales

### Flujos síncronos (HTTP/REST)

* Canales → API Gateway → BFF correspondiente.
* BFF Web → SearchService / BookingService / PostSalesService.
* BFF Partners → PartnerManagementService / SearchService / BookingService / PostSalesService.
* OrchestrationService → PMS / PaymentsService / NotificationService / AuditTraceService.

### Flujos asíncronos (Eventos)

Publicadores típicos hacia el **Event Bus**:

* **BookingService:** `BookingCreated`, `BookingFailed`
* **PostSalesService:** `BookingChanged`, `BookingCancelled`
* **OrchestrationService:** `PaymentAuthorized`, `PaymentCaptured`, `RefundRequested`, `RefundCompleted`, `PartnerConfirmed`, `PartnerRejected`
* **PartnerManagementService:** `InventoryUpdated`, `RatePlanUpdated`
* **NotificationService:** `NotificationSent`
* **AuditTraceService:** `AuditRecorded`

Consumidor principal:

* **AnalyticsIngestionService** → Data Lake/Warehouse → Portal Partners

---

## Reglas de Arquitectura Relevantes

* Los canales no consumen servicios de dominio directamente: siempre pasan por **API Gateway + BFF**.
* Los servicios de dominio encapsulan reglas y estados propios; la coordinación multi-servicio se delega a **OrchestrationService (Saga)**.
* Los eventos representan “hechos ocurridos” y habilitan extensiones sin modificar emisores.
* La autorización se resuelve en el borde mediante **IdentityAccessService**, evitando duplicación de políticas en cada servicio.
* La analítica se alimenta preferiblemente desde eventos para evitar impacto en cargas transaccionales.