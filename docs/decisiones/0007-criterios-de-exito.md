# ADR 0007 — Criterios de éxito y conjunto de evaluación

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto
- Enmendada: 2026-12-20 — cifras de vacaciones adaptadas a España (ADR 0019);
  registradas inicialmente como de 14 a 15 días.

## Contexto

Sin criterios de éxito, «funciona» es una opinión. La práctica habitual es un
conjunto de evaluación: preguntas con respuestas correctas conocidas, que se
ejecutan contra el asistente para medirlo, de modo que pueda demostrarse si cada
cambio mejora o empeora la calidad. Para apoyarlo, los documentos de política se
escriben primero, como paso de preparación: políticas con datos concretos y un
escenario `v2` (una nueva versión de los documentos) que cambia los días de
vacaciones de 22 a 23 días laborables, añade una política y elimina otra.

## Alternativas consideradas

Elaboración de las preguntas de evaluación:

- **Escritas por el responsable del proyecto (~30 preguntas)** — lo más
  realista; lleva mucho tiempo.
- **Generadas por una IA y revisadas por el responsable del proyecto** — más
  rápido; riesgo de preguntas que copian la redacción de la política y son
  demasiado fáciles.
- **Mixto** — una IA genera el conjunto base; el responsable del proyecto
  escribe a mano los casos difíciles.

Qué medir (cualquier combinación):

- Respuestas correctas y bien citadas.
- Abstención correcta.
- Detección de cambios tras la actualización a `v2`.
- Velocidad: tiempo hasta que se muestra la primera frase verificada.

## Decisión

- **Conjunto de evaluación mixto.** Una IA genera un conjunto base de preguntas
  a partir de las políticas, revisado por el responsable del proyecto; el
  responsable escribe a mano los casos difíciles: preguntas que combinan varias
  políticas, preguntas sin respuesta en las políticas (incluidos los casos
  personales) y preguntas formuladas con palabras distintas de las del texto de
  la política.
- **Se miden cuatro cosas:**
  1. **Corrección y cita** — la respuesta indica el dato correcto y su cita lo
     respalda de verdad (ADR 0005, 0006).
  2. **Abstención** — el asistente se abstiene cuando la respuesta no está en las
     políticas, y no se abstiene cuando sí está.
  3. **Detección de cambios** — tras actualizar a `v2`, las respuestas reflejan
     los datos nuevos (23 días laborables de vacaciones, la nueva política de
     IA) y nunca citan la política eliminada (ADR 0004).
  4. **Velocidad** — tiempo hasta que se muestra la primera frase verificada
     (ADR 0004, 0005).

## Consecuencias

- Cada pregunta de evaluación necesita su resultado esperado: el dato y la
  fuente correctos, o «abstenerse».
- El conjunto de evaluación debe cubrir las dos versiones de los documentos
  (base y `v2`).
- Todavía no se fijan objetivos numéricos para cada medida; se fijan en la fase
  de restricciones o tras una primera medición de referencia.
