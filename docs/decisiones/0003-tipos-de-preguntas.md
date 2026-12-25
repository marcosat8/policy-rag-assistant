# ADR 0003 — Tipos de preguntas que debe responder el asistente

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

Con los empleados como usuarios (ADR 0002), el tipo de preguntas condiciona la
dificultad de la recuperación y de la generación: encontrar un dato, devolver un
procedimiento completo o combinar varias políticas son problemas distintos.
Algunas preguntas no pueden responderse en absoluto a partir de las políticas.

## Alternativas consideradas

- **Un dato de una sola política** — «¿Cuántos días de vacaciones tengo al
  año?». Lo responde un solo fragmento. Dificultad baja.
- **Procedimientos paso a paso** — «¿Cómo solicito el reembolso de un gasto?».
  Hay que devolver la secuencia completa e intacta; la fragmentación
  (*chunking*) no debe partirla. Media.
- **Combinación de varias políticas** — «Si teletrabajo desde otra provincia,
  ¿qué gastos se cubren?». Necesita fragmentos de 2 o más documentos y razonar
  entre ellos; mayor riesgo de alucinación, y cada parte debe citarse. Alta.
- **Casos personales** — «¿Cuántos días me quedan?». Necesita datos del empleado
  que las políticas no contienen (integración con el sistema de RR. HH.). Fuera
  de RAG.

## Decisión

El asistente responde a **datos concretos, procedimientos paso a paso y
preguntas que combinan varias políticas**. Las preguntas sobre casos personales
quedan fuera del alcance.

## Consecuencias

- La fragmentación debe mantener enteros los procedimientos (se decide más
  adelante, en la fase de tecnología).
- La recuperación debe poder devolver fragmentos de varios documentos, y las
  respuestas deben citar todas las fuentes que combinan.
- Las preguntas sobre casos personales no se responden a partir de las
  políticas; cómo las trata el asistente (abstenerse y remitir a RR. HH., u otra
  forma) forma parte de la decisión sobre anti-alucinación.
