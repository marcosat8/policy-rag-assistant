# ADR 0004 — Qué significa «tiempo real»

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto
- Enmendada: 2026-12-20 — ejemplo de las vacaciones adaptado a España (ADR 0019);
  registrado inicialmente como de 14 a 15 días.

## Contexto

El objetivo del proyecto dice que el asistente «responde en tiempo real». Esa
expresión abarca dos propiedades independientes que se diseñan de forma
distinta:

1. **Actualidad de los datos** — cuánto tarda un cambio de una política en el
   repositorio de documentos en reflejarse en las respuestas (p. ej., que los
   días de vacaciones pasen de 22 a 23 días laborables en una nueva versión de
   los documentos, el escenario `v2`).
2. **Velocidad de respuesta** — cuánto espera un empleado entre preguntar y leer
   la respuesta.

Las políticas de la empresa cambian pocas veces (unas cuantas veces al año),
pero responder a partir de una política desactualizada sale caro, porque los
empleados actúan según ella.

## Alternativas consideradas

Actualidad:

- **Instantánea (consultar el repositorio en cada pregunta)** — siempre al día,
  pero lenta, depende de que el repositorio esté disponible y es difícil buscar
  en todos los documentos en el momento de la pregunta.
- **Minutos (comprobar si hay cambios cada pocos minutos)** — casi en directo;
  requiere una detección de cambios eficiente.
- **Diaria, más activación manual** — hasta 24 h de retraso; sencilla; se puede
  mostrar al usuario la fecha de los datos.
- **Solo manual** — la más sencilla, pero se queda desactualizada si nadie se
  acuerda de actualizar.

Velocidad de respuesta:

- **Texto progresivo** — las palabras aparecen a medida que se generan; la
  primera, en segundos, aunque la respuesta completa tarde más.
- **Respuesta completa en menos de ~5 s** — exige un modelo muy rápido o una API
  externa.
- **Hasta ~30 s** — espera apreciable; deja margen para comprobar antes la
  respuesta.
- **Minutos** — experiencia de tique de soporte, no de chat.

## Decisión

- **Actualidad: actualización diaria más activación manual.** Una vez al día se
  revisa el repositorio en busca de documentos modificados, un administrador
  puede forzar una actualización en cualquier momento y cada respuesta muestra
  cuándo se actualizaron sus datos por última vez.
- **Velocidad de respuesta: texto progresivo.** La respuesta se muestra a medida
  que se genera, y las primeras palabras aparecen en cuestión de segundos.

## Consecuencias

- Las respuestas pueden ir hasta 24 h por detrás del repositorio; mostrar la
  fecha de los datos hace visible ese retraso en lugar de ocultarlo.
- Hacen falta dos formas de iniciar una actualización: una programación diaria y
  una acción manual restringida a los administradores (quién es administrador
  pasa a formar parte de la decisión de control de acceso derivada de la
  ADR 0002).
- El texto progresivo condiciona la interfaz: la respuesta debe poder mostrarse
  antes de estar completa. Cómo se combina esto con las comprobaciones
  anti-alucinación (que pueden necesitar la respuesta completa) forma parte de la
  decisión sobre anti-alucinación.
