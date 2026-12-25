# ADR 0011 — Orden de construcción de los componentes

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

La ADR 0010 construye el asistente componente a componente, cada uno completo
antes del siguiente. Los componentes dependen unos de otros (ingesta →
almacenamiento y búsqueda → generación → verificación → interfaz, con el acceso
y las trazas de forma transversal); solo el conjunto de evaluación no depende de
nada más que de los documentos de política, que todavía no existen y se escriben
primero como paso de preparación. El orden decide a qué riesgo se hace frente
primero.

## Alternativas consideradas

- **Primero la evaluación, después el flujo de datos** — cada componente
  posterior puede medirse en cuanto existe; comienzo lento y sin IA.
- **Flujo de datos, evaluación al final** — lo más fácil de seguir; la calidad de
  las respuestas solo se conoce al final.
- **Lo más difícil primero (verificación por frase)** — resuelve pronto la mayor
  incógnita, con entradas escritas a mano; empieza por la parte más compleja.
- **Primero la interfaz, con respuestas falsas** — visible pronto; choca con
  terminar cada componente antes del siguiente.

## Decisión

**Primero la evaluación, después el flujo de datos:**

1. Conjunto de evaluación
2. Ingesta
3. Almacenamiento y búsqueda
4. Generación con citas
5. Verificación
6. Trazas y acceso
7. Interfaz

## Consecuencias

- El conjunto de evaluación debe registrar, para cada pregunta, el fragmento de
  origen esperado además de la respuesta esperada, para que la búsqueda pueda
  medirse antes de que exista la generación.
- Aunque las trazas y el acceso van en sexto lugar, la ingesta ya debe capturar
  a qué área (pública o interna) pertenece cada fragmento, porque la búsqueda
  debe filtrar por rol.
- Cada componente se mide contra el conjunto de evaluación en cuanto se
  construye, lo que limita el riesgo de integración tardía registrado en la
  ADR 0010.
