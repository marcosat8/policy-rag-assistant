# ADR 0022 — Idioma del repositorio

- Estado: Aceptada
- Fecha: 2026-12-25
- Decidido por: responsable del proyecto

## Contexto

Hasta ahora la conversación con el agente era en español rioplatense y los
artefactos del repositorio (ADR, README, código) estaban en inglés. Los textos de
las políticas ya estaban en español de España (ADR 0019). El responsable del
proyecto quiere un único idioma, coherente con la empresa ficticia, que es
española.

## Alternativas consideradas

- **Todo en español, incluidas las ADR ya escritas** — el repositorio queda en un
  solo idioma; obliga a traducir y revisar las ADR existentes.
- **Solo lo nuevo en español** — sin coste de traducción, pero el repositorio
  queda mezclado.
- **Solo la conversación en español** — los artefactos siguen en inglés.

Para el código:

- **Nombres en inglés; comentarios y commits en español** — los nombres siguen la
  convención de Python y de sus librerías; las explicaciones y el historial de
  git quedan en español.
- **Todo en español** — coherente, pero mezcla nombres en español con API en
  inglés.
- **Todo en inglés.**

## Decisión

- **Conversación** con el agente: español de España.
- **Documentación** (ADR, README, `AGENTS.md`, documentos de tareas): español de
  España, incluidas las ADR ya escritas, que se traducen sin cambiar su
  contenido. Los nombres de fichero no cambian.
- **Código**: nombres de funciones, variables, clases y módulos en inglés;
  comentarios, docstrings, mensajes al usuario y mensajes de commit en español de
  España.

Sustituye la parte de la ADR 0019 según la cual el repositorio, el código y las
ADR seguían en inglés.

## Consecuencias

- Todo lo escrito evita el voseo y los usos latinoamericanos, igual que los
  textos de las políticas (ADR 0019).
- Las ADR 0001–0021 se traducen como una traducción fiel: mismos datos, códigos,
  referencias y estructura.
- Los commits anteriores a esta ADR siguen en inglés; el historial de git no se
  reescribe.
