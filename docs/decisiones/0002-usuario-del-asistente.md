# ADR 0002 — Quién es el usuario del asistente

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

La fase 0 (planteamiento del problema) empieza por el usuario, porque condiciona
casi todas las decisiones posteriores: qué políticas puede leer el asistente
(solo documentos públicos, o también documentos internos), qué preguntas recibe
y qué significa «trazabilidad» (citar una fuente frente a demostrar qué versión
de la política estaba en vigor).

## Alternativas consideradas

- **A. Empleados de Acme** — asistente interno de RR. HH. y políticas
  (vacaciones, teletrabajo, gastos). Flujo RAG completo más control de acceso:
  la recuperación debe filtrarse según quién pregunta. Dificultad media.
- **B. Clientes / público** — solo políticas públicas (envíos, devoluciones). Sin
  permisos; tono más estricto y mayor coste de una respuesta pública errónea.
  Dificultad mínima.
- **C. Equipo de RR. HH. / cumplimiento normativo** — enfoque de auditoría: qué
  versión de la política estaba en vigor en una fecha y qué cambió. El
  versionado afecta a la ingesta, al almacenamiento y a las respuestas.
  Dificultad máxima.
- **A + C** — la más completa, pero amplía el alcance; descartada para aprender
  bien un solo eje.

## Decisión

**A. Empleados de Acme.** El asistente responde a las preguntas de los empleados
sobre las políticas de la empresa.

## Consecuencias

- Los documentos internos entran en el alcance, por lo que una decisión
  posterior debe definir el control de acceso: cómo se identifica a los usuarios
  y cómo se filtra la recuperación.
- El versionado de políticas y la auditoría (opción C) quedan fuera del alcance
  por ahora; pueden añadirse más adelante como una fase aparte mediante una
  nueva ADR.
