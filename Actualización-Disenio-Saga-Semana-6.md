# Documento de Diseño Arquitectónico: Consistencia Transaccional Distribuida en Travelhub

## 1. Fundamento Arquitectónico: Patrón Saga y Consistencia Eventual
En el ecosistema de microservicios de Travelhub, mantener transacciones ACID mediante bloqueos de base de datos distribuidos limitaría drásticamente la escalabilidad y acoplaría los servicios. 

Por ello, se implementó el **Patrón Saga**, adoptando el modelo **BASE** (Basically Available, Soft state, Eventual consistency). La Saga fragmenta la transacción global (la reserva de una habitación) en una secuencia de transacciones locales independientes. Si una de estas operaciones falla o es rechazada por una regla de negocio (ej. rechazo manual del hotel), el sistema alcanza la consistencia eventual ejecutando **Transacciones Compensatorias (Rollbacks)** que deshacen los cambios de los pasos anteriores de manera autónoma en orden estricto LIFO (Last-In, First-Out).

---

## 2. Diseño de Interacción: Saga Híbrida (Orquestación + Coreografía)
Se seleccionó un enfoque híbrido estratégico para balancear control y desacoplamiento:

*   **Orquestación Estricta Agnóstica (Core Domain):** Un motor centralizador coordina las interacciones que mutan el estado crítico (Pagos, PMS). El Orquestador lee de una Base de Datos (`SagaDefinition` y `SagaStepsDefinition`) qué comando emitir ante qué evento. Es agnóstico al negocio de los microservicios, operando puramente por configuración reactiva.
*   **Coreografía Reactiva (Side-effects):** Operaciones finales (ej. envío de correos o vouchers) se acoplan por coreografía. El último paso de la Saga simplemente espera pasivamente el evento final `VoucherEnviadoEvt` desde el servicio de notificaciones para marcar la transacción global como concluida, sin dictar la lógica interna de envío.

---

## 3. Matriz de Transición de Estados y Compensación (Routing Slip)

La configuración de enrutamiento (Routing Slip) en base de datos dicta el flujo funcional exacto. Si se detecta un evento de éxito, la ejecución avanza. Si se detecta un evento de error parametrizado en la tabla, se gatilla de inmediato el Rollback LIFO.

**Tabla: `Saga_Steps_Definition` (Versión 1 - RESERVA_ESTANDAR)**

| Índice | Comando Hacia Delante | Evento Esperado (Éxito) | Evento Error Esperado (Falla) | Comando Rollback (LIFO) |
| :--- | :--- | :--- | :--- | :--- |
| **0** | `CrearReservaLocalCmd`* | `ReservaCreadaIntegracionEvt` | `ReservaCreadaFalloEvt` | `CancelarReservaLocalCmd` |
| **1** | `ProcesarPagoCmd` | `PagoExitosoEvt` | `PagoRechazadoEvt` | `ReversarPagoCmd` |
| **2** | `ConfirmarReservaPmsCmd` | `ConfirmacionPmsExitosaEvt` | `ReservaRechazadaPmsEvt` | `CancelarReservaPmsCmd` |
| **3** | `SolicitarAprobacionManualCmd` | `ReservaAprobadaManualEvt` | `ReservaRechazadaManualEvt` | *(Desencadena el Rollback)* |
| **4** | `ConfirmarReservaLocalCmd` | `ReservaConfirmadaLocalEvt` | `FallaActualizacionLocalEvt` | `CancelarReservaLocalCmd` |
| **5** | `MarcarSagaEsperandoVoucher` | `VoucherEnviadoEvt` | `FalloEnvioVoucherEvt` | `NotificarFalloTecnicoCmd` |

*\*El Paso 0 es inyectado virtualmente por el Orquestador al inicio para asegurar que la reserva inicial en HOLD sea cancelada localmente si falla cualquier paso posterior.*

---

## 4. Diagramas de Secuencia

### 4.1 Ejecución Forward (Camino Feliz)
Al recibir el pago y confirmación inicial del usuario, la Saga avanza paso a paso hasta llegar a un estado de completitud. Destaca la inclusión de interacciones locales (Base de Datos) e interacciones distribuidas (RabbitMQ).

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

box "Fase 0: Bloqueo Local Inicial" #white
User -> APIGW: Selecciona Habitación
APIGW -> Booking: Comando HTTP: Crear Reserva Estado Hold
Booking --> APIGW: Hold Confirmado
end box

box "Fase 1 y 2: Checkout e Inicio (Transacción Local)" #E0FFFF
User -> APIGW: Confirmar y Pagar
APIGW -> Booking: Comando HTTP: FormalizarReservaCmd
Booking -> Booking: Transacción Local: Cambia a PENDIENTE
Booking -> Saga: Evento Interno: ReservaFormalizadaLocalmente\n(Inicia la Saga y Paso 0: CrearReservaLocalCmd)
Saga -> Pago: Comando (Vía Bus): ProcesarPagoCmd
Pago --> Saga: Evento (Vía Bus): PagoExitosoEvt
end box

box "Fase 3: Bloqueo Global (Hotel)" #LightGreen
Saga -> PMS: Comando: ConfirmarReservaPmsCmd
PMS --> Saga: Evento: ConfirmacionPmsExitosaEvt
Saga -> Admin: Comando (Notificación/Portal): SolicitarAprobacionManualCmd
end box

box "Fase 4: Confirmación Manual" #e6e6fa
Admin -> APIGW: Revisa reserva en Dashboard
Admin -> APIGW: Clic en "Confirmar"
APIGW -> Saga: Evento: ReservaAprobadaManualEvt
end box

box "Fase 5: Sincronización Local" #D4EDDA
Saga -> Booking: Comando Interno: ConfirmarReservaLocalCmd
Booking --> Saga: Evento Interno: ReservaConfirmadaLocalEvt
end box

box "Fase 6: Cierre por Coreografía" #FFE4E1
Saga -> Notif: Comando (Implícito / Espera): MarcarSagaEsperandoVoucher
Notif -> User: Envía Email con Voucher digital
Notif --> Saga: Evento (Vía Bus): VoucherEnviadoEvt
note left of Saga: El Motor marca la Saga como\nCOMPLETADA en su BD.
end box
@enduml
```

### 4.2 Ejecución Backward (Rollback Dinámico LIFO)
Si un Microservicio responde con un evento que coincide explícitamente con la columna `Evento_Error_Esperado` (ej. `ReservaRechazadaManualEvt` en el Paso 3), el Orquestador lo detecta orgánicamente sin requerir Handlers de escape adicionales o estáticos:

1.  **Stop y Detección**: Detiene la ejecución exitosa e inicia el método LIFO `compensar_saga()`.
2.  **Reversión en Reversa**: Lee el historial invertido para deshacer paso a paso. Específicamente deshace primero lo más reciente (PMS) y luego lo más antiguo (Pagos y Local).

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

box "Fases 0 a 3: Ejecución Hacia Adelante (Optimista)" #E0FFFF
User -> APIGW: Confirmar y Pagar
Booking -> Saga: Inicia Instancia de Saga
Saga -> Pago: Comando (Vía Bus): ProcesarPagoCmd
Pago --> Saga: Evento (Vía Bus): PagoExitosoEvt
Saga -> PMS: Comando (Vía Bus): ConfirmarReservaPmsCmd
PMS --> Saga: Evento (Vía Bus): ConfirmacionPmsExitosaEvt
Saga -> Admin: Comando: SolicitarAprobacionManualCmd
end box

box "Fase 4: El Detonante (Rechazo Manual)" #LightPink
Admin -> APIGW: Revisa reserva en Dashboard
Admin -> APIGW: Clic en "Rechazar"
APIGW -> Saga: **Evento (Vía Bus): ReservaRechazadaManualEvt**
note left of Saga: El Motor despierta, detecta el error\ne inicia compensación en orden LIFO
end box

box "Fase 5: Rollback LIFO Distribuido" #LightYellow
Saga -> Saga: Lee 'SagaExecutionLog' Hacia Atrás
Saga -> PMS: Comando: CancelarReservaPmsCmd (Reverso Paso 2)
PMS --> Saga: (Confirmación asíncrona)
Saga -> Pago: Comando: ReversarPagoCmd (Reverso Paso 1)
Pago --> Saga: (Confirmación asíncrona)
end box

box "Fase 6: Rollback LIFO Local" #FFE4B5
Saga -> Booking: Comando Interno: CancelarReservaLocalCmd (Reverso Paso 0)
Booking -> Booking: Actualiza estado a CANCELADA
note left of Saga: El Motor marca la Saga como\nCOMPENSACION_EXITOSA en BD.
end box

box "Fase 7: Efectos Secundarios (Coreografía Mínima)" #FFE4E1
Notif -> User: (Futuro) Envío de correo de rechazo/reembolso
end box
@enduml
```

---

## 5. Saga Log y Memoria de Compensación Autónoma (Event Sourcing)
La resiliencia en tiempo de compensación pura se logra con un registro de solo inserción (*Append-Only Log*) adherido a las bases de datos de Booking:

### Tabla: `Saga_Instance` (Estado Operativo Abstracto)
Rastrea la máquina de estados macro de cada reserva activa en la plataforma.

| Columna | Descripción |
| :--- | :--- |
| **ID_Reserva** | El Correlation ID que viaja entre microservicios. |
| **Estado_Global** | `EN_PROCESO`, `COMPLETADA`, `COMPENSACION_EXITOSA`, etc. Permite detectar Sagas atascadas (Timeout). |
| **Paso_Actual** | Índice entero correspondiente al nivel más alto alcanzado en la tabla de Routing Slip. |

### Tabla: `Saga_Execution_Log` (Trazabilidad y Semilla LIFO)
Consolida cada movimiento para empoderar al compensador LIFO sin usar red:

| Columna | Descripción |
| :--- | :--- |
| **Tipo_Mensaje**| `COMANDO_EMITIDO`, `EVENTO_RECIBIDO`, etc. |
| **Accion** | Nombre literal del DataClass manejado (Ej: `ConfirmarReservaPmsCmd`). |
| **Payload_Snapshot**| Formato JSON. Guarda la metadata crítica y el payload completo en el instante de tiempo (Ej: el `token_pasarela` que devolvió la plataforma de Pagos externa). Permite reconstruir los argumentos para exigir el reembolso en reversa *sin* tener que realizar llamadas de red sincrónicas adicionales para preguntar por los datos. |

---

## 6. Cohesión y Atomicidad: Bounded Context
Para mitigar el anti-patrón de "Sagas Huérfanas", el Motor de la Saga y la capa transaccional inicial se agrupan dentro del *Bounded Context* del `BookingService`.
* La mutación inicial del Agregado Raíz (reserva avanza de `HOLD` a `PENDIENTE`) y la creación del registro persistente de la `SagaInstance` se manejan atómicamente. Si el motor falla, la base de datos hace un rollback de ambas operaciones: ni hay registro falso de base de datos ni Saga huérfana en el aire.

---

## 7. Deuda Técnica Actual: Hardcoding de Playloads Compensatorios
En la iteración actual (Prototipo I), la invocación del comando de rollback cuenta con una debilidad arquitectónica de empaquetado. La inferencia de parámetros (ej: deducir de todo un JSON dinámico cómo construir la clase de Python `ReversarPagoCmd` con sus parámetros estrictos) se gestiona algorítmicamente mediante mapeos manuales y bloques `if/elif` en el método `compensar_saga()` del propio Orquestador. 

El Roadmap para alcanzar una arquitectura puramente agnóstica exige refactorizar dicha porción para utilizar **Event Sourcing Dinámico** (ej. librerías dinámicas como `inspect` de Python para inyectar argumentos) o la pre-fabricación continua basada en el **Patrón Memento**, guardando en la BD los comandos de compensación totalmente serializados y listos para detonar durante las fases exitosas de avance. Esto permitirá conectar Sagas de nuevos microservicios con dependencias complejas sin alterar el código central.