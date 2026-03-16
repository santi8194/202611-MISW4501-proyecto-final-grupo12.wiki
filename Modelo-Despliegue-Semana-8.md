# Modelo de Despliegue - TravelHub

Esta vista del **Diagrama de Despliegue** describe la infraestructura física y lógica sobre la cual se ejecuta TravelHub. La versión final refleja una arquitectura **multi-AZ**, orientada a eventos y desacoplada, con autenticación delegada a Cognito, orquestación SAGA independiente del dominio y sincronización externa basada en eventos.

---

## 1. Diagrama de Despliegue

[Enlace a Draw.IO](https://app.diagrams.net/#G15vM0OrcvntO_y9bQBSvxvEsUkKK3szBP#%7B"pageId"%3A"a9RZbZl0KBY1o7wJYOq1"%7D)

![Despliegue Semana8](https://github.com/user-attachments/assets/cdf9d7d2-e7be-42ba-b975-3daf1105a390)

---

## 2. Panorama general del despliegue

### 2.1 Canales (Frontend)

Incluyen:

* Portal Web Clientes
* Portal Web Partners
* App Mobile

Todos consumen APIs mediante HTTPS y autenticación vía Cognito.

---

### 2.2 Public Edge

La capa Edge centraliza el acceso al sistema mediante:

* **AWS WAF + Rate limit** para protección perimetral.
* **Application Load Balancer (ALB)** como punto de entrada HTTP.
* **API Gateway** para control de tráfico y validación temprana.

Responsabilidades principales:

* Validación del JWT emitido por Cognito.
* Rate limiting y protección ante ataques comunes.
* Enrutamiento hacia los servicios desplegados en múltiples AZ.

---

### 2.3 Gestión de Identidad

La autenticación se delega completamente a **Amazon Cognito**, utilizando OAuth2/OIDC.

Características:

* MFA obligatorio para usuarios administrativos.
* Tokens JWT firmados.
* Integración directa con ALB/API Gateway.

La autorización se implementa de forma distribuida mediante validación de claims y RBAC en los microservicios.

---

### 2.4 Core Services

Los microservicios principales se despliegan en un clúster **ECS Fargate multi-AZ**, mientras que los servicios de soporte se despliegan como funciones Serverless, permitiendo resiliencia y autoescalado horizontal.

#### Servicios principales:

**Booking Service**

* Dueño del agregado de reservas.
* Maneja persistencia transaccional.
* Reacciona a eventos externos.

**Saga Orchestrator**

* Servicio independiente del dominio.
* Coordina flujos distribuidos mediante eventos.
* Ejecuta transacciones compensatorias.

**Payments Service**

* Procesamiento desacoplado vía eventos.
* Integración con pasarelas externas.

**Partner Management Service**

* Gestión de partners y configuración operativa.

**Search Service**

* Servicio orientado a consultas (modelo CQRS).
* Mantiene un índice optimizado (OpenSearch) con datos del dominio.
* Se actualiza mediante eventos publicados por servicios core.
* Optimiza lecturas complejas (búsqueda, filtros, ranking).

#### Servicios serverless:

**Sync Service**

* Integrador de PMS externos.
* Normaliza eventos y los publica al broker.
* Mantiene estado técnico (idempotencia y reintentos).


---

### 2.5 Eventos y Mensajería

Se utiliza **Amazon MQ** como broker principal.

Responsabilidades:

* Comunicación asíncrona entre servicios.
* Coordinación del patrón Saga.
* Aislamiento ante fallos de integraciones externas.

---

### 2.6 Data y Persistencia

Cada servicio mantiene su persistencia propia siguiendo *database per service*.

#### Componentes:

**Bases transaccionales (RDS Multi-AZ)**

* Booking DB
* Payments DB
* Partner DB

Permiten alta disponibilidad mediante failover automático.

**Saga Execution Log (DynamoDB)**
Registro append-only de ejecución de sagas, optimizado para auditoría y recuperación.

**Search Index (OpenSearch)**
Optimizado para consultas complejas (<800 ms p95).

**Sync State DB (DynamoDB)**
Estado técnico de integración: deduplicación, offsets y reintentos.

---

## 3. Decisiones de Diseño y Atributos de Calidad

### 3.1 Consistencia Transaccional (Patrón SAGA)

Se adopta un **orquestador independiente** para coordinar operaciones distribuidas entre servicios.

Beneficios:

* Transacciones compensatorias automáticas.
* Aislamiento entre servicios.
* Consistencia eventual sin bloqueos distribuidos.

---

### 3.2 Alta Disponibilidad y Escalabilidad

El despliegue se diseña para cumplir los requisitos del enunciado:

* Disponibilidad objetivo ≥ 99.95% 
* Autoescalado horizontal por servicio 

Estrategias:

* Despliegue multi-AZ.
* Balanceo dinámico de carga.
* Persistencia replicada.

---

### 3.3 Arquitectura Event-Driven

El uso de mensajería permite:

* desacoplamiento entre dominios
* resiliencia ante fallos externos
* escalabilidad independiente

El Sync Service publica eventos sin acoplarse al dominio.

---

### 3.4 Rendimiento

El diseño cumple los objetivos:

* búsqueda ≤ 800ms p95 
* disponibilidad ≤ 200ms p99 

Se logra mediante:

* OpenSearch dedicado
* desacoplamiento lectura/escritura

---

## 4. Seguridad en el Despliegue

### 4.1 Protección de acceso

* Cognito + JWT.
* Validación en gateway y servicios.
* MFA obligatorio (admins) 

---

### 4.2 Protección de datos

* TLS 1.2+ en tránsito 
* AES-256 en reposo 

---

### 4.3 Auditoría y trazabilidad

Se registran:

* operaciones sensibles
* identidad del usuario
* timestamp e IP

El Saga Log complementa la trazabilidad distribuida.