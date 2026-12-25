# ADR 0006 — Qué significa «trazabilidad»

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

Trazabilidad significa poder responder a «¿de dónde ha salido esta respuesta?».
La pregunta la hacen dos públicos: el empleado que lee una respuesta, y Acme
cuando algo sale mal y tiene que reconstruir qué dijo el asistente y por qué.
Las preguntas de los empleados pueden revelar asuntos personales (p. ej., una
baja por enfermedad), así que registrarlas es útil para las auditorías, pero
supone almacenar datos personales.

## Alternativas consideradas

Qué ve el empleado en cada cita:

- **Solo el enlace a la política** — sencillo; el empleado tiene que buscar el
  párrafo.
- **Enlace y fragmento citado** — verificable de un vistazo.
- **Enlace, fragmento citado, y versión y fecha de entrada en vigor de la
  política** — añade el código, la versión y la fecha de entrada en vigor de la
  política (almacenados como metadatos del documento) y la fecha de la última
  actualización de los datos (ADR 0004).

Qué registra el sistema por cada pregunta:

- **Nada** — máxima privacidad; imposible auditar o medir la calidad.
- **Traza técnica sin la pregunta** — fragmentos usados, frases rechazadas y
  versión de los datos, pero no el texto de la pregunta ni quién la hizo;
  auditoría parcial.
- **Traza completa con un periodo de conservación** — pregunta, respuesta,
  fragmentos, resultados de la verificación y versión de los datos, que se
  eliminan tras un periodo fijado, con acceso restringido.
- **Traza completa conservada para siempre** — auditoría completa; acumula datos
  personales sin límite.

## Decisión

- **Cada cita muestra el enlace, el fragmento citado, y el código, la versión y
  la fecha de entrada en vigor de la política**, además de la fecha de la última
  actualización de los datos.
- **Cada pregunta se registra como una traza completa** (pregunta, respuesta,
  fragmentos usados, resultados de la verificación por frase, versión de los
  datos), **con acceso restringido y eliminación tras un periodo de
  conservación**.

## Consecuencias

- El código, la versión y la fecha de entrada en vigor de cada política deben
  capturarse como datos de la política, no solo su texto.
- La verificación por frase de la ADR 0005 debe producir resultados que puedan
  almacenarse en la traza.
- El periodo de conservación y quién puede leer las trazas son cuestiones
  abiertas para la fase de restricciones; las trazas contienen datos personales y
  se tratan como tales.
