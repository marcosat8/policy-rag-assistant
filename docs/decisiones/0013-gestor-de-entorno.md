# ADR 0013 — Gestor de entorno y dependencias: uv

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

El proyecto está escrito en Python 3.12. Necesita un entorno aislado por
proyecto, una lista declarada de dependencias y un bloqueo de sus versiones
exactas, para que el mismo código produzca los mismos resultados en cualquier
máquina. La reproducibilidad importa especialmente para el conjunto de
evaluación (ADR 0007): dos ejecuciones de la evaluación deben usar los mismos
paquetes para ser comparables.

El proyecto se ejecuta en un ordenador personal (ADR 0008) y llama a un servicio
de IA externo; no necesita paquetes científicos ni de GPU compilados en local.

## Alternativas consideradas

- **uv** — una sola herramienta que instala versiones de Python, crea el entorno
  virtual y resuelve, bloquea (`uv.lock`) e instala las dependencias a partir del
  `pyproject.toml` estándar; muy rápida. Relativamente nueva (2024).
- **conda** — fuerte en paquetes científicos con dependencias de C/CUDA; más
  pesada y lenta, los entornos residen fuera del proyecto y el bloqueo es menos
  natural.
- **pip + venv** — viene con Python y lo conoce todo el mundo; no tiene un
  fichero de bloqueo real y las versiones de Python se gestionan a mano.
- **Poetry** — madura y con fichero de bloqueo; más lenta que uv y no gestiona
  versiones de Python.

## Decisión

**El proyecto usa uv** como gestor de versiones de Python, de entorno y de
dependencias.

## Consecuencias

- `pyproject.toml` declara las dependencias; `uv.lock` fija sus versiones
  exactas y se incluye en los commits; `.python-version` fija Python 3.12.
- `.venv/` es local, git lo ignora y siempre puede reconstruirse con `uv sync`.
- Comandos habituales: `uv sync` para preparar el entorno, `uv add <package>`
  para añadir una dependencia y `uv run <command>` para ejecutar dentro del
  entorno.
- Las herramientas solo de desarrollo (como pytest) van en el grupo de
  dependencias `dev`.
