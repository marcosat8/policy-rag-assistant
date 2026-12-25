# Fuentes de las políticas de Acme Logística

> **Este README no es una política y nunca debe ingerirse.** Solo los ficheros
> llamados `POL-*.md` son documentos de política. La ingesta debe leer únicamente
> ficheros `POL-*.md`.

Fuentes de texto de los documentos de política de la empresa ficticia Acme Logística
S.A. (ADR 0012–0019), escritas en español de España. Generar los ficheros PDF y Word
es un paso posterior.

## Estructura

| Ruta | Contenido |
|------|-----------|
| `fact-sheet.md` | Fuente de verdad de todos los datos concretos (días, importes, límites, bandas, pasos, secciones, referencias, versiones, fechas, cambios de `v2`). No es una política; nunca se ingiere. |
| `base/POL-*.md` | Los 10 documentos de la versión base, en vigor desde el 1 de febrero de 2026. |
| `v2/POL-*.md` | Solo los documentos nuevos o modificados en `v2`, en vigor desde el 1 de enero de 2027. Cada uno es un documento completo, no un diff. |

El conjunto completo de `v2` tiene 10 documentos: los ficheros de `v2/` más los
documentos base que se mantienen sin cambios.

## Cambios de `v2` (ficheros de `v2/`)

| Código | Versión | Cambio |
|--------|---------|--------|
| POL-HR-001 | 2.0 | Días de vacaciones de 22 → 23 días laborables; totales por antigüedad 23/24/25 |
| POL-HR-003 | 2.0 | Bandas salariales revisadas (documento restringido) |
| POL-HR-004 | 1.1 | La referencia a viajes apunta ahora a POL-FIN-001, sección 8 |
| POL-FIN-001 | 2.0 | Dieta nacional completa de 45,00 € → 50,00 €; nueva sección 8 (viajes de trabajo); la sección final pasa de 8 → 9 |
| POL-SEC-002 | 1.0 | Nueva política de uso de IA (general, PDF) |

## Se mantienen sin cambios de `base/`

| Código | Versión | En vigor |
|--------|---------|----------|
| POL-HR-002 | 1.0 | 1 de febrero de 2026 |
| POL-FIN-001-A | 1.0 | 1 de febrero de 2026 |
| POL-CMP-001 | 1.0 | 1 de febrero de 2026 |
| POL-SEC-001 | 1.0 | 1 de febrero de 2026 |
| POL-OPS-001 | 1.0 | 1 de febrero de 2026 |

## Retirada en `v2`

POL-FIN-002 (Viajes de trabajo) se retira el 1 de enero de 2027 y no forma parte de
`v2`. Sus normas están ahora en POL-FIN-001, sección 8. El código no se reutiliza
nunca.
