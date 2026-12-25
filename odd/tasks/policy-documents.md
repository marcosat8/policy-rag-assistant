# Funcionalidad: documentos de política de Acme Logística (fuente de texto)

Escribir la ficha de datos y el texto de cada documento de política (base y `v2`) de
la empresa española ficticia Acme Logística S.A., según lo decidido en las ADR 0003–0019.
Generar los ficheros PDF/Word reales queda fuera de alcance (decisión tecnológica posterior).

## Specs

- **S1 — Proceso de redacción (ADR 0019).** Palabras del responsable: «Un subagente redacta y un
  subagente revisa. Cambia esa decisión si hiciese falta». Un subagente escritor
  redacta primero la ficha de datos y después los documentos a partir de ella; un subagente
  revisor distinto comprueba ambos; el responsable aprueba al final.
- **S2 — España (ADR 0019).** Palabras del responsable: «Español de españa. Tiene que ser todo
  de españa. Cambia lo necesario». Documentos en español de España (sin usos argentinos ni
  latinoamericanos: sin voseo, «ordenador» y no «computadora», «móvil» y no
  «celular», etc.), importes en euros, coherentes con la normativa laboral española
  (p. ej., los 30 días naturales / 22 días laborables de vacaciones legales).
- **S3 — Catálogo y códigos (ADR 0014, 0015, 0019).** Exactamente estos documentos:
  POL-HR-001 Vacaciones y permisos; POL-HR-002 Teletrabajo y trabajo híbrido; POL-HR-003
  Retribución y bandas salariales (restringido); POL-HR-004 Formación y desarrollo;
  POL-FIN-001 Gastos y dietas; POL-FIN-001-A Anexo de límites de aprobación
  por nivel (restringido); POL-FIN-002 Viajes de trabajo (solo base); POL-CMP-001 Código
  de conducta; POL-SEC-001 Seguridad de la información y contraseñas; POL-SEC-002 Uso de la IA
  (solo `v2`); POL-OPS-001 Seguridad y salud en el almacén.
- **S4 — Acceso (ADR 0015, 0018).** Los documentos generales nunca contienen datos
  restringidos (bandas salariales, importes de aprobación). Un documento general puede nombrar un
  documento restringido y decir que es restringido. POL-FIN-001 dice que la aprobación depende del
  nivel del aprobador, pero no da importes.
- **S5 — Formatos y casos difíciles (ADR 0016).** PDF: POL-HR-001, POL-HR-003,
  POL-CMP-001, POL-SEC-001, POL-OPS-001, POL-SEC-002. Word: POL-HR-002, POL-HR-004,
  POL-FIN-001, POL-FIN-001-A, POL-FIN-002. Contenido obligatorio: tablas — bandas salariales
  (POL-HR-003), días de vacaciones por antigüedad (POL-HR-001), dietas (POL-FIN-001),
  límites de aprobación (POL-FIN-001-A); procedimientos numerados — notificación de incidentes
  de seguridad (POL-SEC-001), accidente en el almacén (POL-OPS-001), presentación de gastos
  (POL-FIN-001), solicitud de formación (POL-HR-004). Al menos un procedimiento de un PDF
  lo bastante largo para cruzar un salto de página; la ficha de datos define el texto de
  cabecera y pie de página de los PDF.
- **S6 — Escenario `v2` (ADR 0017, enmendada).** Días de vacaciones de 22 → 23 días laborables
  (POL-HR-001); nueva POL-SEC-002 Uso de la IA (PDF, general); POL-FIN-002 se retira y sus
  normas se integran en POL-FIN-001 `v2`; cambia un importe de dieta en la
  tabla de POL-FIN-001; se revisan las bandas salariales de POL-HR-003. Sin cambios: POL-HR-002,
  POL-FIN-001-A, POL-CMP-001, POL-SEC-001, POL-OPS-001. POL-HR-004 cambia solo su
  referencia (viajes → sección de viajes de POL-FIN-001). Ningún documento `v2` hace referencia a
  POL-FIN-002.
- **S7 — Referencias cruzadas (ADR 0018).** El mapa base y los cambios de `v2` de la ADR 0018,
  escritos como nombre + código + sección, p. ej., «ver la Política de gastos y dietas
  (POL-FIN-001), sección 4». Cada referencia apunta a una sección que existe y
  trata el tema.
- **S8 — Soporte de preguntas (ADR 0003, 0007).** El contenido permite responder datos concretos,
  procedimientos paso a paso y preguntas combinadas, incluida la cadena
  POL-HR-004 → POL-FIN-002 → POL-FIN-001 → POL-FIN-001-A («si viajo a otra provincia
  por un curso, ¿qué me cubren y quién me lo aprueba?»). Los documentos no contienen datos
  personales de empleados.
- **S9 — La ficha de datos es la fuente de verdad (ADR 0019).** Cada dato concreto de los
  documentos (días, importes, límites, bandas, pasos, números de sección, referencias,
  cambios de `v2`, fechas de entrada en vigor, versiones) aparece en la ficha de datos, y los documentos
  coinciden exactamente con ella.

## Tasks

| ID | Specs | Ruta | Commit |
|----|-------|------|--------|
| T1 | S1–S9 | subagente escritor: `policies/fact-sheet.md` | hecho; commit del responsable |
| T2 | S1–S5, S7–S9 | mismo escritor: `policies/base/*.md` (10 documentos) | hecho; commit del responsable |
| T3 | S1–S2, S6–S9 | mismo escritor: `policies/v2/*.md` (documentos modificados y nuevos) | hecho; commit del responsable |
| T4 | S1–S9 | subagente revisor (solo lectura): hallazgos por S# | hecho: 0 bloqueantes, 8 menores |
| T5 | S1 | el escritor corrige los hallazgos de la revisión; el responsable aprueba | hecho: aprobado por el verificador delegado por el responsable (L6); commit del responsable |

## Log

- L1 (2026-12-20, responsable, respuestas a las preguntas de la ADR 0019): «Español de españa.
  Tiene que ser todo de españa. Cambia lo necesario» / «Un subagente redacta y un
  subagente revisa. Cambia esa decisión si hiciese falta».
- L2 (2026-12-20, responsable, a «¿Lo lanzo?»): «Si».
- L3 (decisión, agente): las fuentes de texto están en `policies/` como Markdown, en español
  (España), incluida la ficha de datos (contenido de la empresa, no documentación del repositorio). Cada
  documento empieza con un bloque de metadatos (código, título, versión, fecha de entrada en vigor,
  acceso, formato de destino).
- L4 (revisión, T4): veredicto PASS para S1–S8, PARTIAL para S9 (tres pasos de procedimiento
  redactados de forma distinta a la ficha de datos). 0 hallazgos bloqueantes, 8 menores.
- L5 (correcciones, T5): resueltos los 8 hallazgos; `policies/v2/README.md` sustituido por
  `policies/README.md` (no es una política, nunca se ingiere). Comprobado de nuevo: ninguna palabra
  latinoamericana, ninguna fuga en los documentos generales, las 20 referencias se resuelven,
  ninguna referencia `v2` a POL-FIN-002, los diffs base/`v2` muestran solo los cambios previstos.
  Abierto: el salto de página de OPS-001 §5 solo se podrá confirmar cuando existan los PDF.
- L6 (verificación delegada por el responsable, Gemini, solo lectura): PASS para S1–S9, APROBADO con
  0 hallazgos bloqueantes y 2 menores: F1, falta una coma en el apartado Status de README.md (corregido);
  F2, el recuento de L5 es de 21 referencias cruzadas (14 base + 7 `v2`), no 20 (una referencia
  `v2` salta de línea antes de «sección»); las 21 se resuelven. `git status` confirmó que el
  verificador no modificó nada. Sigue abierto: el salto de página de OPS-001 §5 (necesita los PDF).
