# C4 Container — FTGO

**Ruta esperada:** `docs/diagrams/c4_container.mmd`  
**Artefacto:** Diagrama C4 nivel 2 — Container  
**Versión:** 1.0  
**Estado:** Aprobado  
**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Branch de entrega:** `release/exam-lab`  
**Dependencias aprobadas:** `docs/PRD.md`, `docs/FSD.md`, `docs/adr/0001-estilo-arquitectonico.md`, `docs/adr/0002-ipc-y-datos.md`, `docs/diagrams/c4_context.mmd`

---

## 1. Propósito

Este documento presenta el **diagrama C4 nivel 2 — Container** de FTGO. A diferencia del C4 Context, este nivel abre el sistema `FTGO Platform` y muestra sus principales aplicaciones, servicios, bases de datos, broker de eventos, integraciones externas y relación con el monolito legacy durante la migración incremental Strangler Fig.

El diagrama se construyó a partir de los documentos ya aprobados:

- El PRD define capacidades de negocio, stakeholders, NFRs y alcance.
- El FSD define los casos de uso que atraviesan dichas capacidades.
- El ADR 0001 define microservicios con migración incremental Strangler Fig.
- El ADR 0002 define comunicación híbrida REST + eventos, ownership de datos por servicio, consistencia fuerte dentro de Order y consistencia eventual entre servicios.

---

## 2. Principios aplicados

| Principio | Aplicación en el diagrama |
|---|---|
| Microservicios por capacidades de negocio | Servicios alineados a Consumer, Restaurant, Order, Kitchen, Delivery, Billing, Notifications y Reporting. |
| Migración incremental Strangler Fig | Se conserva `FTGO Legacy Monolith` y el `API Gateway` enruta capacidades no migradas. |
| Comunicación híbrida | REST/HTTPS para interacciones inmediatas; Kafka/Eventuate Tram para eventos, retries, sagas y reporting. |
| Ownership de datos | Cada servicio posee su propia base de datos o read model. |
| Consistencia controlada | `Order Service` mantiene consistencia fuerte del agregado Order; otros servicios se coordinan por eventos. |
| Resiliencia externa | Stripe, Google Maps, SendGrid y Twilio se integran desde servicios especializados. |
| Trazabilidad end-to-end | Todos los contenedores publican logs, métricas y traces hacia Observability Stack. |

---

## 3. Contenedores internos

| Contenedor | Tecnología | Responsabilidad | Fuente |
|---|---|---|---|
| Mobile/Web App | React / React Native | Interfaz del consumidor. | FSD UC-01, UC-05 |
| Restaurant Dashboard | Web App | Gestión de menú, disponibilidad y tickets. | FSD UC-02, UC-07 |
| Courier App | Mobile App | Disponibilidad, asignaciones y estados de entrega. | FSD UC-03, UC-06 |
| Backoffice Web | Web App | Soporte, finanzas, operaciones y reporting. | FSD UC-08 |
| API Gateway | Spring Cloud Gateway / Edge Service | Entrada única, routing, auth, rate limiting, correlation ID y Strangler Fig. | ADR 0001, ADR 0002 |
| Consumer Service | Java 17 / Spring Boot | Perfiles, direcciones y preferencias. | PRD CAP-01 |
| Restaurant Service | Java 17 / Spring Boot | Restaurantes, menús, horarios y disponibilidad. | PRD CAP-02 |
| Order Service | Java 17 / Spring Boot | Creación de pedidos, agregado Order y estado principal. | PRD CAP-03, FSD UC-01 |
| Kitchen Service | Java 17 / Spring Boot | Tickets de cocina, aceptación/rechazo y ETA. | PRD CAP-04, FSD UC-02 |
| Delivery Service | Java 17 / Spring Boot | Asignación de couriers, tracking, rutas y estados. | PRD CAP-05, FSD UC-03, UC-05, UC-06 |
| Billing Service | Java 17 / Spring Boot | Cobros, comisiones, payouts y referencias Stripe. | PRD CAP-06, FSD UC-04 |
| Notification Service | Java 17 / Spring Boot | Emails, SMS, push, confirmaciones, alertas y recibos. | PRD CAP-07 |
| Order History / Reporting Service | Java 17 / Spring Boot | Read models, historial y reporting eventual. | PRD NFR-07, FSD UC-08 |
| Event Broker | Apache Kafka / Eventuate Tram | Eventos, sagas, retries y consistencia eventual. | ADR 0002 |

---

## 4. Bases de datos y ownership

| Base de datos | Dueño | Datos principales | Justificación |
|---|---|---|---|
| Consumer DB | Consumer Service | Perfiles, direcciones y preferencias. | Ownership por servicio. |
| Restaurant DB | Restaurant Service | Restaurantes, menús, horarios y disponibilidad. | Evita dependencia con Order. |
| Order DB | Order Service | Pedidos, ítems y estado del agregado Order. | Consistencia fuerte dentro del agregado Order. |
| Kitchen DB | Kitchen Service | Tickets, aceptación, rechazo y ETA. | Separación de operación de cocina. |
| Delivery DB | Delivery Service | Asignaciones, courier status y tracking. | Tracking puede degradar independiente. |
| Billing DB | Billing Service | Cobros, comisiones, payouts y referencias Stripe. | No almacena datos sensibles de tarjeta. |
| Notification DB | Notification Service | Historial, plantillas y estados de envío. | Notificaciones desacopladas. |
| Order History DB | Order History / Reporting Service | Proyecciones y reportes. | Consistencia eventual aceptada. |

---

## 5. Eventos principales

| Evento | Productor | Consumidores | Relación con FSD |
|---|---|---|---|
| `OrderCreated` | Order Service | Billing, Kitchen, Notification, Order History | UC-01 |
| `PaymentAuthorized` | Billing Service | Order, Kitchen, Notification, Order History | UC-04 |
| `PaymentFailed` | Billing Service | Order, Notification, Back office/Reporting | UC-04 |
| `PaymentRetryScheduled` | Billing Service | Order, Back office/Reporting | UC-04 |
| `KitchenTicketAccepted` | Kitchen Service | Order, Delivery, Notification, Order History | UC-02 |
| `KitchenTicketRejected` | Kitchen Service | Order, Notification, Order History | UC-02 |
| `CourierAssigned` | Delivery Service | Order, Notification, Order History | UC-03 |
| `CourierRejected` | Delivery Service | Delivery, Order History | UC-06 |
| `OrderDelivered` | Delivery Service | Order, Billing, Notification, Order History | UC-03, UC-05 |

---

## 6. Mermaid C4Container

```mermaid
C4Container
title FTGO – C4 Container Diagram (Nivel 2)

Person(consumer, "Consumidor", "Usuario móvil/web que ordena comida y consulta tracking")
Person(restaurant, "Restaurante", "Operador que administra menú y tickets de cocina")
Person(courier, "Courier", "Repartidor que acepta entregas y actualiza estados")
Person(backoffice, "Empleado FTGO / Back office", "Soporte, finanzas y operaciones")

System_Ext(stripe, "Stripe", "Pasarela de pagos externa")
System_Ext(google_maps, "Google Maps", "Mapas, rutas, geocoding y ETA")
System_Ext(sendgrid, "SendGrid", "Emails transaccionales")
System_Ext(twilio, "Twilio", "SMS/push y alertas")
System_Ext(observability_stack, "Observability Stack", "Logs, métricas, traces y correlation IDs")
System_Ext(legacy_monolith, "FTGO Legacy Monolith", "Aplicación Java/WAR con capacidades aún no migradas")

System_Boundary(ftgo, "FTGO Platform") {
    Container(mobile_web_app, "Mobile/Web App", "React / React Native", "Interfaz del consumidor para restaurantes, pedidos, pagos y tracking")
    Container(restaurant_dashboard, "Restaurant Dashboard", "Web App", "Interfaz del restaurante para menú, disponibilidad y tickets")
    Container(courier_app, "Courier App", "Mobile App", "Interfaz del courier para disponibilidad, asignaciones y estados")
    Container(backoffice_web, "Backoffice Web", "Web App", "Interfaz interna de soporte, finanzas, operaciones y reportes")

    Container(api_gateway, "API Gateway", "Spring Cloud Gateway / Edge Service", "Entrada única, routing, auth, rate limiting, correlation ID y transición Strangler Fig")

    Container(consumer_service, "Consumer Service", "Java 17 / Spring Boot", "Consumer Management: perfiles, direcciones y preferencias")
    Container(restaurant_service, "Restaurant Service", "Java 17 / Spring Boot", "Restaurant Management: restaurantes, menús, horarios y disponibilidad")
    Container(order_service, "Order Service", "Java 17 / Spring Boot", "Order Taking: creación de pedidos, agregado Order y estado principal")
    Container(kitchen_service, "Kitchen Service", "Java 17 / Spring Boot", "Order Fulfillment: tickets de cocina, aceptación, rechazo y ETA de preparación")
    Container(delivery_service, "Delivery Service", "Java 17 / Spring Boot", "Delivery: asignación de couriers, tracking, rutas y estados de entrega")
    Container(billing_service, "Billing Service", "Java 17 / Spring Boot", "Billing & Accounting: cobros, comisiones, payouts y referencias Stripe")
    Container(notification_service, "Notification Service", "Java 17 / Spring Boot", "Notifications: emails, SMS, push, confirmaciones, alertas y recibos")
    Container(order_history_service, "Order History / Reporting Service", "Java 17 / Spring Boot", "Proyecciones de consulta, historial de pedidos y reporting eventual")

    ContainerQueue(event_broker, "Event Broker", "Apache Kafka / Eventuate Tram", "Bus de eventos para integración asíncrona, sagas, retries y consistencia eventual")

    ContainerDb(consumer_db, "Consumer DB", "PostgreSQL", "Perfiles, direcciones y preferencias")
    ContainerDb(restaurant_db, "Restaurant DB", "PostgreSQL", "Restaurantes, menús, horarios y disponibilidad")
    ContainerDb(order_db, "Order DB", "PostgreSQL", "Pedidos, ítems y estado del agregado Order")
    ContainerDb(kitchen_db, "Kitchen DB", "PostgreSQL", "Tickets, aceptación/rechazo y ETA de preparación")
    ContainerDb(delivery_db, "Delivery DB", "PostgreSQL", "Asignaciones, estados de courier y tracking")
    ContainerDb(billing_db, "Billing DB", "PostgreSQL", "Cobros, comisiones, payouts y referencias de pago")
    ContainerDb(notification_db, "Notification DB", "PostgreSQL", "Historial de mensajes, plantillas y estados de envío")
    ContainerDb(order_history_db, "Order History DB", "PostgreSQL / Read Model", "Proyecciones de reporting y consultas históricas")
}

Rel(consumer, mobile_web_app, "Usa para buscar restaurantes, ordenar, pagar y consultar tracking", "HTTPS")
Rel(restaurant, restaurant_dashboard, "Usa para administrar menú, disponibilidad y tickets", "HTTPS")
Rel(courier, courier_app, "Usa para marcar disponibilidad y aceptar/rechazar entregas", "HTTPS")
Rel(backoffice, backoffice_web, "Usa para consultar operaciones, finanzas, soporte y reportes", "HTTPS")

Rel(mobile_web_app, api_gateway, "Invoca APIs de consumidor, restaurantes, pedidos, pagos y tracking", "JSON/HTTPS REST")
Rel(restaurant_dashboard, api_gateway, "Invoca APIs de menú, disponibilidad y tickets", "JSON/HTTPS REST")
Rel(courier_app, api_gateway, "Invoca APIs de disponibilidad, asignaciones y entrega", "JSON/HTTPS REST")
Rel(backoffice_web, api_gateway, "Invoca APIs de consultas, reportes e incidentes", "JSON/HTTPS REST")

Rel(api_gateway, consumer_service, "Gestiona perfiles, direcciones y preferencias", "JSON/HTTPS REST")
Rel(api_gateway, restaurant_service, "Consulta restaurantes, menús y disponibilidad", "JSON/HTTPS REST")
Rel(api_gateway, order_service, "Crea pedidos y consulta estado principal", "JSON/HTTPS REST")
Rel(api_gateway, kitchen_service, "Consulta/actualiza tickets de cocina", "JSON/HTTPS REST")
Rel(api_gateway, delivery_service, "Consulta tracking y gestiona asignaciones", "JSON/HTTPS REST")
Rel(api_gateway, billing_service, "Procesa checkout y consulta pagos", "JSON/HTTPS REST")
Rel(api_gateway, order_history_service, "Consulta historial y reporting", "JSON/HTTPS REST")
Rel(api_gateway, legacy_monolith, "Enruta capacidades no migradas durante Strangler Fig", "JSON/HTTPS REST + adaptadores")

Rel(consumer_service, consumer_db, "Lee/escribe datos de consumidores", "JDBC/PostgreSQL")
Rel(restaurant_service, restaurant_db, "Lee/escribe restaurantes, menús y disponibilidad", "JDBC/PostgreSQL")
Rel(order_service, order_db, "Lee/escribe agregado Order con consistencia fuerte", "JDBC/PostgreSQL")
Rel(kitchen_service, kitchen_db, "Lee/escribe tickets y estados de cocina", "JDBC/PostgreSQL")
Rel(delivery_service, delivery_db, "Lee/escribe asignaciones y tracking", "JDBC/PostgreSQL")
Rel(billing_service, billing_db, "Lee/escribe cobros, comisiones y referencias Stripe", "JDBC/PostgreSQL")
Rel(notification_service, notification_db, "Lee/escribe historial de notificaciones", "JDBC/PostgreSQL")
Rel(order_history_service, order_history_db, "Lee/escribe proyecciones de consulta", "JDBC/PostgreSQL")

Rel(order_service, event_broker, "Publica OrderCreated, OrderCancelled, OrderStatusChanged", "Kafka/Eventuate Tram")
Rel(billing_service, event_broker, "Publica PaymentAuthorized, PaymentFailed, PaymentRetryScheduled", "Kafka/Eventuate Tram")
Rel(kitchen_service, event_broker, "Publica KitchenTicketAccepted, KitchenTicketRejected", "Kafka/Eventuate Tram")
Rel(delivery_service, event_broker, "Publica CourierAssigned, CourierRejected, OrderDelivered", "Kafka/Eventuate Tram")
Rel(notification_service, event_broker, "Consume eventos para enviar confirmaciones, recibos y alertas", "Kafka/Eventuate Tram")
Rel(order_history_service, event_broker, "Consume eventos para construir read models y reporting eventual", "Kafka/Eventuate Tram")
Rel(legacy_monolith, event_broker, "Publica/consume eventos de capacidades en transición", "Kafka/Eventuate Tram + adaptadores")

Rel(event_broker, billing_service, "Entrega OrderCreated para iniciar autorización de pago/retry", "Kafka/Eventuate Tram")
Rel(event_broker, kitchen_service, "Entrega OrderCreated/PaymentAuthorized para crear ticket de cocina", "Kafka/Eventuate Tram")
Rel(event_broker, delivery_service, "Entrega KitchenTicketAccepted para asignar courier", "Kafka/Eventuate Tram")
Rel(event_broker, notification_service, "Entrega eventos de pedido, pago, cocina y delivery", "Kafka/Eventuate Tram")
Rel(event_broker, order_history_service, "Entrega eventos de dominio para proyecciones", "Kafka/Eventuate Tram")
Rel(event_broker, order_service, "Entrega resultados de pago, cocina y delivery para actualizar estado", "Kafka/Eventuate Tram")

Rel(billing_service, stripe, "Autoriza cobros y registra referencias sin almacenar tarjeta", "HTTPS/API Stripe")
Rel(delivery_service, google_maps, "Obtiene geocoding, rutas, ETA y soporte de tracking", "HTTPS/API Google Maps")
Rel(notification_service, sendgrid, "Envía emails transaccionales", "HTTPS/API SendGrid")
Rel(notification_service, twilio, "Envía SMS/push y alertas", "HTTPS/API Twilio")

Rel(api_gateway, observability_stack, "Publica access logs, métricas y correlation IDs", "OpenTelemetry/HTTPS")
Rel(consumer_service, observability_stack, "Publica logs, métricas y traces", "OpenTelemetry/HTTPS")
Rel(restaurant_service, observability_stack, "Publica logs, métricas y traces", "OpenTelemetry/HTTPS")
Rel(order_service, observability_stack, "Publica logs, métricas y traces del agregado Order", "OpenTelemetry/HTTPS")
Rel(kitchen_service, observability_stack, "Publica logs, métricas y traces", "OpenTelemetry/HTTPS")
Rel(delivery_service, observability_stack, "Publica logs, métricas y traces de tracking/asignación", "OpenTelemetry/HTTPS")
Rel(billing_service, observability_stack, "Publica logs, métricas y traces de pagos/retries", "OpenTelemetry/HTTPS")
Rel(notification_service, observability_stack, "Publica logs, métricas y traces de envíos", "OpenTelemetry/HTTPS")
Rel(order_history_service, observability_stack, "Publica logs, métricas y traces de reporting", "OpenTelemetry/HTTPS")
```

---

## 7. Validación contra la consigna

| Criterio | Resultado |
|---|---|
| Mermaid C4Container válido | Cumple: usa `C4Container`, `Person`, `System_Ext`, `System_Boundary`, `Container`, `ContainerDb`, `ContainerQueue`, `Rel`. |
| Incluye mínimo 5 contenedores | Cumple: incluye más de 10 contenedores funcionales. |
| Incluye tecnología en contenedores | Cumple: React, React Native, Java/Spring Boot, PostgreSQL, Kafka/Eventuate Tram. |
| Relaciones con tecnología/protocolo | Cumple: HTTPS/JSON REST, Kafka/Eventuate Tram, JDBC/PostgreSQL, OpenTelemetry/HTTPS. |
| Coherente con ADR 0001 | Cumple: microservicios + legacy monolith + API Gateway para Strangler Fig. |
| Coherente con ADR 0002 | Cumple: REST + eventos, datos por servicio, consistencia eventual, retries, trazabilidad. |
| Coherente con FSD | Cumple: cubre UCs de pedido, ticket, courier, pago, tracking, reasignación, menú y back office. |
| Coherente con PRD | Cumple: cubre las 7 capacidades de negocio y NFRs críticos. |

---

## 8. Self-check técnico

- `Order Service` es dueño del agregado `Order`.
- No se usa base de datos compartida como arquitectura objetivo.
- `Billing Service` integra con Stripe y no almacena tarjetas.
- `Delivery Service` integra con Google Maps de forma degradable.
- `Notification Service` integra con SendGrid/Twilio.
- `Order History / Reporting Service` usa read models con consistencia eventual.
- `Event Broker` soporta eventos de dominio, retries y coordinación distribuida.
- `API Gateway` ayuda a Strangler Fig y propaga correlation ID.
- Todos los servicios envían trazas a Observability Stack.

---

## 9. Relación directa con entregables siguientes

Este C4 Container será usado por:

- `prompts_mejorados/prd_mejorado.md`: para validar estructura de artefactos derivados.
- `prompts_mejorados/fsd_mejorado.md`: para verificar que los UCs lleguen a contenedores concretos.
- `README.md`: para documentar estructura del repositorio, comandos y self-check global.
