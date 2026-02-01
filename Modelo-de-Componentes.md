### [Enlace a diagrama en draw.io](https://drive.google.com/file/d/19OpPb8h2Dn6BESm3f6r1kALnF0ZUehbz/view?usp=sharing)
---
## Visión de Arquitectura - Modelo de Componentes

<img width="1526" height="80" alt="image" src="https://github.com/user-attachments/assets/0e67d8bb-1f01-4976-b076-64568a16b6b5" />

![Modelo Componentes](https://github.com/user-attachments/assets/7a935550-f1c9-43a8-b31b-73b3bbe05921)

| Convención |
|--- |
| ![Convención Modelo Componentes](https://github.com/user-attachments/assets/9b9ddf51-337e-471a-81e5-71c64eeb1786) |

---

## Modelo de Componentes

Esta sección describe el modelo de componentes de TravelHub, el cual define cómo se organiza el sistema a nivel de servicios y canales para soportar el flujo transaccional de búsqueda, disponibilidad, reserva, postventa, pagos, notificaciones y analítica para clientes y partners, garantizando desempeño en lectura y corrección en operaciones críticas mediante orquestación (Saga) y sincronización con proveedores.

### Alcance del Modelo

El modelo de componentes se centra en el flujo crítico end-to-end que incluye:

* Búsqueda y consulta de disponibilidad (cliente y partners)
* Creación y consulta de reservas
* Postventa (cambios, cancelaciones y reembolsos) con trazabilidad/auditoría
* Coordinación de procesos largos mediante orquestación (Saga)
* Publicación y consumo de eventos para analítica e integración desacoplada
* Sincronización con PMS para mantener modelos de lectura local actualizados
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

* **SearchService:** resuelve búsquedas rápidas y consistentes usando la base de datos y consulta disponibilidad desde un **Availability Cache/Store.**

  _Nota_: SearchService **no depende del PMS por cada query**.
* **BookingService:** gestiona creación/consulta de reservas y su ciclo de vida transaccional. Inicia procesos largos mediante orquestación(Saga). Publica eventos de dominio asociados a reservas/holds.
* **PostSalesService:** gestiona cambios, cancelaciones y postventa. Inicia procesos largos mediante orquestación (Saga) y garantiza trazabilidad/auditoría. Publica eventos de dominio asociados a cambios/cancelaciones.
* **PartnerManagementService:** gestiona oferta y operación del partner (propiedades, tarifas, inventario, acceso partner). Emite eventos cuando cambia inventario o tarifas/planes.
* **PaymentsService (Adapter):** encapsula la integración con pasarelas de pago para autorizar, capturar y reembolsar. Puede publicar eventos del resultado (p. ej., pago capturado o reembolso completado).
* **NotificationService (Adapter):** encapsula el envío de notificaciones por canales externos (email/SMS/WhatsApp). Publica eventos de resultado (enviado/fallido).
* **AuditTraceService:** registra auditoría funcional y trazabilidad relevante del negocio (acciones, actor, timestamp, cambios). Publica eventos de auditoría.
* **AnalyticsIngestionService:** consume eventos del bus y los transforma para alimentar almacenamiento analítico (data lake/warehouse).

Para evitar dependencia directa del PMS en flujos de búsqueda (lecturas), se introduce un componente de sincronización:

* **SupplierSyncService:** 
  * sincroniza desde el Hotel PMS / Channel Manager hacia modelos locales de lectura:
    * Transactional DB (catálogo, unidades, tarifas/planes)
    * Availability Cache/Store (disponibilidad local aproximada/reciente)
  * puede operar por temporizador (polling), por eventos/webhooks del PMS o un enfoque híbrido.
  * publica eventos de sincronización cuando sea útil (p. ej. CatalogUpdated, AvailabilityUpdated).

---

## Orquestación de Procesos Largos (Saga)

Para flujos con múltiples pasos y compensaciones (reserva, cancelación con reembolso, cambios), se utiliza orquestación:

* **OrchestrationService (Saga / Orquestación):**

  * coordina secuencias de pasos entre proveedor (PMS), pagos, notificaciones y auditoría.
  * maneja fallos, reintentos, timeouts y compensaciones (por ejemplo, anular autorización de pago si el proveedor rechaza).
  * verifica con PMS en operaciones críticas: hold/confirmación/cambio/cancelación.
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

* **Transactional DB:** persistencia OLTP para reservas, postventa, partners y auditoría (fuente transaccional). Alimentado principalmente por SupplierSyncService y/o cambios de partners.
* **Availability Cache:** store local para disponibilidad consultada por SearchService. Se alimenta por **SupplierSyncService** y/o proyecciones de eventos internos.
* **Event Bus / Queue:** Bus asíncrono donde se publican “hechos” del negocio, habilitando unna distribución y consumo desacoplado (analítica, auditoría extendida, notificaciones, extensiones futuras).
* **Data Lake/Warehouse:** capa analítica alimentada por eventos (AnalyticsIngestionService), expone insights para partners.

---

## Conexiones y Colaboraciones Principales

### Flujos síncronos (HTTP/REST)

* Canales → API Gateway → BFF correspondiente.
* BFF Web → SearchService / BookingService / PostSalesService.
* BFF Partners → PartnerManagementService / SearchService / BookingService / PostSalesService.
* OrchestrationService → PMS / PaymentsService / NotificationService / AuditTraceService.
* SupplierSyncService → PMS (sync por polling/webhook) y actualiza Transactional DB + Availability Cache/Store.

### Flujos asíncronos (Eventos)

Publicadores típicos hacia el **Event Bus**:

* **BookingService:** `BookingCreated`, `BookingFailed`, `HoldCreated`, `HoldExpired`
* **PostSalesService:** `BookingChanged`, `BookingCancelled`
* **OrchestrationService:** `PaymentAuthorized`, `PaymentCaptured`, `RefundRequested`, `RefundCompleted`, `PartnerConfirmed`, `PartnerRejected`
* **PartnerManagementService:** `InventoryUpdated`, `RatePlanUpdated`
* **SupplierSyncService:** `CatalogUpdated`, `AvailabilityUpdated`
* **NotificationService:** `NotificationSent`
* **AuditTraceService:** `AuditRecorded`

---

## Reglas de Arquitectura Relevantes

* Los canales no consumen servicios de dominio directamente: siempre pasan por **API Gateway + BFF**.
* Search se diseña local-first: consulta Transactional DB + Availability Cache/Store, evitando dependencia del PMS en cada búsqueda.
* La exactitud transaccional se garantiza en la Saga, que valida con PMS en operaciones críticas (hold/confirm/cambio/cancelación).
* Evitar “dual write”: los servicios transaccionales actualizan Transactional DB y publican eventos; el cache se actualiza por sincronización y/o proyecciones.
* Los eventos representan “hechos ocurridos” y habilitan extensiones sin modificar emisores.
* La autorización se resuelve en el borde mediante **IdentityAccessService**, evitando duplicación de políticas en cada servicio.
* La analítica se alimenta preferiblemente desde eventos para evitar impacto en cargas transaccionales.