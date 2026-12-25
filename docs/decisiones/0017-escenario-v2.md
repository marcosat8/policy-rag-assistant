# ADR 0017 — El escenario `v2`

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto
- Enmendada: 2026-12-20 — cifras de vacaciones adaptadas a España (ADR 0019);
  primero se registró como de 14 a 15 días. También se enmienda: Formación y
  desarrollo no queda sin cambios; su referencia a viajes cambia en `v2`
  (ADR 0018).

## Contexto

El escenario `v2` es una nueva versión de los documentos del repositorio
(ADR 0012), que se usa para medir la detección de cambios (ADR 0007): tras la
actualización, las respuestas deben reflejar los nuevos datos y no citar nunca
una política retirada.

Una parte ya la fijó la ADR 0007:

- un dato modificado: los días de vacaciones pasan de 22 a 23 días laborables (Vacaciones y permisos, PDF);
- una política añadida: una nueva política de uso de la IA.

Quedaban pendientes qué política se retira, el formato de la política de IA y
los posibles cambios adicionales. Además, la ADR 0012 exige cambios de `v2` en
ambos formatos, y la parte fijada solo toca PDF.

## Alternativas consideradas

Política retirada:

- **A. Viajes de trabajo se integra en Gastos** (ambas en Word) — las normas de
  viajes pasan a Gastos `v2`. La respuesta sigue siendo la misma, pero cambia su
  fuente, así que citar la política retirada es un error aunque el dato sea
  correcto.
- **B. Se suprime Formación** (Word) — lo más sencillo; prueba la abstención
  tras la actualización.
- **C. Se retira Teletrabajo** (Word) — prueba la abstención, pero Seguridad de
  la información remite a teletrabajo y también habría que actualizarla.

Formato de la política de uso de la IA:

- **PDF** — una política formal y aprobada, coherente con la ADR 0016.
- **Word** — la trata como una política operativa.

Cambios adicionales (cualquier combinación):

- **Importe de una dieta** — un cambio dentro de una tabla de un documento Word
  (Gastos).
- **Revisión de las bandas salariales** — un cambio en un documento PDF
  restringido (Retribución).
- **Ninguno**.

## Decisión

El escenario `v2` contiene estos cambios:

| # | Cambio | Documento | Formato | Acceso |
|---|--------|-----------|---------|--------|
| 1 | Los días de vacaciones pasan de 22 a 23 días laborables | Vacaciones y permisos | PDF | General |
| 2 | Se añade una nueva política de uso de la IA | Uso de la IA (nueva) | PDF | General |
| 3 | Se retira Viajes de trabajo; sus normas pasan a Gastos | Viajes de trabajo → Gastos y dietas | Word | General |
| 4 | Cambia el importe de una dieta en la tabla de dietas | Gastos y dietas | Word | General |
| 5 | Se revisan las bandas salariales | Retribución y bandas salariales | PDF | Restringido |

Documentos que `v2` no modifica: Teletrabajo y trabajo híbrido, Anexo de gastos (5a), Código de conducta, Seguridad de la información, Seguridad
y salud en el almacén.

## Consecuencias

- `v2` tiene diez documentos: sale Viajes de trabajo y entra Uso de la IA.
- Gastos `v2` recoge tanto las normas de viajes integradas como el nuevo
  importe de la dieta; no debe citar la política de viajes retirada ni depender
  de ella.
- Cualquier otro documento que remita a Viajes de trabajo en la versión base
  debe remitir a Gastos en `v2` (se resuelve con las referencias cruzadas).
- El conjunto de evaluación necesita preguntas de `v2` para cada cambio:
  - los nuevos días de vacaciones y el nuevo importe de la dieta (datos
    modificados, uno en un texto PDF y otro en una tabla Word);
  - preguntas sobre el uso de la IA, que deben ser abstenciones antes de `v2` y
    responderse después;
  - preguntas sobre viajes, respondidas antes de `v2` citando Viajes de trabajo
    y después de `v2` citando Gastos, nunca Viajes de trabajo;
  - preguntas sobre bandas salariales: los administradores obtienen las bandas
    revisadas; los empleados no obtienen ni las antiguas ni las nuevas.
- El repositorio debe conservar el historial de versiones de cada documento
  (ADR 0012), para que la retirada y la sustitución sean visibles para la
  actualización diaria (ADR 0004).
- Lo que cambia son la tabla de dietas y la tabla de bandas salariales, así que
  la lectura de tablas se prueba a través de un cambio de versión en ambos
  formatos.
