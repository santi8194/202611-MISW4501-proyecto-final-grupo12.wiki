# Backlog de Arquitectura

_**ASR-01 – Desempeño en flujos de búsqueda**_

**Cuando** los usuarios realizan búsquedas de hospedaje, **dado que** el sistema opera bajo carga concurrente, **quiero** respuestas rápidas y consistentes, **para que** los usuarios no abandonen la plataforma. **Esto debe suceder** cumpliendo ≤ 800 ms (p95)

⸻

_**ASR-02 – Desempeño en consultas de detalle y disponibilidad**_

**Cuando** los usuarios consultan los detalles de propiedades o disponibilidad, **dado que** el inventario se actualiza en tiempo real, **quiero** respuestas casi inmediatas, **para que** la información sea confiable. **Esto debe suceder** cumpliendo ≤ 500 ms (p95) para el detalle y ≤ 200 ms (p99) para la disponibilidad

⸻

_**ASR-03 – Desempeño en transacciones críticas**_

**Cuando** los usuarios crean reservas o realizan pagos, **dado que** el sistema valida reglas de negocio y servicios externos, **quiero** que reciban respuestas lo más pronto posible, **para que** no se pierdan ventas. **Esto debe suceder** en ≤ 1.5 s para el sistema de reservas y ≤ 3 s para el sistema de pagos

⸻

_**ASR-04 – Acceso eficiente a histórico de reservas**_

**Cuando** los usuarios consultan su histórico, **dado que** el sistema maneja grandes volúmenes de datos, **quiero** que se le presente de manera rápida la información, **para** que el usuario tenga visibilidad de su actividad. **Esto debe suceder** en ≤ 1 s (p95)

⸻

_**ASR-05 – Escalabilidad horizontal automática**_

**Cuando** aumenta la carga del sistema, **dado que** existen picos por temporada alta y el sistema está sobrecargado, **quiero** que la plataforma escale automáticamente, **para que** el desempeño se mantenga estable. **Esto debe suceder** soportando hasta 800 TPM y 600 usuarios concurrentes por país

⸻

_**ASR-06 – Escalado independiente por dominio**_

**Cuando** un tipo de operación crece de forma desigual, **dado que** los dominios están manejados como microservicios, **quiero** escalar solo los componentes afectados, **para que** otros flujos no se degraden. **Esto debe suceder** sin impacto a otros servicios.

⸻

_**ASR-07 – Aislamiento y escalabilidad de datos por país**_

**Cuando** múltiples países generan carga simultánea, **dado que** el sistema opera de manera regular, **quiero** evitar contención de datos entre países, **para que** el rendimiento sea consistente. **Esto debe suceder** mediante partición lógica por país

⸻

_**ASR-08 – Alta disponibilidad del sistema**_

**Cuando** la plataforma está en operación continua, **dado que** presta servicios críticos de negocio, **quiero** mantener alta disponibilidad, **para que** el servicio esté siempre accesible. **Esto debe suceder** con ≥ 99.95% de uptime mensual

⸻

_**ASR-09 – Tolerancia a fallos y balanceo automático**_

**Cuando** ocurre una falla parcial de infraestructura, **dado que** existen múltiples instancias activas, **quiero** redistribuir el tráfico automáticamente, **para que** el usuario no perciba interrupciones. _**Esto debe suceder**_ sin afectar los flujos críticos

⸻

_**ASR-10 – Recuperación ante desastres**_

**Cuando** ocurre una falla total de una región, **dado que** el sistema está desplegado en múltiples regiones, **quiero** recuperar la operación rápidamente, **para que** el impacto al negocio sea mínimo. **Esto debe suceder** con RTO ≤ 15 min y RPO ≤ 5 min

⸻

_**ASR-11 – Despliegues sin interrupciones**_

**Cuando** se liberan nuevas versiones, **dado que** el sistema opera con normalidad, **quiero** desplegar cambios de forma progresiva, **para que** no haya downtime. **Esto debe suceder** con despliegues graduales y reversión automática

⸻

_**ASR-12 – Detección temprana de fallas críticas**_

**Cuando** ocurre una anomalía en el sistema de cobros, reservas o impuestos, **dado que** el sistema monitorea operaciones sensibles, **quiero** detectar la falla rápidamente, **para que** se minimicen impactos financieros. **Esto debe suceder** en ≤ 500 ms

⸻

_**ASR-13 – Seguridad de la información**_

**Cuando** el sistema procesa o transmite datos sensibles, **dado que** opera en entornos públicos y con normalidad, **quiero** proteger la información, **para** asegurar la privacidad y evitar accesos no autorizados. **Esto debe suceder** con TLS 1.2+, AES-256 y cumplimiento PCI-DSS

⸻

_**ASR-14 – Control de acceso y cumplimiento regulatorio**_

**Cuando** usuarios acceden a datos y funciones administrativas, **dado que** existen regulaciones internacionales, **quiero** aplicar control de acceso estricto y auditoría, **para que** se cumplan GDPR, LGPD y normativas locales. **Esto debe suceder** usando RBAC, MFA y trazabilidad completa
