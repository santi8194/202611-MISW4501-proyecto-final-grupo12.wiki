## Restricciones de Negocio

1. **Plazo máximo del proyecto**  
   El proyecto debe completarse en un plazo máximo de **16 semanas**, distribuidas de la siguiente forma:
   - **8 semanas** para la definición de la arquitectura.
   - **8 semanas** para el desarrollo del prototipo funcional (MVP).

2. **Presupuesto limitado**  
   El desarrollo del prototipo debe realizarse con un presupuesto restringido, priorizando el uso de **tecnologías open-source** y validando la viabilidad técnica antes de realizar inversiones significativas.

3. **Continuidad operativa del negocio**  
   La plataforma actual de TravelHub debe **seguir operando durante toda la transformación**, permitiendo una **migración gradual** sin interrupciones del servicio para clientes, hoteles y agencias.

4. **Alcance limitado del prototipo**  
   No todas las funcionalidades definidas en la visión completa del sistema serán implementadas en el prototipo. El MVP debe enfocarse en demostrar la **viabilidad arquitectónica** y las capacidades críticas del negocio.

5. **Cumplimiento regulatorio obligatorio**  
   El sistema debe cumplir con las regulaciones de seguridad y protección de datos aplicables al negocio, incluyendo:
   - **PCI-DSS 3.2.1** para el manejo de pagos.
   - **GDPR** para la protección de datos de clientes en Europa.
   - **LGPD** como restricción de negocio obligatoria para la operación en Brasil.
   - Normativas locales de protección de datos y comercio electrónico en cada país donde opera TravelHub.

6. **Soporte a los objetivos estratégicos del negocio**  
   La arquitectura debe habilitar los objetivos estratégicos de TravelHub, incluyendo:
   - Incrementar los ingresos anuales en un **25%** durante los próximos 3 años.
   - Reducir los costos operativos en al menos un **15%** mediante automatización y eficiencia.


## Restricciones de Tecnología

1. **Tamaño del equipo**  
   El diseño de la arquitectura y el desarrollo del prototipo deben realizarse con un **equipo máximo de 5 personas**, lo que condiciona el alcance y la complejidad de la solución.

2. **Arquitectura cloud-agnostic**  
   La solución debe ser **independiente del proveedor de nube**, permitiendo portabilidad entre plataformas (actualmente AWS), y evitando dependencias críticas de servicios propietarios.

3. **Despliegue activo-activo multi-región**  
   La arquitectura debe contemplar un **despliegue activo-activo en al menos dos regiones**, garantizando alta disponibilidad, tolerancia a fallos y continuidad del servicio ante caídas regionales.

4. **Limitaciones en integraciones externas**  
   Las integraciones con sistemas externos (pasarelas de pago, sistemas PMS y otros proveedores) están sujetas a **limitaciones técnicas y operativas externas**. Para el prototipo, estas integraciones podrán ser simuladas o acotadas.

5. **Stack tecnológico definido para el prototipo**  
   El Equipo de desarrollo  ha introducido una restricción del stack tecnológico. Esto debido a que se usarán las tecnologías que hemos usado durante el desarrollo de la maestría y los miembros del equipo conocen, con el fin de asegurar mayor velocidad de desarrollo y disminuir riesgos en los tiempos de entrega:
   - Backend: **Python / Flask**
   - Frontend Web: **Angular**
   - Aplicación móvil Android: **Kotlin**
   - Persistencia cuando necesitemos datos relacionales: **PostgreSQL** con **SQLAlchemy**

6. **Despliegue sin interrupciones del servicio**  
   La solución debe permitir **despliegues sin downtime**, utilizando estrategias como *canary* o *blue-green*, en coherencia con la necesidad de continuidad operativa del negocio.

7. TravelHub deberá poder utilizarse desde teléfonos móviles comunes, incluyendo aquellos con capacidades limitadas, de modo que los usuarios puedan acceder a la plataforma y realizar sus actividades sin depender de dispositivos de alta gama

8. El sistema TravelHub deberá permitir el acceso a través de los navegadores web más utilizados, garantizando que los usuarios puedan ingresar y utilizar la plataforma sin inconvenientes.
