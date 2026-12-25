# ADR 0010 — Estrategia de entrega

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

La fase 0 fijó un alcance ambicioso (preguntas sobre varias políticas,
verificación por frase, trazas completas) y la ADR 0008 fija el tiempo
disponible en unas 20 horas por semana (registrado inicialmente como unas pocas
horas por semana). El orden en que se construye el sistema decide cuándo es
utilizable por primera vez y cuándo se descubren los problemas.

## Alternativas consideradas

- **De extremo a extremo primero** — una versión mínima que cubre todo el
  recorrido (leer los documentos, buscar, responder con una cita) y después se
  añaden capas (verificación por frase, inicio de sesión, trazas); algo
  utilizable pronto.
- **Componente a componente, completo** — cada parte se termina antes de empezar
  la siguiente; nada es utilizable hasta el final.
- **Recortar el alcance ahora** — reabrir decisiones de la fase 0 (p. ej.,
  comprobar al final en lugar de frase a frase) para ajustarse a menos tiempo.

## Decisión

**Componente a componente, completo.** Cada componente se diseña, se construye y
se prueba por completo antes de empezar el siguiente.

## Consecuencias

- El asistente no es utilizable de extremo a extremo hasta que se termina el
  último componente; con unas 20 horas por semana, se prevé que esto lleve de
  unas semanas a unos pocos meses.
- Los problemas que solo aparecen cuando los componentes trabajan juntos (p. ej.,
  texto extraído en una forma que la búsqueda maneja mal) se descubren tarde.
  Para limitarlo, cada componente debe definir los datos exactos que entrega al
  siguiente y probarse contra ese contrato.
- El conjunto de evaluación (ADR 0007) solo puede medir el asistente completo al
  final; entretanto, cada componente necesita sus propias comprobaciones.
- El orden de los componentes debe decidirse explícitamente antes de empezar a
  construir.
