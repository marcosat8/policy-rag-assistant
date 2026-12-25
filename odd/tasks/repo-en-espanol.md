# Funcionalidad: repositorio en español de España

Traducir al español de España toda la documentación del repositorio (ADR 0022).
Es una traducción fiel: no cambia ninguna decisión, dato ni referencia.

## Specs

- **S1 — Alcance.** Palabras del responsable: «Escribe todo en español de españa.
  Incluso la conversacion es español de españa.» Respuesta a «¿Qué documentación
  pasa a escribirse en español de España?»: «Todo, incluidas las ADR ya escritas».
  Se traducen: `docs/decisiones/0001`–`0021`, `README.md`, `AGENTS.md`,
  `policies/README.md` y `odd/tasks/policy-documents.md`. Los nombres de fichero no
  cambian.
- **S2 — Código.** Respuesta a «¿en qué idioma van los comentarios, los nombres y los
  mensajes de commit?»: «Nombres en inglés; comentarios y commits en español».
- **S3 — Español de España.** Sin voseo ni usos latinoamericanos («ordenador», no
  «computadora»; «móvil», no «celular»; «fichero» o «archivo», no «archivo de
  computadora»; «vale», no «dale»). Registro impersonal en las ADR.
- **S4 — Fidelidad.** Se traduce el sentido sin añadir, quitar ni reinterpretar nada.
  Se conservan idénticos: números, fechas, importes, códigos (`POL-…`, `ADR 0xxx`),
  rutas, nombres de fichero, comandos, bloques de código, enlaces, `v2`, nombres de
  herramientas y librerías, y las citas que ya están en español. Se conserva la
  estructura: mismos títulos (traducidos), listas, tablas y orden.
- **S5 — Glosario fijo.** Cabecera de ADR: «Estado: Aceptada», «Fecha», «Decidido
  por: responsable del proyecto», «Enmendada». Secciones: «Contexto», «Alternativas
  consideradas», «Decisión», «Consecuencias». Términos: owner → responsable del
  proyecto; agent → agente; fact sheet → ficha de datos; policy → política; policy
  document → documento de política; restricted → restringido; per diems → dietas;
  approval limits → límites de aprobación; cross-references → referencias cruzadas;
  evaluation set → conjunto de evaluación; simulated repository → repositorio
  simulado; real time → tiempo real; anti-hallucination → anti-alucinación;
  traceability → trazabilidad; chunking → fragmentación (*chunking*);
  retrieval → recuperación; embedding y RAG no se traducen; header/footer →
  cabecera/pie de página; page break → salto de página; dependency → dependencia;
  lockfile → fichero de bloqueo (`uv.lock`).

## Tasks

| ID | Specs | Ruta | Commit |
|----|-------|------|--------|
| T1 | S1–S2 | inline: ADR 0022 (hecha); enmienda de la ADR 0019 delegada al escritor B | lo hace el responsable |
| T2 | S1, S3–S5 | escritor A: `docs/decisiones/0001`–`0011` | hecho; lo hace el responsable |
| T3 | S1, S3–S5 | escritor B: `docs/decisiones/0012`–`0021` y enmienda de la 0019 | hecho; lo hace el responsable |
| T4 | S1–S5 | inline: `AGENTS.md`, `README.md`, `policies/README.md`, `odd/tasks/policy-documents.md` | hecho (números conservados); lo hace el responsable |
| T5 | S3–S4 | inline: comprobación mecánica (números, códigos, estructura, voseo) | hecho (L4) |

## Log

- L1 (2026-12-25, responsable): «Escribe todo en español de españa. Incluso la
  conversacion es español de españa.»
- L2 (2026-12-25, responsable, respuestas): documentación «Todo, incluidas las ADR ya
  escritas»; código «Nombres en inglés; comentarios y commits en español».
- L3 (decisión, agente): la decisión se registra en la ADR 0022; la ADR 0019 se
  enmienda porque decía que el repositorio, el código y las ADR siguen en inglés.
- L4 (comprobación, T5): en las 21 ADR traducidas coinciden con el original los números
  (salvo las enmiendas previstas de la 0001 y la 0019) y los códigos `POL-…`; las 22 ADR
  tienen «Estado: Aceptada» y las cuatro secciones del glosario; sin restos de inglés,
  voseo ni vocabulario latinoamericano. Pendiente del responsable: confirmar la
  traducción del mensaje de abstención de la ADR 0005.
