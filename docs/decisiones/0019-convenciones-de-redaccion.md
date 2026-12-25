# ADR 0019 — Convenciones para redactar los documentos de política

- Estado: Aceptada
- Fecha: 2026-12-20
- Decidido por: responsable del proyecto
- Enmendada: 2026-12-25 — el idioma del repositorio, del código y de las ADR lo decide ahora la ADR 0022.

## Contexto

El catálogo, el acceso, los formatos, el escenario `v2` y las referencias
cruzadas están fijados (ADR 0014–0018). Antes de redactar los documentos
quedaban tres cosas pendientes:

- el esquema de códigos, aplazado por la ADR 0014 y usado por las citas
  (ADR 0006) y las referencias cruzadas (ADR 0018);
- el idioma y el país de los documentos y de las preguntas, nunca decididos;
- quién redacta y quién revisa los documentos.

Un código de política identifica un documento y debe mantenerse estable entre
versiones; la versión es un metadato aparte (ADR 0012).

## Alternativas consideradas

Esquema de códigos:

- **A. Área + número** (`POL-HR-001`, `POL-FIN-001`) — el código indica el
  departamento; cada área numera por su cuenta.
- **B. Número secuencial** (`POL-001` … `POL-011`) — lo más sencillo; no aporta
  significado.
- **C. Versión dentro del código** (`POL-FIN-001-v2`) — cada nueva versión cambia
  el identificador y rompe todas las referencias a él; descartada.

Idioma y país:

- **Español (Argentina)** — primera propuesta.
- **Inglés** — coherente con el repositorio, poco realista para Acme.
- **Documentos en español con algunas preguntas en inglés** — prueba la
  recuperación entre idiomas, una dificultad añadida no deseada.
- **Español (España)** — elegido por el responsable del proyecto como respuesta
  propia.

Proceso de redacción:

- **El agente redacta todo y el responsable del proyecto revisa al final** —
  rápido; revisión pesada.
- **Primero la ficha de datos** — el responsable del proyecto aprueba cada dato
  concreto y después se redactan los documentos a partir de ella.
- **El responsable del proyecto redacta algunos documentos** — no es el foco del
  proyecto (ADR 0001).
- **Un subagente redacta y otro subagente revisa** — elegida por el responsable
  del proyecto como respuesta propia, lo que permite ajustar el proceso si hace
  falta.

## Decisión

- **Códigos: área + número.** Áreas: `HR` (personas), `FIN` (finanzas), `CMP`
  (cumplimiento normativo), `SEC` (seguridad), `OPS` (operaciones). Un anexo
  toma el código de su documento padre más `-A`. **Un código retirado nunca se
  reutiliza.**

  | Código | Documento | Versión |
  |--------|-----------|---------|
  | POL-HR-001 | Vacaciones y permisos | base, `v2` |
  | POL-HR-002 | Teletrabajo y trabajo híbrido | base |
  | POL-HR-003 | Retribución y bandas salariales (restringido) | base, `v2` |
  | POL-HR-004 | Formación y desarrollo | base, `v2` (solo la referencia) |
  | POL-FIN-001 | Gastos y dietas | base, `v2` |
  | POL-FIN-001-A | Gastos — límites de aprobación por nivel (restringido) | base |
  | POL-FIN-002 | Viajes de trabajo | solo base (retirada en `v2`) |
  | POL-CMP-001 | Código de conducta | base |
  | POL-SEC-001 | Seguridad de la información y contraseñas | base |
  | POL-SEC-002 | Uso de la IA | solo `v2` (nueva) |
  | POL-OPS-001 | Seguridad y salud en el almacén | base |

- **Todo se sitúa en España.** Acme Logística S.A. es una empresa española: los
  documentos se redactan en español de España, los importes están en euros y
  las políticas son coherentes con la normativa laboral española (por ejemplo,
  el mínimo legal de 30 días naturales de vacaciones, que suele expresarse como
  22 días laborables). Las preguntas de evaluación se redactan en español de
  España. El repositorio, el código y las ADR siguen en inglés (sustituido por
  la ADR 0022).
- **Proceso de redacción:**
  1. Un subagente redactor elabora primero una **ficha de datos** con todos los
     datos concretos (días, importes, límites, bandas salariales, pasos de los
     procedimientos, números de sección, referencias cruzadas y todos los
     cambios de `v2`) y después redacta los documentos a partir de ella.
  2. Un subagente revisor distinto comprueba la ficha de datos y los documentos
     frente a las ADR 0003–0019: ningún dato restringido en los documentos
     generales, todas las referencias remiten a una sección existente, los casos
     difíciles están presentes en ambos formatos, los cambios de `v2` están
     completos y no hay usos argentinos ni ajenos al español de España.
  3. El responsable del proyecto lee las observaciones del revisor y aprueba el
     resultado (ADR 0001). El redactor corrige lo que encuentra la revisión
     antes de la aprobación.

## Consecuencias

- España cambia el dato de vacaciones fijado antes: 14 → 15 días está por debajo
  del mínimo legal español. El cambio de `v2` pasa a ser **22 → 23 días
  laborables**, y las ADR 0004, 0005, 0007 y 0017 se enmiendan en consecuencia.
- La ficha de datos aprobada es la fuente de verdad del conjunto de evaluación
  (ADR 0007): cada respuesta esperada debe poder trazarse hasta ella.
- Producir los ficheros PDF y Word reales es un paso posterior y requiere
  herramientas; esa elección tecnológica es una decisión aparte. Los documentos
  se redactan primero como texto.
- Puede hacerse referencia al contexto legal español donde resulte natural
  (p. ej., la compensación del teletrabajo, la prevención de riesgos laborales,
  la protección de datos), pero los documentos son políticas ficticias de una
  empresa, no asesoramiento jurídico.
