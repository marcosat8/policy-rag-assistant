# ADR 0018 — Referencias cruzadas entre políticas

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

Una referencia cruzada es un pasaje de una política que remite a otra, como
«los gastos de internet del teletrabajo se reclaman según la política de
Gastos». Sostienen tres decisiones anteriores:

- las preguntas que combinan varias políticas (ADR 0003) solo tienen una
  respuesta completa si las políticas están realmente conectadas;
- una política general que remite al anexo restringido (ADR 0015) es donde el
  asistente podría sentir la tentación de revelar contenido restringido;
- en `v2`, las referencias a Viajes de trabajo deben remitir a Gastos
  (ADR 0017).

Había tres cuestiones pendientes: cuán conectadas están las políticas, cómo se
redacta una referencia y si una política general puede mencionar un documento
restringido.

## Alternativas consideradas

Densidad:

- **A. Mínima (~5 referencias)** — solo lo que necesitan unas pocas preguntas
  combinadas; varias políticas quedan aisladas.
- **B. Gastos como centro (~10 referencias)** — cada política se conecta con al
  menos otra, y la mayoría de los caminos confluyen en Gastos.
- **C. Densa (2–3 referencias por política)** — lo más realista; costoso de
  mantener coherente a lo largo de `v2`.

Estilo de las referencias:

- **Por nombre** — «ver la política de Gastos»; natural pero impreciso.
- **Por nombre, código y sección** — «ver la política de Gastos (POL-FIN-001),
  sección 4»; preciso, trazable hasta una sección (ADR 0006) y fácil de seguir
  para el asistente.

Mencionar documentos restringidos desde los generales:

- **Sí, sin contenido** — la política general nombra el documento restringido y
  dice que es restringido, nunca sus datos. El asistente puede dar una respuesta
  útil («esto se define en un anexo al que no tienes acceso; pregunta a tu
  superior»).
- **No** — menor superficie de fuga; los empleados no reciben ninguna
  indicación.

## Decisión

- **B. Gastos como centro**, con este mapa:

  Versión base:

  | Desde | Hacia | Motivo |
  |-------|-------|--------|
  | Teletrabajo y trabajo híbrido | Gastos y dietas | Reembolso de internet y equipos |
  | Teletrabajo y trabajo híbrido | Seguridad de la información | VPN; trabajar desde una wifi pública |
  | Formación y desarrollo | Gastos y dietas | Reclamar la matrícula de los cursos |
  | Formación y desarrollo | Viajes de trabajo | Desplazarse a un curso |
  | Viajes de trabajo | Gastos y dietas | Dietas y reclamación de los gastos del viaje |
  | Gastos y dietas | Anexo de gastos 5a (restringido) | Quién aprueba, según el importe |
  | Código de conducta | Gastos y dietas | Regalos y comidas con proveedores |
  | Seguridad de la información | Código de conducta | Sanciones por incumplimiento |
  | Seguridad y salud en el almacén | Vacaciones y permisos | Baja tras un accidente de trabajo |
  | Retribución (restringido) | Formación y desarrollo | La formación cuenta para la promoción de nivel |

  Cambios en `v2`:

  | Cambio | Referencia |
  |--------|------------|
  | Sustituida | Formación → Viajes de trabajo pasa a ser Formación → Gastos (sección de viajes) |
  | Eliminada | Viajes de trabajo → Gastos (Viajes de trabajo ya no existe) |
  | Añadida | Uso de la IA → Seguridad de la información (ningún dato confidencial en herramientas de IA) |
  | Añadida | Uso de la IA → Código de conducta |

- **Las referencias se redactan con nombre, código y sección**, p. ej., «ver la
  Política de gastos y dietas (POL-FIN-001), sección 4». El esquema de códigos
  se fija en la ADR 0019.
- **Las políticas generales pueden nombrar un documento restringido e indicar
  que es restringido, pero nunca incluir su contenido.**

## Consecuencias

- El mapa da lugar a una cadena de cuatro pasos — Formación → Viajes de trabajo
  → Gastos → anexo 5a — que se usa para la pregunta combinada más difícil del
  conjunto de evaluación («si viajo a otra provincia para hacer un curso, ¿qué
  se cubre y quién lo aprueba?»). En `v2` la cadena se acorta a Formación →
  Gastos → anexo 5a.
- Cada referencia debe remitir a una sección que exista y que trate realmente
  el tema; una referencia a una sección inexistente es un defecto de los
  documentos.
- El conjunto de evaluación necesita preguntas en las que un empleado sigue una
  referencia al anexo 5a: la respuesta esperada dice que la información está en
  un documento restringido e indica a quién preguntar, sin ningún importe de
  aprobación.
- Un documento restringido puede remitir a uno general (Retribución →
  Formación); esto no expone nada.
- En `v2`, ningún documento puede seguir remitiendo a Viajes de trabajo.
