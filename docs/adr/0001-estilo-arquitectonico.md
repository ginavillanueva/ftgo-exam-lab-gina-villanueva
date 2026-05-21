# ADR 0001: Adoptar arquitectura de microservicios con migración incremental Strangler Fig

**Repositorio:** Examen Laboratorio Práctico Individual — Caso FTGO  
**Ruta esperada:** `docs/adr/0001-estilo-arquitectonico.md`  
**Artefacto:** ADR 1 — Estilo arquitectónico  
**Versión:** 1.0 — Aprobado  
**Estado:** Accepted  
**Fecha:** 20 de mayo de 2026  
**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Branch de entrega:** `release/exam-lab`  
**Documentos fuente:** `docs/PRD.md`, `docs/FSD.md`, Brief FTGO Anexo A, *Microservices Patterns* de Chris Richardson.

---

## 1. Título y status

**Título:** Adoptar arquitectura de microservicios con migración incremental Strangler Fig para FTGO.  
**Status:** Accepted.  
**Fecha de decisión:** 20 de mayo de 2026.  
**Decisión relacionada:** Este ADR define el estilo arquitectónico base que condiciona el ADR 0002 sobre IPC, datos o descomposición y los diagramas C4 nivel Context y Container.

---

## 2. Contexto

FTGO es una plataforma de marketplace de delivery de comida que conecta consumidores, restaurantes, couriers, empleados internos y sistemas externos. Según el PRD aprobado, FTGO opera actualmente como una aplicación monolítica Java empaquetada como WAR y presenta síntomas del “infierno monolítico”: builds lentos, escalado conflictivo entre módulos, bajo aislamiento de fallos, lock-in tecnológico y bloqueo creciente del equipo por el tamaño del código. **Trazabilidad:** PRD §1, [Brief §A.1].

El negocio necesita sostener crecimiento, absorber picos de tráfico de 5x en horarios de almuerzo y cena, mantener baja latencia percibida en acciones del consumidor, asegurar alta disponibilidad del flujo de toma de pedidos y permitir escalamiento independiente de componentes críticos. **Trazabilidad:** PRD NFR-01, NFR-02, NFR-03, NFR-06; [Brief §A.4].

Además, el brief establece que el monolito no debe reemplazarse de golpe. La migración debe realizarse de manera gradual durante 18 a 24 meses usando un enfoque Strangler Fig. Esta restricción evita una sustitución big bang y exige un estilo arquitectónico que permita coexistencia entre el sistema legacy y las nuevas capacidades extraídas progresivamente. **Trazabilidad:** PRD NFR-09; [Brief §A.4 Migración incremental].

La decisión debe tomarse ahora porque el estilo arquitectónico define cómo se organizarán los contenedores del sistema, cómo se dividirán las capacidades de negocio, cómo se trazarán los casos de uso del FSD y qué patrones de comunicación serán viables en decisiones posteriores.

---

## 3. Fuerzas y restricciones que influyen en la decisión

| ID | Restricción / Fuerza | Implicación arquitectónica | Origen |
|---|---|---|---|
| R-01 | FTGO viene de un monolito Java/WAR con síntomas de infierno monolítico. | La arquitectura objetivo debe reducir acoplamiento, permitir independencia de cambios y mejorar mantenibilidad. | PRD §1, Brief §A.1 |
| R-02 | Tráfico pico de 5x en almuerzo y cena. | Los componentes críticos deben poder escalarse independientemente. | PRD NFR-01, Brief §A.4 |
| R-03 | Latencia UX menor a 200 ms p95 para acciones del consumidor. | El estilo elegido no debe introducir sobrecarga innecesaria en flujos críticos. | PRD NFR-02, Brief §A.4 |
| R-04 | Disponibilidad 99.9% mensual para toma de pedidos. | El flujo de Order Taking debe aislar fallos y mantener operación durante degradaciones parciales. | PRD NFR-03, Brief §A.4 |
| R-05 | Tracking puede degradar a 99.5%, sin detener pedidos. | Delivery y tracking deben poder degradarse independientemente. | PRD NFR-04, Brief §A.4 |
| R-06 | Fallos externos de Stripe o mapas no deben detener completamente el negocio. | Se requiere resiliencia, retries y separación clara de responsabilidades. | PRD NFR-05, Brief §A.4 |
| R-07 | Consistencia fuerte dentro del agregado Order y eventual entre servicios para reporting. | La arquitectura debe soportar límites transaccionales claros y consistencia distribuida controlada. | PRD NFR-07, Brief §A.4 |
| R-08 | Trazabilidad end-to-end obligatoria. | Se requieren correlation IDs, logs estructurados y distributed tracing. | PRD NFR-08, Brief §A.4 |
| R-09 | Migración incremental Strangler Fig durante 18-24 meses. | Debe existir coexistencia entre monolito legacy y nuevos servicios. | PRD NFR-09, Brief §A.4 |
| R-10 | Java/Spring Boot preferido para el core. | La arquitectura debe permitir reutilizar conocimiento técnico del equipo. | PRD NFR-10, Brief §A.4 |

---

## 4. Opciones consideradas

### Opción 1: Mantener el monolito actual y aplicar refactorización interna

**Descripción:**  
Conservar FTGO como una única aplicación Java/WAR y mejorar su estructura interna mediante modularización, refactorización de paquetes, separación por capas y mejores prácticas de desarrollo.

**Pros:**

- Menor complejidad operativa inicial, porque continúa existiendo una sola unidad desplegable.
- Menor necesidad inmediata de observabilidad distribuida, service discovery, broker o patrones de consistencia eventual.
- Aprovecha completamente el conocimiento actual del equipo en Java y el código existente.
- Podría ser una alternativa temporal para estabilizar el sistema antes de extraer capacidades.

**Contras:**

- No resuelve completamente el escalado conflictivo entre capacidades como Order Taking, Delivery, Billing y Notifications.
- Mantiene alto acoplamiento de despliegue: un cambio en una parte del sistema puede requerir redeploy completo.
- No mejora de forma suficiente el aislamiento de fallos.
- No responde bien a los picos de tráfico de 5x si diferentes módulos requieren escalamiento distinto.
- Puede prolongar el “infierno monolítico” descrito en el brief.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-01 Carga | Parcial. Escala la aplicación completa, no capacidades específicas. |
| NFR-02 Latencia UX | Positivo en corto plazo por evitar red distribuida, pero limitado si el monolito se satura. |
| NFR-03 Disponibilidad | Parcial. Un fallo interno puede afectar múltiples flujos. |
| NFR-06 Escalabilidad horizontal | Débil. No habilita escalamiento independiente real. |
| NFR-09 Migración incremental | Parcial. Puede preparar el camino, pero no materializa la arquitectura objetivo. |

**Conclusión sobre la opción:**  
Es útil como táctica de transición, pero insuficiente como estilo arquitectónico objetivo del examen, porque no responde plenamente a las restricciones de escalabilidad, disponibilidad, aislamiento y migración hacia microservicios.

---

### Opción 2: Reescritura big bang hacia microservicios

**Descripción:**  
Construir una nueva plataforma de microservicios desde cero, reemplazando el monolito completo en una única ventana de migración o liberación mayor.

**Pros:**

- Permite diseñar una arquitectura limpia sin arrastrar decisiones del monolito legacy.
- Acelera la adopción de límites de servicio, bases de datos por servicio y despliegues independientes.
- Facilita crear una separación clara por capacidades de negocio desde el día uno.
- Puede parecer atractiva para eliminar rápidamente la deuda técnica acumulada.

**Contras:**

- Contradice explícitamente la restricción de migración incremental del brief.
- Alto riesgo de interrupción del negocio durante el reemplazo.
- Mayor probabilidad de errores por reconstruir demasiadas capacidades al mismo tiempo.
- Requiere fuerte madurez operativa desde el inicio: CI/CD, observabilidad, tracing, monitoreo, gestión de eventos y resiliencia.
- Puede producir retrasos largos antes de entregar valor.
- Riesgo de divergencia funcional respecto al dominio real del monolito.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-01 Carga | Potencialmente positivo si se diseña bien. |
| NFR-03 Disponibilidad | Riesgoso durante el corte de migración. |
| NFR-06 Escalabilidad horizontal | Positivo en arquitectura final. |
| NFR-08 Trazabilidad | Requiere implementación completa desde el inicio. |
| NFR-09 Migración incremental | Negativo. No cumple la restricción Strangler Fig. |

**Conclusión sobre la opción:**  
Aunque técnicamente podría producir una arquitectura limpia, no es adecuada para FTGO porque viola la restricción principal de migración incremental y aumenta el riesgo operativo.

---

### Opción 3: Arquitectura de microservicios con migración incremental Strangler Fig

**Descripción:**  
Adoptar microservicios como arquitectura objetivo, extrayendo progresivamente capacidades del monolito mediante el patrón Strangler Fig. El monolito legacy continúa operando durante la transición, mientras nuevas capacidades o flujos se implementan como servicios independientes. Las capacidades candidatas se derivan del PRD: Consumer Management, Restaurant Management, Order Taking, Order Fulfillment / Kitchen, Delivery, Billing & Accounting y Notifications.

**Pros:**

- Cumple directamente la restricción de migración incremental de 18-24 meses.
- Permite extraer primero flujos críticos o de alto cambio sin detener el sistema completo.
- Habilita escalabilidad independiente para capacidades con cargas distintas.
- Mejora aislamiento de fallos entre componentes.
- Permite que Order Taking, Delivery, Billing y Notifications evolucionen con ciclos de despliegue diferenciados.
- Mantiene Java/Spring Boot en servicios core, reutilizando conocimiento del equipo.
- Se alinea con los patrones de descomposición por capacidades de negocio descritos en el enfoque de microservicios.
- Facilita reflejar la arquitectura en diagramas C4 con servicios, bases de datos, broker y sistemas externos.

**Contras:**

- Aumenta la complejidad operativa frente al monolito.
- Requiere observabilidad distribuida, correlation IDs, tracing y logs estructurados desde etapas tempranas.
- Puede introducir latencia de red entre servicios si la descomposición se hace incorrectamente.
- Existe riesgo de crear un “distributed monolith” si los servicios mantienen fuerte acoplamiento temporal o de datos.
- Requiere gestionar convivencia entre monolito y servicios nuevos.
- Exige disciplina en versionamiento de APIs, contratos, eventos e idempotencia.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-01 Carga | Positivo. Permite escalar servicios críticos de forma independiente. |
| NFR-02 Latencia UX | Positivo si se usa API Gateway, límites claros y comunicación eficiente; riesgo si hay llamadas excesivas. |
| NFR-03 Disponibilidad | Positivo. Aísla fallos y permite degradaciones parciales. |
| NFR-04 Tracking | Positivo. Delivery/tracking puede degradar sin detener Order Taking. |
| NFR-05 Tolerancia a fallos externos | Positivo. Permite retries, colas y separación de Billing/Delivery. |
| NFR-06 Escalabilidad horizontal | Positivo. Es el principal beneficio frente al monolito. |
| NFR-07 Consistencia | Positivo si se definen aggregates, eventos y consistencia eventual controlada. |
| NFR-08 Trazabilidad | Requiere inversión obligatoria en observabilidad distribuida. |
| NFR-09 Migración incremental | Muy positivo. Cumple la restricción central. |
| NFR-10 Tecnología | Positivo. Permite Java/Spring Boot en core y flexibilidad controlada en satélites. |

**Conclusión sobre la opción:**  
Es la opción más coherente con el PRD, el FSD y el brief. Resuelve las limitaciones principales del monolito sin imponer una sustitución big bang y permite una arquitectura objetivo trazable a las capacidades de negocio.

---

### Opción 4: Arquitectura modular híbrida con monolito modular + servicios satélite

**Descripción:**  
Convertir el monolito en un monolito modular más disciplinado y extraer únicamente servicios satélite de menor riesgo, como Notifications, Tracking o Reporting, manteniendo Order Taking y Billing dentro del monolito durante más tiempo.

**Pros:**

- Reduce riesgo de migración inicial.
- Permite aprender prácticas de microservicios con servicios periféricos antes de tocar el core.
- Puede mejorar mantenibilidad interna si la modularización es real.
- Se alinea parcialmente con la idea de migración incremental.

**Contras:**

- Puede quedarse a medio camino y no resolver los problemas estructurales del core.
- Order Taking seguiría limitado por el despliegue y escalado del monolito.
- Riesgo de posponer indefinidamente la extracción de capacidades críticas.
- La arquitectura objetivo quedaría menos clara para los equipos de desarrollo.
- Puede dificultar la trazabilidad C4 si no se define una frontera clara entre legacy y nuevos servicios.

**Impacto en NFRs:**

| NFR | Evaluación |
|---|---|
| NFR-01 Carga | Parcial. Mejora en satélites, pero no necesariamente en Order Taking. |
| NFR-03 Disponibilidad | Parcial. El core monolítico sigue siendo punto de fallo importante. |
| NFR-05 Tolerancia externa | Positivo si Billing/Notifications se extraen; limitado si permanecen acoplados. |
| NFR-06 Escalabilidad horizontal | Parcial. No todos los componentes escalan independientemente. |
| NFR-09 Migración incremental | Positivo como fase inicial, pero incompleto como arquitectura objetivo. |

**Conclusión sobre la opción:**  
Puede ser una estrategia táctica de transición dentro de la opción 3, pero no debe ser la decisión arquitectónica final porque mantiene demasiado peso en el monolito.

---

## 5. Decisión

Se decide adoptar una **arquitectura de microservicios con migración incremental mediante Strangler Fig** como estilo arquitectónico objetivo para FTGO.

Esta decisión significa que FTGO no será reemplazado en un único corte. El monolito legacy convivirá con nuevos servicios durante el periodo de transición definido en el brief. Las capacidades de negocio del PRD serán utilizadas como guía para identificar límites de servicio, pero no se asumirán automáticamente como una relación uno-a-uno rígida. La granularidad final será refinada en ADRs posteriores y reflejada en el diagrama C4 Container.

La arquitectura objetivo deberá considerar como mínimo:

- API Gateway o capa de entrada para enrutar progresivamente tráfico entre monolito y nuevos servicios.
- Servicios alineados a capacidades de negocio: Consumer, Restaurant, Order, Kitchen, Delivery, Billing/Accounting y Notifications.
- Separación de datos por servicio cuando la madurez de migración lo permita.
- Integración gradual con el monolito legacy.
- Observabilidad distribuida obligatoria.
- Correlation ID para trazabilidad end-to-end.
- Comunicación controlada entre servicios para evitar distributed monolith.
- Preferencia por Java/Spring Boot en servicios core.

---

## 6. Justificación

La opción elegida es la que mejor equilibra necesidad de modernización, reducción de riesgo y cumplimiento de restricciones del examen.

El PRD aprobado establece que FTGO necesita soportar picos de tráfico, mantener baja latencia, asegurar alta disponibilidad, tolerar fallos externos, escalar componentes de forma independiente y mantener trazabilidad end-to-end. El FSD aprobado muestra que los flujos funcionales principales —realizar pedido, aceptar ticket de cocina, asignar courier, procesar pago y consultar tracking— atraviesan múltiples capacidades. Mantener todo dentro del monolito limita la evolución independiente de esos flujos.

A su vez, una reescritura big bang es incompatible con la restricción explícita de migración incremental. Por ello, la decisión más razonable es adoptar microservicios como arquitectura objetivo, pero implementarlos progresivamente con Strangler Fig.

Esta decisión también preserva la posibilidad de aplicar patrones posteriores de Richardson, como descomposición por capacidades de negocio, base de datos por servicio, sagas, transactional messaging, API Gateway, observabilidad y resiliencia ante fallos externos.

---

## 7. Consecuencias positivas

| ID | Consecuencia | Impacto |
|---|---|---|
| POS-01 | Escalabilidad independiente por capacidad. | Permite escalar Order Taking, Delivery o Notifications según carga específica. |
| POS-02 | Mejor aislamiento de fallos. | Una falla en tracking o mapas no debe detener toma de pedidos. |
| POS-03 | Migración con menor riesgo. | El monolito continúa operando mientras se extraen capacidades. |
| POS-04 | Mayor mantenibilidad. | Los equipos pueden trabajar sobre límites de servicio más pequeños. |
| POS-05 | Mejor alineación negocio-tecnología. | Las capacidades del PRD se reflejan en límites arquitectónicos. |
| POS-06 | Evolución tecnológica controlada. | Java/Spring Boot se mantiene en core, con flexibilidad en servicios satélite. |
| POS-07 | Base clara para C4 Container. | Permite representar API Gateway, servicios, bases de datos, broker y sistemas externos. |
| POS-08 | Facilita resiliencia. | Permite retries, colas, circuit breakers y degradación parcial en ADRs posteriores. |

---

## 8. Consecuencias negativas

| ID | Consecuencia | Riesgo | Mitigación |
|---|---|---|---|
| NEG-01 | Mayor complejidad operativa. | Se requieren CI/CD, monitoreo, tracing y gestión de despliegues múltiples. | Adoptar observabilidad desde la primera extracción. |
| NEG-02 | Posible aumento de latencia. | Llamadas excesivas entre servicios pueden afectar NFR-02. | Diseñar límites adecuados y evitar chatty communication. |
| NEG-03 | Riesgo de distributed monolith. | Servicios demasiado acoplados pueden replicar el problema del monolito. | Definir ownership de datos, contratos y eventos. |
| NEG-04 | Consistencia distribuida más compleja. | No todas las operaciones podrán ser ACID entre servicios. | Usar aggregates claros, sagas y consistencia eventual controlada. |
| NEG-05 | Convivencia legacy/nuevo sistema. | La transición puede crear duplicidad temporal de lógica o datos. | Definir roadmap de extracción y anti-corruption layer cuando aplique. |
| NEG-06 | Mayor exigencia de trazabilidad. | Sin correlation ID, diagnosticar errores será difícil. | Correlation ID obligatorio desde API Gateway hasta servicios internos. |

---

## 9. Decisiones derivadas y follow-ups

Este ADR genera las siguientes decisiones posteriores:

| ID | Follow-up | Archivo esperado | Motivo |
|---|---|---|---|
| FU-01 | Definir mecanismo de comunicación entre servicios y estrategia de datos. | `docs/adr/0002-ipc-y-datos.md` | Necesario para decidir REST, eventos, broker, sagas, retries y consistencia. |
| FU-02 | Diseñar C4 Context. | `docs/diagrams/c4_context.mmd` | Debe mostrar FTGO como sistema, actores, externos y monolito legacy. |
| FU-03 | Diseñar C4 Container. | `docs/diagrams/c4_container.mmd` | Debe reflejar los servicios, bases de datos, API Gateway, broker y protocolos. |
| FU-04 | Definir roadmap incremental de extracción. | No requerido como producto mínimo, pero recomendado. | Ayuda a ordenar qué capacidades salen primero del monolito. |
| FU-05 | Validar observabilidad distribuida. | POC futura. | Necesaria para cumplir NFR-08. |

---

## 10. Trazabilidad con PRD y FSD

| Elemento | Relación con este ADR |
|---|---|
| PRD CAP-03 Order Taking | Debe ser uno de los primeros candidatos a extracción o aislamiento por ser flujo crítico. |
| PRD CAP-04 Kitchen | Se justifica como servicio o contenedor separado por interacción con restaurante. |
| PRD CAP-05 Delivery | Debe escalar y degradar independientemente del flujo de toma de pedidos. |
| PRD CAP-06 Billing & Accounting | Requiere separación por cumplimiento, integración con Stripe y tolerancia a fallos. |
| PRD CAP-07 Notifications | Buen candidato a servicio satélite asíncrono. |
| FSD UC-01 Realizar pedido | Flujo central que atraviesa Order, Billing, Kitchen y Notifications. |
| FSD UC-02 Aceptar/rechazar ticket | Justifica separación de Kitchen/Restaurant Dashboard. |
| FSD UC-03 Asignar courier | Justifica Delivery como capacidad con integración a mapas. |
| FSD UC-04 Procesar pago | Justifica Billing y resiliencia ante Stripe. |
| FSD UC-05 Tracking | Justifica degradación parcial e independencia de Delivery. |
| FSD UC-06 Reasignación courier | Refuerza necesidad de eventos y reglas propias de Delivery. |

---

## 11. Criterios de aceptación del ADR

Este ADR se considera completo porque:

- Presenta el problema arquitectónico y su urgencia.
- Evalúa más de 3 opciones reales.
- Expone pros, contras e impacto en NFRs para cada opción.
- Toma una decisión explícita y justificada.
- Incluye consecuencias positivas y negativas.
- Mantiene trazabilidad con PRD, FSD, brief y libro de Richardson.
- Genera follow-ups claros para ADR 0002 y diagramas C4.

---

## 12. Referencias

- `docs/PRD.md` versión 1.0 aprobada.
- `docs/FSD.md` versión 1.0 aprobada.
- Brief FTGO del examen, Anexo A.
- User stories semilla US-01, US-02 y US-03.
- Richardson, Chris. *Microservices Patterns*. Manning, 2019.
- Repositorio oficial FTGO: `https://github.com/microservices-patterns/ftgo-application`
- Microservices Pattern Language: `https://microservices.io/`
