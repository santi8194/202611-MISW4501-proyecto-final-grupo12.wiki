# 1. Titulo del experimento 

_Validación del ASR de Desempeño del microservicio SearchQuery en una Arquitectura de Microservicios bajo carga concurrente controlada en TravelHub_

##  1.1 Propósito del experimento

El experimento tiene como propósito evaluar si la arquitectura propuesta para el componente de búsqueda de hospedaje, implementada dentro de una Arquitectura de Microservicios, permite cumplir el siguiente ASR de desempeño:

``El tiempo de respuesta de las búsquedas debe ser ≤ 800 ms en el percentil 95 (p95) bajo carga concurrente moderada.``

La evaluación analizará el impacto de decisiones arquitectónicas propias de microservicios como:

* Despliegue independiente del servicio Search.
* Separación de responsabilidades (CQRS).
* Uso de un índice especializado para lectura.
* Replicación horizontal del microservicio.
* Se evalúa únicamente el comportamiento del microservicio de búsqueda bajo carga
* Se asume que el índice SearchDB ya está construido y optimizado.

##  1.2 Resultados esperados

1. Tiempo de respuesta ≤ 800 ms en el percentil 95.
2. Soporte de entre 200 y 400 usuarios concurrentes durante 30 minutos continuos.
3. Sin errores HTTP bajo carga moderada.
4. Escalabilidad horizontal efectiva al aumentar réplicas del microservicio Search.
5. Uso de CPU menor al 75% en nodos de Search bajo carga objetivo.

##  1.3 Recursos requeridos

1. Entorno Docker para despliegue de microservicios.
2. 1 a 3 instancias del microservicio SearchQuery.
3. Motor de base de datos con índice previamente construido.
4. Balanceador de carga (Nginx).
5. Herramienta de generación de carga (JMeter).
6. Herramienta de monitoreo (Prometheus / OpenTelemetry). ??????????
7. Infraestructura Linux para ejecución de pruebas.

##  1.4 Elementos de arquitectura involucrados

La arquitectura experimental está basada en Microservicios independientes, donde cada servicio tiene responsabilidad específica:

* Generador de carga (JMeter).
+ Balanceador de carga (Nginx).
* Microservicio SearchQuery (lado lectura).
* SearchDB (Base de datos índice particionada).

##  1.5 Esfuerzo estimado


Configuración entorno Docker: 6 horas
Preparación del entorno de microservicios: 6 horas
Configuración índice y optimización: 6 horas
Implementación de pruebas de carga: 6 horas jmeter
Análisis de resultados: 6 horas

Total estimado: 30 horas aprox

# 2. Hipótesis de diseño

En una Arquitectura de Microservicios, la separación del componente Search como servicio independiente, junto con el uso de un índice optimizado y replicación horizontal controlada, permitirá mantener tiempos de respuesta inferiores a 800 ms en el percentil 95 bajo carga concurrente moderada.

## 2.1 Punto de sensibilidad

Los principales puntos de sensibilidad del experimento son: La latencia de acceso al índice SearchDB, saturación de CPU en instancias Search, número de réplicas activas. Un incremento en cualquiera de estos factores puede afectar directamente el p95.

## 2.2 Historia de arquitectura asociada

### * HU-Web-01 – Buscar hospedaje por ciudad, fechas y capacidad
_Como Viajero quiero buscar hospedajes por ciudad, fechas y capacidad teniendo en cuenta la disponibilidad existente durante el periodo seleccionado para ver solo opciones adecuadas_

### * HU-Movil-01 – Búsqueda de hospedaje
_Como viajero quiero poder ingresar mi ciudad de destino, capacidad y las fechas exactas de mi viaje para ver únicamente las propiedades que están disponibles en ese periodo específico, destino y capacidad._

### * HU-Web-02 – Ver detalle de propiedad
_Como Viajero quiero ver el detalle de una propiedad con una lista de imágenes, descripción, amenidades específicas (piscina, wifi, desayuno incluido)  y reseñas para decidir si la reservo._

### * HU-Web-03 – Seleccionar oferta
_Como Viajero quiero seleccionar una oferta de hospedaje desde el listado o el detalle de una propiedad para indicar mi intención de reservar una opción específica y continuar con el proceso de compra evitando que otros usuarios puedan tomar la oferta mientras la confirmo_ 

## 2.3 Nivel de incertidumbre

Intermedio, ya que al utilizar el  SearchQuery, , existe incertidumbre sobre si podremos cumplir con la variabilidad en el comportamiento bajo carga concurrente yla efectividad real del índice bajo múltiples consultas simultáneas.

# 3. Estilos de Arquitectura asociados al experimento


Arquitectura de Microservicios:  El experimento se desarrolla dentro de una Arquitectura de Microservicios, donde el componente SearchQuery es un servicio independiente, desplegable y escalable de forma autónoma.


# 4. Tácticas de Arquitectura asociadas al experimento

Replicación del microservicio Search:  Se despliegan múltiples instancias del microservicio SearchQuery con el objetivo  Distribuir carga y mejorar el tiempo de respuesta bajo concurrencia.

Incremento de recursos (Escalado vertical):  Aumento de CPU y memoria del nodo que aloja SearchDB, con el objetivo de Incrementar throughput y reducir saturación.

# 5. Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio / Componente | Propósito y comportamiento esperado | Tecnología asociada |
|----------------------------|------------------------------------|---------------------|
| **SearchQuery Service** | Microservicio responsable de procesar solicitudes de búsqueda por ciudad, fechas y capacidad. Implementa validación de parámetros, aplicación de filtros y algoritmo de ranking (Strategy). Es el componente crítico del experimento y el principal objeto de medición del ASR de desempeño. | Python (FastAPI) |
| **SearchDB (Índice de búsqueda)** | Base de datos optimizada exclusivamente para consultas (modelo CQRS – lado lectura). Se encuentra previamente indexada y puede estar particionada por región (Sharding) para mejorar el desempeño bajo carga. | PostgreSQL con índices avanzados o ElasticSearch |
| **Nginx (Load Balancer)** | Distribuye solicitudes HTTP entre múltiples instancias del microservicio SearchQuery cuando se aplica replicación horizontal. Permite evaluar la escalabilidad del servicio. | Nginx |
| **JMeter (Generador de carga)** | Simula entre 200 y 400 usuarios concurrentes realizando búsquedas. Permite medir tiempo de respuesta, percentil 95, throughput y tasa de errores. | JMeter|


# 6. Listado de conectores involucrados en el experimento

| Conector | Componentes que conecta | Comportamiento esperado en el experimento | Tecnología asociada |
|-----------|--------------------------|--------------------------------------------|---------------------|
| **HTTP REST** | JMeter → Nginx → SearchQuery | Permite el envío de solicitudes de búsqueda simulando usuarios concurrentes. Debe soportar entre 200 y 400 requests simultáneos sin generar errores 5xx. | HTTP/1.1 |
| **Balanceo de carga** | Nginx → Instancias SearchQuery | Distribuye las solicitudes entrantes entre múltiples instancias del microservicio cuando se aplica replicación horizontal. Debe evitar saturación de una única instancia. | Nginx |
| **Conexión a base de datos** | SearchQuery → SearchDB | Permite ejecutar consultas optimizadas sobre el índice previamente construido. Debe mantener baja latencia bajo concurrencia. | Driver PostgreSQL / Cliente ElasticSearch |
| **Conexión interna de red (Docker Network)** | Contenedores del experimento | Permite comunicación interna entre servicios dentro del entorno controlado del experimento. | Docker Network |



# 7. Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento)


| Categoría | Tecnología | Justificación dentro del experimento |
|------------|------------|--------------------------------------|
| **Desarrollo Backend** | Python (FastAPI) | Permite implementar el microservicio SearchQuery de manera asíncrona y de alto rendimiento, ideal para pruebas de concurrencia. |
| **Base de datos (Modelo de lectura)** | PostgreSQL con índices avanzados (o ElasticSearch) | Actúa como SearchDB optimizado para consultas. Se asume previamente indexado y puede estar particionado por región (sharding) para mejorar desempeño. |
| **Balanceador de carga** | Nginx | Distribuye solicitudes entre múltiples instancias del microservicio SearchQuery cuando se aplica replicación horizontal. |
| **Pruebas de carga** | Apache JMeter | Genera entre 200 y 400 usuarios concurrentes simulando búsquedas. Permite medir tiempo de respuesta, percentil 95, throughput y tasa de errores. |
| **Infraestructura de contenedores** | Docker | Permite desplegar de forma aislada el microservicio, la base de datos y el balanceador dentro de un entorno controlado. |
| **Red interna** | Docker Network | Facilita la comunicación entre contenedores simulando una arquitectura distribuida real. |
| **Monitoreo  ???????????| Prometheus / Métricas internas de FastAPI | Permite recolectar métricas de CPU, memoria y latencia durante la ejecución del experimento. |


# 8. Distribución de actividades por integrante


| Integrante | Actividades asignadas | Esfuerzo estimado |
|------------|----------------------|-------------------|
| **Santiago Alvarez** | Implementación del microservicio SearchQuery en FastAPI, configuración del patrón Strategy  | 7 horas |
| **David Alejandro Ruiz Villota** | Configuración y optimización de SearchDB (índices avanzados ). Ajustes de consultas para mejorar desempeño. | 7 horas |
| **Mariana Díaz** | Configuración de infraestructura (Docker) y configuración de Nginx como balanceador de carga. | 6 horas |
| **Steven Hernandez Rios** | Diseño e implementación de escenarios de prueba en Apache JMeter, configuración de usuarios concurrentes, medición de p95 y generación de reportes. | 5 horas |
| **Orlando Giovanny Solarte Delgado** | Recolección y análisis de métricas, comparación entre escenarios (baseline vs replicación), documentación de resultados y conclusiones del experimento. | 5 horas |



**Total estimado: 30 horas**

## 9. Procedimiento de ejecución del experimento

<img width="4084" height="2172" alt="image" src="https://github.com/user-attachments/assets/feb041eb-b5e8-4bf4-9d23-eb4ba3a72662" />
