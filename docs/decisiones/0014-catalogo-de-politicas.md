# ADR 0014 — Catálogo de políticas de Acme Logística

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

Los documentos de política se redactan para este proyecto (ADR 0012), y
redactarlos va antes que el conjunto de evaluación (ADR 0011). El conjunto de
políticas determina sobre qué preguntas se puede probar el asistente, así que
cada política debe ganarse su sitio aportando al menos uno de los casos que
exigen las decisiones anteriores:

- datos concretos y procedimientos paso a paso (ADR 0003);
- preguntas que combinan varias políticas (ADR 0003);
- documentos internos que solo puede leer un rol autorizado (ADR 0009);
- cambios de `v2`: un dato modificado, una política añadida, una política
  retirada (ADR 0007, ADR 0012).

El proyecto debe seguir siendo lo bastante ligero para un ordenador personal
(ADR 0008), así que el catálogo debe ser lo bastante grande para preguntas entre
políticas, pero lo bastante pequeño para redactarlo y mantenerlo a mano.

## Alternativas consideradas

Políticas candidatas, por área:

- **Personas y RR. HH.** — vacaciones y permisos; teletrabajo/trabajo híbrido;
  jornada, asistencia y horas extraordinarias; retribución y bandas salariales;
  formación y desarrollo; incorporación/salida.
- **Dinero** — gastos y dietas; viajes de trabajo; compras y límites de
  aprobación.
- **Conducta y cumplimiento normativo** — código de conducta; canal de
  denuncias; acoso y discriminación.
- **Seguridad y tecnología** — uso aceptable de sistemas y equipos; seguridad de
  la información y contraseñas; protección de datos personales.
- **Propias de la logística** — seguridad y salud en el almacén; uso de los
  vehículos de la flota.

Tamaño del catálogo:

- **Menos de 6 políticas** — poco que redactar; casi ninguna pregunta entre
  políticas.
- **De 8 a 10 políticas** — suficientes referencias cruzadas y procedimientos;
  manejable.
- **Más de 12 políticas** — la evaluación más rica; mucho texto que redactar y
  mantener coherente.

## Decisión

**Acme Logística tiene nueve políticas:**

| # | Política | Papel principal en la evaluación |
|---|----------|----------------------------------|
| 1 | Vacaciones y permisos | Datos concretos; candidata para `v2` |
| 2 | Teletrabajo y trabajo híbrido | Entre políticas (gastos, seguridad de la información) |
| 3 | Retribución y bandas salariales | Documento interno (bandas salariales, no salarios individuales) |
| 4 | Formación y desarrollo | Procedimiento; entre políticas (gastos) |
| 5 | Gastos y dietas | Procedimiento numerado; centro de las referencias cruzadas |
| 6 | Viajes de trabajo | Entre políticas (gastos) |
| 7 | Código de conducta | Entre políticas (regalos, conflictos de intereses) |
| 8 | Seguridad de la información y contraseñas | Procedimiento (comunicación de incidentes) |
| 9 | Seguridad y salud en el almacén | Procedimiento; da a Acme su identidad logística |

## Consecuencias

- Con solo dos roles (empleado y administrador, ADR 0009), «interno» significa
  que solo lo pueden leer los administradores. Un rol intermedio (por ejemplo,
  un mando) necesitaría una nueva ADR que modifique la ADR 0009.
- Quedan pendientes, como decisiones separadas antes de redactar los
  documentos:
  - qué políticas son públicas y cuáles internas;
  - qué políticas son PDF y cuáles Word;
  - el escenario `v2`: qué dato cambia, qué política se añade y cuál se retira
    (una política añadida puede salir de las candidatas descartadas arriba);
  - las referencias cruzadas entre políticas.
- Los códigos de política (usados como metadatos del documento, ADR 0006) se
  asignan cuando se redacten los documentos.
