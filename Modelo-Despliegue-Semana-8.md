## Modelo de Despliegue - TravelHub (Versión SAGA & Direct Gateway)

Esta vista del **Diagrama de Despliegue** describe la infraestructura física y lógica sobre la cual se ejecuta TravelHub. Se ha actualizado para reflejar la eliminación de los componentes BFF, permitiendo una comunicación directa desde el API Gateway a los microservicios, e incorporando el **Orquestador SAGA** para garantizar la consistencia transaccional distribuida.

---

## 1. Diagrama de Despliegue
[Enlace a Draw.IO](https://app.diagrams.net/#G15vM0OrcvntO_y9bQBSvxvEsUkKK3szBP#%7B%22pageId%22%3A%22a9RZbZl0KBY1o7wJYOq1%22%7D)
![Despliegue Semana8](https://github.com/user-attachments/assets/b6274d9a-0a12-4626-9f32-e1fb9ad0fb88)

---

## 2. Panorama general del despliegue

El sistema se organiza en zonas lógicas que segregan las responsabilidades de cómputo, mensajería y persistencia:

1. **Canales (Frontend)**: Aplicaciones cliente (Web/Mobile) que interactúan mediante protocolos seguros.
2. **Public Edge (Acceso Unificado)**: Se elimina la capa de BFFs. El **API Gateway General** ahora asume el enrutamiento directo hacia los microservicios core, simplificando la topología de red y reduciendo la latencia.
3. **Core Services (Cómputo Transaccional)**:
* **Booking Service**: Actúa como el **Orquestador de la Saga**. Gestiona el estado de las reservas y coordina a los demás servicios.
* **Payments & Sync Services**: Participantes de la Saga que ejecutan transacciones locales y responden mediante eventos.


4. **Events (Mensajería)**: Se implementa **RabbitMQ** como el bus de eventos principal, permitiendo la comunicación asíncrona necesaria para el patrón Saga y la consistencia eventual.
5. **Data (Persistencia Especializada)**:
* **Saga Execution Log**: Base de datos dedicada (append-only) para el registro inmutable de los pasos de la saga, asegurando la recuperabilidad ante fallos.
* **Search DB & Cache**: Optimizados para cumplir con el ASR de respuesta en < 800ms.



---

## 3. Decisiones de Diseño y Atributos de Calidad

### 3.1 Consistencia Transaccional (Patrón SAGA)

Para garantizar la integridad de las reservas entre múltiples microservicios (Booking, Payments, Inventory), se despliega un **Orquestador centralizado** dentro del `Booking Service`. Este diseño permite:

* **Transacciones Compensatorias**: En caso de fallo en el pago o en la sincronización con el PMS externo, el orquestador dispara acciones de "rollback" automático a través de RabbitMQ.
* **Aislamiento**: Cada servicio mantiene su propia base de datos (Database per Service), evitando bloqueos distribuidos.

### 3.2 Simplificación de la Capa Edge

La **remoción de los BFFs** responde a una estrategia de reducir la sobrecarga de mantenimiento. El API Gateway gestiona ahora de forma centralizada:

* Autenticación y validación de tokens con el Identity Service.
* Rate Limiting y protección perimetral (WAF).
* Enrutamiento directo basado en paths a los servicios core.

### 3.3 Disponibilidad y Rendimiento (ASR)

* **Desacoplamiento vía RabbitMQ**: El uso de colas permite que el sistema siga aceptando peticiones de reserva aunque servicios externos (como una pasarela de pago o un PMS) experimenten degradación temporal.
* **Lecturas Optimizadas**: El `Search DB Index` se mantiene separado de las bases transaccionales para no impactar el rendimiento de la orquestación de reservas durante picos de búsqueda.

---

## 4. Seguridad en el Despliegue

* **Registro Inmutable**: El `Saga Execution Log` no solo sirve para la lógica de negocio, sino como una traza de auditoría técnica para reconstruir cualquier flujo transaccional.
* **Segregación de Tráfico**: El tráfico de gestión de eventos (RabbitMQ) ocurre en una red privada interna, aislada totalmente del acceso público.
* **Identidad**: Integración con IdP externos mediante OAuth2/OpenID Connect para una gestión de sesiones segura y estandarizada.