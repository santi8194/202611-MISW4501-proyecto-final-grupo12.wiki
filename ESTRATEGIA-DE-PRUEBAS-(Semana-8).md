# ESTRATEGIA DE PRUEBAS (Semana 8)
## 1. APLICACIÓN BAJO PRUEBAS

## Presentación

### 1.1 Nombre de la Aplicación
**TravelHub MVP** - Plataforma de Reservas de Hospedaje

***

### 1.2 Versión
**1.0.0-MVP** (Prototipo Funcional para Demostración de Concepto)

***

### 1.3 Descripción
TravelHub es una plataforma digital de transformación de procesos de búsqueda, reserva y pago de hospedaje, diseñada para operar en 6 países de Latinoamérica (Colombia, Perú, Ecuador, México, Chile, Argentina). El MVP incluye:

> - **Portal Web**: Búsqueda de hospedaje, detalle de propiedad, creación de reservas y gestión de pagos
> - **Portal de Hoteles**: Dashboard de reservas, gestión de tarifas y reportes
> - **Aplicación Móvil Android**: Búsqueda, reservas, gestión de reservas y notificaciones
> - **Backend**: Servicios desacoplados para búsqueda, reservas, pagos, autenticación y notificaciones
> - **Base de Datos**: PostgreSQL con replicación para dos regiones

***

### 1.4 Funcionalidades Core a Probar

Las funcionalidades core del MVP de TravelHub se definen a partir de las Historias de Usuario (HU) gestionadas en Jira.

> * **Búsqueda y Descubrimiento de Hospedaje (Web / Mobile)**

> > Permite al usuario buscar hospedajes disponibles según ciudad, fechas, capacidad y filtros relevantes, siendo el principal punto de entrada al sistema.

> > > - HU-Web-01: Buscar hospedaje por ciudad, fechas y capacidad
> > > - HU-Web-02: Ver detalle de propiedad
> > > - HU-Web-03: Seleccionar oferta
> > > - HU-Movil-01: Búsqueda de hospedaje
> > > - HU-Movil-03: Filtrar resultados por precio
> > > - HU-Movil-04: Filtrar resultados por amenidades
> > > - HU-Movil-05: Filtrar resultados por tipo de propiedad
> > > - HU-Movil-06: Detalle de la propiedad

> *  **Gestión de Reserva y Carrito de Compra**

> > Gestiona el flujo de selección, cálculo de precio y retención temporal de disponibilidad previo al pago.

> > > - HU-Web-04: Carrito provisional
> > > - HU-Web-05: Ver precio total
> > > - HU-Web-06: Crear reserva
> > > - HU-Movil-07: Detalle del precio para una reserva
> > > - HU-Movil-09: Detalles de reserva

>  *  **Pagos Seguros y Confirmación**

> > Permite al usuario completar el pago de la reserva mediante pasarela externa y recibir confirmación del proceso.

> > > - HU-Web-07: Pagar reserva con integración
> > > - HU-Web-08: Confirmación por email

> * **Gestión de Usuario Viajero**

> > Permite al usuario registrarse, autenticarse y consultar sus reservas actuales y pasadas.

> > > - HU-Web-12: Registro de viajero
> > > - HU-Web-13: Autenticación de viajero
> > > - HU-Web-09: Consultar mis reservas
> > > - HU-Web-10: Ver detalle de reserva
> > > - HU-Web-11: Cancelar reserva
> > > - HU-Movil-10: Lista de reservas pasadas y futuras

> * **Portal de Hoteles / Agencias (Web)**

> > Permite a los hoteles gestionar reservas, tarifas y consultar reportes operativos y financieros.

> > > - HU-PH-1: Dashboard de reservas de hotel
> > > - HU-PH-2: Detalle y trazabilidad de reserva
> > > - HU-PH-3: Contestar reserva
> > > - HU-PH-4: Gestionar tarifas y disponibilidad
> > > - HU-PH-5: Impacto comercial de las tarifas
> > > - HU-PH-6: Reporte de ocupación
> > > - HU-PH-7: Generar reportes financieros
> > > - HU-PH-8: Autenticación segura en el portal de hoteles
> > > - HU-PH-9: Políticas de cancelación


> * **Check-in y Notificaciones**

>>  Funcionalidades complementarias orientadas a la experiencia del usuario durante y después de la reserva.

> > - HU-Movil-11: Notificación push al confirmar reserva
> > - HU-Movil-13: Generación de código QR para registro en hotel

***

### 1.5 Diagrama de contexto

> [Modelo de Contexto](https://github.com/santi8194/202611-MISW4501-proyecto-final-grupo12/wiki/Modelo-de-Contexto)

> > El diagrama de contexto de TravelHub representa una visión global del sistema, identificando las principales entidades externas que interactúan con la plataforma. TravelHub actúa como el núcleo central que gestiona la comunicación entre usuarios, administradores, proveedores turísticos, pasarelas de pago y servicios externos, permitiendo la búsqueda, reserva y gestión de servicios turísticos de manera integrada.

### 1.6 Diagrama de dominio

> [Modelo de Dominio](https://github.com/santi8194/202611-MISW4501-proyecto-final-grupo12/wiki/Modelo-de-Dominio)

> > Describe el modelo de dominio de TravelHub, el cual representa los conceptos principales del negocio involucrados en el flujo transaccional de búsqueda, cotización, reserva y pago de hospedajes.

### 1.6 Diagrama de componentes

> [Modelo de Componentes](https://github.com/santi8194/202611-MISW4501-proyecto-final-grupo12/wiki/Modelo-de-Componentes)

> > Describe el modelo de componentes de TravelHub, el cual define cómo se organiza el sistema a nivel de servicios y canales para soportar el flujo transaccional de búsqueda, disponibilidad, reserva, postventa, pagos, notificaciones y analítica para clientes y partners.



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
   - Cobertura ≥ 85% para servicios críticos (Booking, PMS, Payment)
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

9. **Pruebas de Internacionalización (i18n)**
   - Correcta visualización de monedas (USD, COP, PEN, CLP, ARS, MXN)
   - Formato regional de fechas y números
   - Manejo de locale en frontend web y aplicación móvil

### 2.2 Duración de la Iteración de Pruebas

**Período Total: 8 semanas**

**Distribución Temporal:**
- **Semanas 1-2**: Preparación del entorno, setup de herramientas, diseño de casos de prueba
- **Semanas 3-5**: Ejecución de pruebas unitarias, integración y funcionales
- **Semana 6**: Pruebas de rendimiento y carga
- **Semana 7**: Pruebas de seguridad y validación de compatibilidad móvil
- **Semana 8**: Cierre, reportes finales, lecciones aprendidas

### 2.3 Presupuesto de Pruebas

#### 2.3.1 Recursos Humanos

| ID | Rol | Perfil | Cantidad | Descripción de Conocimientos | Tiempo Disponible |
|----|-----|--------|----------|------------------------------|------------------|
| QA1 | QA Engineer / Test Lead | Senior | 1 | • Experiencia en estrategias de pruebas • Herramientas: Pytest, Jest, Selenium, Cypress • Python, JavaScript • Metodologías ágiles • Diseño de casos de prueba | 16 horas |
| QA2 | Automatizador Backend | Junior-Mid | 1 | • Python, pytest • APIs REST y testing • PostgreSQL • Git | 16 horas |
| QA3 | Automatizador Frontend Web | Junior-Mid | 1 | • JavaScript, Cypress o similar • Angular • Herramientas de testing UI | 16 horas |
| QA4 | Automatizador Mobile + Perf | Junior-Mid | 1 | • Dart • Flutter ("test", "flutter_test", "integration_test") • Testing móvil • Load testing | 16 horas |
| QA5 | Automatizador Mobile + Perf | Junior-Mid | 1 | • Dart • Flutter ("test", "flutter_test", "integration_test") • Android Studio • Testing móvil • Load testing | 16 horas |

**Total Horas/Hombre Asignadas a Pruebas: 80 horas**

**Valor Estimado de Recursos Humanos:**
- Asumiendo tarifa promedio ingeniero QA en Colombia: COP $25,000/hora
- **Valor Total: COP $2,000,000** (solo consideración referencial)

#### 2.3.2 Recursos Computacionales

**Infraestructura de Testing:**

| Recurso | Especificación | Cantidad | Notas |
|---------|---|----------|-------|
| Computadores QA | RAM 16GB, SSD 512GB, OS Linux/MacOS | 4 | Para desarrollo de scripts y ejecución local |
| Servidores de Testing | AWS t3.medium (free tier) | 2 | Dev env + staging para pruebas |
| Base de Datos de Prueba | PostgreSQL 14 (managed RDS free tier) | 1 | Réplica de producción en versión reducida |
| Dispositivos Android | Emuladores + dispositivo físico (mínimo) | 2 | Testing de app móvil |
| Herramientas (licencias) | - | Gratuitas | Pytest, Jest, Cypress, Flutter, JMeter (open-source) |

**Costo Estimado de Infraestructura:**
- Capa gratuita de AWS cubre necesidades de MVP
- **Costo: USD $0** (dentro de free tier)

#### 2.3.3 Recursos Económicos para Servicios/Personal

**No aplica.** El presupuesto está contenido en:
- Personal interno del equipo (5 desarrolladores / QA)
- Herramientas de código abierto
- Infraestructura en capa gratuita de AWS



### 2.4 Fase de Experimentación de Pruebas


Durante la estrategia de pruebas se incorpora una fase de experimentación orientada a validar supuestos de diseño y detectar puntos de sensibilidad técnica del sistema, más que a garantizar cobertura completa.

Esta fase busca reducir incertidumbre sobre el comportamiento del sistema en condiciones críticas, permitiendo realizar ajustes de diseño antes de ampliar el alcance de las pruebas en ciclos posteriores.

#### Objetivos de la Experimentación

- Identificar cuellos de botella en el flujo de búsqueda de hospedaje
- Evaluar la sensibilidad del sistema ante picos de carga controlados
- Validar el manejo de concurrencia en inventario limitado
- Analizar el impacto de latencia y fallos parciales en servicios no críticos

#### Experimentos Definidos

| Experimento | Componente | HU Relacionada | Supuesto de Diseño a Validar | Resultado Esperado |
|------------|------------|---------------|------------------------------|-------------------|
| Carga focalizada | Búsqueda API | HU-Web-01 / HU-Movil-01 | El servicio de búsqueda responde ≤800ms bajo carga moderada | Métrica p95 validada |
| Concurrencia | Reserva / Inventario | HU-Web-04 / HU-Web-06 | No se permite sobreventa con accesos concurrentes | Consistencia transaccional |
| Integración crítica | Pago | HU-Web-07 | Fallos en pasarela no comprometen integridad de la reserva | Rollback correcto |
| Latencia artificial | Backend | HU-Web-01 / HU-Web-02 | El sistema degrada de forma controlada ante latencia | Comportamiento estable |
| Fallo parcial | Servicio de notificaciones | HU-Web-08 | Fallo no bloquea confirmación de reserva | Flujo principal intacto |

**Aclaración**

La fase de experimentación arquitectónica (30 H/H) está incluida dentro del presupuesto total de 80 horas asignadas a pruebas. Esta fase prioriza validación de ASRs críticos (desempeño, concurrencia, tolerancia a fallos y desacoplamiento de pagos), reduciendo alcance en pruebas no críticas del MVP.

---

## 3. ESTRATEGIA DE PRUEBAS: TNT (TÉCNICAS, NIVELES Y TIPOS)

### 3.1 Matriz TNT - Tipos, Niveles y Técnicas

Se agrega la priorización en la ultima columna. 

| ID | Componente | Nivel | Tipo | Técnica | Herramientas | Objetivo Crítico | Automatización | Prioridad (MVP) |
|----|-----------|-------|------|---------|-------------|------------------|----------------|----------------|
| 1 | Backend – Search Service | Unitaria | Funcional | Prueba de caja blanca (unit tests) | Pytest, unittest | Validar lógica de filtrado, ordenamiento y validación de inputs | 80% | Alta |
| 2 | Backend – Reservation Service | Unitaria | Funcional | Prueba de caja blanca (unit tests) | Pytest | Validar cálculo de tarifa, hold de inventario y reglas de negocio | 80% | Alta |
| 3 | Backend – Payment Service | Unitaria | Funcional + Seguridad | Unit tests + tokenización | Pytest | Validar tokenización y no persistencia de datos sensibles | 80% | Alta |
| 4 | Backend – Auth Service | Unitaria | Funcional + Seguridad | Prueba de caja blanca (unit tests) | Pytest | Validar hash de contraseñas, JWT y MFA | 80% | Media |
| 5 | Backend – APIs | Integración | Funcional | Pruebas de API REST | Pytest + Requests / Supertest | Validar contratos, códigos HTTP y payloads | 85% | Alta |
| 6 | Backend – Flujo Completo | Integración | Funcional | Pruebas end-to-end de APIs | Pytest, Requests | Flujo Búsqueda → Detalle → Carrito → Pago | 80% | Alta |
| 7 | Backend – BD + Consistencia | Integración | Funcional | Pruebas transaccionales y concurrencia | Pytest + threading | Consistencia de inventario y rollbacks | 70% | Alta |
| 8 | Frontend Web – UI | Funcional | Funcional | Pruebas E2E (caja negra) | Cypress | Flujos críticos de búsqueda y reserva | 80% | Alta |
| 9 | Frontend Web – Usabilidad | Funcional | No funcional | Pruebas exploratorias manuales | Manual + screenshots | UX, navegabilidad y manejo de errores | Manual | Baja |
| 10 | Frontend Web – Compatibilidad | Funcional | No funcional | Pruebas en navegadores | Cypress + BrowserStack (free tier) | Chrome, Firefox y Safari | 60% | Media |
| 11 | Mobile App – Funcional | Funcional | Funcional | Unit + Integration tests | Flutter | Lógica de negocio y consumo de APIs | 85% | Media |
| 12 | Mobile App – UI | Funcional | Funcional | Pruebas E2E | "integration_test" (Flutter), UIAutomator | Búsqueda, reserva y gestión | 75% | Media |
| 13 | Mobile App – Offline | Funcional | Funcional | Pruebas de sincronización | Manual + "integration_test" (Flutter) | Cache y sincronización | 50% | Baja |
| 14 | Mobile App – Compatibilidad | Funcional | No funcional | Pruebas por versión Android | "integration_test" (Flutter) | Android 10–13 | 70% | Baja |
| 15 | Rendimiento – Búsqueda API | No funcional | Rendimiento | Pruebas de carga focalizadas | JMeter, Locust | Validar ≤800 ms en búsqueda (p95) | Experimental | Alta |
| 16 | Escalabilidad – Backend | No funcional | Rendimiento | Load / stress testing | JMeter, Locust | Comportamiento bajo concurrencia | Experimental | Media |
| 17 | Seguridad – Encriptación | No funcional | Seguridad | Verificación TLS 1.2+ | OpenSSL, curl | Tráfico cifrado end-to-end | 100% | Alta |
| 18 | Seguridad – PCI-DSS | No funcional | Seguridad | Auditoría y checklist | Manual + herramientas | Cumplimiento de tokenización | Verificación | Alta |
| 19 | Seguridad – OWASP | No funcional | Seguridad | Pruebas de vulnerabilidades | OWASP ZAP | XSS, CSRF y SQLi en flujos críticos | 70% | Media |
| 20 | Exploración | Exploratoria | Mixto | Pruebas exploratorias manuales | Manual, ad-hoc | Casos edge y defectos no previstos | Manual | Media |
| 21 | Backend - Internacionalización | Integración | No funcional | Pruebas de moneda por país | Pytest | Validar consistencia para manejar múltiples monedas | 70% | Alta |
| 22 | Frontend Web - i18n | Integración | No funcional | Pruebas regionales UI | Cypress | Validar formato de moneda, fecha y localización | 70% | Media |
| 23 | Mobile App - i18n | Integración | No funcional | Pruebas de localización | Flutter (intl, integration_test) | Validar cambio dinámico de locale y formatos | 70% | Media |
| 24 | Orchestrator - Reserva Saga | Integración | Funcional + Confiabilidad | Pruebas de orquestración distribuida | Pytest + mocks | Validar coordinación correcta de pasos (Reserva → Pago → Confirmación) | 75% | Alta |
| 25 | Saga - Compensación | Integración | Confiabilidad | Pruebas de compensación | Pytest + fault injection | Validar rollback cuando falla Payment Service | 70% | Alta |
| 26 | Saga - Idempotencia | Integración | Confiabilidad | Reintentos controlados | Pytest + concurrencia | Validar que múltiples eventos no generen duplicación de reservas | 70% | Media |
| 27 | Orchestrator - Fallo Parcial | No funcional | Resiliencia | Simulación de caída de servicio | Interrupción manual del servicio | Validar consistencia eventual ante caída de servicio intermedio | Manual| Alta |

La matriz TNT del proyecto I prioriza los flujos de mayor riesgo funcional y no funcional. Las pruebas de rendimiento y seguridad se abordan de forma focalizada y experimental, con el objetivo de reducir incertidumbre técnica y validar supuestos de diseño.


## 3. DISTRIBUCIÓN DE ESFUERZO

### 3.1 Tabla de Distribución de Esfuerzo por Actividad
Actividad | Horas | Responsable | Semanas
-- | -- | -- | --
Planificación & Setup | 5 | QA1 | 1
Unitarias Backend | 14 | QA2 | 2-4
Integración API | 10 | QA2 | 4-6
Funcionales Web | 12 | QA3 | 3-6
Funcionales Mobile | 14 | QA4 + QA5 | 3-5
Experimentación Arquitectura | 30 | QA1 + QA4 + QA5 | 4-6
Seguridad | 5 | QA1 | 7
Exploratorias & Cierre | 5 | QA1 + QA3 | 7-8
TOTAL | 80 hrs |   | 

### 3.2 Gráfico de Distribución de Esfuerzo por Semana
Sem | QA1 | QA2 | QA3 | QA4 | QA5 | Total
-- | -- | -- | -- | -- | -- | --
1 | 5 | 0 | 0 | 0 | 0 | 5
2 | 0 | 6 | 0 | 0 | 0 | 6
3 | 1 | 5 | 4 | 4 | 4 | 18
4 | 1 | 5 | 4 | 4 | 4 | 18
5 | 1 | 0 | 4 | 4 | 4 | 13
6 | 2 | 0 | 2 | 4 | 4 | 12
7 | 4 | 0 | 1 | 0 | 0 | 5
8 | 2 | 0 | 1 | 0 | 0 | 3
Tot | 16 | 16 | 16 | 16 | 16 | 80



<div style="max-width:900px;margin:auto;font-family:Arial">

<div style="display:flex;justify-content:space-between;margin-bottom:10px">
<button onclick="prevSlide()">⬅</button>
<button onclick="nextSlide()">➡</button>
</div>

<div id="slides">

<div class="slide">
<h2>1. Contexto – TravelHub MVP</h2>
<ul>
<li>Plataforma de reservas en 6 países LATAM</li>
<li>Canales: Web, Portal Hoteles y App Android</li>
<li>Arquitectura basada en microservicios</li>
<li>Funciones core: búsqueda, reservas, pagos, usuarios</li>
</ul>
</div>

<div class="slide">
<h2>2. Objetivos de Pruebas</h2>
<ul>
<li>Desempeño: búsqueda ≤ 800ms</li>
<li>Escalabilidad: 600 usuarios concurrentes</li>
<li>Disponibilidad ante fallo de nodo</li>
<li>Seguridad: TLS + PCI-DSS</li>
<li>Confiabilidad de inventario</li>
</ul>
</div>

<div class="slide">
<h2>3. Estrategia TNT</h2>
<ul>
<li>Pruebas Unitarias (Pytest)</li>
<li>Pruebas de Integración (APIs)</li>
<li>Pruebas Funcionales Web (Cypress)</li>
<li>Pruebas Mobile (Flutter Test)</li>
<li>Rendimiento y Seguridad</li>
</ul>
</div>

<div class="slide">
<h2>4. Plan de Ejecución</h2>
<ul>
<li>Sem 1–2: Setup y diseño</li>
<li>Sem 3–5: Unitarias + integración + funcionales</li>
<li>Sem 6: Rendimiento</li>
<li>Sem 7: Seguridad</li>
<li>Sem 8: Cierre</li>
</ul>
</div>

</div>

</div>

<style>
.slide{
display:none;
padding:25px;
border:1px solid #ddd;
border-radius:10px;
background:#fafafa;
}
</style>

<script>
let slideIndex=0;
const slides=document.getElementsByClassName("slide");

function showSlide(n){
for(let i=0;i<slides.length;i++){
slides[i].style.display="none";
}
slides[n].style.display="block";
}

function nextSlide(){
slideIndex=(slideIndex+1)%slides.length;
showSlide(slideIndex);
}

function prevSlide(){
slideIndex=(slideIndex-1+slides.length)%slides.length;
showSlide(slideIndex);
}

showSlide(slideIndex);
</script>