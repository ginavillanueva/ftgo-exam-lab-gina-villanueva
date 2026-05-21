# PRD ligero de FTGO

**Repositorio:** Examen Laboratorio Práctico Individual — Caso FTGO  
**Ruta esperada:** `docs/PRD.md`  
**Artefacto:** PRD ligero de FTGO  
**Versión:** 1.0 — Aprobado  
**Estado:** Aprobado para derivar FSD, ADRs y diagramas C4  
**Fecha:** 20 de mayo de 2026  
**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Branch de entrega:** `release/exam-lab`  
**Trazabilidad base:** Brief FTGO Anexo A, user stories semilla US-01/US-02/US-03, *Microservices Patterns* de Chris Richardson, repositorio oficial FTGO y Microservices Pattern Language.

---

## 1. Contexto y objetivos

FTGO, Food To Go, es una plataforma de marketplace de delivery de comida que conecta consumidores, restaurantes, couriers, empleados internos y sistemas externos como pasarela de pago, mapas y notificaciones. El producto ya opera desde hace varios años como una aplicación monolítica Java empaquetada como WAR. Según el brief del examen, este monolito presenta síntomas clásicos del “infierno monolítico”: builds lentos, escalado conflictivo entre módulos, bajo aislamiento de fallos, lock-in tecnológico y bloqueo progresivo del equipo por el tamaño del código. **Origen:** [Brief §A.1].

El objetivo de este PRD ligero es definir los lineamientos funcionales y no funcionales de la arquitectura objetivo de FTGO para iniciar una migración incremental hacia microservicios. Este documento no propone construir FTGO desde cero, sino documentar una arquitectura inicial suficientemente clara para alimentar el FSD, los ADRs y los diagramas C4. La migración debe considerar que el monolito legacy seguirá operando durante un periodo de transición de 18 a 24 meses bajo el enfoque Strangler Fig. **Origen:** [Brief §A.1], [Brief §A.4 Migración incremental].

### Objetivos del producto

| ID | Objetivo | Justificación | Origen |
|---|---|---|---|
| OBJ-01 | Permitir que consumidores realicen pedidos de comida de forma rápida, confiable y trazable. | Es la función central del marketplace y está directamente asociada a la experiencia del consumidor. | [US-01], [Brief §A.5] |
| OBJ-02 | Permitir que restaurantes gestionen tickets de cocina y controlen su carga operativa. | Evita saturación de cocina y mejora la coordinación entre pedido y preparación. | [US-02], [Brief §A.5] |
| OBJ-03 | Permitir que couriers reciban, acepten y ejecuten entregas cercanas con apoyo de rutas. | Mejora la eficiencia de entrega y la experiencia del consumidor. | [US-03], [Brief §A.5] |
| OBJ-04 | Documentar una arquitectura objetivo escalable, resiliente y migrable desde el monolito. | Responde al problema del monolito actual y a la necesidad de crecimiento sostenido. | [Brief §A.1], [Brief §A.4] |
| OBJ-05 | Asegurar trazabilidad end-to-end de acciones críticas del consumidor. | Es necesaria para observabilidad, soporte, auditoría e investigación de incidentes. | [Brief §A.4 Trazabilidad] |

---

## 2. Stakeholders

| Stakeholder | Descripción | Necesidad principal | Capacidades relacionadas | Origen |
|---|---|---|---|---|
| Consumidor | Usuario final móvil o web que ordena comida. | UX rápida, transparencia del estado del pedido y tracking en tiempo real. | Consumer Management, Order Taking, Delivery, Notifications. | [Brief §A.2] |
| Restaurante | Negocio asociado que prepara la comida. | Gestión de tickets, control de carga de cocina y dashboard de pedidos. | Restaurant Management, Order Fulfillment / Kitchen, Notifications. | [Brief §A.2] |
| Courier | Repartidor independiente que entrega pedidos. | Asignaciones cercanas, rutas optimizadas y pago confiable. | Delivery, Billing & Accounting, Notifications. | [Brief §A.2] |
| Empleado FTGO / Back office | Personal interno de soporte, finanzas y operaciones. | Visibilidad operativa, reportes y resolución de incidentes. | Billing & Accounting, Delivery, Order Taking, Notifications. | [Brief §A.2] |
| Equipo de arquitectura | Responsable del rediseño hacia microservicios. | Calidad arquitectónica, mantenibilidad, trazabilidad y migración incremental. | Todas las capacidades. | [Brief §A.2] |
| Sistemas externos | Stripe, Google Maps, SendGrid y Twilio. | Integración estable y SLAs predecibles. | Billing & Accounting, Delivery, Notifications. | [Brief §A.2] |

---

## 3. Capacidades de negocio

Las siguientes capacidades están basadas en las 7 capacidades estables identificadas para FTGO. No se asume que cada capacidad sea automáticamente un microservicio uno-a-uno; la decisión final de descomposición se documentará en los ADRs y en el diagrama C4 de contenedores. **Origen:** [Brief §A.3].

### CAP-01: Consumer Management

Gestiona el registro, perfiles, direcciones y preferencias de los consumidores. Esta capacidad permite identificar al consumidor, mantener sus datos de contacto y habilitar una experiencia de compra recurrente. Debe respetar requisitos de privacidad y cumplimiento relacionados con datos personales. **Origen:** [Brief §A.3], [Brief §A.4 Cumplimiento].

### CAP-02: Restaurant Management

Gestiona restaurantes registrados, menús, horarios y disponibilidad. Es clave para que el consumidor pueda consultar restaurantes activos y para que el sistema valide disponibilidad antes de confirmar pedidos. También habilita la gestión de menús y la operación diaria del restaurante. **Origen:** [Brief §A.3], [US-01].

### CAP-03: Order Taking

Gestiona la toma del pedido: selección de restaurante, validación de menú, cálculo de total, dirección, método de pago y confirmación. Es la capacidad central para el flujo de compra y requiere alta disponibilidad, baja latencia y consistencia fuerte dentro del agregado de pedido. **Origen:** [Brief §A.3], [Brief §A.4], [US-01].

### CAP-04: Order Fulfillment / Kitchen

Gestiona la entrega de tickets al restaurante y el estado de preparación. Permite que el restaurante acepte, rechace o estime tiempos de preparación. Es fundamental para evitar saturación de cocina y mantener informado al consumidor. **Origen:** [Brief §A.3], [US-02].

### CAP-05: Delivery

Gestiona asignación de couriers, rutas y tracking en tiempo real. Debe permitir asignaciones cercanas, aceptación o rechazo dentro de un timeout y visualización de rutas optimizadas al restaurante y al consumidor. Puede aceptar una disponibilidad menor que el flujo de toma de pedidos, pero debe mantener una experiencia confiable. **Origen:** [Brief §A.3], [Brief §A.4 Disponibilidad], [US-03].

### CAP-06: Billing & Accounting

Gestiona cobros, comisiones y payouts a restaurantes y couriers. Debe integrarse con Stripe para delegar manejo de datos de pago bajo PCI-DSS. Además, debe tolerar caídas temporales de la pasarela usando colas de retry o mecanismos equivalentes. **Origen:** [Brief §A.3], [Brief §A.4 Tolerancia a fallos externos], [Brief §A.4 Cumplimiento].

### CAP-07: Notifications

Gestiona emails, SMS, push, confirmaciones, alertas y recibos. Permite comunicar cambios de estado a consumidores, restaurantes y couriers. Debe integrarse con SendGrid y Twilio, y debe diseñarse para soportar comunicación asíncrona y tolerante a fallos. **Origen:** [Brief §A.3], [Brief §A.2 Sistemas externos].

---

## 4. Requisitos no funcionales

| ID | Categoría | Requisito | Métrica / Criterio de aceptación | Origen | Capacidades impactadas |
|---|---|---|---|---|---|
| NFR-01 | Carga | El sistema debe soportar picos de tráfico durante horarios de almuerzo y cena. | Capacidad para absorber tráfico pico de 5x entre 12:00-14:00 y 19:00-22:00 hora local. | [Brief §A.4 Carga] | Order Taking, Restaurant Management, Delivery, Notifications |
| NFR-02 | Latencia UX | Las acciones críticas del consumidor deben responder rápidamente. | Tiempo de respuesta percibido menor a 200 ms p95 para acciones del consumidor en la app. | [Brief §A.4 Latencia UX] | Consumer Management, Order Taking, Delivery |
| NFR-03 | Disponibilidad de toma de pedidos | El flujo de toma de pedidos debe mantenerse altamente disponible. | 99.9% mensual mínimo para el flujo de toma de pedidos. | [Brief §A.4 Disponibilidad] | Order Taking, Restaurant Management, Billing & Accounting |
| NFR-04 | Disponibilidad de tracking | El tracking en tiempo real puede degradarse sin detener la toma de pedidos. | Tracking en tiempo real con disponibilidad mínima de 99.5%. | [Brief §A.4 Disponibilidad] | Delivery |
| NFR-05 | Tolerancia a fallos externos | FTGO debe poder continuar la toma de pedidos ante fallas temporales de sistemas externos. | Si Stripe está caído, el sistema debe registrar el pedido y encolar/reintentar el cobro según política definida; mapas pueden degradar temporalmente. | [Brief §A.4 Tolerancia a fallos externos] | Order Taking, Billing & Accounting, Delivery |
| NFR-06 | Escalabilidad horizontal | Los componentes deben escalarse de forma independiente. | Cada componente crítico debe permitir escalamiento horizontal independiente bajo X-axis y Y-axis del Scale Cube. | [Brief §A.4 Escalabilidad horizontal] | Todas |
| NFR-07 | Consistencia de datos | El sistema debe equilibrar consistencia fuerte y eventual según el caso. | Consistencia fuerte dentro del agregado de un pedido; consistencia eventual aceptada para reporting entre servicios. | [Brief §A.4 Consistencia de datos] | Order Taking, Billing & Accounting, Delivery, Reporting |
| NFR-08 | Trazabilidad | Cada acción del consumidor debe ser rastreable end-to-end. | Uso obligatorio de correlation ID, logs estructurados y distributed tracing en flujos críticos. | [Brief §A.4 Trazabilidad] | Todas |
| NFR-09 | Migración incremental | La transición desde el monolito debe ser gradual. | Migración bajo patrón Strangler Fig durante 18-24 meses; el monolito legacy sigue coexistiendo durante la transición. | [Brief §A.4 Migración incremental] | Todas |
| NFR-10 | Tecnología base | El core debe favorecer tecnologías conocidas por el equipo. | Java/Spring Boot preferido para servicios core; libertad tecnológica en servicios satélite con justificación arquitectónica. | [Brief §A.4 Tecnología] | Servicios core |
| NFR-11 | Cumplimiento | El sistema debe proteger datos de consumidores y pagos. | PCI-DSS delegado a Stripe; cumplimiento GDPR/local para datos de consumidores. | [Brief §A.4 Cumplimiento] | Consumer Management, Billing & Accounting |

---

## 5. Alcance

### 5.1 Dentro del alcance

| ID | Ítem | Descripción | Origen |
|---|---|---|---|
| IN-01 | Arquitectura objetivo inicial | Definir una arquitectura documentada para FTGO como base de migración hacia microservicios. | [Brief §A.1] |
| IN-02 | PRD ligero | Documentar contexto, stakeholders, capacidades, NFRs y alcance. | Consigna del examen |
| IN-03 | Base para FSD | Proveer capacidades y requisitos para derivar al menos 5 casos de uso Given/When/Then. | [Brief §A.5] |
| IN-04 | Base para ADRs | Proveer restricciones y motivadores para decisiones de estilo arquitectónico, IPC, datos o descomposición. | [Brief §A.4] |
| IN-05 | Base para C4 | Proveer actores, sistemas externos, capacidades y restricciones para diagramas C4 nivel 1 y 2. | [Brief §A.2], [Brief §A.3] |
| IN-06 | Migración incremental | Considerar explícitamente convivencia con el monolito legacy durante 18-24 meses. | [Brief §A.4 Migración incremental] |

### 5.2 Fuera del alcance

| ID | Ítem | Justificación |
|---|---|---|
| OUT-01 | Implementación de código productivo | El examen solicita documentación arquitectónica, no construcción del sistema. |
| OUT-02 | Rediseño exhaustivo del dominio | El PRD debe ser ligero, no exhaustivo. |
| OUT-03 | Inventar nuevas capacidades de negocio | El brief exige usar las capacidades oficiales del caso FTGO. |
| OUT-04 | Sustitución big bang del monolito | Contradice la restricción de migración incremental Strangler Fig. |
| OUT-05 | Definición final de infraestructura cloud | Puede mencionarse conceptualmente, pero no es un entregable requerido por la consigna. |
| OUT-06 | Manejo directo de datos de tarjeta | El cumplimiento PCI-DSS se delega a Stripe según el brief. |

---

## 6. Supuestos y restricciones

| ID | Tipo | Descripción | Origen |
|---|---|---|---|
| SUP-01 | Dominio | FTGO opera como marketplace de delivery entre consumidores, restaurantes y couriers. | [Brief §A.1] |
| SUP-02 | Migración | El monolito legacy seguirá operando mientras se extraen capacidades gradualmente. | [Brief §A.4 Migración incremental] |
| SUP-03 | Arquitectura | Las capacidades de negocio son candidatas a límites de servicio, pero no equivalen automáticamente a microservicios uno-a-uno. | [Brief §A.3] |
| SUP-04 | Datos | La consistencia fuerte aplica dentro del agregado de pedido; entre servicios se acepta consistencia eventual para reporting. | [Brief §A.4 Consistencia de datos] |
| SUP-05 | Tecnología | Java/Spring Boot se prioriza en el core para reutilizar conocimiento del equipo. | [Brief §A.4 Tecnología] |

---

## 7. Trazabilidad PRD

| Elemento PRD | Fuente principal | Documentos derivados |
|---|---|---|
| Stakeholders | [Brief §A.2] | FSD, C4 Context |
| 7 capacidades de negocio | [Brief §A.3] | FSD, ADRs, C4 Container |
| NFRs | [Brief §A.4] | ADRs, C4 Container, README self-check |
| US-01 Toma de pedido | [Brief §A.5] | FSD UC-01, ADR de IPC/datos |
| US-02 Ticket restaurante | [Brief §A.5] | FSD UC-02, C4 Container |
| US-03 Asignación courier | [Brief §A.5] | FSD UC-03, UC-06, C4 Container |
| Migración Strangler Fig | [Brief §A.1], [Brief §A.4] | ADR 0001, C4 Context, C4 Container |

---

## 8. Criterios de aceptación del PRD

El PRD se considera completo cuando cumple los siguientes criterios:

- Incluye contexto y objetivos del caso FTGO.
- Incluye todos los stakeholders del brief.
- Incluye las 7 capacidades de negocio oficiales.
- Incluye al menos 5 NFRs con métrica y origen; este documento incluye 11.
- Define alcance dentro y fuera del laboratorio.
- No inventa stakeholders, capacidades ni NFRs fuera del brief.
- Permite derivar el FSD, los ADRs y los diagramas C4.
- Mantiene trazabilidad explícita al brief, user stories y restricciones del laboratorio.

---

## 9. Referencias

- Brief FTGO del examen, Anexo A.
- User stories semilla US-01, US-02 y US-03.
- Richardson, Chris. *Microservices Patterns*. Manning, 2019.
- Repositorio oficial FTGO: `https://github.com/microservices-patterns/ftgo-application`
- Microservices Pattern Language: `https://microservices.io/`
