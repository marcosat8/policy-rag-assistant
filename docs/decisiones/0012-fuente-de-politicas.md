# ADR 0012 — Origen de las políticas: un repositorio documental simulado

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

El asistente responde a las preguntas de los empleados de Acme sobre las
políticas de la empresa (ADR 0002), incluidas políticas internas que solo pueden
leer algunos roles (ADR 0009). Dónde se guardan esas políticas determina cómo se
ingieren y qué metadatos, permisos y versiones hay disponibles.

En las empresas reales, las políticas internas de RR. HH. residen en sistemas de
gestión documental (SharePoint, Google Drive, Confluence) que ofrecen una API, y
un asistente interno las lee mediante un conector. El *web scraping* se usa
sobre todo para fuentes sin API o para contenido público de terceros.

## Alternativas consideradas

Origen de las políticas:

- **Web de la empresa (sitio público más una intranet con inicio de sesión),
  ingerida mediante *web scraping*** — realista para intranets sin API; el
  control de acceso y los metadatos deben reconstruirse a partir de las páginas.
- **Repositorio documental** — lo más realista para un asistente interno; la
  ingesta es un conector a la API del repositorio.
- **Mixto (web de la intranet más documentos)** — lo más completo; lo que más
  trabajo exige.

Forma del repositorio:

- **Carpeta local de ficheros** — lo más sencillo; sin API, permisos ni
  versiones.
- **API de gestión documental simulada (al estilo de SharePoint)** — un pequeño
  servidor local que lista documentos, expone metadatos, permisos y versiones, y
  sirve las descargas.
- **Servicio real (Google Drive o SharePoint)** — lo más real; configuración,
  credenciales, dependencia de internet y pruebas más difíciles.

Formatos de los documentos:

- **PDF y Word** / **Solo PDF** / **PDF, Word y páginas wiki**.

## Decisión

- **Las políticas proceden de un repositorio documental.** La ingesta es un
  conector a la API del repositorio.
- **El repositorio es una API de gestión documental simulada**, al estilo de
  SharePoint, que se ejecuta en local: lista los documentos y expone sus
  metadatos (código, versión, fecha de entrada en vigor), permisos (qué rol puede
  leer cada documento) y versiones, y sirve los ficheros.
- **Los documentos son ficheros PDF y Word.**
- **Los documentos de política se redactan específicamente para este
  proyecto**, diseñados desde el principio para las ADR 0002–0011.

## Consecuencias

- Las decisiones anteriores se aplican a los documentos así:
  - ADR 0004: la actualización diaria pregunta al repositorio qué documentos han
    cambiado.
  - ADR 0006: el código, la versión y la fecha de entrada en vigor proceden de
    los metadatos del documento.
  - ADR 0007: el escenario `v2` es una nueva versión de los documentos del
    repositorio (un dato modificado, una política añadida, una política
    retirada).
  - ADR 0009: los permisos del repositorio indican qué rol puede leer cada
    documento; los documentos internos solo los pueden leer los roles
    autorizados.
- El conjunto de evaluación (primer componente, ADR 0011) necesita que existan
  los documentos de política. Por tanto, redactarlos va antes, como paso de
  preparación.
- Los documentos deben incluir procedimientos numerados paso a paso,
  referencias entre políticas, políticas internas (p. ej., una política de
  retribución con bandas salariales, no salarios individuales) y cambios de `v2`
  en ambos formatos.
- La lectura de ficheros PDF y Word forma parte del componente de ingesta.
