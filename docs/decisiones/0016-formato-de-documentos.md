# ADR 0016 — Formato de cada documento de política

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

Los documentos de política son ficheros PDF y Word (ADR 0012), y la lectura de
ambos formatos forma parte del componente de ingesta. Los diez documentos los
fijan la ADR 0014 y la ADR 0015.

Los dos formatos no son igual de fáciles de leer para un programa:

- **Word (.docx)** guarda la estructura de forma explícita: los títulos, las
  listas numeradas y las tablas están marcados como tales.
- **PDF** guarda sobre todo dónde se sitúa cada carácter en la página. Los
  títulos, las listas y las tablas deben reconstruirse; las tablas pueden salir
  como texto mezclado, los saltos de página pueden partir un procedimiento y las
  cabeceras y los pies de página pueden colarse en el cuerpo.

Todos los casos difíciles (tablas, procedimientos numerados, documentos
restringidos) deben aparecer en ambos formatos; si no, el conjunto de evaluación
(ADR 0007) nunca pone a prueba un defecto de lectura de uno de los formatos.

## Alternativas consideradas

Reparto de formatos:

- **A. Según la naturaleza del documento** — las políticas formales y aprobadas,
  en PDF; las políticas operativas que cambian a menudo, en Word. Realista, y
  cada formato acaba con un documento restringido, tablas y procedimientos.
- **B. El contenido difícil en PDF** — tablas y documentos restringidos en PDF,
  contenido sencillo en Word. Pone a prueba a fondo el lector de PDF, pero deja
  el lector de Word apenas probado; artificial.
- **C. Cada documento en ambos formatos** — la mejor cobertura, pero las fuentes
  duplicadas con el mismo texto obligan a decidir cuál se cita.

PDF escaneados:

- **Solo PDF digitales** — texto seleccionable; sin OCR.
- **Incluir un PDF escaneado** — realista (una política antigua firmada), pero
  añade OCR, peso (ADR 0008) y errores de reconocimiento ajenos a los objetivos
  del proyecto.

## Decisión

**A. Los formatos siguen la naturaleza de cada documento**, y **solo se usan PDF
digitales** (sin documentos escaneados ni OCR).

| # | Documento | Acceso (ADR 0015) | Formato |
|---|-----------|-------------------|---------|
| 1 | Vacaciones y permisos | General | PDF |
| 2 | Teletrabajo y trabajo híbrido | General | Word |
| 3 | Retribución y bandas salariales | Restringido | PDF |
| 4 | Formación y desarrollo | General | Word |
| 5 | Gastos y dietas | General | Word |
| 5a | Gastos — límites de aprobación por nivel (anexo) | Restringido | Word |
| 6 | Viajes de trabajo | General | Word |
| 7 | Código de conducta | General | PDF |
| 8 | Seguridad de la información y contraseñas | General | PDF |
| 9 | Seguridad y salud en el almacén | General | PDF |

Cobertura por formato:

| Caso difícil | PDF | Word |
|--------------|-----|------|
| Documento restringido | Retribución | Anexo de gastos |
| Tabla | Bandas salariales; días de vacaciones por antigüedad | Dietas; límites de aprobación |
| Procedimiento numerado | Comunicación de incidentes de seguridad; accidente en el almacén | Presentación de gastos; solicitud de formación |

## Consecuencias

- Cuando se redacten los documentos, las tablas y los procedimientos indicados
  arriba deben estar realmente en sus documentos, para que se pongan a prueba
  ambos lectores.
- Al menos un procedimiento en PDF debe ser lo bastante largo para cruzar un
  salto de página, y los PDF deben llevar una cabecera o un pie de página
  continuos, para probar cómo trata el lector ambas cosas.
- El componente de ingesta necesita un lector de PDF digitales y otro de .docx;
  sin dependencia de OCR.
- Las preguntas entre políticas mezclan formatos de forma natural (p. ej.,
  teletrabajo en Word con seguridad de la información en PDF).
- El escenario `v2` (aún pendiente) debe cambiar documentos de ambos formatos
  (ADR 0012).
