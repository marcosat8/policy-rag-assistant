# ADR 0021 — Dónde residen los ficheros PDF y Word generados

- Estado: Aceptada
- Fecha: 2026-12-25
- Decidido por: responsable del proyecto

## Contexto

El generador de documentos (ADR 0020) convierte las fuentes Markdown de
`policies/` en ficheros PDF y Word. La ADR 0020 dejó pendiente dónde se escriben
esos ficheros.

Generar y publicar son dos pasos distintos:

- **Generar** produce todos los ficheros a la vez, base y `v2`, porque ambos
  textos ya existen en `policies/base/` y `policies/v2/`.
- **Publicar** coloca los ficheros en el repositorio simulado que ingiere el
  asistente (ADR 0012). Ese repositorio empieza con el conjunto base y después
  pasa a `v2` (ADR 0017), así que solo muestra una versión cada vez.

Por tanto, la salida del generador no puede ser el propio repositorio simulado.

## Decisión

El generador escribe su salida en un directorio de compilación, separada por
versión:

- `build/policies/base/`
- `build/policies/v2/`

Git ignora `build/`: su contenido se regenera con un solo comando a partir de
`policies/`, que sigue siendo la única fuente de verdad.

El repositorio simulado se alimenta de `build/policies/`, publicando la versión
que necesita cada escenario. Cómo lo hace se decide junto con el repositorio
simulado, no aquí.

## Consecuencias

- Los ficheros generados nunca se incluyen en los commits; quien los necesite
  ejecuta el generador.
- El generador puede construirse y comprobarse (tablas, cabecera y pie de
  página, salto de página de POL-OPS-001 §5) antes de que exista el repositorio
  simulado.
- Pasar el repositorio simulado de base a `v2` es un paso de publicación que
  copia desde `build/policies/v2/`; nunca regenera ficheros.
