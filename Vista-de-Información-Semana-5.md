[Link al modelo](https://drive.google.com/file/d/14aWdo1jJ-GiBAStDnu05jrRvYHYGsc_D/view?usp=sharing)
<img alt="image" src="https://github.com/user-attachments/assets/a72cda8d-a0f4-4208-9b6d-19ef62ea062c" />
<img alt="2 VistaInformaciónFinal 2 0" src="https://github.com/user-attachments/assets/a2f4d3f1-b57c-4625-a206-cb46c9e25f32" />


Esta vista describe la estructura de los datos, las fronteras de consistencia (**Agregados**) y la lógica de negocio necesaria para cumplir con los **Atributos de Calidad (ASR)**, especialmente la búsqueda de disponibilidad en **< 800ms**, integración técnica con **1,200 hoteles** y el procesamiento confiable de pagos transaccionales de extremo a extremo.

---

## 1. Decisiones de Diseño (DDD)

Para garantizar la escalabilidad y la modificabilidad, hemos aplicado los siguientes principios de **Domain-Driven Design** y patrones distribuidos:

* **Encapsulamiento en Agregados:** Cada raíz de agregado garantiza la integridad de sus entidades internas.
* **Separación de Ciclos de Vida:** El catálogo de hospedaje (estático) está desacoplado de la oferta comercial (volátil) y de la reserva (transaccional).
* **Consistencia Transaccional (Patrón Saga):** Implementación de un orquestador encapsulado en el dominio transaccional para manejar flujos de larga duración entre microservicios (Pagos, PMS) sin requerir bloqueos de bases de datos distribuidas.
* **Modelo de Lectura (CQRS):** Se define un índice de búsqueda desnormalizado (`Search_Index`) para optimizar el rendimiento de las consultas pesadas separándolo de las transacciones de escritura.

---

## 2. Catálogo de Agregados y Entidades

| Agregado | Raíz (Aggregate Root) | Propósito Principal |
| :--- | :--- | :--- |
| **Socio** | Partner | Gestión legal de proveedores e integración técnica (PMS). |
| **Hospedaje** | Propiedad | Información física, multimedia y ubicación geográfica. |
| **Oferta** | Oferta_SKU | Definición comercial de habitaciones, tarifas e inventario diario. |
| **Reserva** | Reserva | Gestión del contrato, estados de pago y bloqueos temporales. |
| **Orquestación (Saga)** | Saga_Instance | **(Técnico)** Gestión del estado transaccional distribuido, coordinando pagos, PMS y compensaciones (Rollbacks). |
| **Reputación** | Reseña | Gestión de feedback verificado post-estadía. |
| **Notificación** | Notificacion | Trazabilidad de comunicaciones y vouchers enviados. |
| **Soporte** | Usuario, Auditoría | Identidad, perfiles de acceso y trazabilidad (PCI-DSS). |

---

## 3. Lógica de Negocio Crítica

### Gestión de Disponibilidad y Bloqueos
La disponibilidad no es un valor estático, sino una proyección temporal calculada para cada fecha del calendario. La **Capacidad Real** se rige por la siguiente fórmula:

> **El Concepto de "Hold":** Para evitar el *overbooking* durante el proceso de compra, se utiliza un bloqueo temporal (15 min) que reserva el cupo en el carrito antes de confirmar la transacción financiera. Si el proceso falla o expira, el sistema libera automáticamente esta capacidad.

### Transacciones Distribuidas (Saga)
Para garantizar la integridad de los datos entre el inventario global (PMS), los cobros (PaymentsService) y la base de datos local de reservas, se utiliza el **Patrón Saga (Orquestación)**. 
* Si todo es exitoso ("Camino Feliz"), la saga confirma el pago y el bloqueo en el hotel. 
* Si ocurre un error o un rechazo manual, el Motor de la Saga ejecuta transacciones compensatorias en orden inverso (*LIFO*), como reversar cobros en tarjetas de crédito y liberar cupos internacionales, asegurando la consistencia eventual.

---

## 4. Modelo de Proyección para Búsqueda (SearchDB)

Para alcanzar el ASR de rendimiento, el sistema proyecta datos desde el modelo de escritura (transaccional) hacia un índice plano en la base de datos de búsqueda:

* **Atributos Desnormalizados:** Nombre del hotel, estrellas, ciudad, coordenadas.
* **Datos Dinámicos:** Precio mínimo por SKU, promedio de calificaciones (Reputación) y mapa de fechas disponibles.

---

## 5. Matriz de Cardinalidades

* **Partner (1) : Propiedad (N):** Un socio puede administrar múltiples hoteles.
* **Propiedad (1) : Oferta_SKU (N):** Un hotel define diversos productos y tarifas.
* **Oferta_SKU (1) : Inventario (N):** Una oferta posee un calendario de cupos por fecha.
* **Reserva (1) : Pago (N):** Soporte para múltiples intentos de pago o pagos parciales.
* **Reserva (1) : Notificacion (N):** Una reserva dispara múltiples alertas.
* **Reserva (1) : Reseña (0..1):** Solo se permite una calificación por estadía verificada.
* **Reserva (1) : Saga_Instance (1):** El cambio de estado en la reserva detona de manera atómica la creación del orquestador.
* **Saga_Instance (1) : Saga_Execution_Log (N):** La saga registra una bitácora inmutable (*append-only*) de comandos enviados y payloads recibidos para futuras compensaciones.

---

## 6. Consideraciones de Implementación

* **Consistencia:** El sistema utiliza consistencia **fuerte y atómica** dentro de los límites locales de cada agregado (ej. Guardar la reserva e instanciar la Saga ocurren en la misma transacción ACID de BD), y consistencia **eventual** soportada por colas de mensajería (RabbitMQ) para las operaciones distribuidas y las vistas de búsqueda.
* **Seguridad:** Los datos sensibles de pago residen exclusivamente en el microservicio de pagos, cumpliendo con **PCI-DSS**. La bitácora de la Saga solo almacena referencias (tokens) no sensibles de transacciones.

---

## 📖 Glosario de Términos

### Conceptos de Dominio
* **SKU (Stock Keeping Unit):** Unidad vendible mínima (Propiedad + Habitación + Tarifa).
* **Hold (Bloqueo Temporal):** Reserva de cupo provisional mientras se procesa la orquestación de la reserva.
* **Capacidad Real:** Cantidad de unidades disponibles tras restar reservas y bloqueos activos.
* **Voucher:** Comprobante digital de reserva exitosa.

### Conceptos de Arquitectura
* **Agregado (Aggregate):** Conjunto de objetos de dominio que se tratan como una unidad lógica.
* **Aggregate Root:** Entidad principal que actúa como puerta de entrada al agregado.
* **VO (Value Object):** Objeto definido por sus atributos, sin identidad propia (ej. Moneda).
* **CQRS (Command Query Responsibility Segregation):** Segregación de operaciones de lectura y escritura para maximizar el desempeño.
* **Saga / Orquestador:** Patrón arquitectónico que divide una transacción global distribuida en múltiples transacciones locales encadenadas, coordinando el flujo de estados.
* **Compensación (Rollback):** Acción que deshace el impacto en negocio de una transacción local completada previamente dentro de una Saga (ej. Ejecutar un reembolso).

### Integración
* **PMS (Property Management System):** Software del hotel con el que TravelHub sincroniza inventario global.
* **ASR (Attribute-Driven Design):** Atributos de calidad que guían las decisiones arquitectónicas críticas del sistema.