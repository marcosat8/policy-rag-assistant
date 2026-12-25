# Asistente RAG de políticas

Objetivo: un asistente interno que responde a las preguntas de los empleados sobre
las políticas de la empresa. Ingiere las políticas desde un repositorio documental y
responde en tiempo real con control anti-alucinación y trazabilidad.

La empresa es ficticia (Acme Logística S.A.). Sus políticas están en una API de
gestión documental simulada, al estilo de SharePoint, que sirve documentos PDF y
Word con metadatos, permisos y versiones.

## Cómo se construye este proyecto

El proyecto se guía por decisiones: cada decisión de diseño se registra como una ADR
en [`docs/decisiones/`](docs/decisiones/), desde la definición del problema hasta la
elección de tecnologías. Los componentes se construyen de uno en uno, en el orden
que fija la ADR 0011.

## Estado

Están decididos la definición del problema, las restricciones, el gestor de
entorno, el catálogo de políticas, qué políticas son restringidas, sus formatos, el
escenario `v2`, las referencias cruzadas, las convenciones de redacción, cómo se
generan los ficheros PDF y Word, dónde se escriben y el idioma del repositorio
(ADR 0001–0022). El texto de los documentos de política (base y `v2`) y su ficha de
datos están escritos en [`policies/`](policies/). Siguiente paso: generar los
ficheros PDF y Word y el repositorio simulado; después, el conjunto de evaluación.

## Requisitos

- [uv](https://docs.astral.sh/uv/) (Python 3.12 está fijado en `.python-version`)

```bash
uv sync
```
