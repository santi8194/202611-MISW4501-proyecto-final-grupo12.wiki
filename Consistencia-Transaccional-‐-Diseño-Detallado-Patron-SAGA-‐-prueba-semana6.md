# Documento de Diseño Arquitectónico: Consistencia Transaccional Distribuida en Travelhub

## 1. Fundamento Arquitectónico: Patrón Saga y Consistencia Eventual
En el ecosistema de microservicios de Travelhub, mantener transacciones ACID (Atomicidad, Consistencia, Aislamiento, Durabilidad) mediante bloqueos de base de datos distribuidos (como *Two-Phase Commit*) limitaría drásticamente la escalabilidad y acoplaría los servicios. 

Por ello, se implementó el **Patrón Saga**, adoptando el modelo **BASE** (*Basically Available, Soft state, Eventual consistency*). La Saga fragmenta la transacción global (la reserva de una habitación) en una secuencia de transacciones locales independientes. Si una de estas operaciones falla o es rechazada por una regla de negocio (ej. rechazo manual del hotel), el sistema alcanza la consistencia eventual ejecutando **Transacciones Compensatorias (Rollbacks)** que deshacen los cambios de los pasos anteriores, garantizando la integridad de los datos sin comprometer la disponibilidad del sistema.

---

## 2. Diseño de Interacción: Saga Híbrida (Orquestación + Coreografía)
Se seleccionó un enfoque híbrido estratégico para balancear el control transaccional y el acoplamiento:

* **Orquestación Estricta (Core Domain):** Un componente centralizador coordina las interacciones que mutan el estado crítico y financiero (`PaymentsService` y `PmsIntegration`). El Orquestador mantiene la máquina de estados, lo cual es imperativo para flujos complejos que requieren pausas asíncronas (como la espera de la revisión manual del administrador).
* **Coreografía Reactiva (Side-effects):** Las operaciones que no exigen compensación estricta, como el envío de correos, se manejan por coreografía. El `NotificationService` actúa como un suscriptor autónomo ante el evento `ReservaConfirmadaEvt` o `ReservaCanceladaEvt`. Esto desacopla el dominio principal y evita que un fallo en el servidor de correos detenga el flujo de confirmación de una reserva.

---

## 3. Transición de Estados y Compensación LIFO
El ciclo de vida de la transacción aísla la intención de compra de la confirmación financiera:

* **Aislamiento Pre-Saga (Hold Local):** El bloqueo de inventario inicial (15 minutos) utiliza concurrencia optimista y ocurre fuera de la Saga. Esto protege al Orquestador de procesar carritos abandonados.

### 3.1 Ejecución Forward (Camino Feliz)
Al recibir el `FormalizarReservaCmd`, la Saga avanza emitiendo `ProcesarPagoCmd` y `ConfirmarReservaPmsCmd`, transicionando a un estado de latencia (`ESPERANDO_REVISION_HOTEL`).

```plantuml
@startuml
skinparam maxMessageSize 150
autonumber

actor "Viajero\n(Navegador)" as User
participant "API Gateway\n(Unified)" as APIGW

box "BookingService (Dueño del Agregado)" #LightCyan
participant "API / Dominio" as Booking
participant "Motor Saga\n(Orquestador)" as Saga
end box

participant "PaymentsService" as Pago
participant "PmsIntegration" as PMS
actor "Admin Hotel\n(Portal)" as Admin
participant "NotificationService" as Notif

box "Fase 0: Carrito (Fuera de la Saga)" #white
User -> APIGW: Selecciona Habitación
APIGW -> Booking: Comando HTTP: Crear Reserva Estado Hold
Booking --> APIGW: Hold Confirmado
end box

box "Fase 1 y 2: Checkout e Inicio (Transacción Local)" #E0FFFF
User -> APIGW: Confirmar y Pagar
APIGW -> Booking: Comando HTTP: FormalizarReservaCmd
Booking -> Booking: Transacción Local: Cambia a PENDIENTE
Booking -> Saga: Inicia Instancia de Saga (Interno)
Saga -> Pago: Comando (Vía Bus): ProcesarPagoCmd
Pago --> Saga: Evento (Vía Bus): PagoExitosoEvt
end box

box "Fase 3: Bloqueo Global" #LightGreen
Saga -> PMS: Comando: ConfirmarReservaPmsCmd
PMS --> Saga: Evento: ConfirmacionPmsExitosaEvt
end box

box "Fase 4 y 5: Confirmación Manual" #e6e6fa
Admin -> APIGW: Revisa reserva en Dashboard
Admin -> APIGW: Clic en "Confirmar"
APIGW -> Saga: Comando HTTP o Bus: ConfirmarReservaManualCmd
end box

box "Fase 6: Cierre de Dominio" #D4EDDA
Saga -> Booking: Actualiza estado a CONFIRMADA (Transacción Local)
Booking --> Notif: **Evento (Vía Bus): ReservaConfirmadaEvt**
note left of Saga: El Motor marca la Saga como\nCOMPLETADA en su base de datos.
end box

box "Fase 7: Efectos Secundarios (Coreografía)" #FFE4E1
note right of Booking: Este evento asíncrono tiene\nmúltiples oyentes
Notif -> User: Envía Email con Voucher digital
Notif --> Saga: Evento (Vía Bus): VoucherEnviadoEvt
note left of Saga: El Motor guarda el registro\ndel envío en el Saga Log
end box
@enduml
```

**Tabla de Comandos y Eventos (Avance):**

| Fase | Comando / Acción | Emisor → Receptor | Respuesta / Evento | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **0. Carrito** | `CrearReservaEstadoHold` (HTTP) | API Gateway → BookingService | `Hold Confirmado` (Estado: HOLD) | Bloqueo temporal del inventario. Ocurre completamente por fuera de la Saga. |
| **1. Checkout** | `FormalizarReservaCmd` (HTTP) | API Gateway → BookingService | *Transacción Local Exitosa* | El usuario paga. El dominio valida, cambia la reserva a PENDIENTE en su base de datos y enciende el Motor de la Saga interno. |
| **2. Cobro** | `ProcesarPagoCmd` | Motor Saga → PaymentsService | `PagoExitosoEvt` | El orquestador instruye el débito a la tarjeta de crédito. |
| **3. Bloqueo Global** | `ConfirmarReservaPmsCmd`| Motor Saga → PmsIntegration | `ConfirmacionPmsExitosaEvt` | El orquestador asegura el inventario real en el ecosistema del hotel y luego entra en latencia. |
| **4. Intervención** | `ConfirmarReservaManualCmd`| API Gateway → Motor Saga | *(Reanuda la ejecución)* | El administrador del hotel aprueba al huésped. El mensaje reactiva la máquina de estados. |
| **5. Cierre Interno** | *(Actualización en Base de Datos)*| Motor Saga → BookingService | `ReservaConfirmadaEvt` (Se publica al Bus) | La Saga actualiza el estado local a CONFIRMADA. El dominio anuncia el éxito al resto del sistema. |

### 3.2 Ejecución Backward (Rollback LIFO)
Si el API Gateway enruta un `RechazarReservaCmd` desde el portal de administración, el Orquestador calcula el vector de compensación y ejecuta las reversas en orden estricto de *Last In, First Out* (LIFO). Emite primero `CancelarReservaPmsCmd` y luego `ReversarPagoCmd`, asegurando que los sistemas de terceros se liberen antes de anular el estado local en el dominio.

```plantuml
@startuml
skinparam maxMessageSize 150
autonumber

actor "Viajero\n(Navegador)" as User
participant "API Gateway\n(Unified)" as APIGW

box "BookingService (Dueño del Agregado)" #LightCyan
participant "API / Dominio" as Booking
participant "Motor Saga\n(Orquestador)" as Saga
end box

participant "PaymentsService" as Pago
participant "PmsIntegration" as PMS
actor "Admin Hotel\n(Portal)" as Admin
participant "NotificationService" as Notif

box "Fase 0: Carrito (Fuera de la Saga)" #white
User -> APIGW: Selecciona Habitación
APIGW -> Booking: Comando HTTP: Crear Hold
Booking --> APIGW: Hold Confirmado
end box

box "Fase 1 a 3: Ejecución Hacia Adelante" #E0FFFF
User -> APIGW: Confirmar y Pagar
APIGW -> Booking: Comando HTTP: FormalizarReservaCmd
Booking -> Booking: Transacción Local: Cambia a PENDIENTE
Booking -> Saga: Inicia Instancia de Saga (Interno)
Saga -> Pago: Comando (Vía Bus): ProcesarPagoCmd
Pago --> Saga: Evento (Vía Bus): PagoExitosoEvt
Saga -> PMS: Comando (Vía Bus): ConfirmarReservaPmsCmd
PMS --> Saga: Evento (Vía Bus): ConfirmacionPmsExitosaEvt
end box

box "Fase 4: El Detonante (Falla Manual)" #LightPink
Admin -> APIGW: Revisa reserva en Dashboard
Admin -> APIGW: Clic en "Rechazar"
APIGW -> Saga: **Comando HTTP o Bus: RechazarReservaCmd**
note left of Saga: El Motor despierta e inicia\nla compensación en orden LIFO
end box

box "Fase 5: Rollback Distribuido (Orquestación)" #LightYellow
Saga -> PMS: Comando: CancelarReservaPmsCmd
PMS --> Saga: Evento: ReservaCanceladaPmsEvt (Libera cupo global)
Saga -> Pago: Comando: ReversarPagoCmd
Pago --> Saga: Evento: PagoReversadoEvt (Ejecuta Reembolso)
end box

box "Fase 6: Rollback Local (Fin de Orquestación)" #FFE4B5
Saga -> Booking: Comando Interno: CancelarReservaLocalCmd
Booking -> Booking: Actualiza estado a CANCELADA
Booking --> Notif: **Evento (Vía Bus): ReservaCanceladaEvt**
note left of Saga: El Motor marca la Saga como\nCOMPENSADA en su base de datos.
end box

box "Fase 7: Efectos Secundarios (Coreografía)" #FFE4E1
Notif -> User: Envía Email con motivo de rechazo y reembolso
Notif --> Saga: Evento (Vía Bus): NotificacionFalloEnviadaEvt
note left of Saga: El Motor guarda el registro\ndel envío en el Saga Log
end box
@enduml
```

**Tabla de Comandos y Eventos (Compensación LIFO):**

 Fase | Comando / Acción | Emisor → Receptor | Respuesta / Evento | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **0. Carrito** | `CrearReservaEstadoHold` (HTTP) | API Gateway → BookingService | `Hold Confirmado` (Estado: HOLD) | Bloqueo temporal del inventario. Ocurre completamente por fuera de la Saga. |
| **1. Checkout** | `FormalizarReservaCmd` (HTTP) | API Gateway → BookingService | *Transacción Local Exitosa* | El usuario paga. El dominio valida, cambia la reserva a PENDIENTE en su base de datos y enciende el Motor de la Saga interno. |
| **2. Cobro** | `ProcesarPagoCmd` | Motor Saga → PaymentsService | `PagoExitosoEvt` | El orquestador instruye el débito a la tarjeta de crédito. |
| **3. Bloqueo Global** | `ConfirmarReservaPmsCmd`| Motor Saga → PmsIntegration | `ConfirmacionPmsExitosaEvt` | El orquestador asegura el inventario real en el ecosistema del hotel y luego entra en latencia. |
| **4. Intervención** | `RechazarReservaCmd` | API Gateway → Motor Saga | *(Inicia Rollback)* | El administrador rechaza. Detonante principal. |
| **5. Deshacer PMS** | `CancelarReservaPmsCmd` | Motor Saga → PmsIntegration | `ReservaCanceladaPmsEvt` | Libera la habitación a nivel mundial. |
| **5. Deshacer Pago** | `ReversarPagoCmd` | Motor Saga → PaymentsService | `PagoReversadoEvt` | Devuelve el dinero a la tarjeta del usuario. |
| **6. Cierre Interno** | `CancelarReservaLocalCmd` | Motor Saga → BookingService | `ReservaCanceladaEvt` (Al Bus) | La API local actualiza la base de datos marcando la reserva como CANCELADA definitivamente. |
| **7. Coreografía** | *Reacción Autónoma* | NotificationService → User | `NotificacionFalloEnviadaEvt` | Se envía el correo de disculpa y comprobante de reembolso. El Motor cierra el log. |

---

## 4. Cohesión y Atomicidad Local: El Orquestador como parte del Agregado
Para mitigar el antipatrón de "Sagas Huérfanas" (donde una saga inicia sin que la reserva se haya guardado exitosamente), el Motor de la Saga se encapsuló dentro del límite de contexto (*Bounded Context*) del `BookingService`.

* **Mecanismo:** La mutación del Agregado Raíz (cambiar la reserva a PENDIENTE) y la creación de la instancia de la Saga ocurren dentro de la **misma transacción de base de datos local** (`@Transactional`).
* **Beneficio:** Se garantiza la consistencia atómica de inicio. Si el disco falla, la base de datos hace un rollback de ambas operaciones. El Gateway recibe un error 500 y no se emiten mensajes espurios al bus de eventos.

---

## 5. Motor de Flujos Parametrizado (Patrón Routing Slip)
Para garantizar la mantenibilidad y evolución continua del producto, la lógica de enrutamiento se extrajo del código fuente (*hardcode*) hacia un modelo relacional parametrizado, implementando una variante del patrón **Routing Slip**:
* `Saga_Definition` y `Saga_Steps_Definition` configuran las reglas de transición.
* **Soporte de Versionado:** Si el negocio requiere inyectar un paso de validación antifraude (Versión 2), el modelo de datos asegura que las reservas iniciadas bajo la Versión 1 culminen con sus reglas originales, permitiendo despliegues continuos (*Zero-Downtime Deployments*) sin corromper transacciones en vuelo.

### Tabla: `Saga_Definition`
| ID_Flujo | Version | Nombre_Descriptivo | Activo |
| :--- | :--- | :--- | :--- |
| RESERVA_ESTANDAR | 1 | Flujo actual (Cobro → Bloqueo PMS → Revisión Manual) | TRUE |
| RESERVA_ESTANDAR | 2 | (Ejemplo futuro) Flujo con validación de fraude adicional | FALSE |

### Tabla: `Saga_Steps_Definition`
| Orden | ID_Flujo | Version | Paso_Actual (Evento Recibido) | Comando_A_Emitir (Acción hacia adelante) | Paso_Compensacion (Comando de Rollback) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | RESERVA_ESTANDAR | 1 | ReservaFormalizadaLocalmente (Inicia la Saga) | ProcesarPagoCmd | CancelarReservaLocalCmd |
| 2 | RESERVA_ESTANDAR | 1 | PagoExitosoEvt | ConfirmarReservaPmsCmd | ReversarPagoCmd |
| 3 | RESERVA_ESTANDAR | 1 | ConfirmacionPmsExitosaEvt | Pausar_EsperarRevisionHotel | CancelarReservaPmsCmd |
| 4 | RESERVA_ESTANDAR | 1 | ConfirmarReservaManualCmd (Aprobación del Admin) | ConfirmarReservaLocalCmd | NULL (Punto de no retorno) |
| 5 | RESERVA_ESTANDAR | 1 | VoucherEnviadoEvt (Coreografía desde Notificaciones) | MarcarSagaCompletada | NULL |

---

## 6. Saga Log y Memoria de Compensación Autónoma
La trazabilidad y la resiliencia en tiempo de compensación se manejan mediante un registro de solo inserción (*Append-Only Log*), inspirado en principios de *Event Sourcing*:

* **`Saga_Instance`:** Consolida el estado macro para facilitar auditorías y permitir la inyección futura de políticas de Timeout (ej. auto-rechazar si el hotel no responde en 24 horas).
* **`Saga_Execution_Log`:** Almacena un `Payload_Snapshot` (en formato JSONB) por cada evento recibido. Durante un escenario de compensación, el Orquestador lee este snapshot para extraer identificadores foráneos (ej. el `token_pasarela` de Stripe). Esto elimina la necesidad de realizar consultas sincrónicas en red hacia el microservicio de pagos en el momento de la falla, garantizando que el rollback sea rápido, autónomo y tolerante a caídas parciales del sistema.

### Tabla: `Saga_Instance` (El Estado Operativo)
Esta tabla rastrea el ciclo de vida general de cada intento de reserva. Es la que consultarías para saber rápidamente si una reserva está atorada o ya terminó.

| Columna | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| ID_Instancia | UUID (PK) | Identificador único de la ejecución de esta Saga. |
| ID_Reserva | UUID | El Correlation ID. Vincula esta saga con la reserva local en el dominio del BookingService. |
| ID_Flujo | String | Llave foránea lógica hacia Saga_Definition (Ej: "RESERVA_ESTANDAR"). |
| Version_Ejecucion | Entero | Clave para el versionado: Registra con qué versión de la saga arrancó esta instancia (Ej: 1). |
| Estado_Global | Enum | EN_PROCESO, PAUSADA_ESPERANDO_HOTEL, COMPLETADA, COMPENSANDO, COMPENSACION_EXITOSA. |
| Paso_Actual | Entero | El número de orden del último paso completado (hace match con el Orden de tu tabla Saga_Steps_Definition). |
| Fecha_Creacion | Timestamp | Cuándo arrancó la saga. |
| Ultima_Actualizacion | Timestamp | Última vez que cambió de estado. (Muy útil para crear alertas de Timeout si el hotel no responde en 24h). |

### Tabla: `Saga_Execution_Log`
| Columna | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| ID_Log | UUID (PK) | Identificador único del registro. |
| ID_Instancia | UUID (FK) | Relación con Saga_Instance. |
| Tipo_Mensaje | Enum | COMANDO_EMITIDO, EVENTO_RECIBIDO, COMPENSACION_EMITIDA. |
| Accion | String | El nombre del mensaje (Ej: ProcesarPagoCmd, PagoExitosoEvt). |
| Payload_Snapshot | JSON / JSONB | El campo más crítico. Guarda la información exacta que devolvió el microservicio (Ej: el token del pago o el código del PMS) para usarla si hay que reversar. |
| Fecha_Registro | Timestamp | Orden cronológico en milisegundos. |

---

## 7. Tolerancia a Fallos de Infraestructura (Consideraciones Finales)
El diseño soporta fallos transitorios de red mediante dos mecanismos complementarios:

* **Idempotencia de Consumidores:** Todos los microservicios participantes (`PaymentsService`, `PmsIntegration`) implementan llaves de idempotencia basadas en el `Correlation_ID` (ID de Reserva) para evitar dobles cobros o bloqueos duplicados en caso de que el bus de mensajes (RabbitMQ/Kafka) entregue un evento más de una vez (*At-Least-Once Delivery*).
* **Segregación de Responsabilidades (CQRS):** El portal administrativo (`PartnerManagementService`) no participa en la transacción bloqueante. Consume los eventos resultantes de la Saga de forma asíncrona para actualizar sus vistas materializadas (Dashboard), aislando la carga de lectura analítica del flujo transaccional de compra.