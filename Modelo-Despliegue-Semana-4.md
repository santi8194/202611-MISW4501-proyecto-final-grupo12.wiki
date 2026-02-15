
<img width="3389" height="400" alt="diagram-despliegue" src="https://github.com/user-attachments/assets/14697845-ef83-4897-b0f0-14cd69b3a121" />


## Diagrama de Despliegue - TravelHub

Esta vista del **Diagrama de Despliegue** describe la infraestructura física y lógica sobre la cual se ejecuta TravelHub, mostrando cómo los componentes del sistema se distribuyen en **nodos de ejecución**, **zonas de red**, y **servicios externos**, garantizando los **Atributos de Calidad (ASR)**.

***

## 1. Panorama general del diagrama

El sistema se despliega en cuatro zonas principales:

1. **Canales (Frontend)**
   - **Web App** y **Mobile App**: aplicaciones cliente que acceden al sistema mediante HTTPS/1.2.
   - **Portal Partners**: interfaz para agencias y hoteles que gestionan su integración.

2. **Public Edge (Entrada pública)**
   - **WAF + Rate Limiting**: primera capa de seguridad para filtrar tráfico malicioso y controlar tasas de petición.
   - **API Gateway**: punto de entrada unificado que enruta peticiones hacia los BFFs y servicios core.
   - **DNS y CDN**: resolución de nombres y distribución de contenido estático.

3. **Identity (Gestión de identidad)**
   - **Identity Access Service**: servicio de autenticación y autorización.
   - **Identity Provider (IDP)**: SSO externo (OAuth/SAML) para delegar autenticación.

4. **Core Services (Compute)**
   - **BFF Partners y BFF Web**: backends específicos por canal.
   - **Microservicios core**: Search, Booking, Payments, Notification, PartnerManagement, PMSIntegration.
   - **SyncService**: servicio serverless para sincronización con sistemas externos.

5. **Data (Persistencia)**
   - **Availability Cache**: caché para consultas de disponibilidad de alta frecuencia.
   - **Search DB (Index)**: índice desnormalizado optimizado para búsquedas rápidas.

6. **Events (Mensajería asíncrona)**
   - **Pub de Eventos**: sistema de publicación de eventos.
   - **Cola de Mensajes**: colas para procesamiento asíncrono de notificaciones, auditoría y sincronización.

7. **Analytics (Análisis)**
   - **Data Lake**: almacenamiento de datos históricos y raw data.
   - **Motor SQL**: motor de análisis para consultas ad-hoc y reportería.

8. **External (Servicios externos)**
   - **Partner on Page**: páginas de partners integradas.
   - **Email/SMS/Webhook**: proveedores de notificaciones.
   - **PMS / Channel Manager**: sistemas de gestión de propiedades hoteleras.

***

## 2. Decisiones de despliegue

### 2.1 Separación por zonas de seguridad

El diagrama organiza los componentes en zonas con diferentes niveles de exposición:

- **Edge público**: WAF/API Gateway como frontera de seguridad.
- **Zona de identidad**: aislada para gestionar autenticación sin exponer servicios core.
- **Zona de cómputo**: microservicios internos sin acceso directo desde internet.
- **Zona de datos**: bases de datos y cachés protegidas, accesibles solo desde servicios autorizados.

### 2.2 Escalabilidad horizontal en microservicios

Los servicios core se despliegan como **contenedores independientes** que permiten:

- Escalar individualmente según demanda (ej: Search puede tener más instancias que Booking).
- Desplegar nuevas versiones sin afectar otros servicios.
- Distribuir carga mediante balanceadores internos.

### 2.3 Protocolos de comunicación diferenciados

- **HTTPS/1.2+**: comunicación externa entre clientes y edge.
- **HTTP/2 o gRPC interno**: comunicación interna entre microservicios para mejor rendimiento.
- **Conexiones privadas**: servicios core no exponen puertos públicos directamente.

### 2.4 Separación de responsabilidades en persistencia

- **Availability Cache**: lecturas ultrarrápidas para disponibilidad en tiempo real.
- **Search DB (Index)**: modelo de lectura desnormalizado para búsquedas complejas sin impactar la DB transaccional.

### 2.5 Integración con externos mediante conectores dedicados

- **PMSIntegration** y **SyncService** encapsulan la complejidad de integrarse con PMS/Channel Managers externos.
- **Notification Service** se comunica con proveedores de email/SMS mediante webhooks.
- **Payment Service** integra pasarelas de pago mediante adaptadores seguros.

***

## 3. Alta disponibilidad y resiliencia

- **Multi-región/Multi-AZ**: servicios críticos desplegados en múltiples zonas de disponibilidad.
- **Load Balancers**: balanceo de carga en API Gateway y servicios internos.
- **Health checks**: monitoreo activo de servicios con reemplazo automático de instancias fallidas.

***

## 4. Seguridad en despliegue

- **Perímetro**: WAF + API Gateway como primera línea de defensa.
- **Cifrado en tránsito**: TLS 1.2+ obligatorio en todas las comunicaciones externas.
- **Cifrado en reposo**: datos sensibles cifrados en bases de datos y almacenamiento.
- **Secretos gestionados**: credenciales en vaults (AWS Secrets Manager).
- **Aislamiento de red**: VPC privadas, subnets segregadas, security groups restrictivos.
- **Auditoría**: logs centralizados en Data Lake para análisis forense y cumplimiento.
