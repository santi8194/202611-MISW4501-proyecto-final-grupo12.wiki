### [Enlace a diagrama en draw.io](https://drive.google.com/file/d/19OpPb8h2Dn6BESm3f6r1kALnF0ZUehbz/view?usp=sharing)
---
## Visión de Arquitectura - Modelo de Despliegue

<img width="1527" height="70" alt="image" src="https://github.com/user-attachments/assets/12438b04-d1eb-4e78-8c8e-38650ab86590" />

![Modelo Despliegue](https://github.com/user-attachments/assets/3b158195-3ed9-4918-a46b-02b4d7d22275)

---

## Modelo de Despliegue

Esta sección describe el modelo de despliegue de TravelHub, mostrando cómo se distribuyen los componentes del sistema en zonas de infraestructura (borde público, cómputo, datos, eventos, analítica e integraciones), y cómo fluye el tráfico desde los canales (Web/Mobile/Partners) hacia los servicios core. El despliegue prioriza: **lecturas rápidas (Search local-first), enfoque transaccional (Saga), desacople por eventos y operación sencilla**.

### Alcance del Modelo

El modelo de despliegue cubre:

* Exposición pública de contenido estático y APIs (edge).
* Servicios de cómputo para BFFs, microservicios core y orquestación (Saga).
* Capa de identidad transversal.
* Persistencia transaccional y cache de disponibilidad.
* Flujo asíncrono: bus de eventos + cola de mensajes.
* Ingesta analítica y almacenamiento de datos.
* Integración con sistemas externos: PMS/Channel Manager, pasarela de pago y proveedor de notificaciones.
* Sincronización de datos de proveedor mediante `PartnerSyncService` (serverless).

---

## Zonas de Despliegue

### 1) Public / Edge

Zona expuesta a internet, optimizada para entrega rápida y control de entrada.

* **DNS (Resolución de dominio)**
  Dirige el tráfico de los usuarios al punto de entrada del sistema.

* **CDN (Cache y entrega)**
  Sirve contenido estático con baja latencia y reduce carga del origen.

* **Hosting estático (Web/Portal)**
  Aloja archivos del frontend (HTML/CSS/JS) del Web App y Portal Partners.

* **API Gateway (Enrutamiento HTTP)**
  Punto único de entrada para APIs. Encapsula enrutamiento a BFFs y aplica controles básicos.

**Flujo principal (edge):**
DNS → CDN → (Hosting estático) y CDN → API Gateway → BFFs

---

### 2) Identity

Zona que soporta autenticación y autorización de forma transversal.

* **Proveedor de Identidad (login/tokens) – `<<Función Serverless>>`**
  Responsable de AuthN: login, emisión/validación de tokens, SSO/OAuth si aplica.

* **IdentityAccessService (roles/políticas) – `<<Función Serverless>>`**
  Responsable de AuthZ: validación de permisos y políticas de acceso por rol (cliente/agencia/hotel/operación).

**Flujo de seguridad:**
BFFWeb/BFFPartners → AuthN (tokens) y → AuthZ (decisión de permisos)

---

### 3) Compute

Zona donde corre la lógica del sistema. Se separa por tipo de carga: request/response, procesos largos y sincronizaciones.

* **BFFWebService – `<<Función Serverless>>`**
  Backend-for-Frontend para canal cliente (Web/Mobile). Compone respuestas y enruta a servicios core.

* **BFFPartnersService – `<<Función Serverless>>`**
  BFF específico para Portal Partners. Maneja payloads y necesidades del canal partner.

* **Servicios core (Search/Booking/PostSales/PartnerMgmt) – `<<Contenedores/VMs>>`**
  Runtime principal de microservicios. Maneja lógica de negocio transaccional y consulta modelos de lectura. Publica eventos de dominio.

* **Motor de Workflows (Saga/Orquestación)**
  Orquesta procesos largos y compensaciones (hold/confirm/cancel/change con PMS + pagos + notificaciones + auditoría). Inicia desde servicios core (Start saga).

* **PaymentsService – `<<Contenedores/VMs>>`**
  Adaptador de pagos ejecutado como servicio persistente (útil para estabilidad y control en integraciones financieras).

* **NotificationService – `<<Función Serverless>>`**
  Adaptador de notificaciones. Envía mensajes a proveedor externo (email/SMS/WhatsApp). Puede operar por eventos.

* **PartnerSyncService – `<<Función Serverless>>`**
  Servicio de sincronización con el PMS/Channel Manager para mantener actualizado el modelo local de lectura (especialmente **Availability Cache** y catálogo). Puede dispararse por temporizador o señales/eventos.

* **AnalyticsIngestionService – `<<Función Serverless>>`**
  Consume eventos del bus/cola y carga datos al Data Lake con fines analíticos.

---

### 4) Data

Zona de persistencia. Se separa OLTP (verdad transaccional) de caches de lectura.

* **DB Transaccional (OLTP)**
  Fuente de verdad interna para reservas, postventa, partners y auditoría.

* **Availability Cache**
  Store de lectura rápida para disponibilidad. Lo consulta Search (local-first). Se alimenta por sincronización (PartnerSyncService) y/o proyecciones derivadas de eventos internos.

**Regla importante:**
Los servicios transaccionales escriben OLTP y publican eventos; el cache se actualiza por sincronización/proyección, no manualmente.

---

### 5) Events / Queues

Flujo asíncrono para desacople, resiliencia y analítica.

* **Bus de eventos (Pub/Sub)**
  Transporta hechos del negocio (`BookingCreated`, `PaymentCaptured`, `partnerConfirmed`, etc.).

* **Cola de mensajes**
  Buffer de trabajo y reintentos. Reduce impacto de picos.

Los servicios core publican eventos → Bus → Cola → consumidores (Analytics/Notifications/otros).

---

### 6) Analytics

Zona de datos analíticos (no transaccionales).

* **Data Lake (Almacenamiento analítico)**
  Guarda eventos/histórico para analítica y reporting.

* **Motor de consulta/SQL (sobre Lake/Warehouse)**
  Permite consultas analíticas, agregaciones e indicadores.

---

### 7) External

Sistemas externos.

* **Sistema Proveedor (PMS/Channel Manager)**
  Confirma/valida operaciones críticas: holds, confirmación de reserva, cambios, cancelaciones. Además alimenta la sincronización (PartnerSyncService).

* **Pasarela de Pago**
  Autoriza, captura y ejecuta pagos/reembolsos.

* **Proveedor de notificaciones**
  Entrega comunicaciones al usuario (email/SMS/WhatsApp).

---

## Flujos principales del despliegue

### Flujo 1: Navegación + Búsqueda (rápido)

1. Usuario carga Web/Portal desde Hosting estático vía CDN.
2. App llama APIs → API Gateway → BFF.
3. BFF → servicios core.
4. Search/servicios consultan **Availability Cache** (local) + OLTP según necesidad.

### Flujo 2: Reserva/Postventa

1. BFF → Booking/PostSales en servicios core.
2. Servicios core actualizan OLTP y disparan Start saga.
3. Saga valida con PMS + gestiona pagos + notifica + audita.
4. Se publican eventos al bus para desacoplar analítica y notificaciones.

### Flujo 3: Sincronización de disponibilidad (local-first)

1. `PartnerSyncService` consulta PMS/Channel Manager (polling o eventos).
2. Actualiza **Availability Cache** (y catálogo).
3. Emite eventos si es útil para trazabilidad/analítica.

---

## Justificación del despliegue

* **Serverless para BFF/Identity/Notifications/Ingestion/Sync:** cargas event-driven, menos operación, escalado simple.
* **Contenedores/VMs para servicios core:** control de runtime, latencia más estable y despliegue de microservicios con mayor tráfico.
* **Workflow engine para Saga:** hace explícita la coordinación y compensación.
* **Availability Cache:** reduce dependencia del PMS en tiempo real y habilita búsquedas rápidas.
* **Bus + cola:** desacopla y mejora resiliencia (fan-out + reintentos).