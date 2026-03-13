# Definición de Frameworks y Ambientes para el Proyecto TravelHub

## 1. Frameworks para Pruebas

### 1.1 Backend – API REST (Python)

* Python
* API REST desacoplada (arquitectura de servicios)

Frameworks de Pruebas:
* Pruebas Unitarias: Pytest
* Pruebas de Integración: Pytest + Requests
* Pruebas End-to-End (E2E): Pytest / Cypress 
* Pruebas de Concurrencia: Pytest + threading
* Pruebas de Seguridad (básicas): OWASP ZAP (free)

Estrategia de Pruebas Backend:

Las pruebas unitarias validan la lógica de negocio crítica (búsqueda, reservas, pagos).
Las pruebas de integración validan la comunicación entre servicios y contratos API.
Las pruebas end-to-end validan flujos completos de negocio a nivel API.
Las pruebas de concurrencia se enfocan en inventario y reservas.
Las pruebas de seguridad se focalizan en autenticación y pagos.

###  1.2 Frontend Web – Angular

Framework Frontend:

* Angular (SPA)

Frameworks de Pruebas:

* Pruebas Unitarias: Jasmine + Karma
* Pruebas End-to-End (E2E): Cypress

Estrategia de Pruebas Frontend Web:

* Las pruebas unitarias validan componentes, servicios y lógica de presentación.
* Las pruebas E2E validan flujos críticos de usuario: búsqueda, selección, reserva y pago.
* Se priorizan flujos de alto impacto al negocio sobre cobertura total del frontend.
* Las pruebas de compatibilidad se ejecutan en navegadores modernos.

### 1.3 Aplicación Móvil – Android (Flutter)

Lenguaje y Plataforma:

* Dart
* Cross Platform Flutter (compilado para Android)

Frameworks de Pruebas:

* Pruebas Unitarias: paquetes "test" y "flutter_test" de flutter
* Pruebas de Integración y E2E: paquete "integration_test" de flutter

Estrategia de Pruebas Mobile:

* Las pruebas unitarias validan lógica de negocio local y utilidades.
* Las pruebas de integración validan consumo de APIs REST.
* Las pruebas E2E validan flujos críticos en dispositivos y emuladores.
* Se realizan pruebas de compatibilidad en diferentes versiones de Android (10+).
* Las pruebas offline se ejecutan de forma parcial y exploratoria.

## 2. Ambiente Cloud para Backend y Pruebas

### 2.1 Plataforma Cloud

Proveedor Cloud:

* AWS 

Servicios Utilizados:

* EC2 / contenedores para servicios backend
* RDS PostgreSQL (entorno de pruebas)

Base de Datos:

* PostgreSQL
* Entorno de pruebas con datos controlados


### 2.2 Ambientes Definidos

Desarrollo: Desarrollo local y pruebas unitarias
Testing: Pruebas de integración, E2E y experimentación
Producción: Uso final del sistema

Gestión del Entorno:

* Configuración controlada de variables de entorno. (GitHub)
* Separación clara entre ambientes para evitar contaminación de datos.
* Despliegues manuales o semi-automatizados para el MVP.


## 3. Herramientas de Pruebas y Soporte

Pruebas de API:

* Postman (pruebas manuales y exploratorias)
* Pytest + Requests (automatizadas)

Pruebas de Rendimiento:

* JMeter
Enfoque experimental y focalizado en flujos críticos (búsqueda)

Gestión de Defectos:

* Jira para registro y seguimiento de incidencias.

Control de Versiones:

* Git (repositorio central del proyecto).

## 4. Estrategia General de Uso de Frameworks

* Los frameworks se seleccionan según el tipo de prueba y el componente del sistema.
* Se prioriza la reutilización de herramientas para mantener consistencia.
* Las pruebas E2E se concentran en Cypress (Web) y Flutter (Mobile).
* Las pruebas de rendimiento y seguridad se ejecutan de forma focalizada y experimental.

## 5. Tecnologías Principales del Proyecto

* Backend: Python – API REST
* Frontend Web: Angular
* Aplicación Móvil: Android cross platform (flutter)
* Base de Datos: PostgreSQL
* Infraestructura: AWS (entorno MVP)