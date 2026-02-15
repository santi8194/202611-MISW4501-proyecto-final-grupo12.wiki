![diagramas_proy_final-Sem 4 Component Diagram](https://github.com/user-attachments/assets/cabb5858-0552-4032-92c3-60c9f080ae52)

[Diagrama en Draw.io](https://app.diagrams.net/#G19OpPb8h2Dn6BESm3f6r1kALnF0ZUehbz#%7B"pageId"%3A"O15xX34UIAfltskU_wlJ"%7D)

---

Esta vista del **Diagrama de Componentes** describe cómo se organiza TravelHub en **canales**, **capa de entrada (edge)** y **microservicios core**, para cumplir los **Atributos de Calidad (ASR)**: rendimiento en búsqueda/consulta de disponibilidad, seguridad end-to-end (MFA, control de intentos, auditoría), y capacidad de integración con múltiples **partners/hoteles** (PMS/Channel Managers).

---

## 1. Panorama general del diagrama

El sistema se estructura en tres capas claras:

1. **Canales (Front doors)**

* **Web App (cliente final)** y **Web Mobile (cliente final)** consumen el sistema mediante el **BFF Web**.
* **Portal Partners (Agencias/Hoteles)** y/o API clients consumen el sistema mediante el **BFF Partners**.

2. **Capa de Entrada (Edge)**

* **WAF + Rate Limiting**: frena abuso, picos y tráfico elevado.
* **API Gateway**: enruta, aplica políticas y estandariza acceso a BFFs/servicios.

3. **Core Services**
   Microservicios con responsabilidades separadas: **Search**, **BookingService**, **PaymentsService**, **NotificationService**, **AuditTraceService**, **PartnerManagementService**, **PMSIntegration** y un **SyncService** (serverless) para sincronización.

---

## 2. Decisiones de diseño que se ven en el diagrama

### 2.1 BFF por canal (Web vs Partners)

Se usan **BFF Web** y **BFF Partners** para:

* evitar que el front quede acoplado a contratos internos,
* adaptar payloads y orquestar llamadas sin exponer complejidad,
* permitir evoluciones distintas (los cambios en el portal de partners no afectan al portal de cliente final y viceversa).

### 2.2 Seguridad “en la entrada” y “en el core”

* **IdentityAccessService** centraliza **login/sign up** y delega autenticación a un **Identity Provider externo (SSO/OAuth)** vía adaptador (**ADP**).
* **MFA** aparece como requisito explícito.
* **WAF/Rate limit** reduce riesgo de DoS/abuso.
* **SecurityAuditDecorator** refuerza políticas y lleva trazas hacia auditoría.

### 2.3 Integración con terceros vía adaptadores

Para no contaminar el dominio con SDKs y rarezas externas:

* **PaymentAdapter** encapsula el **Payment Gateway**.
* **NotificationService** se integra con **Notification Provider (Email/SMS)** vía ADP.
* **PMSIntegration** encapsula la conversación con **Hotel PMS / Channel Manager**.

### 2.4 Asincronía con bus de eventos

El diagrama muestra **tópicos/eventos** como backbone para:

* desacoplar procesos largos,
* evitar que fallas externas tumben el core,
* permitir proyecciones y auditoría sin bloquear el flujo transaccional.

---

## 3. Responsabilidades por componente

### Search + Search DB (índice)

* **Search** responde consultas de búsqueda y disponibilidad usando **Search DB (índice)**.
* Este índice existe para rendimiento: lecturas rápidas, estructura desnormalizada, orientada a consulta.

**Regla implícita:** Search *no calcula todo* en tiempo real.

### BookingService

* Orquesta el ciclo de vida de la reserva: **crear**, **confirmar**, **cancelar** y manejar estados.
* Publica/consume eventos para coordinar con pagos, notificaciones, auditoría y sincronización con PMS.

### PaymentsService + PaymentAdapter

* **PaymentsService** maneja intención/estado de pago y publica eventos de resultado (aprobado, fallido, reversado).
* **PaymentAdapter** aísla el proveedor (Payment Gateway) para poder tomar decisiones sin reescribir el core.

### NotificationService

* Construye y dispara notificaciones.
* Se integra con proveedor externo por ADP y se activa principalmente por eventos.

### AuditTraceService (+ sanitización)

* Centraliza **trazas auditables** (“historial…”) y **sanitiza logs** para evitar filtrar datos sensibles.
* Recibe señales desde **SecurityAuditDecorator** y desde eventos del core.

### PartnerManagementService

* Administra el ciclo de vida del partner: registro, consulta, administración.
* Publica eventos para disparar sincronizaciones o ajustes de integración.

### PMSIntegration + SyncService (serverless)

* **PMSIntegration**: integra operaciones y confirmaciones/validaciones contra PMS/Channel Manager.
* **SyncService**: ejecuta procesos de sincronización (trigger por evento/cron), ideal cuando se depende de terceros lentos o inconsistentes.

---

## 4. Flujos críticos reflejados en el diagrama

### 4.1 Búsqueda y disponibilidad (ASR de rendimiento)

**Cliente → WAF → API GW → BFF Web → Search → Search DB (índice)**

Punto clave: el SLA de búsqueda se sostiene porque **Search** lee de un **índice** diseñado para eso.

### 4.2 Reserva con coordinación (transacción + procesos largos)

**Cliente/Partner → BFF → BookingService**

* BookingService emite eventos para:

  * **PaymentsService** (cobro),
  * **NotificationService** (voucher/mensajes),
  * **AuditTraceService** (trazabilidad),
  * **PMSIntegration/SyncService** (confirmación y sincronización externa).

### 4.3 Reversos/cancelaciones (postventa)

Cuando hay cancelación o reverso:

* BookingService coordina la operación,
* PaymentsService emite eventos de reverso,
* NotificationService informa al usuario/partner,
* AuditTraceService registra todo.

---

## 5. Consistencia y confiabilidad

* **Consistencia fuerte**: dentro del flujo transaccional de **Booking/Payments** para estados críticos.
* **Consistencia eventual**: **auditoría**, **notificaciones**, **sincronización con PMS** y **proyecciones** de búsqueda.
* **Aislamiento de fallas externas**: si el proveedor de notificaciones o el PMS está caído, el core no colapsa; se reintenta por eventos.

---

## 6. Seguridad y cumplimiento

* **IdentityAccessService + IdP externo** para SSO/OAuth sin "reinventar" autenticación.
* **MFA obligatorio** para reducir compromiso de cuentas.
* **WAF/Rate limiting** para proteger la plataforma antes de que toque la lógica de negocio.
* **AuditTraceService** para evidencia y trazabilidad.

---

## Glosario mínimo del diagrama

* **BFF (Backend for Frontend):** backend específico por canal para simplificar y desacoplar front.
* **ADP (Adapter):** capa para integrar un proveedor externo sin filtrar dependencias al core.
* **Search DB (índice):** modelo de lectura optimizado para consultas rápidas.
* **Tópicos/Eventos:** comunicación asíncrona para desacoplar y coordinar procesos largos.
* **PMS/Channel Manager:** sistema del hotel para inventario, reservas y disponibilidad.