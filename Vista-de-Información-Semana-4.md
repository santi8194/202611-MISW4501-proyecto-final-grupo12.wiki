# 🏛️ Vista de Información: Arquitectura de TravelHub

Esta vista describe la estructura de los datos, las fronteras de consistencia (**Agregados**) y la lógica de negocio necesaria para cumplir con los **Atributos de Calidad (ASR)**, especialmente la búsqueda de disponibilidad en **< 800ms** e integración técnica con **1,200 hoteles**.

---

## 1. Decisiones de Diseño (DDD)

Para garantizar la escalabilidad y la modificabilidad, hemos aplicado los siguientes principios:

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
La disponibilidad no es un valor estático, sino una proyección temporal. La **Capacidad Real** se rige por:

$$Capacidad_{Real} = Capacidad_{Total} - (Reservas_{Confirmadas} + Holds_{Activos})$$

> **El Concepto de "Hold":** Bloqueo temporal (15 min) que reserva el cupo antes de confirmar la transacción. Si el pago falla, el sistema libera automáticamente esta capacidad.

---

## 4. Modelo de Proyección para Búsqueda (SearchDB)

Para alcanzar el ASR de rendimiento, el sistema proyecta datos hacia un índice plano:

* **Atributos Desnormalizados:** Nombre del hotel, estrellas, ciudad, coordenadas.
* **Datos Dinámicos:** Precio mínimo por SKU, promedio de calificaciones y mapa de fechas.

---

## 5. Matriz de Cardinalidades

| Relación | Descripción |
| :--- | :--- |
| **Partner (1) : Propiedad (N)** | Un socio administra múltiples hoteles. |
| **Propiedad (1) : Oferta_SKU (N)** | Un hotel define diversos productos y tarifas. |
| **Oferta_SKU (1) : Inventario (N)** | Una oferta posee un calendario de cupos por fecha. |
| **Reserva (1) : Pago (N)** | Soporte para múltiples intentos de pago. |
| **Reserva (1) : Reseña (0..1)** | Solo una calificación por estadía verificada. |

---

## 📖 Glosario de Términos

* **SKU:** Unidad vendible mínima (Propiedad + Habitación + Tarifa).
* **Hold:** Reserva de cupo provisional durante el pago.
* **PMS:** Software del hotel para sincronizar inventario.
* **CQRS:** Separación de lectura y escritura para máximo desempeño.

---

## 📊 Diagrama de Clases (Mermaid)

```mermaid
classDiagram
    direction TB
    namespace Agregado_Socio {
        class Partner { <<Raiz>> }
        class Configuracion_PMS { <<Entidad>> }
    }
    Partner "1" -- "*" Propiedad : Gestiona
    Propiedad "1" -- "*" Oferta_SKU : Define
    Oferta_SKU "1" *-- "*" Inventario : Calendario
    Reserva "*" -- "1" Oferta_SKU : Vincula