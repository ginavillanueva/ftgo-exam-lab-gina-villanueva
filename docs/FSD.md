# FSD ligero de FTGO

**Repositorio:** Examen Laboratorio Práctico Individual — Caso FTGO  
**Ruta esperada:** `docs/FSD.md`  
**Artefacto:** FSD ligero  
**Versión:** 1.0  
**Estado:** Aprobado para derivar ADRs y diagramas C4  
**Fecha:** 20 de mayo de 2026  
**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Branch de entrega:** `release/exam-lab`  
**Documento fuente primario:** `docs/PRD.md` versión 1.0 aprobada  
**Trazabilidad base:** PRD aprobado, Brief FTGO Anexo A, user stories semilla US-01/US-02/US-03, *Microservices Patterns* de Chris Richardson.

---

## 1. Introducción

Este FSD ligero describe los casos de uso funcionales mínimos de FTGO derivados del PRD aprobado y del brief oficial del examen. Su objetivo es traducir las capacidades de negocio y requisitos no funcionales del PRD en flujos funcionales verificables mediante escenarios Given/When/Then. El alcance se mantiene intencionalmente ligero: se cubren los flujos esenciales para documentar la arquitectura objetivo y alimentar los ADRs y diagramas C4, sin convertir este documento en una especificación exhaustiva de producto.

El FSD mantiene trazabilidad explícita con las user stories semilla del brief y con las capacidades de negocio definidas en el PRD. Los casos derivados se justifican únicamente desde el brief, las restricciones técnicas, las capacidades del PRD o patrones del libro de Richardson. No se incorporan actores, capacidades ni procesos externos al dominio oficial FTGO.

---

## 2. Regla de granularidad funcional

Para evitar duplicidad o invención de casos de uso, este FSD aplica la siguiente regla:

- Un flujo se modela como **caso de uso nuevo** cuando tiene un actor primario claro, un objetivo funcional propio, una capacidad de negocio principal distinta o un resultado de negocio independiente.
- Un flujo se modela como **flujo alternativo** cuando ocurre dentro del mismo objetivo del actor, modifica el camino principal, representa una excepción o no produce un resultado funcional independiente.
- Los casos derivados deben poder rastrearse a una user story semilla, a una capacidad del PRD o a una restricción técnica del brief.

---

## 3. Tabla resumen de casos de uso

| ID | Título | Actor primario | Capacidad PRD principal | NFRs relacionados | Origen |
|---|---|---|---|---|---|
| UC-01 | Realizar pedido de comida | Consumidor | CAP-03 Order Taking | NFR-01, NFR-02, NFR-03, NFR-07, NFR-08 | US-01, Brief §A.5 |
| UC-02 | Aceptar o rechazar ticket de cocina | Restaurante | CAP-04 Order Fulfillment / Kitchen | NFR-03, NFR-08 | US-02, Brief §A.5 |
| UC-03 | Asignar entrega a courier | Courier | CAP-05 Delivery | NFR-01, NFR-04, NFR-08 | US-03, Brief §A.5 |
| UC-04 | Procesar pago del pedido | Consumidor / Sistema de Billing | CAP-06 Billing & Accounting | NFR-03, NFR-05, NFR-07, NFR-11 | Brief §A.3, Brief §A.4 |
| UC-05 | Consultar tracking en tiempo real | Consumidor | CAP-05 Delivery | NFR-02, NFR-04, NFR-08 | Brief §A.4, US-03 derivado |
| UC-06 | Reasignar pedido si courier rechaza o expira timeout | Sistema FTGO / Courier | CAP-05 Delivery | NFR-04, NFR-08 | US-03, Brief §A.5 |
| UC-07 | Gestionar menú y disponibilidad del restaurante | Restaurante | CAP-02 Restaurant Management | NFR-01, NFR-08 | Brief §A.3, US-01 derivado |
| UC-08 | Consultar dashboard operativo de back office | Empleado FTGO / Back office | CAP-06 Billing & Accounting / CAP-05 Delivery | NFR-07, NFR-08 | Brief §A.2, Brief §A.4 |

> Nota: El examen exige al menos 5 UCs con Given/When/Then explícito. Este FSD incluye 8 UCs para fortalecer trazabilidad y cobertura, sin salir del dominio oficial FTGO.

---

## 4. UC-01: Realizar pedido de comida

| Campo | Valor |
|---|---|
| Actor primario | Consumidor |
| Actores secundarios | Restaurante, Stripe, Notifications |
| Capacidad PRD | CAP-03 Order Taking |
| NFRs relacionados | NFR-01 Carga, NFR-02 Latencia UX, NFR-03 Disponibilidad, NFR-07 Consistencia, NFR-08 Trazabilidad |
| Origen | US-01, Brief §A.5 |
| Prioridad | Alta |
| Resultado esperado | Pedido creado con identificador único y estado inicial trazable |

### Precondiciones

- El consumidor está registrado o identificado en la plataforma.
- El restaurante seleccionado está registrado y visible.
- El menú del restaurante está disponible.
- El consumidor tiene una dirección de entrega válida.
- El sistema genera o propaga un correlation ID para el flujo.

### Flujo principal

1. El consumidor abre la app móvil o web.
2. El sistema lista restaurantes disponibles según criterios de búsqueda y disponibilidad.
3. El consumidor selecciona un restaurante.
4. El sistema muestra el menú vigente del restaurante.
5. El consumidor agrega o quita ítems del carrito.
6. El sistema calcula subtotal, impuestos, cargos y total estimado.
7. El consumidor confirma dirección de entrega y método de pago.
8. El sistema valida disponibilidad del restaurante y consistencia del pedido.
9. El sistema crea el pedido con número único.
10. El sistema inicia el flujo de pago y notificación correspondiente.
11. El consumidor recibe confirmación del pedido.

### Flujos alternativos

- **A1: Restaurante no disponible.** El sistema informa indisponibilidad y evita confirmar el pedido.
- **A2: Ítem no disponible.** El sistema informa el ítem afectado y solicita modificar el carrito.
- **A3: Falla temporal de Stripe.** El sistema registra el intento, encola retry y mantiene trazabilidad según política definida.
- **A4: Dirección inválida.** El sistema solicita corregir la dirección antes de confirmar.

### Postcondiciones

- Existe un pedido con identificador único.
- El pedido queda asociado al consumidor, restaurante, dirección y detalle de ítems.
- El flujo queda trazado con correlation ID.
- Se emite evento o notificación para continuar con kitchen, billing y delivery según arquitectura definida en ADRs.

### Given/When/Then

```gherkin
Given el Consumidor tiene un carrito con al menos un ítem válido
And el restaurante seleccionado está disponible
And el Consumidor tiene una dirección de entrega válida
When el Consumidor confirma el pedido con método de pago
Then el sistema crea un pedido con número único
And devuelve confirmación al Consumidor
And registra la acción con correlation ID
```

---

## 5. UC-02: Aceptar o rechazar ticket de cocina

| Campo | Valor |
|---|---|
| Actor primario | Restaurante |
| Actores secundarios | Consumidor, Notifications |
| Capacidad PRD | CAP-04 Order Fulfillment / Kitchen |
| NFRs relacionados | NFR-03 Disponibilidad, NFR-08 Trazabilidad |
| Origen | US-02, Brief §A.5 |
| Prioridad | Alta |
| Resultado esperado | Ticket aceptado con tiempo estimado o rechazado con motivo |

### Precondiciones

- Existe un pedido creado y válido.
- El pedido fue enviado al restaurante como ticket de cocina.
- El restaurante tiene acceso a su dashboard.
- El sistema mantiene correlation ID del pedido original.

### Flujo principal

1. El restaurante recibe notificación de nuevo ticket en su dashboard.
2. El restaurante revisa detalle del pedido.
3. El restaurante acepta el ticket.
4. El restaurante informa tiempo estimado de preparación.
5. El sistema actualiza el estado del pedido.
6. El sistema notifica al consumidor el nuevo estado y tiempo estimado.

### Flujos alternativos

- **A1: Restaurante rechaza ticket.** El restaurante indica motivo; el sistema cancela o marca el pedido para resolución según política; el consumidor es notificado.
- **A2: Timeout de respuesta del restaurante.** Si el restaurante no responde en el tiempo definido, el sistema escala el incidente o cancela según regla operativa.
- **A3: Dashboard temporalmente no disponible.** El sistema conserva el ticket y reintenta entrega/notificación.

### Postcondiciones

- El pedido queda en estado aceptado por cocina o rechazado.
- El consumidor recibe actualización de estado.
- La decisión del restaurante queda registrada para auditoría.

### Given/When/Then

```gherkin
Given existe un ticket de cocina pendiente para un restaurante
And el restaurante visualiza el ticket en su dashboard
When el restaurante acepta el ticket e informa tiempo estimado de preparación
Then el sistema actualiza el pedido a estado aceptado por cocina
And notifica al Consumidor el tiempo estimado
And registra la decisión con correlation ID
```

---

## 6. UC-03: Asignar entrega a courier

| Campo | Valor |
|---|---|
| Actor primario | Courier |
| Actores secundarios | Consumidor, Google Maps, Notifications |
| Capacidad PRD | CAP-05 Delivery |
| NFRs relacionados | NFR-01 Carga, NFR-04 Disponibilidad tracking, NFR-08 Trazabilidad |
| Origen | US-03, Brief §A.5 |
| Prioridad | Alta |
| Resultado esperado | Courier asignado a un pedido cercano y ruta disponible |

### Precondiciones

- Existe un pedido aceptado por restaurante o listo para preparación/retiro.
- El courier está registrado y marcó disponibilidad.
- El sistema conoce la ubicación aproximada del courier.
- El servicio de mapas está disponible o degradado con fallback aceptable.

### Flujo principal

1. El courier marca disponibilidad en la app.
2. El sistema identifica pedidos elegibles cerca de su ubicación.
3. El sistema ofrece una asignación al courier.
4. El courier acepta dentro del timeout definido.
5. El sistema asigna el pedido al courier.
6. El sistema solicita ruta optimizada a Google Maps.
7. El courier visualiza ruta al restaurante y luego al consumidor.
8. El consumidor recibe actualización de asignación.

### Flujos alternativos

- **A1: Courier rechaza asignación.** El sistema libera el pedido para reasignación.
- **A2: Courier no responde dentro del timeout.** El sistema considera expirado el ofrecimiento y busca otro courier.
- **A3: Google Maps degradado.** El sistema muestra información básica de dirección y reintenta ruta.
- **A4: Courier pierde conectividad.** El sistema marca estado incierto y activa monitoreo/reasignación según política.

### Postcondiciones

- Pedido asignado a un courier o devuelto a cola de asignación.
- Consumidor y restaurante pueden recibir actualización de estado.
- La decisión queda trazada con correlation ID.

### Given/When/Then

```gherkin
Given un Courier está disponible cerca de un restaurante
And existe un pedido elegible para entrega
When el sistema ofrece la entrega y el Courier acepta dentro de 30 segundos
Then el sistema asigna el pedido al Courier
And muestra la ruta al restaurante y al Consumidor
And notifica el nuevo estado del pedido
```

---

## 7. UC-04: Procesar pago del pedido

| Campo | Valor |
|---|---|
| Actor primario | Sistema de Billing |
| Actores secundarios | Consumidor, Stripe, Order Service |
| Capacidad PRD | CAP-06 Billing & Accounting |
| NFRs relacionados | NFR-03 Disponibilidad, NFR-05 Tolerancia a fallos externos, NFR-07 Consistencia, NFR-11 Cumplimiento |
| Origen | Brief §A.3 Billing & Accounting, Brief §A.4 Tolerancia a fallos externos, Brief §A.4 Cumplimiento |
| Prioridad | Alta |
| Resultado esperado | Pago autorizado, rechazado o encolado para retry según disponibilidad externa |

### Precondiciones

- Existe un pedido creado.
- El consumidor seleccionó un método de pago válido.
- La integración con Stripe está configurada para delegar datos sensibles de pago.
- El sistema mantiene trazabilidad del flujo de checkout.

### Flujo principal

1. El sistema recibe solicitud de cobro asociada al pedido.
2. Billing calcula monto final, comisiones y datos necesarios para autorización.
3. Billing envía solicitud a Stripe.
4. Stripe responde con autorización exitosa.
5. Billing registra resultado del cobro.
6. Order Taking actualiza el estado del pedido.
7. Notifications envía confirmación o recibo al consumidor.

### Flujos alternativos

- **A1: Pago rechazado.** El sistema informa al consumidor y permite seleccionar otro método.
- **A2: Stripe no disponible.** El sistema encola retry y mantiene el pedido en estado pendiente de cobro según política.
- **A3: Timeout de Stripe.** El sistema evita doble cobro, registra intento y aplica idempotencia.
- **A4: Error de consistencia.** El sistema no confirma estados finales hasta resolver el resultado del pago.

### Postcondiciones

- El pago queda autorizado, rechazado o pendiente de retry.
- No se almacenan datos sensibles de tarjeta en FTGO.
- El resultado queda trazado y asociado al pedido.

### Given/When/Then

```gherkin
Given existe un pedido creado con método de pago válido
And Stripe está disponible
When Billing solicita la autorización del cobro
Then Stripe autoriza el pago
And Billing registra el resultado
And el pedido avanza al siguiente estado del flujo
```

### Given/When/Then — escenario de degradación

```gherkin
Given existe un pedido creado con método de pago válido
And Stripe está temporalmente caído
When Billing intenta procesar el pago
Then el sistema registra el intento fallido
And encola el cobro para retry
And mantiene el pedido en un estado pendiente trazable
```

---

## 8. UC-05: Consultar tracking en tiempo real

| Campo | Valor |
|---|---|
| Actor primario | Consumidor |
| Actores secundarios | Courier, Google Maps, Notifications |
| Capacidad PRD | CAP-05 Delivery |
| NFRs relacionados | NFR-02 Latencia UX, NFR-04 Disponibilidad tracking, NFR-08 Trazabilidad |
| Origen | Brief §A.4 Disponibilidad, Brief §A.4 Latencia UX, US-03 derivado |
| Prioridad | Media-Alta |
| Resultado esperado | Consumidor visualiza estado y ubicación aproximada del pedido |

### Precondiciones

- Existe un pedido activo.
- El pedido tiene courier asignado o estado de preparación visible.
- El consumidor tiene acceso al detalle del pedido.
- El sistema recibe actualizaciones de estado y/o ubicación.

### Flujo principal

1. El consumidor abre el detalle del pedido.
2. El sistema consulta el estado actual del pedido.
3. El sistema muestra fase actual: confirmado, en preparación, listo para retiro, en camino o entregado.
4. Si hay courier asignado, el sistema muestra ubicación aproximada o ruta.
5. El consumidor recibe actualizaciones de estado en tiempo real o casi real.

### Flujos alternativos

- **A1: Tracking degradado.** El sistema muestra último estado conocido y mensaje de actualización temporalmente limitada.
- **A2: Google Maps no disponible.** El sistema muestra estado textual sin mapa.
- **A3: Courier sin conectividad.** El sistema muestra última ubicación conocida y registra degradación.

### Postcondiciones

- El consumidor conoce el estado actual del pedido.
- La consulta queda registrada para trazabilidad.
- Si el tracking está degradado, el flujo principal de toma de pedidos no se afecta.

### Given/When/Then

```gherkin
Given el Consumidor tiene un pedido activo con Courier asignado
When el Consumidor consulta el tracking del pedido
Then el sistema muestra el estado actual del pedido
And muestra la ubicación aproximada o último estado conocido
And mantiene trazabilidad de la consulta
```

---

## 9. UC-06: Reasignar pedido si courier rechaza o expira timeout

| Campo | Valor |
|---|---|
| Actor primario | Sistema FTGO |
| Actores secundarios | Courier, Consumidor, Notifications |
| Capacidad PRD | CAP-05 Delivery |
| NFRs relacionados | NFR-04 Disponibilidad tracking, NFR-08 Trazabilidad |
| Origen | US-03, Brief §A.5 |
| Prioridad | Media-Alta |
| Resultado esperado | Pedido vuelve a cola de asignación y se ofrece a otro courier elegible |

### Precondiciones

- Existe un pedido elegible para entrega.
- El sistema ofreció la entrega a un courier.
- El courier rechazó o no respondió dentro del timeout.

### Flujo principal

1. El sistema detecta rechazo o expiración del timeout.
2. El sistema libera la asignación tentativa.
3. El sistema busca otro courier disponible y cercano.
4. El sistema ofrece el pedido al nuevo courier.
5. Si el nuevo courier acepta, el sistema confirma asignación.
6. El sistema notifica actualización de estado cuando corresponda.

### Flujos alternativos

- **A1: No hay couriers disponibles.** El sistema mantiene el pedido en cola y escala la situación operativa.
- **A2: Múltiples rechazos consecutivos.** El sistema ajusta prioridad o radio de búsqueda según política.
- **A3: Pedido se retrasa.** El sistema actualiza ETA y notifica al consumidor.

### Postcondiciones

- El pedido queda asignado a otro courier o permanece en cola de asignación.
- El proceso queda trazado para análisis operativo.

### Given/When/Then

```gherkin
Given un pedido fue ofrecido a un Courier disponible
And el Courier rechaza la asignación o no responde en 30 segundos
When el sistema detecta el rechazo o timeout
Then libera la asignación tentativa
And busca otro Courier elegible
And registra el evento para trazabilidad
```

---

## 10. UC-07: Gestionar menú y disponibilidad del restaurante

| Campo | Valor |
|---|---|
| Actor primario | Restaurante |
| Actores secundarios | Consumidor |
| Capacidad PRD | CAP-02 Restaurant Management |
| NFRs relacionados | NFR-01 Carga, NFR-08 Trazabilidad |
| Origen | Brief §A.3 Restaurant Management, US-01 derivado |
| Prioridad | Media |
| Resultado esperado | Menú, horarios y disponibilidad actualizados para toma de pedidos |

### Precondiciones

- El restaurante está registrado.
- El usuario del restaurante tiene permisos para administrar menú y disponibilidad.
- El sistema conserva auditoría de cambios.

### Flujo principal

1. El restaurante ingresa a su dashboard.
2. El restaurante actualiza ítems del menú, precios, horarios o disponibilidad.
3. El sistema valida la información.
4. El sistema publica los cambios para consulta de consumidores.
5. Los nuevos pedidos usan la versión vigente del menú y disponibilidad.

### Flujos alternativos

- **A1: Datos inválidos.** El sistema rechaza cambios incompletos o inconsistentes.
- **A2: Restaurante marca cierre temporal.** El sistema evita aceptar nuevos pedidos de ese restaurante.
- **A3: Cambio durante pedido activo.** El sistema preserva consistencia del pedido ya iniciado.

### Postcondiciones

- Menú y disponibilidad quedan actualizados.
- Cambios quedan trazados.
- La toma de pedidos usa información vigente.

### Given/When/Then

```gherkin
Given el Restaurante tiene permisos de administración
When actualiza la disponibilidad de un ítem del menú
Then el sistema guarda el cambio
And evita que consumidores agreguen ítems no disponibles a nuevos pedidos
And registra la modificación
```

---

## 11. UC-08: Consultar dashboard operativo de back office

| Campo | Valor |
|---|---|
| Actor primario | Empleado FTGO / Back office |
| Actores secundarios | Sistema FTGO |
| Capacidad PRD | CAP-06 Billing & Accounting / CAP-05 Delivery / CAP-03 Order Taking |
| NFRs relacionados | NFR-07 Consistencia de datos, NFR-08 Trazabilidad |
| Origen | Brief §A.2 Empleado FTGO, Brief §A.4 Consistencia de datos |
| Prioridad | Media |
| Resultado esperado | Back office consulta información operativa para soporte, finanzas e incidentes |

### Precondiciones

- El empleado FTGO tiene credenciales autorizadas.
- Existen pedidos, pagos o entregas registrados.
- El sistema dispone de datos operativos o reporting eventualmente consistente.

### Flujo principal

1. El empleado ingresa al dashboard de back office.
2. El sistema autentica y autoriza acceso.
3. El empleado busca pedido, consumidor, restaurante o courier.
4. El sistema muestra estado del pedido, pago, ticket y entrega.
5. El empleado revisa información para soporte, finanzas u operación.
6. La consulta queda auditada.

### Flujos alternativos

- **A1: Datos de reporting aún no sincronizados.** El sistema indica última actualización disponible.
- **A2: Usuario sin permisos.** El sistema bloquea acceso.
- **A3: Incidente operativo.** El empleado registra observación o inicia flujo de soporte según proceso interno.

### Postcondiciones

- El empleado obtiene visibilidad operativa.
- La consulta queda registrada.
- No se altera el estado del pedido salvo que exista acción autorizada posterior.

### Given/When/Then

```gherkin
Given un Empleado FTGO autorizado accede al dashboard
When busca un pedido por identificador único
Then el sistema muestra estado de pedido, pago, cocina y entrega
And registra la consulta para auditoría
```

---

## 12. Matriz de trazabilidad FSD → PRD → ADR/C4

| UC | PRD relacionado | Decisión arquitectónica que alimenta | Elemento C4 esperado |
|---|---|---|---|
| UC-01 Realizar pedido | CAP-03, NFR-01, NFR-02, NFR-03, NFR-07, NFR-08 | ADR 0001 estilo arquitectónico; ADR 0002 IPC/datos | Mobile/Web App, API Gateway, Order Service, Order DB |
| UC-02 Ticket cocina | CAP-04, NFR-03, NFR-08 | ADR 0002 IPC/eventos | Kitchen Service, Restaurant Dashboard, Event Broker |
| UC-03 Asignar courier | CAP-05, NFR-04, NFR-08 | ADR 0002 IPC/eventos + integración mapas | Delivery Service, Google Maps |
| UC-04 Procesar pago | CAP-06, NFR-05, NFR-11 | ADR 0002 resiliencia externa/retry | Billing Service, Stripe, Event Broker |
| UC-05 Tracking | CAP-05, NFR-02, NFR-04 | ADR 0002 comunicación híbrida | Delivery Service, Tracking API, Google Maps |
| UC-06 Reasignación | CAP-05, NFR-04, NFR-08 | ADR 0002 eventos e idempotencia | Delivery Service, Event Broker |
| UC-07 Menú | CAP-02, NFR-08 | ADR 0001 descomposición por capacidad | Restaurant Service, Restaurant DB |
| UC-08 Back office | CAP-06/CAP-05/CAP-03, NFR-07, NFR-08 | ADR 0002 consistencia eventual/reporting | Backoffice Web, Reporting/Order History Service |

---

## 13. Criterios de aceptación del FSD

El FSD se considera completo si cumple los siguientes criterios:

- Incluye una introducción clara, propósito y alcance.
- Incluye tabla resumen de UCs con ID, título, actor, capacidad PRD, NFRs y origen.
- Contiene al menos 5 UCs completos; este documento contiene 8.
- Cada UC incluye actor primario, capacidad PRD, origen, precondiciones, flujo principal, flujos alternativos, postcondiciones y Given/When/Then.
- Cada UC está trazado a una user story semilla, capacidad del PRD o restricción del brief.
- No incorpora actores ni capacidades fuera del dominio oficial FTGO.
- Sirve como entrada directa para los ADRs y diagramas C4.

---

## 14. Referencias

- `docs/PRD.md` versión 1.0 aprobada.
- Brief FTGO del examen, Anexo A.
- User stories semilla US-01, US-02 y US-03.
- Richardson, Chris. *Microservices Patterns*. Manning, 2019.
- Repositorio oficial FTGO: `https://github.com/microservices-patterns/ftgo-application`
- Microservices Pattern Language: `https://microservices.io/`
