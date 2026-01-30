## [Enlace a diagrama en herramienta. Abrir con draw.io](https://drive.google.com/file/d/1tm9dzFFXFjhDu9zbO5jVMOAfIGzse0kc/view?usp=sharing)
<img  alt="image" src="https://github.com/user-attachments/assets/e6fc9b7d-19f6-4f0a-b215-5a63b0ae9ae4" />


## Modelo de Dominio (VC-002)

Esta sección describe el **modelo de dominio** de TravelHub, el cual representa los conceptos principales del negocio involucrados en el flujo transaccional de búsqueda, cotización, reserva y pago de hospedajes.  


---

### Alcance del Modelo

El modelo de dominio se centra en el **flujo crítico de reserva**, que incluye:

- Búsqueda y selección de hospedaje  
- Cotización y carrito provisional  
- Bloqueo temporal de disponibilidad (hold)  
- Confirmación de reserva  
- Procesamiento de pagos y reembolsos  

Conceptos informativos o de experiencia de usuario (por ejemplo, reseñas detalladas) se consideran **extensiones futuras del dominio** 

---

### Entidades del Dominio

Las entidades representan conceptos con **identidad propia** y **ciclo de vida** dentro del negocio:

- **Usuario**: Persona que interactúa con la plataforma para buscar y reservar hospedajes.
- **Propiedad**: Alojamiento ofrecido en la plataforma (hotel, hostal, apartamento, etc.).
- **Unidad**: Tipo de unidad alojable dentro de una propiedad (por ejemplo, habitación doble).
- **Oferta de Unidad (SKU de Habitación)**: Representa la unidad comercial vendible, incluyendo condiciones de tarifa y políticas asociadas.
- **Carrito**: Cotización activa asociada a un usuario para una única oferta de unidad.
- **Bloqueo Temporal (Hold)**: Reserva provisional de cupo asociada al carrito, con tiempo de expiración definido.
- **Reserva**: Confirmación del hospedaje para una oferta, fechas y ocupación específicas.
- **Pago**: Registro de un intento o confirmación de cobro asociado a una reserva.
- **Reembolso**: Devolución total o parcial de un pago asociado a una reserva.
- **Inventario**: Capacidad máxima vendible asociada a una oferta de unidad.
- **Pasarela de Pago**: Proveedor externo que procesa el pago (por ejemplo, Stripe, MercadoPago).

---

### Value Objects

Los Value Objects representan conceptos **sin identidad propia**, definidos únicamente por su valor, e inmutables dentro del dominio:

- **Rango de Fechas / Estadía**: Intervalo de check-in y check-out de una reserva.
- **Ocupación**: Cantidad de huéspedes asociados a una cotización o reserva.
- **Precio (Dinero)**: Monto y moneda aplicados a una cotización, pago o reembolso.
- **Política de Cancelación**: Condiciones bajo las cuales una reserva puede ser cancelada y reembolsada.
- **Amenidad**: Característica o servicio ofrecido por una propiedad (por ejemplo, WiFi, piscina).
- **País**: Contexto geográfico asociado a una propiedad, utilizado para reglas de negocio y moneda.

---

### Conceptos Derivados

- **Disponibilidad**: Concepto derivado que indica la capacidad actual para reservar una oferta en un período determinado.  
  La disponibilidad se calcula a partir del inventario, las reservas activas y los bloqueos temporales vigentes, y se sincroniza con sistemas externos (PMS).

---

### Reglas de Dominio Relevantes

- Un **carrito** representa una única cotización activa y está asociado a una sola oferta de unidad.
- El **bloqueo temporal** protege la disponibilidad durante un período limitado antes de confirmar una reserva.
- Una **reserva** puede generar uno o varios pagos y, eventualmente, uno o más reembolsos.
- El **inventario** define el límite máximo de venta; la **disponibilidad** representa el cupo restante.
- El **precio** siempre está asociado a una moneda y puede variar según fechas, ocupación y condiciones comerciales.

---

### Consideraciones de Evolución

El modelo está diseñado para evolucionar en futuras iteraciones, donde podrán incorporarse conceptos como:
- Reseñas y calificaciones de usuarios
- Gestión avanzada de inventario por canal o tarifa
- Reglas fiscales y de conversión monetaria más detalladas
- Componentes adicionales de operación y reporting
