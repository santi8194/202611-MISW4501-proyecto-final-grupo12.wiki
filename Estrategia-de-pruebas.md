# ESTRATEGIA DE PRUEBAS
## 1. APLICACIÓN BAJO PRUEBAS

### 1.1 Nombre de la Aplicación
**TravelHub MVP** - Plataforma de Reservas de Hospedaje

### 1.2 Versión
**1.0.0-MVP** (Prototipo Funcional para Demostración de Concepto)

### 1.3 Descripción
TravelHub es una plataforma digital de transformación de procesos de búsqueda, reserva y pago de hospedaje, diseñada para operar en 6 países de Latinoamérica (Colombia, Perú, Ecuador, México, Chile, Argentina). El MVP incluye:

- **Portal Web**: Búsqueda de hospedaje, detalle de propiedad, creación de reservas y gestión de pagos
- **Portal de Hoteles**: Dashboard de reservas, gestión de tarifas y reportes
- **Aplicación Móvil Android**: Búsqueda, reservas, gestión de reservas y notificaciones
- **Backend**: Servicios desacoplados para búsqueda, reservas, pagos, autenticación y notificaciones
- **Base de Datos**: PostgreSQL con replicación para dos regiones

### 1.4 Funcionalidades Core a Probar

**Backend (Servicios API):**
- Autenticación y gestión de usuarios (login, registro, MFA)
- Búsqueda de hospedaje con filtros (ciudad, fechas, capacidad, amenidades, precio)
- Gestión de disponibilidad en tiempo real
- Carrito de compra con hold provisional de 15 minutos
- Creación de reserva con cálculo de tarifa
- Gestión de pagos (integración con Stripe/Mercado Pago)
- Cancelación y cambio de reservas
- Gestión de hospedajes (CRUD)
- Servicio de notificaciones (email, push)

**Portal Web (Frontend):**
- Flujo de búsqueda y presentación de resultados
- Detalle de propiedad con imágenes, descripciones, reseñas
- Proceso de checkout y pago
- Confirmación de reserva
- Consulta de reservas del usuario
- Cancelación desde portal

**Portal de Hoteles:**
- Autenticación de hoteles
- Dashboard con reservas (listado filtrable)
- Detalle de reserva
- Gestión de tarifas (crear, editar, descuentos)
- Reportes de ingresos por mes

**Aplicación Móvil Android (Kotlin):**
- Búsqueda de hospedaje
- Detalle de propiedad
- Creación de reserva desde móvil
- Visualización de reservas
- Push notifications para cambios de estado
- QR code check-in (si aplica)

### 1.5 Diagrama de Arquitectura


### 1.6 Diagrama de Contexto

### 1.7 Modelo de Datos

---

## 2. CONTEXTO DE LA ESTRATEGIA DE PRUEBAS

### 2.1 Objetivos de Pruebas

**Objetivo Primario:**
Validar que el MVP de TravelHub cumple con los requisitos funcionales y atributos de calidad definidos, especialmente en:
- **Desempeño**: Búsqueda ≤ 800ms (p95), Detalle ≤ 500ms, Disponibilidad ≤ 200ms (p99)
- **Escalabilidad**: Soportar 600 usuarios concurrentes por país sin degradación
- **Disponibilidad**: Funcionalidad crítica bajo fallo de nodo individual
- **Seguridad**: Cumplimiento PCI-DSS 3.2.1, encriptación TLS 1.2+, sin almacenamiento de datos de tarjeta
- **Confiabilidad**: Consistencia de inventario, manejo de concurrencia, transaccionalidad

**Objetivos Específicos:**

1. **Pruebas Unitarias**
   - Cobertura ≥ 80% para servicios críticos (Search, Reservation, Payment)
   - Validar lógica de negocio (cálculo de tarifas, hold de inventario, reembolsos)
   - Detectar regresiones en cambios de código

2. **Pruebas de Integración (API)**
   - Validar flujos end-to-end: Búsqueda → Detalle → Carrito → Pago → Confirmación
   - Consistencia entre servicios (Search, Reservation, Inventory)
   - Manejo de errores y rollback en fallos transaccionales

3. **Pruebas Funcionales (UI - Web)**
   - Validar casos de uso críticos en portal web
   - Flujo de usuario completo (búsqueda, selección, pago, confirmación)
   - Casos negativos y manejo de errores

4. **Pruebas Funcionales (UI - Mobile)**
   - Validar casos de uso críticos en Android
   - Búsqueda, reserva, gestión de reservas desde aplicación móvil
   - Push notifications y QR check-in
   - Manejo offline y sincronización

5. **Pruebas de Rendimiento**
   - Medir tiempos de respuesta en operaciones críticas
   - Validar escalabilidad bajo carga (load testing)
   - Identificar cuellos de botella en BD y servicios

6. **Pruebas de Seguridad**
   - Validar encriptación TLS en tránsito
   - Validar tokenización de datos de tarjeta (sin almacenamiento en BD local)
   - Autenticación y MFA
   - CSRF, XSS, SQL Injection en inputs críticos

7. **Pruebas de Compatibilidad (Móvil)**
   - Compatibilidad Android (versiones 10+)
   - Diferentes tamaños de pantalla
   - Conectividad: WiFi, 4G, conexiones lentas

8. **Pruebas Exploratorias**
   - Exploración manual de flujos complejos
   - Casos edge y situaciones inesperadas
   - Reporte de incidencias

### 2.2 Duración de la Iteración de Pruebas

**Período Total: 8 semanas**

**Distribución Temporal:**
- **Semanas 1-2**: Preparación del entorno, setup de herramientas, diseño de casos de prueba
- **Semanas 3-5**: Ejecución de pruebas unitarias, integración y funcionales
- **Semana 6**: Pruebas de rendimiento y carga
- **Semana 7**: Pruebas de seguridad y validación de compatibilidad móvil
- **Semana 8**: Cierre, reportes finales, lecciones aprendidas

**Disponibilidad de Recursos:**
- 96 horas/hombre asignadas para pruebas y validación (10% de 960 horas totales)
- Distribuidas entre 3-4 miembros del equipo en paralelo con desarrollo
- Pruebas continuas (cada sprint/incremento) desde semana 3

### 2.3 Presupuesto de Pruebas

#### 2.3.1 Recursos Humanos

| ID | Rol | Perfil | Cantidad | Descripción de Conocimientos | Tiempo Disponible |
|----|-----|--------|----------|------------------------------|------------------|
| QA1 | QA Engineer / Test Lead | Senior | 1 | • Experiencia en estrategias de pruebas • Herramientas: Pytest, Jest, Selenium, Cypress • Python, JavaScript • Metodologías ágiles • Diseño de casos de prueba | 24 horas (estrategia, coordin., reportes) |
| QA2 | Automatizador Backend | Junior-Mid | 1 | • Python, pytest • APIs REST y testing • PostgreSQL • Git | 24 horas (unitarias, integración) |
| QA3 | Automatizador Frontend Web | Junior-Mid | 1 | • JavaScript, Cypress o similar • Angular • Herramientas de testing UI | 20 horas (E2E web, funcionales) |
| QA4 | Automatizador Mobile + Perf | Junior-Mid | 1 | • Kotlin, JUnit, Espresso • Android Studio • Testing móvil • Load testing | 16 horas (Android, performance) |
| DEV (participación) | Developers | Jr/Sr | 5 | • Apoyo en unit testing • Setup de fixtures • Debugging | 12 horas (coordinado con QA) |

**Total Horas/Hombre Asignadas a Pruebas: 96 horas**

**Valor Estimado de Recursos Humanos:**
- Asumiendo tarifa promedio ingeniero QA en Colombia: COP $25,000/hora
- **Valor Total: COP $2,400,000** (solo consideración referencial)

#### 2.3.2 Recursos Computacionales

**Infraestructura de Testing:**

| Recurso | Especificación | Cantidad | Notas |
|---------|---|----------|-------|
| Computadores QA | RAM 16GB, SSD 512GB, OS Linux/MacOS | 4 | Para desarrollo de scripts y ejecución local |
| Servidores de Testing | AWS t3.medium (free tier) | 2 | Dev env + staging para pruebas |
| Base de Datos de Prueba | PostgreSQL 14 (managed RDS free tier) | 1 | Réplica de producción en versión reducida |
| Dispositivos Android | Emuladores + dispositivo físico (mínimo) | 2 | Testing de app móvil |
| Herramientas (licencias) | - | Gratuitas | Pytest, Jest, Cypress, Espresso, JMeter (open-source) |

**Costo Estimado de Infraestructura:**
- Capa gratuita de AWS cubre necesidades de MVP
- **Costo: USD $0** (dentro de free tier)

#### 2.3.3 Recursos Económicos para Servicios/Personal

**No aplica.** El presupuesto está contenido en:
- Personal interno del equipo (5 desarrolladores + QA)
- Herramientas de código abierto
- Infraestructura en capa gratuita de AWS

---

## 3. ESTRATEGIA DE PRUEBAS: TNT (TÉCNICAS, NIVELES Y TIPOS)

### 3.1 Matriz TNT - Tipos, Niveles y Técnicas

| ID | Componente | Nivel | Tipo | Técnica | Herramientas | Objetivo Crítico | Automatización |
|----|-----------|-------|------|---------|-------------|------------------|----------------|
| 1 | Backend - Search Service | Unitaria | Funcional | Prueba de caja blanca (unit tests) | Pytest, unittest | Validar lógica de filtrado, ordenamiento, validación de inputs | 100% |
| 2 | Backend - Reservation Service | Unitaria | Funcional | Prueba de caja blanca (unit tests) | Pytest | Validar cálculo de tarifa, hold de inventario, validación de reglas de negocio | 100% |
| 3 | Backend - Payment Service | Unitaria | Funcional + Seguridad | Prueba de caja blanca (unit tests) + tokenización | Pytest | Validar tokenización, encriptación, sin almacenamiento de datos sensibles | 100% |
| 4 | Backend - Auth Service | Unitaria | Funcional + Seguridad | Prueba de caja blanca (unit tests) | Pytest | Validar hash de contraseña, generación de tokens JWT, MFA | 100% |
| 5 | Backend - APIs | Integración | Funcional | Pruebas de API REST (integration tests) | pytest + Requests/Supertest | Validar contratos entre servicios, códigos HTTP, formato de respuestas | 95% |
| 6 | Backend - Flujo Completo | Integración | Funcional | Pruebas end-to-end de APIs | pytest, Requests | Flujo Búsqueda→Detalle→Carrito→Pago→Confirmación | 90% |
| 7 | Backend - BD + Consistencia | Integración | Funcional | Pruebas transaccionales y de concurrencia | Pytest + threading | Consistencia de inventario bajo acceso concurrente, rollbacks | 85% |
| 8 | Frontend Web - UI | Funcional | Funcional | Pruebas E2E (caja negra) | Cypress | Flujos completos en navegador: búsqueda, reserva, pago | 80% |
| 9 | Frontend Web - Usabilidad | Funcional | No-Funcional | Pruebas exploratorias manuales | Manual + screenshots | Validar UX, navegabilidad, respuesta a errores | 20% (manual) |
| 10 | Frontend Web - Compatibilidad | Funcional | No-Funcional | Pruebas en navegadores múltiples | Cypress + BrowserStack (free tier) | Chrome, Firefox, Safari (últimas versiones) | 60% |
| 11 | Mobile App - Funcional | Funcional | Funcional | Unit tests + Integration tests | JUnit, Espresso | Lógica de negocio, llamadas a API, parseo de datos | 85% |
| 12 | Mobile App - UI | Funcional | Funcional | Pruebas E2E en emulador/dispositivo | Espresso, UIAutomator | Búsqueda, reserva, gestión de reservas, notificaciones | 75% |
| 13 | Mobile App - Offline | Funcional | Funcional | Pruebas de sincronización | Manual + tests en Espresso | Modo offline, cache, sincronización al conectar | 50% |
| 14 | Mobile App - Compatibilidad | Funcional | No-Funcional | Pruebas en versiones Android | Espresso (emulador) | Android 10, 11, 12, 13 | 70% |
| 15 | Rendimiento - APIs | No-Funcional | Rendimiento | Pruebas de carga y estrés | JMeter, Locust | Tiempo respuesta ≤800ms búsqueda, ≤200ms disponibilidad | 100% |
| 16 | Escalabilidad - Backend | No-Funcional | Rendimiento | Load testing, stress testing | JMeter, Locust | Soportar 600 usuarios concurrentes, 800 TPM pico | 100% |
| 17 | Seguridad - Encriptación | No-Funcional | Seguridad | Verificación de TLS 1.2+ | OpenSSL, curl | Todo el tráfico encriptado, sin datos sensibles en logs | 100% |
| 18 | Seguridad - PCI-DSS | No-Funcional | Seguridad | Auditoría y checklist | Manual + herramientas | Validar tokenización, sin almacenamiento de tarjeta en BD | 100% (verificación) |
| 19 | Seguridad - OWASP | No-Funcional | Seguridad | Pruebas de vulnerabilidades comunes | OWASP ZAP (free) | CSRF, XSS, SQL Injection en inputs críticos | 90% |
| 20 | Exploración | Exploratoria | Mixto | Pruebas exploratorias manuales | Manual, casos ad-hoc | Detectar defectos no previstos, casos edge | Manual (100% tiempo dedicado) |

## 3. DISTRIBUCIÓN DE ESFUERZO

### 3.1 Tabla de Distribución de Esfuerzo por Actividad

| Actividad | Descripción | Horas Estimadas | Responsable | Semana(s) |
|-----------|-----------|-----------------|-------------|----------|
| **Planificación & Setup (6 hrs)** | | | | |
| 3.1.1 | Diseño de estrategia, casos de prueba, checklists | 4 | QA1 (Lead) | 1 |
| 3.1.2 | Setup de entorno: herramientas, BD de prueba, repos | 2 | QA1 + QA2 | 1 |
| **Pruebas Unitarias Backend (24 hrs)** | | | | |
| 3.2.1 | Pruebas Search Service (>70 tests) | 6 | QA2 | 2-3 |
| 3.2.2 | Pruebas Reservation Service (>60 tests) | 6 | QA2 | 3-4 |
| 3.2.3 | Pruebas Payment Service (>40 tests) | 4 | QA2 | 4 |
| 3.2.4 | Pruebas Auth & Notification (>50 tests) | 5 | QA2 + DEV | 4-5 |
| 3.2.5 | Coverage check, reportes de cobertura | 3 | QA2 | 5 |
| **Pruebas de Integración API (18 hrs)** | | | | |
| 3.3.1 | Tests de API REST: búsqueda, detalle, disponibilidad | 5 | QA2 | 3-4 |
| 3.3.2 | Tests de API: reserva, pago, confirmación | 5 | QA2 | 4-5 |
| 3.3.3 | Tests de concurrencia e inventario | 4 | QA2 | 5 |
| 3.3.4 | Flujo E2E de APIs (end-to-end) | 4 | QA2 | 5-6 |
| **Pruebas Funcionales Web (14 hrs)** | | | | |
| 3.4.1 | Scripts Cypress: búsqueda y resultados | 3 | QA3 | 3-4 |
| 3.4.2 | Scripts Cypress: detalle y carrito | 3 | QA3 | 4 |
| 3.4.3 | Scripts Cypress: checkout y confirmación | 3 | QA3 | 4-5 |
| 3.4.4 | Scripts Cypress: mis reservas, cancelación | 2 | QA3 | 5 |
| 3.4.5 | Compatibilidad navegadores (manual + Cypress) | 3 | QA3 | 5-6 |
| **Pruebas Funcionales Mobile (12 hrs)** | | | | |
| 3.5.1 | Unit tests + Integration tests Kotlin | 3 | QA4 | 3-4 |
| 3.5.2 | Tests Espresso: búsqueda y detalle | 3 | QA4 | 4 |
| 3.5.3 | Tests Espresso: reserva y pagos | 3 | QA4 | 4-5 |
| 3.5.4 | Tests Espresso: gestión, notificaciones, QR | 2 | QA4 | 5 |
| 3.5.5 | Testing en múltiples versiones Android | 1 | QA4 | 6 |
| **Pruebas de Rendimiento (8 hrs)** | | | | |
| 3.6.1 | Load testing con JMeter: búsqueda | 2 | QA4 | 6 |
| 3.6.2 | Load testing: reserva, pago, disponibilidad | 3 | QA4 | 6 |
| 3.6.3 | Stress testing y análisis de resultados | 2 | QA4 | 6 |
| 3.6.4 | Reporte de métricas y optimizaciones | 1 | QA1 + QA4 | 6 |
| **Pruebas de Seguridad (6 hrs)** | | | | |
| 3.7.1 | Verificación TLS/HTTPS y headers de seguridad | 1 | QA1 | 7 |
| 3.7.2 | Validación de tokenización (sin almacenamiento sensible) | 2 | QA1 + QA2 | 7 |
| 3.7.3 | OWASP ZAP: CSRF, XSS, SQL Injection | 2 | QA1 | 7 |
| 3.7.4 | Checklist PCI-DSS 3.2.1 | 1 | QA1 | 7 |
| **Pruebas Exploratorias & Cierre (8 hrs)** | | | | |
| 3.8.1 | Exploración manual: casos edge, flujos complejos | 4 | QA3 + QA4 | 7-8 |
| 3.8.2 | Generación de reportes finales de defectos | 2 | QA1 | 8 |
| 3.8.3 | Lecciones aprendidas y documentación | 2 | QA1 | 8 |
| | **TOTAL HORAS** | **96 hrs** | | **1-8** |

### 3.2 Gráfico de Distribución de Esfuerzo por Semana

```
Semana    QA1    QA2    QA3    QA4    Total
 1         6      0      0      0       6 (Setup)
 2         2      6      0      0       8
 3         2      8      4      2      16
 4         2      8      4      4      18
 5         2      6      4      4      16
 6         2      2      2      6      12
 7         4      2      2      2      10
 8         0      2      0      0       2
────────────────────────────────────────────
TOTAL     20     34     16     18      88 hrs (parcial sin coordinación)
```

*Nota: Las horas incluyen overlapping y coordinación entre roles. Total asignado = 96 hrs efectivas.*