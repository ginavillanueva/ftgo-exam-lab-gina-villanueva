# C4 Context — FTGO

**Ruta esperada:** `docs/diagrams/c4_context.mmd`  
**Artefacto:** Diagrama C4 nivel 1 — Context  
**Versión:** 2.0 — Mejorado  
**Estado:** Aprobado  
**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Branch de entrega:** `release/exam-lab`  
**Dependencias aprobadas:** `docs/PRD.md`, `docs/FSD.md`, `docs/adr/0001-estilo-arquitectonico.md`, `docs/adr/0002-ipc-y-datos.md`

---

## 1. Propósito

Este documento presenta el **diagrama C4 nivel 1 — Context** para FTGO. El objetivo del diagrama es mostrar el sistema FTGO dentro de su ecosistema de negocio y tecnología, identificando actores humanos, sistemas externos, sistema legacy y relaciones principales.

El diagrama no muestra microservicios, bases de datos ni broker interno porque esos elementos corresponden al **C4 nivel 2 — Container**. En este nivel se representa a FTGO como un sistema/plataforma dentro de su contexto, alineado con la consigna del examen y con las decisiones arquitectónicas ya aprobadas.

---

## 2. Decisiones arquitectónicas reflejadas

Este C4 Context refleja las decisiones ya aprobadas:

| Decisión | Cómo se refleja en el diagrama |
|---|---|
| PRD aprobado | Incluye stakeholders oficiales, sistemas externos y restricciones principales. |
| FSD aprobado | Refleja actores de los casos de uso: Consumidor, Restaurante, Courier y Back office. |
| ADR 0001 | Incluye FTGO Platform en transición y FTGO Legacy Monolith por migración Strangler Fig. |
| ADR 0002 | Refleja integración con Stripe, Google Maps, SendGrid, Twilio y observabilidad distribuida. |

---

## 3. Alcance del nivel 1

### 3.1 Incluye

- Personas externas o internas que interactúan con FTGO.
- FTGO Platform como sistema principal bajo diseño.
- FTGO Legacy Monolith como sistema coexistente durante migración incremental.
- Sistemas externos requeridos por el brief.
- Propósito y protocolo general de cada relación.

### 3.2 No incluye

- Microservicios internos.
- Bases de datos por servicio.
- Event Broker.
- API Gateway.
- Relaciones internas REST/eventos entre servicios.
- Detalles de despliegue.

Esos elementos se documentarán en `docs/diagrams/c4_container.mmd`.

---

## 4. Trazabilidad detallada

| Elemento del diagrama | Tipo C4 | Fuente | Justificación |
|---|---|---|---|
| Consumidor | Person | PRD §2, FSD UC-01, UC-05, Brief §A.2 | Actor principal que ordena comida, paga y consulta tracking. |
| Restaurante | Person | PRD §2, FSD UC-02, UC-07, Brief §A.2 | Actor que gestiona tickets, menú y disponibilidad. |
| Courier | Person | PRD §2, FSD UC-03, UC-06, Brief §A.2 | Actor que acepta/rechaza entregas y actualiza estado. |
| Empleado FTGO / Back office | Person | PRD §2, FSD UC-08, Brief §A.2 | Actor interno para soporte, finanzas, reportes e incidentes. |
| Equipo de arquitectura FTGO | Person | PRD §2, ADR 0001, Brief §A.2 | Responsable de la migración y trazabilidad arquitectónica. |
| FTGO Platform | System | PRD §1, ADR 0001 | Sistema objetivo del marketplace en migración hacia microservicios. |
| FTGO Legacy Monolith | System | PRD NFR-09, ADR 0001, ADR 0002 | Sistema Java/WAR que coexiste durante Strangler Fig. |
| Stripe | System_Ext | PRD CAP-06, NFR-05, NFR-11, ADR 0002 | Pasarela de pago externa y delegación PCI-DSS. |
| Google Maps | System_Ext | PRD CAP-05, FSD UC-03, UC-05, ADR 0002 | Rutas, geocoding y soporte para delivery/tracking. |
| SendGrid | System_Ext | PRD CAP-07, ADR 0002 | Envío de emails transaccionales. |
| Twilio | System_Ext | PRD CAP-07, ADR 0002 | SMS/push para notificaciones y alertas. |
| Observability Stack | System_Ext | PRD NFR-08, ADR 0001, ADR 0002 | Distributed tracing, logs, métricas y correlation IDs. |

---

## 5. Relaciones principales

| Origen | Destino | Propósito | Protocolo |
|---|---|---|---|
| Consumidor | FTGO Platform | Consulta restaurantes, realiza pedidos, paga y revisa tracking. | HTTPS/JSON, Mobile/Web |
| Restaurante | FTGO Platform | Administra menú, disponibilidad y tickets de cocina. | HTTPS/JSON, Web Dashboard |
| Courier | FTGO Platform | Marca disponibilidad, acepta/rechaza asignaciones y actualiza entrega. | HTTPS/JSON, Mobile App |
| Back office | FTGO Platform | Consulta pedidos, pagos, entregas, reportes e incidentes. | HTTPS/JSON, Backoffice Web |
| Equipo de arquitectura | FTGO Platform | Define lineamientos y gobierna migración incremental. | Documentación, ADRs, C4, CI/CD governance |
| FTGO Platform | Stripe | Autoriza cobros y delega datos sensibles de tarjeta. | HTTPS/API Stripe |
| FTGO Platform | Google Maps | Obtiene rutas, geocoding y datos para ETA/tracking. | HTTPS/API Google Maps |
| FTGO Platform | SendGrid | Envía emails transaccionales. | HTTPS/API SendGrid |
| FTGO Platform | Twilio | Envía SMS/push y alertas. | HTTPS/API Twilio |
| FTGO Platform | Observability Stack | Publica logs, métricas, traces y correlation IDs. | OpenTelemetry/HTTPS |
| FTGO Platform | Legacy Monolith | Consulta o deriva capacidades no migradas. | HTTPS/API + adaptadores/eventos |
| Legacy Monolith | FTGO Platform | Sincroniza cambios durante convivencia legacy-nuevo sistema. | HTTPS/API + adaptadores/eventos |

---

## 6. Mermaid C4Context

```mermaid
C4Context
title FTGO – C4 Context Diagram (Nivel 1)

Person(consumer, "Consumidor", "Usuario móvil/web que busca restaurantes, realiza pedidos, paga y consulta tracking")
Person(restaurant, "Restaurante", "Negocio asociado que administra menú, disponibilidad y tickets de cocina")
Person(courier, "Courier", "Repartidor independiente que recibe asignaciones, acepta/rechaza entregas y actualiza estados")
Person(backoffice, "Empleado FTGO / Back office", "Equipo interno de soporte, finanzas y operaciones que monitorea pedidos, pagos e incidentes")
Person(architecture_team, "Equipo de arquitectura FTGO", "Responsable de documentar y gobernar la migración incremental hacia microservicios")

System_Boundary(ftgo_boundary, "Ecosistema FTGO en transición") {
    System(ftgo_platform, "FTGO Platform", "Marketplace de delivery de comida. Sistema objetivo en migración incremental hacia microservicios")
    System(legacy_monolith, "FTGO Legacy Monolith", "Aplicación monolítica Java/WAR que conserva capacidades no migradas durante Strangler Fig")
}

System_Ext(stripe, "Stripe", "Pasarela de pagos externa. FTGO delega procesamiento sensible de tarjeta y cumplimiento PCI-DSS")
System_Ext(google_maps, "Google Maps", "Servicio externo de mapas, geocoding, rutas y soporte para tracking de entregas")
System_Ext(sendgrid, "SendGrid", "Servicio externo de email transaccional para confirmaciones, recibos y alertas")
System_Ext(twilio, "Twilio", "Servicio externo de SMS/push para alertas operativas y notificaciones al usuario")
System_Ext(observability_stack, "Observability Stack", "Herramientas de logs, métricas y distributed tracing para trazabilidad end-to-end")

Rel(consumer, ftgo_platform, "Consulta restaurantes/menús, crea pedidos, paga y revisa estado/tracking", "HTTPS/JSON, Mobile/Web")
Rel(restaurant, ftgo_platform, "Administra disponibilidad, menú y acepta/rechaza tickets de cocina", "HTTPS/JSON, Web Dashboard")
Rel(courier, ftgo_platform, "Marca disponibilidad, recibe asignaciones y actualiza estados de entrega", "HTTPS/JSON, Mobile App")
Rel(backoffice, ftgo_platform, "Consulta pedidos, pagos, entregas, reportes e incidentes operativos", "HTTPS/JSON, Backoffice Web")
Rel(architecture_team, ftgo_platform, "Define lineamientos, observa métricas y gobierna migración por capacidades", "Documentación, ADRs, C4, CI/CD governance")

Rel(ftgo_platform, stripe, "Autoriza cobros, registra referencias de pago y evita almacenar datos sensibles", "HTTPS/API Stripe")
Rel(ftgo_platform, google_maps, "Obtiene rutas, geocoding y apoyo para ETA/tracking de delivery", "HTTPS/API Google Maps")
Rel(ftgo_platform, sendgrid, "Envía emails transaccionales: confirmación, recibos y alertas", "HTTPS/API SendGrid")
Rel(ftgo_platform, twilio, "Envía SMS/push de estado de pedido, asignaciones y alertas", "HTTPS/API Twilio")
Rel(ftgo_platform, observability_stack, "Publica logs, métricas, traces y correlation IDs", "OpenTelemetry/HTTPS")

Rel(ftgo_platform, legacy_monolith, "Deriva o consulta capacidades aún no migradas durante transición", "HTTPS/API + adaptadores/eventos")
Rel(legacy_monolith, ftgo_platform, "Sincroniza cambios necesarios para convivencia legacy-nuevo sistema", "HTTPS/API + adaptadores/eventos")

UpdateRelStyle(consumer, ftgo_platform, $offsetY="-15")
UpdateRelStyle(restaurant, ftgo_platform, $offsetY="-10")
UpdateRelStyle(courier, ftgo_platform, $offsetY="10")
UpdateRelStyle(backoffice, ftgo_platform, $offsetY="15")
UpdateRelStyle(architecture_team, ftgo_platform, $offsetY="20")
UpdateRelStyle(ftgo_platform, legacy_monolith, $offsetY="-15")
UpdateRelStyle(legacy_monolith, ftgo_platform, $offsetY="15")
```

---

## 7. Validación del diagrama

| Criterio de la consigna | Resultado |
|---|---|
| Mermaid C4Context válido | Cumple: usa `C4Context`, `Person`, `System`, `System_Ext`, `System_Boundary`, `Rel`. |
| Incluye al menos 1 persona | Cumple: incluye 5 personas. |
| Incluye al menos 2 sistemas externos | Cumple: Stripe, Google Maps, SendGrid, Twilio, Observability Stack. |
| Incluye FTGO como sistema principal | Cumple: `FTGO Platform`. |
| No mezcla nivel 1 con nivel 2 | Cumple: no incluye microservicios, DBs, API Gateway ni broker interno. |
| Relaciones con propósito y protocolo | Cumple: cada `Rel` declara intención y protocolo/canal. |
| Coherencia con ADR 0001 | Cumple: incluye Legacy Monolith y transición Strangler Fig. |
| Coherencia con ADR 0002 | Cumple: muestra externos usados por comunicación híbrida y trazabilidad. |

---

## 8. Notas para el siguiente diagrama

El siguiente archivo, `docs/diagrams/c4_container.mmd`, debe expandir `FTGO Platform` en contenedores internos. Debe incluir como mínimo:

- Mobile/Web App.
- Restaurant Dashboard.
- Backoffice Web.
- API Gateway.
- Consumer Service.
- Restaurant Service.
- Order Service.
- Kitchen Service.
- Delivery Service.
- Billing Service.
- Notification Service.
- Order History / Reporting Service.
- Event Broker.
- Bases de datos por servicio.
- Conexiones a Stripe, Google Maps, SendGrid, Twilio y Legacy Monolith.
- Protocolos explícitos por relación: `HTTPS/JSON`, `Kafka/Event`, `JDBC/PostgreSQL`, `OpenTelemetry`.

---

## 9. Self-check final

- El diagrama está alineado al PRD aprobado.
- El diagrama está alineado al FSD aprobado.
- El diagrama incorpora las decisiones de ADR 0001 y ADR 0002.
- El diagrama cumple la consigna del entregable 5.
- El diagrama prepara de forma coherente el C4 Container.
