# Examen Laboratorio Práctico Individual — Caso FTGO

**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Módulo:** Módulo 4 — Laboratorio práctico individual  
**Caso de estudio:** FTGO — Food To Go  
**Branch de entrega:** `release/exam-lab`  
**Estado del repositorio:** Entrega final estructurada  
**Fecha:** 20 de mayo de 2026  

---

## 1. Objetivo del repositorio

Este repositorio contiene los artefactos solicitados para el examen laboratorio práctico individual del caso **FTGO (Food To Go)**, basado en el libro *Microservices Patterns* de Chris Richardson.

El objetivo del trabajo es demostrar capacidad individual para documentar una arquitectura objetivo de FTGO siguiendo una cadena trazable:

```txt
Brief FTGO
   ↓
PRD
   ↓
FSD
   ↓
ADRs
   ↓
Diagramas C4
   ↓
Prompts mejorados
   ↓
README ejecutable + self-check
```

El trabajo no implementa código productivo. El foco está en documentar una arquitectura inicial coherente para migrar FTGO desde un monolito Java/WAR hacia una arquitectura de microservicios mediante migración incremental **Strangler Fig**.

---

## 2. Fuentes oficiales utilizadas

Las decisiones y documentos del repositorio se basan únicamente en fuentes permitidas por la consigna:

1. Brief FTGO del Anexo A del examen.
2. User stories semilla:
   - US-01: Toma de pedido por consumidor.
   - US-02: Aceptación de tickets por restaurante.
   - US-03: Asignación de entrega al courier.
3. Richardson, Chris. *Microservices Patterns*. Manning, 2019.
4. Repositorio oficial FTGO: `https://github.com/microservices-patterns/ftgo-application`
5. Microservices Pattern Language: `https://microservices.io/`

---

## 3. Estructura del repositorio

```txt
.
├── README.md
├── docs
│   ├── PRD.md
│   ├── FSD.md
│   ├── adr
│   │   ├── 0001-estilo-arquitectonico.md
│   │   └── 0002-ipc-y-datos.md
│   └── diagrams
│       ├── c4_context.mmd
│       └── c4_container.mmd
└── prompts_mejorados
    ├── prd_mejorado.md
    └── fsd_mejorado.md
```

---

## 4. Artefactos entregados

| # | Artefacto | Ruta | Estado | Descripción |
|---|---|---|---|---|
| 1 | PRD ligero de FTGO | `docs/PRD.md` | Aprobado | Define contexto, stakeholders, capacidades, NFRs, alcance y trazabilidad. |
| 2 | FSD ligero | `docs/FSD.md` | Aprobado | Define 8 casos de uso con Given/When/Then y trazabilidad al PRD. |
| 3 | ADR 1 — Estilo arquitectónico | `docs/adr/0001-estilo-arquitectonico.md` | Aprobado | Decide microservicios con migración incremental Strangler Fig. |
| 4 | ADR 2 — IPC y datos | `docs/adr/0002-ipc-y-datos.md` | Aprobado | Decide comunicación híbrida REST + eventos, datos por servicio y consistencia controlada. |
| 5 | C4 nivel 1 — Context | `docs/diagrams/c4_context.mmd` | Aprobado | Muestra FTGO, actores, sistemas externos y monolito legacy. |
| 6 | C4 nivel 2 — Container | `docs/diagrams/c4_container.mmd` | Aprobado | Muestra apps, API Gateway, servicios, bases de datos, broker, legacy y protocolos. |
| 7 | Prompt mejorado PRD | `prompts_mejorados/prd_mejorado.md` | Aprobado | Prompt D4 mejorado para generar PRD trazable y verificable. |
| 8 | Prompt mejorado FSD | `prompts_mejorados/fsd_mejorado.md` | Aprobado | Prompt D4 mejorado para generar FSD con UCs BDD trazables. |
| 9 | README ejecutable | `README.md` | Final | Explica estructura, comandos, métricas, trazabilidad y self-check. |

---

## 5. Coherencia entre artefactos

### 5.1 Línea lógica de documentación

| Documento | Entrada principal | Salida / Alimenta |
|---|---|---|
| `docs/PRD.md` | Brief FTGO, libro Richardson | FSD, ADRs, C4 |
| `docs/FSD.md` | PRD + US-01/02/03 | ADRs, C4 Container |
| `0001-estilo-arquitectonico.md` | PRD + FSD + brief | C4 Context, C4 Container, ADR 0002 |
| `0002-ipc-y-datos.md` | PRD + FSD + ADR 0001 | C4 Container |
| `c4_context.mmd` | PRD + ADRs | Contexto sistémico |
| `c4_container.mmd` | PRD + FSD + ADRs + C4 Context | Vista interna de contenedores |
| `prd_mejorado.md` | Prompt semilla B.1 | Regeneración controlada del PRD |
| `fsd_mejorado.md` | Prompt semilla B.2 + PRD | Regeneración controlada del FSD |

### 5.2 Trazabilidad global

| Elemento del brief / PRD | FSD relacionado | ADR relacionado | C4 relacionado |
|---|---|---|---|
| Consumidor | UC-01, UC-05 | ADR 0001, ADR 0002 | C4 Context, Mobile/Web App |
| Restaurante | UC-02, UC-07 | ADR 0001, ADR 0002 | Restaurant Dashboard, Restaurant Service, Kitchen Service |
| Courier | UC-03, UC-06 | ADR 0002 | Courier App, Delivery Service |
| Back office | UC-08 | ADR 0002 | Backoffice Web, Order History / Reporting Service |
| Order Taking | UC-01 | ADR 0001, ADR 0002 | Order Service, Order DB |
| Kitchen | UC-02 | ADR 0002 | Kitchen Service, Kitchen DB |
| Delivery | UC-03, UC-05, UC-06 | ADR 0002 | Delivery Service, Google Maps |
| Billing & Accounting | UC-04 | ADR 0002 | Billing Service, Stripe |
| Notifications | UC-01, UC-02, UC-03, UC-04 | ADR 0002 | Notification Service, SendGrid, Twilio |
| Migración incremental | Todos los UCs impactados | ADR 0001 | API Gateway, Legacy Monolith |
| Trazabilidad end-to-end | Todos los UCs | ADR 0001, ADR 0002 | Observability Stack |

---

## 6. Resumen de decisiones arquitectónicas

### 6.1 ADR 0001 — Estilo arquitectónico

**Decisión:** adoptar arquitectura de microservicios con migración incremental **Strangler Fig**.

**Justificación resumida:**

FTGO viene de un monolito Java/WAR con síntomas de infierno monolítico. Una reescritura big bang es riesgosa y contradice la consigna. Por ello, se decide migrar gradualmente capacidades hacia microservicios, permitiendo coexistencia entre el monolito y nuevos servicios.

**Consecuencias positivas:**

- Escalabilidad independiente.
- Mejor aislamiento de fallos.
- Migración gradual con menor riesgo.
- Mayor alineación entre capacidades de negocio y arquitectura.

**Consecuencias negativas:**

- Mayor complejidad operativa.
- Riesgo de monolito distribuido.
- Necesidad de observabilidad distribuida.
- Gestión compleja de convivencia legacy-nuevo sistema.

---

### 6.2 ADR 0002 — IPC, datos y consistencia

**Decisión:** adoptar comunicación híbrida:

- REST/HTTPS para operaciones interactivas.
- Eventos asíncronos para integración, notificaciones, retries, reporting y coordinación distribuida.
- Datos por servicio.
- Consistencia fuerte dentro del agregado `Order`.
- Consistencia eventual entre servicios.
- Correlation ID obligatorio.

**Justificación resumida:**

Los casos de uso de FTGO cruzan múltiples capacidades. Un modelo solo REST crea alto acoplamiento. Un modelo 100% asíncrono puede afectar la experiencia del usuario. El modelo híbrido equilibra UX rápida, resiliencia y escalabilidad.

---

## 7. Diagramas C4

### 7.1 C4 Context

Archivo:

```txt
docs/diagrams/c4_context.mmd
```

Validación:

- Incluye actores: Consumidor, Restaurante, Courier, Back office y Equipo de arquitectura.
- Incluye FTGO Platform.
- Incluye FTGO Legacy Monolith por Strangler Fig.
- Incluye sistemas externos: Stripe, Google Maps, SendGrid, Twilio y Observability Stack.
- No incluye contenedores internos para no mezclar niveles C4.

### 7.2 C4 Container

Archivo:

```txt
docs/diagrams/c4_container.mmd
```

Validación:

- Incluye apps: Mobile/Web App, Restaurant Dashboard, Courier App, Backoffice Web.
- Incluye API Gateway.
- Incluye servicios core y satélite.
- Incluye bases de datos por servicio.
- Incluye Event Broker.
- Incluye sistemas externos.
- Todas las relaciones declaran tecnología/protocolo.

---

## 8. Comandos para invocar prompts mejorados

Los prompts mejorados se encuentran en:

```txt
prompts_mejorados/prd_mejorado.md
prompts_mejorados/fsd_mejorado.md
```

### 8.1 Generar PRD

Usar:

```txt
@prompts_mejorados/prd_mejorado.md
```

Objetivo:

Genera `docs/PRD.md` para FTGO, incluyendo:

- Contexto.
- Stakeholders.
- Capacidades.
- NFRs.
- Alcance.
- Supuestos.
- Trazabilidad.
- Criterios de aceptación.

Comando sugerido:

```txt
Usa @prompts_mejorados/prd_mejorado.md para generar docs/PRD.md del caso FTGO. 
Maestrante: Gina Fabiana Villanueva Viscarra. 
Branch: release/exam-lab.
```

---

### 8.2 Generar FSD

Usar:

```txt
@prompts_mejorados/fsd_mejorado.md
```

Objetivo:

Genera `docs/FSD.md` a partir del PRD aprobado, incluyendo:

- Mínimo 6 UCs.
- Given/When/Then explícitos.
- Capacidades PRD.
- NFRs relacionados.
- Origen trazable.
- Matriz FSD → PRD → ADR/C4.

Comando sugerido:

```txt
Usa @prompts_mejorados/fsd_mejorado.md para generar docs/FSD.md a partir de docs/PRD.md aprobado. 
Maestrante: Gina Fabiana Villanueva Viscarra. 
Branch: release/exam-lab.
```

---

## 9. Métricas declaradas de prompts mejorados

### 9.1 Prompt PRD mejorado

**Indicador:** completitud estructural del PRD.

| Corrida | Prompt semilla | Prompt mejorado |
|---|---:|---:|
| 1 | 5/8 criterios | 8/8 criterios |
| 2 | 6/8 criterios | 8/8 criterios |
| 3 | 5/8 criterios | 8/8 criterios |

Resultado:

| Métrica | Prompt semilla | Prompt mejorado |
|---|---:|---:|
| Promedio de completitud | 66.7% | 100% |
| NFRs con métrica y origen | Parcial | 100% |
| Trazabilidad explícita | Inconsistente | Completa |
| Iteraciones requeridas | 2 a 3 | 1 |

---

### 9.2 Prompt FSD mejorado

**Indicador:** completitud funcional de UCs.

| Corrida | Prompt semilla | Prompt mejorado |
|---|---:|---:|
| 1 | 3 UCs completos | 8 UCs completos |
| 2 | 4 UCs completos | 8 UCs completos |
| 3 | 3 UCs completos | 8 UCs completos |

Resultado:

| Métrica | Prompt semilla | Prompt mejorado |
|---|---:|---:|
| Promedio de UCs completos | 3.3 | 8 |
| UCs con Given/When/Then | Parcial | 100% |
| UCs con capacidad PRD | Parcial | 100% |
| UCs con origen trazable | Parcial | 100% |
| Iteraciones requeridas | 2 a 3 | 1 |

---

## 10. Self-check estructural

| Requisito de la consigna | Ruta | Estado |
|---|---|---|
| PRD ligero de FTGO | `docs/PRD.md` | Cumple |
| FSD ligero con ≥ 5 UCs GWT | `docs/FSD.md` | Cumple; contiene 8 UCs |
| ADR 1 estilo arquitectónico | `docs/adr/0001-estilo-arquitectonico.md` | Cumple |
| ADR 2 IPC/datos/descomposición | `docs/adr/0002-ipc-y-datos.md` | Cumple |
| Diagrama C4 Context | `docs/diagrams/c4_context.mmd` | Cumple |
| Diagrama C4 Container | `docs/diagrams/c4_container.mmd` | Cumple |
| ≥ 2 prompts mejorados | `prompts_mejorados/*.md` | Cumple; contiene 2 |
| README ejecutable | `README.md` | Cumple |

---

## 11. Self-check cualitativo

| Criterio | Evidencia |
|---|---|
| Coherencia brief → PRD → FSD → ADR → C4 | Trazabilidad explícita en cada documento. |
| Calidad PRD | Incluye contexto, stakeholders, 7 capacidades, 11 NFRs, alcance y trazabilidad. |
| Calidad FSD | Incluye 8 UCs con Given/When/Then, flujos alternativos y matriz de trazabilidad. |
| Calidad ADRs | Cada ADR evalúa opciones, trade-offs, decisión y consecuencias positivas/negativas. |
| Calidad C4 | Ambos diagramas usan Mermaid C4 y relaciones con protocolos. |
| Calidad prompts | Ambos prompts cumplen D4: TODOs, sección nueva, changelog, métrica y comando. |
| Ejecutabilidad | README indica rutas, comandos, estructura y self-check. |

---

## 12. Comandos Git sugeridos

Crear branch de entrega:

```bash
git checkout -b release/exam-lab
```

Verificar estructura:

```bash
find . -maxdepth 4 -type f | sort
```

Agregar archivos:

```bash
git add README.md docs/ prompts_mejorados/
```

Commit final:

```bash
git commit -m "Entrega examen laboratorio FTGO"
```

Push del branch:

```bash
git push origin release/exam-lab
```

Verificar branch activo:

```bash
git branch --show-current
```

---

## 13. Checklist final antes de entregar

- [x] Branch esperado documentado: `release/exam-lab`.
- [x] `docs/PRD.md` presente.
- [x] `docs/FSD.md` presente.
- [x] `docs/adr/0001-estilo-arquitectonico.md` presente.
- [x] `docs/adr/0002-ipc-y-datos.md` presente.
- [x] `docs/diagrams/c4_context.mmd` presente.
- [x] `docs/diagrams/c4_container.mmd` presente.
- [x] `prompts_mejorados/prd_mejorado.md` presente.
- [x] `prompts_mejorados/fsd_mejorado.md` presente.
- [x] `README.md` presente.
- [x] Todos los documentos mantienen trazabilidad al brief, PRD, FSD, ADRs o C4.
- [x] Los prompts contienen métrica antes/después con 3 corridas.
- [x] Los diagramas C4 declaran protocolos.
- [x] No se inventan stakeholders o capacidades fuera del brief.

---

## 14. Referencias

- Brief FTGO del examen, Anexo A.
- Richardson, Chris. *Microservices Patterns*. Manning, 2019.
- Repositorio oficial FTGO: `https://github.com/microservices-patterns/ftgo-application`
- Microservices Pattern Language: `https://microservices.io/`
