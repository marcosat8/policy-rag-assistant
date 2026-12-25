# AGENTS.md

Normas para los agentes de código en este repositorio que no se pueden deducir del
código. Las decisiones de diseño y sus motivos están en `docs/decisiones/` (ADR).

## Forma de trabajo

- Decide el responsable del proyecto; el agente propone. Para cada decisión,
  plantea el problema y presenta de 2 a 4 alternativas con sus ventajas e
  inconvenientes y una recomendación no vinculante; después espera la elección
  del responsable (ADR 0001).
- Las decisiones van del problema a las restricciones y de ahí a la tecnología.
  Nunca elijas por tu cuenta una librería, una herramienta o una arquitectura.
- Registra cada decisión como una ADR en `docs/decisiones/` antes de
  implementarla: siguiente número correlativo, nombre de fichero y contenido en
  español de España.
- Antes de empezar cada componente, pregunta al responsable quién lo escribe: él
  (con guía) o el agente (ADR 0001, enmienda).
- Nunca ejecutes `git commit` ni `git push`. Cuando el trabajo esté listo, da al
  responsable los comandos exactos.

## Idioma (ADR 0022)

- Todo en español de España, sin voseo ni usos latinoamericanos: la conversación
  con el responsable, las ADR, los README, este fichero y los documentos de
  tareas.
- Código: nombres de funciones, variables, clases y módulos en inglés;
  comentarios, docstrings, mensajes al usuario y mensajes de commit en español de
  España.
- Los textos de las políticas de `policies/` también están en español de España
  (ADR 0019).

## Fuentes de verdad

- `policies/fact-sheet.md` contiene todos los datos concretos (días, importes,
  límites, secciones, referencias, cambios de `v2`). Los textos de las políticas
  deben coincidir exactamente con ella; primero se cambia la ficha de datos y
  después los documentos.
- `policies/base/` y `policies/v2/` son las únicas fuentes de los ficheros PDF y
  Word. `policies/README.md` no es una política y nunca se ingiere.
- `build/` se genera y Git lo ignora: nunca se edita a mano, se regenera
  (ADR 0021).
- Los documentos generales nunca contienen datos restringidos (bandas salariales,
  importes de aprobación) (ADR 0015).

## Entorno (Windows)

- La generación de PDF usa `weasyprint`, que necesita las librerías GTK/Pango de
  MSYS2 (`pacman -S mingw-w64-ucrt-x86_64-pango`) y la variable de entorno
  `WEASYPRINT_DLL_DIRECTORIES=C:\msys64\ucrt64\bin` (ADR 0020).
- La generación de Word usa Pandoc, una herramienta externa que debe estar en el
  `PATH` (ADR 0020).
- En Windows, Python lee los ficheros en cp1252 por defecto: abre siempre los
  ficheros de texto con `encoding="utf-8"`.
