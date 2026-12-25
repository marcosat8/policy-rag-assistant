# ADR 0020 — Cómo se generan los ficheros PDF y Word

- Estado: Aceptada
- Fecha: 2026-12-25
- Decidido por: responsable del proyecto

## Contexto

El texto de cada documento de política (base y `v2`) se redacta en Markdown en
`policies/` (ADR 0019), pero el asistente ingiere ficheros PDF y Word
(ADR 0012, ADR 0016). Por tanto, los ficheros deben producirse a partir de las
fuentes Markdown, y el resultado debe cumplir los requisitos ya decididos:

- Tablas reales en ambos formatos (bandas salariales, días de vacaciones,
  dietas, límites de aprobación — ADR 0016).
- Los PDF llevan el texto de cabecera y pie de página continuos definido en la
  ficha de datos (`policies/fact-sheet.md`, §1.4).
- Al menos un procedimiento en PDF cruza un salto de página (POL-OPS-001 §5).
- Solo PDF digitales, sin documentos escaneados (ADR 0016).
- Todo el conjunto (base y `v2`) se puede regenerar con un solo comando, de modo
  que el Markdown sigue siendo la única fuente de verdad.

Pandoc 3.9 ya está instalado en la máquina del responsable del proyecto. El
proyecto usa Python 3.12 gestionado con uv (ADR 0013).

## Alternativas consideradas

- **1. Pandoc para todo** — excelente conversión de Markdown → Word. El PDF
  necesita un motor adicional (LaTeX o un motor HTML), y las cabeceras, los pies
  de página continuos y la maquetación son más difíciles de controlar.
- **2. Todo en Python** — `python-docx` para Word y `weasyprint` o `reportlab`
  para PDF. Control total, pero la conversión de Markdown → Word hay que
  escribirla a mano (títulos, listas numeradas, tablas).
- **3. Mixta** — Pandoc para Word; Markdown → HTML más una hoja de estilos de
  impresión renderizada con `weasyprint` para PDF. Cada formato usa la
  herramienta que mejor lo maneja; el CSS de impresión cubre las cabeceras y
  los pies de página continuos y los saltos de página.

## Decisión

**3. Generación mixta**: los ficheros Word se producen con Pandoc, y los
ficheros PDF se producen a partir de HTML con una hoja de estilos de impresión
renderizada con `weasyprint`. Un solo comando regenera todos los ficheros a
partir de `policies/`.

## Consecuencias

- El proyecto incorpora `weasyprint` (y un paso de Markdown → HTML) como
  dependencia del generador de documentos, gestionada con uv; Pandoc sigue
  siendo una herramienta externa que el generador necesita.
- `weasyprint` en Windows necesita las librerías GTK/Pango. Si no pueden
  instalarse, la alternativa para PDF es `reportlab`, registrada en una nueva
  ADR.
- La hoja de estilos de impresión debe renderizar el texto de cabecera y pie de
  página de la ficha de datos y permitir que POL-OPS-001 §5 cruce un salto de
  página; esto se comprueba en el PDF generado, lo que cierra el punto que
  quedó pendiente en la funcionalidad de documentos de política.
- Dónde residen los ficheros generados y cómo los expone el repositorio simulado
  se decide junto con el repositorio simulado, no aquí.
