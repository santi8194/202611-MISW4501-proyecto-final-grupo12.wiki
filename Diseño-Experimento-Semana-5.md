# 1. Titulo del experimento 

_Validación de Confiabilidad, Consistencia Transaccional y Lógica de Compensación mediante el Patrón Saga (Orquestador) y Mensajería Asíncrona en el Proceso de Reserva de TravelHub_

##  1.1 Propósito del experimento

El experimento tiene como propósito evaluar la capacidad de la arquitectura basada en microservicios para mantener la consistencia de los datos ante fallos parciales durante una transacción distribuida compleja (la creación de una reserva).

Específicamente, se validará el comportamiento del Orquestador Saga frente a un escenario de fallo tardío: un pago procesado exitosamente que posteriormente es rechazado por el sistema de gestión de propiedades (PMS) o un reinicio inesperado del servicio en medio de la transacción. El experimento demostrará que el sistema es capaz de coordinar y ejecutar correctamente las transacciones compensatorias (rollback del pago, liberación de la oferta y cancelación de la reserva) sin intervención manual.

##  1.2 Resultados esperados

1. El Orquestador Saga debe coordinar con éxito el flujo feliz (validar -> bloquear oferta -> pagar -> confirmar PMS -> notificar).
2. Escenario crítico (Fallo): Al simular un rechazo del PMS posterior a un pago exitoso, el Orquestador debe interceptar el fallo y disparar automáticamente la lógica de compensación (RefundPayment / Rollback Pago).
3. Escenario crítico (Reinicio): Si el PaymentService se reinicia durante el procesamiento el sistema debe recuperar el estado transaccional, reintentar o compensar automáticamente y no generar duplicaciones ni inconsistencias.
4. Tras el fallo, la propiedad debe quedar nuevamente disponible en el PMS (liberar oferta).
5. El estado final de la orden en el servicio Booking debe ser actualizado a Cancelada.
6. El usuario debe recibir una notificación adecuada informando que la reserva no pudo concretarse y que su dinero ha sido reembolsado.
7. Tolerancia a fallos: La base de datos del Orquestador debe registrar el estado de cada paso para garantizar que ninguna compensación se pierda si un microservicio se reinicia durante el proceso.
8. En todos los escenarios, el sistema no debe dejar estados huérfanos ni inconsistentes entre los microservicios involucrados (Booking, Payment, PMS)

## 1.3 Métricas Observables

* En el 100% de las ejecuciones del escenario de fallo, el estado final del sistema es consistente (Reserva Cancelada + Pago Reembolsado + Oferta Disponible). 
* No se generan reembolsos duplicados ante reintentos del endpoint de compensación. 
* Tiempo máximo para ejecutar compensación debe ser de 5 segundos. 
* En caso de que se reinicie el servicio del orquestador, debe reanudarse en menos de 30 segundos después del reinicio .
* No debe haber pérdida de mensajes en el broker
* Bajo carga de varias transacciones concurrentes, no deben generarse inconsistencias.


##  1.4 Recursos requeridos

1. Entorno Docker para despliegue local de los microservicios.
2. Microservicios implementados (Mock o versiones simplificadas): Booking, Saga Orchestrator, PaymentsService, PmsIntegration, NotificacionService.
3. Base de datos para el mantenimiento del estado del Orquestador Saga y el estado transaccional (Ej. PostgreSQL o Redis).
4. Herramienta para simulación de peticiones y evaluación de escenarios (Postman o una suite de pruebas automatizadas en Python/Node).


##  1.5 Elementos de arquitectura involucrados

La arquitectura experimental se basa en la Orquestación de transacciones distribuidas:

1. Saga Orchestrator: Componente centralizado que dirige el flujo de la transacción y dicta qué servicio debe actuar, este está embebido en el servicio de Booking
2. Microservicios de Dominio: Ejecutores de las acciones locales (Booking, Payments, PMS, Notificaciones).
3. Message Broker: Canal asíncrono (RabbitMQ) para publicación de comandos y eventos.
4. Base de datos de estado: Persistencia del estado actual de la saga (pasos completados) para garantizar la resiliencia de la transacción.


##  1.6 Esfuerzo estimado

* Implementación del servicio Orquestador y máquina de estados: 8 horas
* Implementación de mocks para PMS, Payments (incluyendo endpoints de compensación/rollback): 6 horas
* Implementación de Booking y Notificaciones: 5 horas
* Configuración de la infraestructura (Docker) y base de datos de estado: 5 horas
* Diseño de pruebas (flujo feliz y flujo de fallo) y análisis de resultados: 6 horas

Total estimado: 30 horas aprox.

## 1.7 Interpretación de Resultados

La hipótesis se considerará validada si:
* El 100% de las ejecuciones del escenario de fallo producen: 
   * Estado final consistente entre Booking, Payments y PMS. 
   * Reembolso exitoso sin duplicación. 
   * Liberación efectiva de la oferta en el PMS. 
* No existen estados intermedios inconsistentes tras finalizar la compensación. 
* Ante reinicio del Orchestrator, la saga se reanuda desde el último estado persistido. 
* El tiempo total de compensación no supera los 5 segundos ante fallo y 30 segundos ante reinicio.

La hipótesis se considerará parcialmente validada si: 
* La compensación ocurre, pero existen inconsistencias temporales superiores a 15 segundos. 
* Se requieren reintentos manuales para finalizar la saga. 

La hipótesis se considerará refutada si: 
* Se presentan estados inconsistentes permanentes. 
* Se generan reembolsos duplicados. 
* La saga no puede recuperarse tras reinicio del orquestador. 


# 2. Hipótesis de diseño

En una Arquitectura de Microservicios con comunicación asíncrona mediante mensajería, la implementación de un patrón Saga con Orquestador centralizado garantizará la consistencia eventual y la integridad de los datos en procesos de negocio distribuidos. Ante el fallo de un componente en una etapa avanzada de la transacción (como el PMS fallando tras un pago exitoso) o reinicio inesperado del Payment Service, el orquestador será capaz de ejecutar transacciones compensatorias fiables, revirtiendo el sistema a un estado consistente y evitando retenciones de dinero injustificadas para el usuario.

## 2.1 Punto de sensibilidad

Los principales puntos de sensibilidad son:
1. Fallo en las transacciones compensatorias: ¿Qué pasa si el PaymentsService está caído justo en el momento en que el Orquestador intenta hacer el reembolso? (El orquestador debe encolar o reintentar la compensación).
2. Condiciones de carrera o latencia excesiva en las respuestas de los sistemas externos (como el PMS).

## 2.2 Historia de arquitectura asociada

### * HU-Web-04 – Pagar y confirmar reserva
_Como Viajero quiero pagar la oferta de hospedaje seleccionada y recibir una confirmación final para asegurar que mi viaje está garantizado. En caso de que la propiedad ya no esté disponible tras el pago, quiero que mi dinero sea reembolsado inmediatamente y se me notifique del error._

### * HUA-42
_Cuando ocurre una falla parcial en un microservicio crítico (PaymentService), el sistema debe continuar operando sin interrumpir el flujo principal, mediante desacoplamiento y manejo automático de errores._

### * HUA-45
_Cuando ocurre una anomalía en el sistema de cobros, reservas o impuestos, dado que el sistema monitorea operaciones sensible, quiero detectar la falla rápidamente, para que se minimicen impactos financieros. Esto debe suceder en menos de 500 ms._

## 2.3 Nivel de incertidumbre

Alto. Coordinar transacciones distribuidas y manejar estados de error compensatorios es uno de los problemas más complejos en arquitecturas de microservicios. Existe incertidumbre en la correcta implementación de los mecanismos de reintento (retries) y la idempotencia de los endpoints de compensación (asegurar que un reembolso no se cobre dos veces si hay un reintento de red).

# 3. Estilos de Arquitectura asociados al experimento

* Arquitectura de Microservicios: Desacoplamiento de las capacidades del negocio (Payments, PMS, Booking).
* Orquestación de Servicios basada en mensajería asíncrona: El servicio Booking coordina la transacción mediante publicación y consumo de eventos en RabbitMQ.


# 4. Tácticas de Arquitectura asociadas al experimento

* **Transacciones Compensatorias (Patrón Saga)**: Dado que no se pueden usar transacciones ACID tradicionales (bloqueos de base de datos) a través de múltiples microservicios, se ejecutan operaciones explícitas para deshacer el trabajo de transacciones locales previas en caso de fallo.
* **Mantenimiento de Estado (State Machine)**: El Orquestador persiste el estado actual de la solicitud (Ej. PAGO_COMPLETADO, PMS_FALLIDO, REEMBOLSO_PENDIENTE) para recuperarse en caso de caídas.
* **Idempotencia**: Táctica a aplicar en los conectores (especialmente en PaymentsService) para que llamadas repetidas al endpoint de RefundPayment no generen reembolsos duplicados.
* **Retry controlado con backoff exponencial**: En caso de que una operación crítica falle por indisponibilidad temporal del servicio, el orquestador aplicará una política de reintentos automáticos con backoff exponencial y límite máximo de intentos, para garantizar la eventual ejecución de la compensación sin generar sobrecarga ni efectos duplicados.

# 5. Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio / Componente | Propósito y comportamiento esperado | Tecnología asociada |
|----------------------------|------------------------------------|---------------------|
| **Message Broker** | Canal de comunicación asíncrona entre microservicios. Maneja tópicos de comandos y eventos para desacoplar completamente los servicios. Garantiza entrega al menos una vez.| RabbitMQ / Kafka |
| **Booking Service** | Gestiona la creación de la reserva y contiene la lógica de orquestación Saga. Publica comandos al broker hacia Payments y PMS. Consume eventos de resultado. Ejecuta compensaciones y mantiene el estado persistente de la transacción. Implementa retry con backoff y manejo de correlation_id. | Python / Node.js |
| **Payment Service** | Consume comando PagarReserva desde la cola. Publica evento dependiendo del pago confirmado o fallido. Implementa compensación ReembolsarPago con idempotencia para evitar reembolsos duplicados. | Python / Node.js  |
| **PMS Integration** | Simula el sistema del hotel. Expone HoldOferta, consume comando ConfirmarReserva, publica eventos Confirmado o Fallido. Implementa compensación de LiberarOferta. Para el experimento se configurar para fallar intencionalmente en confirmación. | Python / Node.js  |
| **Notification Service** | Simula envío de correos. Expone endpoint para recibir alertas de Confirmación o Cancelación por fallo. | Python / Node.js  |
| **State DB** | Base de datos interna del Orquestador para guardar la máquina de estados de cada "Saga_ID", incluyendo pasos completados y compensaciones pendientes. Permite recuperación tras reinicio. | PostgresQL / Redis |

# 6. Listado de conectores involucrados en el experimento

| Conector | Componentes que conecta | Comportamiento esperado en el experimento | Tecnología asociada |
|-----------|--------------------------|--------------------------------------------|---------------------|
| **HTTP REST Sincrono** | API Gateway  →   Booking  | Permite iniciar la transacción distribuida (creación de reserva) y consultar el estado de la reserva. Una vez iniciada la operación, la coordinación entre microservicios (Payments y PMS) se realiza exclusivamente mediante mensajería asíncrona a través del Message Broker. | HTTP/REST |
| **Publicación de comandos (Asíncrono)** | Booking → Message Broker → (Payments, PMS) | El servicio Booking que contiene la Saga y el Orchestrator publica comandos (PagarReserva, ConfirmarReserva, RevertirPago, LiberarOferta). Los servicios los consumen de forma desacoplada. | RabbitMQ / Kafka |
| **Publicación de eventos (Asíncrono)** | Payments / PMS → Message Broker → Booking | Los servicios publican eventos de resultado (PagoConfirmado, PMSFallido, etc.). El Orchestrator los consume para avanzar o compensar.| RabbitMQ / Kafka |
| **Conexión a Base de Datos de Estado** | Booking → State DB | Debe escribir el progreso de la saga antes y después de interactuar con cada servicio externo. Permite recuperación ante reinicio. | Driver DB (Ej. asyncpg) |
| **Red interna (Docker Network)** | Entre todos los conectores | Comunicación segura y aislada para la prueba. | Docker Network |

# 7. Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento)


| Categoría | Tecnología | Justificación dentro del experimento |
|------------|------------|--------------------------------------|
| **Desarrollo Backend** | Python (FastAPI) / Node (Express) | Permiten un desarrollo rápido de los microservicios mockeados para centrarse en la lógica del orquestador. |
| **Base de datos (Estado de la Saga)** | PostgreSQL | Permite manejar transacciones ACID locales dentro del orquestador para actualizar el estado de la saga de forma segura. |
| **Orquestación de contenedores** | Docker Compoe | Suficiente para levantar la red local de los 5 microservicios y la BD del orquestador de manera simultánea. |
| **Testing de APIs** | Postman/Newman | Permite automatizar los escenarios: El "Happy Path", el escenario de inyección de error en el PMS para verificar las compensaciones y el reinicio inesperado. |

# 8. Distribución de actividades por integrante


| Integrante | Actividades asignadas | Esfuerzo estimado |
|------------|----------------------|-------------------|
| **Santiago Alvarez** | Diseño e implementación de la lógica Saga embebida en Booking y su máquina de estados (State DB). Integración con Message Broker, implementación de retry con backoff y manejo de correlation_id. | 9 horas |
| **David Alejandro Ruiz Villota** | Implementación de PmsIntegration (Mock) con lógica para inyección de fallos controlados y liberación de ofertas. Incluye consumo de comandos desde la cola de eventos | 5 horas |
| **Mariana Díaz** | Implementación de PaymentsService con enfoque en idempotencia para el endpoint crítico de RefundPayment (Compensación). Incluye consumo de comandos desde la cola de eventos asíncrono y publicación de eventos para la compensación | 5 horas |
| **Steven Hernandez Rios** | Implementación de los endpoints REST de Booking y su estructura base. Desarrollo de servicio de Notificaciones. Integración inicial de contenedores en Docker Compose. | 5 horas |
| **Orlando Giovanny Solarte Delgado** | Configuración del Message Broker. Diseño de casos de prueba (Postman), ejecución del escenario de fallo, validación de estado consistente y documentación de conclusiones. | 6 horas |

**Total estimado: 30 horas**

# 9. Diagramas de Flujo

## Happy Path

<img width="1843" height="449" alt="happy_path drawio" src="https://github.com/user-attachments/assets/e077a88e-684b-4b49-9414-8d1c1684d30c" />

## Fallo 

<img width="1843" height="632" alt="fallo drawio" src="https://github.com/user-attachments/assets/bfa7ad74-71f4-484a-8b1c-f54b56fb08df" />

## Reinicio

<img width="1843" height="661" alt="reinicio drawio" src="https://github.com/user-attachments/assets/2df74904-c5a3-49f5-bc83-e4e6908f4cf0" />
