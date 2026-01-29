## Problema a resolver

La plataforma actual de reservas de **TravelHub** presenta limitaciones críticas en rendimiento, escalabilidad, seguridad y mantenibilidad, derivadas de una arquitectura altamente acoplada y de procesos de integración con sistemas externos poco optimizados. Estas deficiencias provocan tiempos de respuesta elevados, inconsistencias en la disponibilidad hotelera, sobreventas, una alta tasa de abandono del carrito de compra y riesgos significativos de incumplimiento normativo.

Como consecuencia, la organización enfrenta pérdidas económicas, deterioro de la experiencia del usuario y una capacidad limitada para innovar y adaptarse al crecimiento proyectado del negocio, lo que pone en riesgo la continuidad operativa y la competitividad de la compañía.

### Principales problemas identificados

- **Abandono del 25–30 % de los carritos de compra**, debido a tiempos de respuesta lentos ocasionados por una base de datos centralizada en un único servidor. Las búsquedas tardan entre 3 y 5 segundos, existen bloqueos frecuentes en las transacciones de reserva y en la actualización de inventario. Esto genera pérdidas estimadas de aproximadamente **USD 300.000 anuales**, impactando directamente los ingresos y favoreciendo a la competencia.

- **Sobreventa hotelera**, causada por integraciones manuales y semi-automatizadas con más de 15 proveedores de Sistemas de Gestión Hotelera (PMS). La disponibilidad hotelera se actualiza únicamente entre 2 y 3 veces al día.

- **Pérdidas anuales por fraude cercanas a USD 180.000**, junto con tiempos de conciliación elevados, originadas por deficiencias de seguridad en el proceso de pagos. El sistema no cumple con el estándar **PCI-DSS 3.2.1**, no cuenta con encriptación end-to-end en la transmisión de datos de tarjetas de crédito, presenta un 12 % de transacciones rechazadas sin causa clara y un 12 % de transacciones legítimas declinadas.

- **Altos tiempos de respuesta del servicio al cliente** ante cambios, cancelaciones, disputas y reclamaciones, que oscilan entre 4 y 8 horas.

- **Limitaciones de escalabilidad en temporadas de alta demanda**, como Semana Santa, Navidad y períodos vacacionales. La base de datos centralizada alcanza hasta un 85 % de consumo durante los picos de venta (entre las 7:00 p. m. y 9:00 p. m.), provocando fallas en el procesamiento de reservas y reclamos por parte de los hoteles.

- **Incumplimiento de regulaciones de protección de datos**, específicamente en las regiones de Europa (GDPR) y Brasil (LGPD).

- **Alto acoplamiento del sistema**, lo que provoca que cualquier cambio o mejora requiera entre 6 y 8 semanas de implementación.

- **Cobertura de pruebas inferior al 40 %**, lo que incrementa el riesgo de fallos en producción; modificaciones en una parte del código pueden afectar de forma crítica al sistema completo.

- **Documentación técnica desactualizada**, generando una alta curva de aprendizaje para los nuevos integrantes del equipo técnico.

- **Problemas de disponibilidad**, debido a que toda la infraestructura se encuentra desplegada en una sola región. Ante una falla regional, el sistema completo queda fuera de servicio.

- **Ausencia de una estrategia de despliegue sin downtime**. Los mantenimientos programados generan interrupciones de entre 2 y 4 horas, afectando la disponibilidad del servicio y el acceso continuo de los clientes a sus reservas.

- **Procesos de conciliación de pagos ineficientes**, cuyos reportes tardan entre 5 y 7 días en completarse.
