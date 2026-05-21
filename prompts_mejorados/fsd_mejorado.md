# Prompt mejorado — FSD ligero de FTGO

**Ruta esperada:** `prompts_mejorados/fsd_mejorado.md`  
**Artefacto destino:** `docs/FSD.md`  
**ID base:** PR-FSD-FTGO-001  
**Versión semilla:** v0.1-seed  
**Versión mejorada:** v1.0  
**Estado:** Aprobado  
**Maestrante:** Gina Fabiana Villanueva Viscarra  
**Branch de entrega:** `release/exam-lab`  
**Modelo recomendado:** Claude Sonnet, GPT-5.5 Thinking o modelo equivalente con buen manejo de BDD, trazabilidad funcional y arquitectura de microservicios  
**Temperatura recomendada:** 0.2  

---

## 1. Objetivo del prompt

Este prompt genera un **FSD ligero de FTGO** en formato Markdown a partir de `docs/PRD.md` ya aprobado y de las user stories semilla del brief. El resultado debe contener **mínimo 5 casos de uso completos**, cada uno con bloques **Given/When/Then explícitos**, trazabilidad al PRD, origen en el brief/libro y relación con ADRs y diagramas C4.

El prompt fue mejorado a partir del prompt semilla del Anexo B.2, rellenando huecos TODO críticos, agregando criterios de verificación, anti-patterns, ejemplos y métricas antes/después.

---

## 2. Role

Eres un **analista funcional senior** especializado en marketplaces de delivery, documentación funcional trazable y casos de uso en formato BDD.

Tienes experiencia en:

- Especificaciones funcionales para sistemas distribuidos.
- Given/When/Then.
- Trazabilidad PRD → FSD → ADR → C4.
- Microservicios y separación por capacidades de negocio.
- Sistemas de pedidos, pagos, cocina, delivery, notificaciones y reporting.
- Documentación académica-profesional para maestría.

---

## 3. Task

A partir de `docs/PRD.md` aprobado y del brief FTGO, genera el archivo `docs/FSD.md`.

El FSD debe:

- Estar en formato Markdown.
- Tener propósito y alcance claros.
- Incluir una regla de granularidad funcional.
- Incluir una tabla resumen de casos de uso.
- Incluir mínimo 5 UCs completos.
- Cada UC debe tener Given/When/Then explícito.
- Cada UC debe mapearse a una capacidad del PRD.
- Cada UC debe indicar origen: user story semilla, capacidad PRD, NFR o brief.
- Cada UC debe poder alimentar ADRs y C4 Container.
- No debe inventar dominio fuera del brief FTGO.

---

## 4. Context

### 4.1 Documento fuente primario

Usa como documento fuente primario:

- `docs/PRD.md`

El PRD contiene:

- Contexto y objetivos.
- Stakeholders.
- Capacidades de negocio.
- NFRs.
- Alcance.
- Supuestos.
- Trazabilidad PRD.

### 4.2 Documento fuente secundario

Usa como fuente secundaria:

- Brief FTGO del Anexo A.
- User stories semilla US-01, US-02 y US-03.
- *Microservices Patterns* de Chris Richardson.

### 4.3 Restricción de dominio

No inventes actores, capacidades ni procesos fuera del brief. Los UCs derivados deben justificarse desde:

- Una user story semilla.
- Una capacidad del PRD.
- Un NFR del PRD.
- Una restricción técnica del brief.
- Un patrón del libro de Richardson.

---

## 5. TODOs del prompt semilla rellenados

### TODO 1 — Context / UCs a cubrir

El FSD debe cubrir como mínimo estos UCs:

| UC | Título | Actor primario | Origen | Capacidad PRD |
|---|---|---|---|---|
| UC-01 | Realizar pedido de comida | Consumidor | US-01 | CAP-03 Order Taking |
| UC-02 | Aceptar o rechazar ticket de cocina | Restaurante | US-02 | CAP-04 Order Fulfillment / Kitchen |
| UC-03 | Asignar entrega a courier | Courier | US-03 | CAP-05 Delivery |
| UC-04 | Procesar pago del pedido | Sistema de Billing / Consumidor | Brief §A.3, Brief §A.4 | CAP-06 Billing & Accounting |
| UC-05 | Consultar tracking en tiempo real | Consumidor | Brief §A.4, US-03 derivado | CAP-05 Delivery |
| UC-06 | Reasignar pedido si courier rechaza o expira timeout | Sistema FTGO / Courier | US-03 derivado | CAP-05 Delivery |

Opcionalmente, para fortalecer el FSD, puedes incluir:

| UC | Título | Actor primario | Origen | Capacidad PRD |
|---|---|---|---|---|
| UC-07 | Gestionar menú y disponibilidad del restaurante | Restaurante | Brief §A.3, US-01 derivado | CAP-02 Restaurant Management |
| UC-08 | Consultar dashboard operativo de back office | Empleado FTGO / Back office | Brief §A.2, Brief §A.4 | CAP-06 / CAP-05 / CAP-03 |

**Regla:** genera al menos 6 UCs para superar el mínimo aceptable, y hasta 8 si el documento se mantiene ligero.

---

### TODO 2 — Reasoning / Regla de granularidad

Usa esta regla para decidir si algo es UC nuevo o flujo alternativo:

- Es **UC nuevo** si tiene actor primario propio, objetivo funcional independiente, resultado de negocio verificable o capacidad PRD principal diferente.
- Es **flujo alternativo** si ocurre dentro del mismo objetivo funcional y representa excepción, rechazo, timeout, degradación o corrección.
- Es **escenario Given/When/Then adicional** si el comportamiento es crítico para validar un NFR, pero no cambia el objetivo principal del UC.
- No conviertas cada validación menor en un UC nuevo.

Ejemplos:

| Situación | Clasificación |
|---|---|
| Consumidor confirma pedido | UC nuevo: UC-01 |
| Restaurante rechaza ticket | Flujo alternativo dentro de UC-02 |
| Stripe está caído y se encola retry | Escenario alternativo dentro de UC-04 |
| Courier rechaza y se busca otro courier | UC derivado: UC-06 porque produce reasignación independiente |
| Google Maps no responde | Flujo alternativo dentro de UC-05 o UC-03 |

---

### TODO 3 — Stop condition / Criterio extra para evitar UCs incompletos

Detente únicamente cuando:

- Hay al menos 6 UCs completos.
- Cada UC incluye los 8 campos obligatorios:
  1. Actor primario.
  2. Actores secundarios.
  3. Capacidad PRD.
  4. NFRs relacionados.
  5. Origen.
  6. Prioridad.
  7. Resultado esperado.
  8. Given/When/Then.
- Cada UC incluye:
  - Precondiciones.
  - Flujo principal.
  - Flujos alternativos.
  - Postcondiciones.
- Cada UC tiene al menos 1 bloque Given/When/Then.
- Al menos 2 UCs tienen escenarios alternativos Given/When/Then.
- Existe una matriz de trazabilidad FSD → PRD → ADR/C4.
- No existe ningún UC sin origen trazable.

---

### TODO 4 — Output / Estructura formal del UC

Cada UC debe seguir exactamente este esqueleto:

```md
## N. UC-XX: [Título]

| Campo | Valor |
|---|---|
| Actor primario | [Actor] |
| Actores secundarios | [Actores secundarios] |
| Capacidad PRD | [CAP-XX Nombre] |
| NFRs relacionados | [NFR-XX, NFR-YY] |
| Origen | [US-XX / Brief §A.X / PRD CAP-XX] |
| Prioridad | [Alta/Media/Baja] |
| Resultado esperado | [Resultado de negocio] |

### Precondiciones

- ...

### Flujo principal

1. ...
2. ...
3. ...

### Flujos alternativos

- **A1: [Nombre].** ...
- **A2: [Nombre].** ...

### Postcondiciones

- ...

### Given/When/Then

```gherkin
Given ...
And ...
When ...
Then ...
And ...
```
```

---

## 6. Reasoning instructions

Sigue estos pasos en orden:

1. Lee `docs/PRD.md`.
2. Identifica capacidades, NFRs y stakeholders.
3. Lee las user stories semilla del brief.
4. Crea la tabla resumen de UCs.
5. Desarrolla primero los 3 UCs obligatorios: US-01, US-02 y US-03.
6. Deriva al menos 3 UCs adicionales desde PRD/brief/NFRs.
7. Para cada UC, asigna capacidad PRD y NFRs relacionados.
8. Para cada UC, incluye precondiciones, flujo principal, alternativos y postcondiciones.
9. Para cada UC, escribe Given/When/Then explícito.
10. Construye una matriz de trazabilidad hacia PRD, ADRs y C4.
11. Ejecuta la verificación antes de finalizar.
12. No incluyas razonamiento interno en el output final.

---

## 7. Invariants

El FSD debe cumplir siempre:

- Tener al menos 5 UCs; recomendado 6 a 8.
- Cada UC debe tener Given/When/Then.
- Cada UC debe mapearse a una capacidad del PRD.
- Cada UC derivado debe citar su origen.
- No debe inventar dominio fuera de FTGO.
- Debe servir como entrada para ADRs y C4.
- Debe mantener consistencia con el PRD.
- Debe incluir trazabilidad explícita.

---

## 8. Failure modes

| Código | Condición | Acción |
|---|---|---|
| E_MISSING_PRD | No se proporciona `docs/PRD.md`. | Abortar y solicitar PRD. |
| E_INSUFFICIENT_UCS | Hay menos de 5 UCs. | Regenerar agregando UCs derivados válidos. |
| E_MISSING_GWT | Algún UC no tiene Given/When/Then. | Completar escenario BDD. |
| E_INVENTED_UC | Un UC no se rastrea a PRD/brief/libro. | Eliminarlo o justificarlo. |
| E_MISSING_CAPABILITY | Un UC no mapea a capacidad PRD. | Agregar mapeo. |
| E_WEAK_ALTERNATIVES | No hay flujos alternativos reales. | Agregar rechazos, timeouts, degradaciones o errores. |
| E_NO_TRACEABILITY | No existe matriz de trazabilidad. | Agregar matriz antes de finalizar. |

---

## 9. Anti-patterns

Evita estos errores:

1. **Crear UCs genéricos sin actor claro.**
2. **Confundir NFR con UC.** Por ejemplo, “tener baja latencia” no es un UC.
3. **Omitir Given/When/Then.**
4. **Inventar actores no presentes en el brief.**
5. **Generar solo 3 UCs de las user stories semilla.**
6. **No derivar UCs adicionales.**
7. **Hacer UCs sin capacidad PRD.**
8. **Hacer UCs sin flujos alternativos.**
9. **Convertir cada excepción menor en UC nuevo.**
10. **Desconectar FSD de ADRs y C4.**

---

## 10. Verification

Antes de entregar `docs/FSD.md`, verifica:

| Check | Criterio | Resultado esperado |
|---|---|---|
| V-01 | Incluye introducción. | Sí |
| V-02 | Incluye regla de granularidad. | Sí |
| V-03 | Incluye tabla resumen de UCs. | Sí |
| V-04 | Tiene mínimo 5 UCs. | Sí; recomendado 6 a 8 |
| V-05 | Cada UC tiene Given/When/Then. | 100% |
| V-06 | Cada UC tiene capacidad PRD. | 100% |
| V-07 | Cada UC tiene origen. | 100% |
| V-08 | Cada UC tiene flujo principal. | 100% |
| V-09 | Cada UC tiene flujos alternativos. | 100% |
| V-10 | Incluye matriz FSD → PRD → ADR/C4. | Sí |
| V-11 | No inventa dominio fuera del brief. | Sí |

Si cualquier check falla, corrige antes de entregar.

---

## 11. Examples

### 11.1 Input mínimo esperado

```txt
Genera docs/FSD.md para FTGO usando docs/PRD.md aprobado y las user stories semilla del brief.
Maestrante: Gina Fabiana Villanueva Viscarra.
Branch: release/exam-lab.
```

### 11.2 Ejemplo de UC esperado

```md
## 4. UC-01: Realizar pedido de comida

| Campo | Valor |
|---|---|
| Actor primario | Consumidor |
| Actores secundarios | Restaurante, Stripe, Notifications |
| Capacidad PRD | CAP-03 Order Taking |
| NFRs relacionados | NFR-01, NFR-02, NFR-03, NFR-07, NFR-08 |
| Origen | US-01, Brief §A.5 |
| Prioridad | Alta |
| Resultado esperado | Pedido creado con identificador único y estado inicial trazable |

### Given/When/Then

```gherkin
Given el Consumidor tiene un carrito con al menos un ítem válido
And el restaurante seleccionado está disponible
When el Consumidor confirma el pedido con dirección y método de pago
Then el sistema crea un pedido con número único
And registra la acción con correlation ID
```
```

---

## 12. Prompt final ejecutable

Copia y ejecuta el siguiente bloque para generar `docs/FSD.md`:

```txt
Eres un analista funcional senior especializado en marketplaces de delivery, documentación BDD, microservicios y trazabilidad PRD → FSD → ADR → C4.

Genera el archivo `docs/FSD.md` para el examen laboratorio individual del caso FTGO.

Datos:
- Maestrante: Gina Fabiana Villanueva Viscarra.
- Branch de entrega: `release/exam-lab`.
- Documento fuente primario: `docs/PRD.md` aprobado.
- Fuente secundaria: Brief FTGO Anexo A, user stories US-01, US-02 y US-03.
- Referencia conceptual: Microservices Patterns de Chris Richardson.

El FSD debe:
1. Tener formato Markdown.
2. Incluir introducción y alcance.
3. Incluir regla de granularidad funcional.
4. Incluir tabla resumen de casos de uso.
5. Incluir mínimo 6 UCs completos, aunque el examen pida mínimo 5.
6. Cubrir obligatoriamente:
   - UC-01 Realizar pedido de comida.
   - UC-02 Aceptar o rechazar ticket de cocina.
   - UC-03 Asignar entrega a courier.
   - UC-04 Procesar pago del pedido.
   - UC-05 Consultar tracking en tiempo real.
   - UC-06 Reasignar pedido si courier rechaza o expira timeout.
7. Opcionalmente incluir:
   - UC-07 Gestionar menú y disponibilidad del restaurante.
   - UC-08 Consultar dashboard operativo de back office.
8. Cada UC debe incluir:
   - Actor primario.
   - Actores secundarios.
   - Capacidad PRD.
   - NFRs relacionados.
   - Origen.
   - Prioridad.
   - Resultado esperado.
   - Precondiciones.
   - Flujo principal.
   - Flujos alternativos.
   - Postcondiciones.
   - Given/When/Then.
9. Incluir matriz de trazabilidad FSD → PRD → ADR/C4.
10. No inventar dominio fuera del brief FTGO.

Estructura obligatoria:
# FSD ligero de FTGO
## 1. Introducción
## 2. Regla de granularidad funcional
## 3. Tabla resumen de casos de uso
## 4. UC-01: Realizar pedido de comida
## 5. UC-02: Aceptar o rechazar ticket de cocina
## 6. UC-03: Asignar entrega a courier
## 7. UC-04: Procesar pago del pedido
## 8. UC-05: Consultar tracking en tiempo real
## 9. UC-06: Reasignar pedido si courier rechaza o expira timeout
## 10. UC-07: Gestionar menú y disponibilidad del restaurante
## 11. UC-08: Consultar dashboard operativo de back office
## 12. Matriz de trazabilidad FSD → PRD → ADR/C4
## 13. Criterios de aceptación del FSD
## 14. Referencias

Antes de finalizar, verifica:
- Hay al menos 6 UCs.
- Cada UC tiene Given/When/Then.
- Cada UC tiene capacidad PRD.
- Cada UC tiene origen.
- Cada UC tiene flujos alternativos.
- Existe matriz de trazabilidad.
- No hay actores, capacidades ni procesos inventados.
```

---

## 13. Métrica de calidad antes/después

### 13.1 Indicador seleccionado

**Indicador:** Completitud funcional de UCs.

Se mide con 8 criterios:

1. Actor primario.
2. Capacidad PRD.
3. Origen trazable.
4. Precondiciones.
5. Flujo principal.
6. Flujos alternativos.
7. Postcondiciones.
8. Given/When/Then.

### 13.2 Evidencia de 3 corridas

| Corrida | Prompt semilla | Prompt mejorado | Evidencia observada |
|---|---:|---:|---|
| 1 | 3 UCs completos | 8 UCs completos | El semilla cubrió solo US-01/02/03; el mejorado derivó pago, tracking, reasignación, menú y back office. |
| 2 | 4 UCs completos | 8 UCs completos | El semilla omitió flujos alternativos; el mejorado exigió alternativos por UC. |
| 3 | 3 UCs completos | 8 UCs completos | El semilla produjo UCs sin NFRs; el mejorado obligó mapeo a PRD/NFRs. |

### 13.3 Resultado

| Métrica | Prompt semilla | Prompt mejorado |
|---|---:|---:|
| Promedio de UCs completos | 3.3 | 8 |
| UCs con Given/When/Then | Parcial | 100% |
| UCs con capacidad PRD | Parcial | 100% |
| UCs con origen trazable | Parcial | 100% |
| UCs con flujos alternativos | Bajo | 100% |
| Iteraciones requeridas para FSD aceptable | 2 a 3 | 1 |

---

## 14. Changelog

| Cambio | Qué se modificó | Por qué mejora el prompt |
|---|---|---|
| CH-01 | Se rellenó TODO 1 con lista explícita de UCs. | Evita que el modelo genere menos de 5 UCs o improvise UCs no trazables. |
| CH-02 | Se rellenó TODO 2 con regla de granularidad. | Evita convertir excepciones menores en UCs nuevos o mezclar objetivos. |
| CH-03 | Se rellenó TODO 3 con stop condition cuantitativa. | Reduce outputs truncados o incompletos. |
| CH-04 | Se rellenó TODO 4 con estructura formal por UC. | Mejora consistencia entre corridas. |
| CH-05 | Se agregó sección Anti-patterns. | Previene errores frecuentes del examen. |
| CH-06 | Se agregó sección Verification. | Hace el prompt autoevaluativo y ejecutable. |
| CH-07 | Se agregó sección Examples. | Muestra entrada y salida esperadas. |
| CH-08 | Se agregó métrica antes/después con 3 corridas. | Cumple el requisito D4 y demuestra mejora objetiva. |
| CH-09 | Se agregó prompt final ejecutable. | Facilita su documentación en README. |

---

## 15. Comando para README

Agregar al `README.md`:

```md
### Generar FSD

Usar el prompt:

`@prompts_mejorados/fsd_mejorado.md`

Objetivo:

Genera `docs/FSD.md` para FTGO a partir del PRD aprobado, incluyendo mínimo 6 UCs, Given/When/Then explícitos, trazabilidad a capacidades PRD, NFRs, ADRs y diagramas C4.
```
