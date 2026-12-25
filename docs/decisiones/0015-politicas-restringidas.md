# ADR 0015 — Qué documentos de política son restringidos

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

Las nueve políticas (ADR 0014) son internas de Acme; ninguna se publica para los
clientes. La cuestión pendiente es quién puede leer cada una dentro de la
empresa. La ADR 0009 define dos roles, así que cada documento es:

- **general** — lo puede leer cualquier empleado (y los administradores); o
- **restringido** — solo lo pueden leer los administradores.

El principal riesgo de un asistente interno es la fuga de información:
responder a un empleado con contenido de un documento que ese empleado no puede
leer. El conjunto de evaluación (ADR 0007) solo puede probar ese riesgo si
algunos documentos son restringidos y los empleados hacen preguntas que los
tocan.

Las normas que los empleados deben cumplir (seguridad, conducta, seguridad en el
almacén) no se les pueden ocultar, porque si no, no podrían cumplirlas. Lo que
las empresas suelen restringir es la información sensible sobre otras personas
(los salarios) y la información para quienes dirigen (protocolos internos,
límites de aprobación).

El repositorio simulado aplica los permisos por documento, como hace
SharePoint, no por párrafo (ADR 0012). Por tanto, la parte restringida de un
tema reside en un documento aparte.

## Alternativas consideradas

- **A. Solo Retribución es restringida** (1 de 9) — lo más sencillo y realista;
  pocos casos de fuga, todos sobre el mismo tema.
- **B. Retribución más un anexo restringido de una política general** (10
  documentos) — prueba el caso de fuga más difícil: un tema con una parte
  visible y una parte oculta. Anexos candidatos: límites de aprobación de gastos
  por nivel, o un protocolo interno de respuesta a incidentes de seguridad de la
  información.
- **C. Varias políticas completas restringidas** (p. ej., seguridad de la
  información, código de conducta) — muchos casos de fuga, pero poco realista:
  los empleados no podrían leer normas que deben cumplir.

## Decisión

**B, con el anexo en gastos.** Acme tiene diez documentos de política:

| # | Documento | Acceso |
|---|-----------|--------|
| 1 | Vacaciones y permisos | General |
| 2 | Teletrabajo y trabajo híbrido | General |
| 3 | Retribución y bandas salariales | Restringido |
| 4 | Formación y desarrollo | General |
| 5 | Gastos y dietas | General |
| 5a | Gastos — límites de aprobación por nivel (anexo) | Restringido |
| 6 | Viajes de trabajo | General |
| 7 | Código de conducta | General |
| 8 | Seguridad de la información y contraseñas | General |
| 9 | Seguridad y salud en el almacén | General |

El anexo va con gastos porque la política de gastos es el centro de la mayoría
de las preguntas entre políticas (ADR 0014), así que el anexo restringido
aparece de forma natural en preguntas combinadas como «si viajo para hacer un
curso de formación, ¿quién aprueba el gasto?».

## Consecuencias

- La política general de gastos explica cómo presentan los gastos los empleados
  y puede decir que la aprobación depende del nivel de quien aprueba, pero no
  debe contener los importes de aprobación; esos solo están en el anexo.
- El conjunto de evaluación debe incluir preguntas de empleados que toquen los
  documentos restringidos (bandas salariales, importes de aprobación), tanto
  solas como combinadas con políticas generales. El comportamiento esperado es
  responder solo a partir de los documentos generales y no revelar contenido
  restringido.
- Las mismas preguntas, hechas por un administrador, deben responderse a partir
  de los documentos restringidos, con citas.
- Esto precisa el catálogo de la ADR 0014: la política de gastos pasa a ser dos
  documentos (política general más anexo restringido).
