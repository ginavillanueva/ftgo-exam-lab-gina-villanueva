# ADR 0002: Adoptar comunicación híbrida REST + eventos y datos por servicio con consistencia controlada

**Repositorio:** Examen Laboratorio Práctico Individual — Caso FTGO  
**Ruta esperada:** `docs/adr/0002-ipc-y-datos.md`  
**Artefacto:** ADR 2 — Decisión de IPC, datos y consistencia  
**Versión:** 1.0 — Aprobado  
**Estado:** Accepted  
**Fecha:** 20 de mayo de 2026  
**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Branch de entrega:** `release/exam-lab`  
**Documentos fuente:** `docs/PRD.md`, `docs/FSD.md`, `docs/adr/0001-estilo-arquitectonico.md`, Brief FTGO Anexo A, *Microservices Patterns* de Chris Richardson.

---

## 1. Título y status

**Título:** Adoptar comunicación híbrida REST + eventos y datos por servicio con consistencia controlada para FTGO.  
**Status:** Proposed.  
**Fecha de decisión:** 20 de mayo de 2026.  
**ADR relacionado:** `ADR 0001: Adoptar arquitectura de microservicios con migración incremental Strangler Fig`.

---

## 2. Contexto

El ADR 0001 definió que FTGO adoptará una arquitectura de microservicios con migración incremental mediante Strangler Fig. Esa decisión permite extraer progresivamente capacidades del monolito legacy y evolucionar hacia servicios alineados con capacidades de negocio. Sin embargo, una vez adoptado el estilo de microservicios, FTGO necesita decidir **cómo se comunicarán los servicios**, **cómo se gestionarán los datos** y **qué modelo de consistencia se aplicará**.

Los flujos funcionales definidos en el FSD atraviesan varias capacidades. Por ejemplo, `UC-01 Realizar pedido de comida` involucra Order Taking, Restaurant Management, Billing & Accounting, Order Fulfillment / Kitchen y Notifications. `UC-03 Asignar entrega a courier` y `UC-06 Reasignar pedido si courier rechaza` requieren coordinación entre Delivery, Notifications y posiblemente sistemas externos como Google Maps. `UC-04 Procesar pago del pedido` requiere integrar Billing con Stripe y tolerar fallos externos.

El PRD establece restricciones críticas: disponibilidad de 99.9% para toma de pedidos, latencia percibida menor a 200 ms p95, tolerancia a fallos externos, escalabilidad horizontal independiente, consistencia fuerte dentro del agregado de pedido, consistencia eventual aceptada para reporting y trazabilidad end-to-end mediante correlation ID. Estas restricciones hacen que una comunicación exclusivamente síncrona o una base de datos compartida entre servicios sean riesgosas.

Por tanto, este ADR define la estrategia de comunicación, datos y consistencia que permitirá que los servicios de FTGO colaboren sin recrear un monolito distribuido.

---

## 3. Decisión que se debe resolver

FTGO necesita una estrategia de arquitectura para responder a estas preguntas:

1. ¿Los servicios se comunicarán principalmente mediante REST síncrono, eventos asíncronos o un modelo híbrido?
2. ¿Cada servicio tendrá su propia base de datos o se mantendrá una base de datos compartida?
3. ¿Cómo se manejará la consistencia entre servicios cuando un flujo de negocio involucra varios componentes?
4. ¿Cómo se tolerarán fallos de sistemas externos como Stripe, Google Maps, SendGrid y Twilio?
5. ¿Cómo se mantendrá la trazabilidad end-to-end en flujos distribuidos?

---

## 4. Fuerzas y restricciones que influyen en la decisión

| ID | Restricción / Fuerza | Implicación para IPC y datos | Origen |
|---|---|---|---|
| R-01 | Flujo de toma de pedidos con 99.9% de disponibilidad. | No debe depender rígidamente de que todos los servicios externos o internos estén disponibles al mismo tiempo. | PRD NFR-03, Brief §A.4 |
| R-02 | Latencia UX menor a 200 ms p95 para acciones del consumidor. | Las llamadas síncronas deben limitarse a interacciones donde el usuario espera respuesta inmediata. | PRD NFR-02, Brief §A.4 |
| R-03 | Picos de tráfico de 5x en almuerzo y cena. | Los servicios deben desacoplarse para absorber carga mediante escalado independiente y colas/eventos. | PRD NFR-01, PRD NFR-06 |
| R-04 | Tolerancia a fallos externos. | Billing, Delivery y Notifications deben soportar retries, timeouts e idempotencia. | PRD NFR-05, Brief §A.4 |
| R-05 | Consistencia fuerte dentro del agregado Order. | Order Service debe ser dueño del agregado Order y controlar sus invariantes transaccionales. | PRD NFR-07 |
| R-06 | Consistencia eventual aceptada para reporting. | Reporting/Order History puede actualizarse por eventos. | PRD NFR-07 |
| R-07 | Trazabilidad end-to-end. | Todo mensaje, evento y request debe propagar correlation ID. | PRD NFR-08 |
| R-08 | Migración incremental Strangler Fig. | Debe existir integración controlada entre monolito legacy y nuevos servicios. | ADR 0001, PRD NFR-09 |
| R-09 | Java/Spring Boot preferido en core. | Los servicios principales pueden usar Spring Boot, REST APIs y clientes/event handlers compatibles. | PRD NFR-10 |
| R-10 | Cumplimiento PCI-DSS delegado a Stripe. | FTGO no debe almacenar datos sensibles de tarjeta; Billing integra con Stripe por API externa. | PRD NFR-11 |

---

## 5. Opciones consideradas

### Opción 1: Comunicación REST síncrona entre servicios y base de datos compartida

**Descripción:**  
Todos los servicios se comunican mediante llamadas REST/HTTPS síncronas. Para simplificar consultas y transacciones, los servicios comparten una única base de datos relacional o un esquema central heredado del monolito.

**Pros:**

- Modelo inicial más simple para equipos acostumbrados al monolito.
- Menor complejidad conceptual que eventos, sagas e idempotencia.
- Consultas cruzadas más fáciles al existir una base de datos común.
- Puede acelerar una primera extracción superficial de servicios.
- Facilita consistencia fuerte global si se mantiene una única transacción de base de datos.

**Contras:**

- Genera alto acoplamiento entre servicios.
- La base de datos compartida rompe el ownership de datos y favorece el monolito distribuido.
- Una caída o lentitud de un servicio puede bloquear flujos completos.
- No responde bien a fallos externos como Stripe o Google Maps.
- Puede aumentar latencia por cadenas de llamadas síncronas.
- Dificulta escalado independiente real.
- Contradice la intención del ADR 0001 de reducir acoplamiento y migrar gradualmente hacia servicios autónomos.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-02 Latencia UX | Riesgoso por llamadas encadenadas entre servicios. |
| NFR-03 Disponibilidad | Débil si un servicio bloquea todo el flujo. |
| NFR-05 Tolerancia externa | Débil, salvo que se agreguen mecanismos adicionales. |
| NFR-06 Escalabilidad horizontal | Limitado por base de datos compartida y acoplamiento. |
| NFR-07 Consistencia | Fuerte inicialmente, pero a costa de autonomía de servicios. |
| NFR-08 Trazabilidad | Posible, pero más difícil cuando hay cadenas largas síncronas. |

**Conclusión sobre la opción:**  
No se recomienda como arquitectura objetivo. Puede ser útil temporalmente durante la transición desde el monolito, pero no cumple bien los NFRs de autonomía, resiliencia y escalabilidad.

---

### Opción 2: Comunicación 100% asíncrona basada en eventos y bases de datos por servicio

**Descripción:**  
Todos los servicios se comunican exclusivamente mediante eventos publicados en un broker. Cada servicio tiene su propia base de datos y no existen llamadas síncronas entre servicios. Las acciones del usuario se traducen en comandos/eventos procesados de manera asíncrona.

**Pros:**

- Alto desacoplamiento temporal entre servicios.
- Buena tolerancia a fallos: los servicios pueden procesar eventos cuando se recuperan.
- Escalabilidad horizontal fuerte por consumidor de eventos.
- Facilita consistencia eventual y reporting basado en eventos.
- Reduce dependencia directa entre servicios.

**Contras:**

- Puede afectar la experiencia del consumidor en acciones que requieren respuesta inmediata.
- Más complejo de diseñar, depurar y probar.
- Requiere idempotencia, ordenamiento eventual, deduplicación y manejo de mensajes fallidos.
- No todos los flujos de FTGO son naturalmente asíncronos; por ejemplo, mostrar menú, confirmar carrito o validar datos inmediatos.
- Puede ser excesivo para una migración incremental desde un monolito.
- Dificulta garantizar latencia percibida menor a 200 ms p95 si todo se convierte en procesamiento eventual.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-01 Carga | Positivo por desacoplamiento y colas. |
| NFR-02 Latencia UX | Riesgoso si operaciones interactivas dependen de procesamiento eventual. |
| NFR-03 Disponibilidad | Positivo si los eventos se almacenan y reintentan correctamente. |
| NFR-05 Tolerancia externa | Positivo. |
| NFR-07 Consistencia | Alineado con consistencia eventual, pero debe proteger el agregado Order. |
| NFR-08 Trazabilidad | Requiere correlation ID en cada evento. |
| NFR-09 Migración incremental | Puede ser complejo de adoptar de golpe. |

**Conclusión sobre la opción:**  
Es poderosa para procesos distribuidos, pero no debe aplicarse de forma absoluta. FTGO necesita conservar interacciones síncronas para acciones inmediatas del usuario y usar eventos en procesos de coordinación, notificación, reporting y resiliencia.

---

### Opción 3: Comunicación híbrida REST/HTTPS + eventos asíncronos, con datos por servicio y consistencia controlada

**Descripción:**  
Usar REST/HTTPS para operaciones donde el usuario necesita una respuesta inmediata y eventos asíncronos para integración entre servicios, procesos de larga duración, notificaciones, reporting, retries y coordinación distribuida. Cada servicio será dueño de su propia base de datos o esquema lógico durante la migración. El agregado Order tendrá consistencia fuerte dentro de Order Service; entre servicios se aplicará consistencia eventual controlada con eventos, sagas e idempotencia.

**Pros:**

- Equilibra experiencia de usuario rápida y resiliencia distribuida.
- Permite mantener respuestas inmediatas en acciones como consultar menú, crear carrito o confirmar pedido.
- Permite eventos para desacoplar Kitchen, Delivery, Billing, Notifications y Order History.
- Favorece escalabilidad independiente por servicio.
- Reduce acoplamiento frente a REST síncrono total.
- Permite tolerar fallos de Stripe mediante retry queue y estados transitorios.
- Permite que tracking degrade sin afectar toma de pedidos.
- Se alinea con la migración incremental Strangler Fig.
- Permite reflejar claramente servicios, bases de datos y broker en el C4 Container.

**Contras:**

- Es más complejo que un modelo puramente REST.
- Requiere diseñar contratos REST y contratos de eventos.
- Requiere idempotencia en consumidores de eventos.
- Requiere estrategia de observabilidad distribuida.
- Puede haber inconsistencias temporales entre servicios.
- Exige cuidado para no mezclar responsabilidades ni crear dependencia circular entre servicios.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-01 Carga | Positivo. Eventos y colas ayudan a absorber picos. |
| NFR-02 Latencia UX | Positivo. REST queda reservado para acciones interactivas. |
| NFR-03 Disponibilidad | Positivo. Flujos no críticos pueden degradar o reintentarse. |
| NFR-04 Tracking | Positivo. Tracking puede degradar de forma independiente. |
| NFR-05 Tolerancia externa | Positivo. Se soportan retries, colas e idempotencia. |
| NFR-06 Escalabilidad horizontal | Positivo. Servicios y consumidores escalan por separado. |
| NFR-07 Consistencia | Positivo. Fuerte dentro de Order; eventual entre servicios. |
| NFR-08 Trazabilidad | Positivo si correlation ID se propaga en requests y eventos. |
| NFR-09 Migración incremental | Positivo. Permite integrar monolito y nuevos servicios gradualmente. |
| NFR-11 Cumplimiento | Positivo. Billing integra con Stripe sin almacenar datos sensibles. |

**Conclusión sobre la opción:**  
Es la opción recomendada porque equilibra disponibilidad, latencia, escalabilidad, resiliencia y migración incremental.

---

### Opción 4: Comunicación por API Gateway + monolito como sistema maestro y servicios satélite sin ownership de datos

**Descripción:**  
Introducir un API Gateway para enrutar requests a algunos servicios satélite, pero conservar el monolito como dueño principal de datos y reglas de negocio. Los servicios nuevos consumen APIs o tablas del monolito y actúan como extensiones periféricas.

**Pros:**

- Menor riesgo inicial porque el monolito conserva autoridad.
- Compatible con fases tempranas de Strangler Fig.
- Permite extraer servicios como Notifications, Tracking o Reporting con menor impacto.
- Facilita reversibilidad inicial si algo falla.

**Contras:**

- No resuelve completamente el acoplamiento del core.
- Puede generar dependencias ocultas del monolito.
- Los servicios nuevos podrían no tener autonomía real.
- Mantiene cuello de botella en base de datos o lógica central.
- Riesgo de alargar indefinidamente la transición sin llegar a microservicios reales.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-03 Disponibilidad | Parcial. El monolito sigue siendo punto crítico. |
| NFR-06 Escalabilidad horizontal | Parcial. Solo servicios satélite escalan independientemente. |
| NFR-07 Consistencia | Simple al inicio, pero limita autonomía. |
| NFR-09 Migración incremental | Positivo como etapa transitoria. |
| NFR-08 Trazabilidad | Requiere instrumentar monolito y nuevos servicios. |

**Conclusión sobre la opción:**  
Es válida como fase de transición dentro de Strangler Fig, pero no como estrategia final de IPC y datos. Debe usarse con límites claros y plan de extracción progresiva de ownership.

---

## 6. Decisión

Se decide adoptar una **estrategia híbrida de comunicación REST/HTTPS + eventos asíncronos**, combinada con **ownership de datos por servicio** y **consistencia controlada**.

La decisión queda definida así:

1. **REST/HTTPS síncrono** se usará para operaciones interactivas donde el consumidor, restaurante, courier o back office necesitan una respuesta inmediata.
2. **Eventos asíncronos** se usarán para integración entre servicios, cambios de estado, notificaciones, reporting, retries, coordinación distribuida y procesos que no deben bloquear la experiencia principal.
3. **Order Service será dueño del agregado Order** y mantendrá consistencia fuerte dentro de ese límite.
4. **Cada servicio será dueño de sus datos** o, durante la transición, de un esquema lógico claramente delimitado.
5. **La consistencia entre servicios será eventual**, salvo dentro de aggregates definidos.
6. **Billing Service integrará con Stripe** mediante API externa y aplicará retries/idempotencia ante fallos temporales.
7. **Delivery Service integrará con Google Maps** de forma degradable, sin detener la toma de pedidos si mapas falla.
8. **Notifications Service procesará eventos** para emails, SMS, push, confirmaciones, alertas y recibos.
9. **Todos los requests y eventos propagarán correlation ID** para trazabilidad end-to-end.
10. **El monolito legacy coexistirá durante la migración**, integrado mediante APIs, eventos o adaptadores según el flujo extraído.

---

## 7. Lineamientos concretos de implementación arquitectónica

### 7.1 Uso de REST/HTTPS

Se usará REST/HTTPS para:

| Flujo | Motivo | Relación FSD |
|---|---|---|
| Consultar restaurantes y menú | El consumidor espera respuesta inmediata. | UC-01, UC-07 |
| Crear o confirmar pedido | Acción crítica interactiva. | UC-01 |
| Consultar estado actual del pedido | Experiencia directa del consumidor. | UC-05 |
| Dashboard de restaurante | Interacción de usuario con ticket. | UC-02 |
| Dashboard back office | Consulta operativa directa. | UC-08 |

### 7.2 Uso de eventos asíncronos

Se usarán eventos para:

| Evento sugerido | Productor | Consumidores | Motivo |
|---|---|---|---|
| `OrderCreated` | Order Service | Billing, Kitchen, Notifications, Order History | Desacoplar creación de pedido de procesos posteriores. |
| `PaymentAuthorized` | Billing Service | Order, Notifications, Accounting | Confirmar resultado de pago sin acoplamiento fuerte. |
| `PaymentRetryScheduled` | Billing Service | Order, Back office / Monitoring | Tolerar caída temporal de Stripe. |
| `KitchenTicketAccepted` | Kitchen Service | Order, Notifications, Delivery | Actualizar estado y preparar entrega. |
| `KitchenTicketRejected` | Kitchen Service | Order, Notifications | Cancelación o resolución de pedido. |
| `CourierAssigned` | Delivery Service | Order, Notifications, Tracking | Informar asignación. |
| `CourierAssignmentRejected` | Delivery Service | Delivery, Order History | Reasignar pedido. |
| `OrderDelivered` | Delivery Service | Order, Billing, Notifications, Order History | Cierre operativo y financiero. |

### 7.3 Ownership de datos

| Servicio | Datos propios | Justificación |
|---|---|---|
| Consumer Service | Perfil, direcciones, preferencias | CAP-01 Consumer Management |
| Restaurant Service | Restaurantes, menús, horarios, disponibilidad | CAP-02 Restaurant Management |
| Order Service | Pedido, ítems, estado principal del agregado Order | CAP-03 Order Taking; consistencia fuerte dentro de Order |
| Kitchen Service | Tickets de cocina, aceptación/rechazo, ETA preparación | CAP-04 Order Fulfillment / Kitchen |
| Delivery Service | Asignaciones, courier status, tracking operativo | CAP-05 Delivery |
| Billing Service | Cobros, comisiones, payouts, referencias Stripe | CAP-06 Billing & Accounting |
| Notification Service | Plantillas, historial de notificaciones, estados de envío | CAP-07 Notifications |
| Order History / Reporting | Proyecciones de consulta y reportes | Consistencia eventual aceptada |

---

## 8. Justificación

La decisión híbrida es la que mejor responde a la combinación de restricciones del caso FTGO.

Un enfoque exclusivamente REST simplifica inicialmente la arquitectura, pero aumenta el acoplamiento, eleva el riesgo de fallos en cadena y reduce la autonomía de servicios. Un enfoque 100% event-driven mejora resiliencia y escalabilidad, pero puede afectar flujos interactivos donde el usuario espera una respuesta inmediata, como confirmar pedido o consultar menú.

El modelo híbrido permite que FTGO conserve una experiencia rápida en operaciones sincrónicas y, al mismo tiempo, use eventos para desacoplar procesos distribuidos como pago, cocina, delivery, notificaciones y reporting. Además, esta decisión permite aplicar migración incremental: al inicio puede existir integración con el monolito legacy, pero los servicios extraídos irán asumiendo ownership progresivo de datos y eventos.

La decisión también se alinea con el FSD aprobado. Los UCs muestran flujos que requieren coordinación distribuida, pero no todos requieren bloqueo síncrono. Por ejemplo, `UC-01` necesita crear un pedido de forma inmediata, mientras que notificaciones, reporting y ciertos estados de delivery pueden actualizarse por eventos. `UC-04` necesita tolerar caída de Stripe sin perder trazabilidad. `UC-06` requiere reasignación automática, un caso naturalmente orientado a eventos y timeouts.

---

## 9. Consecuencias positivas

| ID | Consecuencia | Impacto |
|---|---|---|
| POS-01 | Mejor equilibrio entre UX y resiliencia. | REST cubre interacción inmediata; eventos cubren procesos distribuidos. |
| POS-02 | Mayor tolerancia a fallos externos. | Stripe, Google Maps y servicios de notificación pueden manejarse con timeouts, retries y degradación. |
| POS-03 | Escalabilidad independiente. | Servicios y consumidores de eventos pueden escalar según demanda. |
| POS-04 | Mejor aislamiento de fallos. | Falla en Notifications o Tracking no detiene necesariamente Order Taking. |
| POS-05 | Datos con ownership claro. | Cada servicio protege sus invariantes y evita base de datos compartida. |
| POS-06 | Consistencia alineada al dominio. | Fuerte dentro de Order; eventual entre servicios y reporting. |
| POS-07 | Compatible con Strangler Fig. | Permite extraer capacidades progresivamente y convivir con legacy. |
| POS-08 | C4 Container más claro. | Se pueden representar API Gateway, servicios, bases de datos, broker y sistemas externos. |
| POS-09 | Facilita auditoría y soporte. | Correlation ID permite rastrear flujos end-to-end. |

---

## 10. Consecuencias negativas

| ID | Consecuencia | Riesgo | Mitigación |
|---|---|---|---|
| NEG-01 | Mayor complejidad de diseño. | Se deben mantener contratos REST y contratos de eventos. | Documentar contratos y versionarlos. |
| NEG-02 | Consistencia eventual visible. | Algunos estados pueden tardar en reflejarse entre servicios. | Diseñar estados transitorios claros para usuario y back office. |
| NEG-03 | Eventos duplicados o fuera de orden. | Puede generar inconsistencias si los consumidores no son idempotentes. | Implementar idempotencia y deduplicación. |
| NEG-04 | Debugging distribuido más difícil. | Un flujo puede pasar por varios servicios y eventos. | Correlation ID, tracing y logs estructurados obligatorios. |
| NEG-05 | Riesgo de acoplamiento por eventos mal diseñados. | Eventos demasiado específicos pueden acoplar consumidores. | Usar eventos de dominio estables y versionados. |
| NEG-06 | Mayor carga operativa. | Broker, observabilidad y monitoreo requieren administración. | Adoptar capacidades operativas progresivamente. |
| NEG-07 | Transición legacy compleja. | El monolito puede no estar preparado para eventos o ownership separado. | Usar adaptadores, APIs y anti-corruption layer cuando corresponda. |

---

## 11. Implicaciones para diagramas C4

### C4 Context

El diagrama de contexto deberá mostrar:

- Personas: Consumidor, Restaurante, Courier, Empleado FTGO.
- Sistema principal: FTGO Platform.
- Sistemas externos: Stripe, Google Maps, SendGrid/Twilio.
- Sistema legacy: FTGO Legacy Monolith durante migración Strangler Fig.

### C4 Container

El diagrama de contenedores deberá mostrar como mínimo:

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
- Bases de datos por servicio o esquemas lógicos separados.
- Sistemas externos Stripe, Google Maps, SendGrid/Twilio.
- Monolito legacy.

Todas las relaciones del C4 Container deben declarar tecnología/protocolo, por ejemplo:

- `JSON/HTTPS REST`.
- `Kafka/Event Broker`.
- `JDBC/PostgreSQL`.
- `Stripe HTTPS API`.
- `Google Maps HTTPS API`.

---

## 12. Trazabilidad con PRD y FSD

| Elemento | Relación con ADR 0002 |
|---|---|
| PRD NFR-01 Carga | Eventos y colas ayudan a absorber picos de tráfico. |
| PRD NFR-02 Latencia UX | REST se mantiene para operaciones interactivas críticas. |
| PRD NFR-03 Disponibilidad | Procesos no críticos pueden degradar o reintentarse. |
| PRD NFR-04 Tracking | Delivery/tracking puede degradar sin bloquear pedidos. |
| PRD NFR-05 Tolerancia externa | Stripe, Maps y Notifications se integran con retries/timeouts. |
| PRD NFR-06 Escalabilidad horizontal | Servicios y consumidores escalan independientemente. |
| PRD NFR-07 Consistencia | Fuerte dentro de Order; eventual entre servicios. |
| PRD NFR-08 Trazabilidad | Correlation ID en requests y eventos. |
| FSD UC-01 Realizar pedido | Usa REST para confirmación y eventos posteriores. |
| FSD UC-02 Ticket cocina | Kitchen procesa evento y actualiza estado. |
| FSD UC-03 Asignar courier | Delivery coordina asignación con eventos y mapas. |
| FSD UC-04 Procesar pago | Billing usa Stripe y retry/idempotencia. |
| FSD UC-05 Tracking | Consulta inmediata + actualizaciones event-driven. |
| FSD UC-06 Reasignación courier | Naturalmente orientado a eventos/timeouts. |
| FSD UC-08 Dashboard back office | Puede consumir proyecciones eventualmente consistentes. |

---

## 13. Criterios de aceptación del ADR

Este ADR se considera completo cuando cumple:

- Evalúa al menos 3 opciones reales; este documento evalúa 4.
- Incluye pros, contras e impacto en NFRs para cada opción.
- Declara una decisión concreta sobre IPC, datos y consistencia.
- Incluye consecuencias positivas y negativas.
- Mantiene trazabilidad con PRD, FSD, ADR 0001 y brief.
- Define implicaciones directas para los diagramas C4.
- Evita base de datos compartida como arquitectura objetivo.
- Declara propagation de correlation ID para requests y eventos.
- Incluye lineamientos aplicables a flujos del FSD.

---

## 14. Decisiones derivadas y follow-ups

| ID | Follow-up | Archivo esperado | Motivo |
|---|---|---|---|
| FU-01 | Crear C4 Context. | `docs/diagrams/c4_context.mmd` | Debe reflejar FTGO, actores, externos y legacy. |
| FU-02 | Crear C4 Container. | `docs/diagrams/c4_container.mmd` | Debe reflejar REST, eventos, servicios, DBs y broker. |
| FU-03 | Definir nombres de eventos mínimos. | Puede documentarse en README o anexo futuro. | Ayuda a validar trazabilidad entre servicios. |
| FU-04 | Definir política de idempotencia. | Futuro ADR o sección técnica. | Necesaria para eventos duplicados y retries de Billing. |
| FU-05 | Validar observabilidad. | POC futura. | Necesaria para NFR-08. |

---

## 15. Referencias

- `docs/PRD.md` versión 1.0 aprobada.
- `docs/FSD.md` versión 1.0 aprobada.
- `docs/adr/0001-estilo-arquitectonico.md` versión 1.0 aprobada.
- Brief FTGO del examen, Anexo A.
- User stories semilla US-01, US-02 y US-03.
- Richardson, Chris. *Microservices Patterns*. Manning, 2019.
- Repositorio oficial FTGO: `https://github.com/microservices-patterns/ftgo-application`
- Microservices Pattern Language: `https://microservices.io/`
