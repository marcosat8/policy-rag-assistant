# ADR 0001 — Forma de trabajo

- Estado: Aceptada
- Fecha: 2026-12-17
- Decidido por: responsable del proyecto
- Enmendada: 2026-12-25 — quién escribe cada componente se decide por
  componente, antes de empezarlo.

## Contexto

Este proyecto se construye con un agente de código de IA. El objetivo no es solo
un sistema que funcione, sino entender cómo se diseña un sistema así: el valor
está en las decisiones y en sus motivos, no solo en el código. Sin un proceso
explícito, el agente tiende a tomar por su cuenta decisiones de arquitectura y
de tecnología, y el razonamiento que las sustenta se pierde.

## Decisión

1. **Proceso.** Para cada decisión, el agente plantea el problema y presenta
   2–4 alternativas con sus ventajas e inconvenientes y una recomendación no
   vinculante; el responsable del proyecto lo debate y decide.
2. **Orden.** Las decisiones van del problema → las restricciones → la
   tecnología. No se elige ninguna tecnología antes del problema y de las
   restricciones que la justifican.
3. **Registro.** Una ADR por decisión en `docs/decisiones/`, con numeración
   correlativa (contexto, alternativas, decisión, consecuencias).
4. **Autoría del código.** Mixta: el agente escribe la estructura inicial y el
   código repetitivo; el responsable del proyecto escribe la lógica clave con
   guía. No hay una línea fija entre ambos: antes de empezar cada componente, el
   agente pregunta al responsable del proyecto quién lo escribe.

## Alternativas consideradas

- El agente decide e implementa todo: descartada, el responsable del proyecto no
  sería dueño del diseño ni lo entendería.
- Un único registro de decisiones / ningún registro escrito: descartada, las ADR
  permiten encontrar y revisar cada motivo.
- El agente escribe todo el código / el responsable del proyecto escribe todo el
  código: descartadas en favor de la autoría mixta.

## Consecuencias

- Toda decisión de arquitectura y de tecnología debe tomarse explícitamente y
  registrarse antes de implementarse.
- La carpeta `docs/decisiones/` documenta cómo se diseñó el sistema y por qué.
