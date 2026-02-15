[Link al modelo](https://drive.google.com/file/d/1DfVzH2Yxmhv5yXv_JRNu8G8UKUVNhyxP/view?usp=sharing)
<img alt="image" src="https://github.com/user-attachments/assets/d4a92034-9945-4434-bc6a-440750f3e7bb" />
<img alt="VistaInformaciónFinal" src="https://github.com/user-attachments/assets/28747aa4-779a-44fa-bdf5-62f22c3f77aa" />





Esta vista describe la estructura de los datos, las fronteras de consistencia (**Agregados**) y la lógica de negocio necesaria para cumplir con los **Atributos de Calidad (ASR)**, especialmente la búsqueda de disponibilidad en **< 800ms** e integración técnica con **1,200 hoteles**.




---

## 1. Decisiones de Diseño (DDD)

Para garantizar la escalabilidad y la modificabilidad, hemos aplicado los siguientes principios de **Domain-Driven Design**:

* **Encapsulamiento en Agregados:** Cada raíz de agregado garantiza la integridad de sus entidades internas.
* **Separación de Ciclos de Vida:** El catálogo de hospedaje (estático) está desacoplado de la oferta comercial (volátil) y de la reserva (transaccional).
* **Modelo de Lectura (CQRS):** Se define un índice de búsqueda desnormalizado (`Search_Index`) para optimizar el rendimiento de las consultas pesadas.

---

## 2. Catálogo de Agregados y Entidades

| Agregado | Raíz (Aggregate Root) | Propósito Principal |
| :--- | :--- | :--- |
| **Socio** | Partner | Gestión legal de proveedores e integración técnica (PMS). |
| **Hospedaje** | Propiedad | Información física, multimedia y ubicación geográfica. |
| **Oferta** | Oferta_SKU | Definición comercial de habitaciones, tarifas e inventario diario. |
| **Reserva** | Reserva | Gestión del contrato, estados de pago y bloqueos temporales. |
| **Reputación** | Reseña | Gestión de feedback verificado post-estadía. |
| **Notificación** | Notificacion | Trazabilidad de comunicaciones y vouchers enviados. |
| **Soporte** | Usuario, Auditoría | Identidad, perfiles de acceso y trazabilidad (PCI-DSS). |

---

## 3. Lógica de Negocio Crítica

### Gestión de Disponibilidad

La disponibilidad no es un valor estático, sino una proyección temporal calculada para cada fecha del calendario. La **Capacidad Real** se rige por la siguiente fórmula:

> **El Concepto de "Hold":** Para evitar el *overbooking* durante el proceso de pago, se utiliza un bloqueo temporal (15 min) que reserva el cupo antes de confirmar la transacción financiera. Si el pago falla o expira, el sistema libera automáticamente esta capacidad.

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

---

## 6. Consideraciones de Implementación

* **Consistencia:** El sistema utiliza consistencia **fuerte** dentro de los agregados y consistencia **eventual** para las proyecciones de búsqueda y auditoría.
* **Seguridad:** Los datos sensibles de pago residen exclusivamente en el microservicio de pagos, cumpliendo con **PCI-DSS**.

---

## 📖 Glosario de Términos

### Conceptos de Dominio

* **SKU (Stock Keeping Unit):** Unidad vendible mínima (Propiedad + Habitación + Tarifa).
* **Hold (Bloqueo Temporal):** Reserva de cupo provisional mientras se procesa el pago.
* **Capacidad Real:** Cantidad de unidades disponibles tras restar reservas y bloqueos activos.
* **Voucher:** Comprobante digital de reserva exitosa.

### Conceptos de Arquitectura

* **Agregado (Aggregate):** Conjunto de objetos de dominio que se tratan como una unidad.
* **Aggregate Root:** Entidad principal que actúa como puerta de entrada al agregado.
* **VO (Value Object):** Objeto definido por sus atributos, sin identidad propia (ej. Moneda).
* **CQRS:** Segregación de operaciones de lectura y escritura para maximizar el desempeño.

### Integración

* **PMS (Property Management System):** Software del hotel con el que TravelHub sincroniza inventario.
* **ASR:** Atributos de calidad que guían las decisiones arquitectónicas.


