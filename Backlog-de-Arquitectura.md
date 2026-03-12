# Backlog de Arquitectura

El backlog de Arquitectura se ha almacenado en el tablero de Jira del equipo, para ello se ha creado una épica que relaciona todas las ASRs de arquitectura.

[Backlog Arquitectura - Jira](https://202611-misw4501-proyecto-final-grupo12.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog?epics=visible&jql=parent%20%3D%20SCRUM-33)

<img width="1268" height="696" alt="image" src="https://github.com/user-attachments/assets/d7675551-d970-474f-bc3a-a5972339a68a" />

## Listado de HUAs

**HUA-1:** Cuando los usuarios realizan búsquedas de hospedaje, dado que el sistema opera bajo carga concurrente, quiero respuestas rápidas y consistentes, para que los usuarios no abandonen la plataforma. Esto debe suceder cumpliendo ≤ 800 ms (p95).

**HUA-2:** Cuando los usuarios consultan los detalles de del sistema, dado que el sistema está estable, quiero respuestas casi inmediatas, para que la información sea confiable. Esto debe suceder en ≤ 500 ms para el del detalle y ≤ 200 ms para la disponibilidad

**HUA-3:** Cuando los usuarios crean reservas o realizan pagos, dado que el sistema valida servicios externos, quiero que reciban respuestas pronto, para que no se pierdan ventas. Esto debe suceder en ≤ 1.5s para el sistema de reservas y ≤ 3s para el de pagos

**HUA-4:** Cuando los usuarios consultan su histórico, dado que el sistema maneja grandes volúmenes de datos, quiero que se le presente de manera rápida la información, para que el usuario tenga visibilidad de su actividad. Esto debe suceder en ≤ 1 s (p95)

**HUA-5:** Cuando aumenta la carga del sistema, dado que el sistema está sobrecargado, quiero que la plataforma escale automáticamente, para que el desempeño se mantenga estable. Esto debe suceder soportando hasta 800 TPM y 600 usuarios concurrentes por país

**HUA-6:** Cuando un tipo de operación crece de forma desigual, dado que los dominios están manejados como microservicios, quiero escalar solo los componentes afectados, para que otros flujos no se degraden. Esto debe suceder sin impacto a otros servicios.

**HUA-7:** Cuando múltiples países generan carga simultánea, dado que el sistema opera de manera regular, quiero evitar contención de datos entre países, para que el rendimiento sea consistente. Esto debe suceder mediante partición lógica por país

**HUA-8:** Cuando la plataforma está en operación continua, dado que presta servicios críticos de negocio, quiero mantener alta disponibilidad, para que el servicio esté siempre accesible. Esto debe suceder con ≥ 99.95% de uptime mensual

**HUA-9:** Cuando ocurre una falla parcial de infraestructura, dado que existen múltiples instancias activas, quiero redistribuir el tráfico automáticamente, para que el usuario no perciba interrupciones. Esto debe suceder sin afectar los flujos críticos

**HUA-10:** Cuando ocurre una falla total de una región, dado que el sistema está desplegado en múltiples regiones, quiero recuperar la operación rápidamente, para que el impacto al negocio sea mínimo. Esto debe suceder con RTO ≤ 15 min y RPO ≤ 5 min

**HUA-11:** Cuando se liberan nuevas versiones, dado que el sistema opera con normalidad, quiero desplegar cambios de forma progresiva, para que no haya downtime. Esto debe suceder con despliegues graduales y reversión automática

**HUA-12:** Cuando ocurre una anomalía en el sistema de cobros, reservas o impuestos, dado que el sistema monitorea operaciones sensibles, quiero detectar la falla rápidamente, para que se minimicen impactos financieros. Esto debe suceder en ≤ 500 ms

**HUA-13:** Cuando el sistema procesa  datos sensibles, dado que opera en entornos públicos y con normalidad, quiero proteger la información, para asegurar la privacidad y evitar accesos no autorizados. Esto debe suceder con TLS 1.2+, AES-256 y cumplimiento PCI-DSS