# ADR 0005 — Qué significa «anti-alucinación»

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto
- Enmendada: 2026-12-20 — ejemplo de las vacaciones adaptado a España (ADR 0019);
  registrado inicialmente como 20 frente a 14 días.

## Contexto

Un modelo de lenguaje alucina cuando afirma con seguridad algo que ninguna
fuente respalda. En un asistente de políticas, esto significa inventarse una
norma (p. ej., «tienes 30 días laborables de vacaciones» cuando la política dice
22). La alucinación no puede eliminarse, solo reducirse y hacerse visible. Había
que decidir tres comportamientos: qué ocurre cuando no hay información
suficiente, con qué rigor deben estar respaldadas las respuestas y cuándo se
hace la comprobación, dado el texto progresivo (ADR 0004).

## Alternativas consideradas

Sin información suficiente:

- **Abstenerse y remitir a RR. HH.** — riesgo mínimo de invención; a veces no
  responde cuando la respuesta existe (falso negativo).
- **Responder la parte conocida y avisar** — más útil; la frontera entre lo que
  se sabe y lo que no debe quedar clara.
- **Responder siempre con conocimiento general** — justo lo que la
  anti-alucinación intenta evitar.

Respaldo de las respuestas:

- **Toda afirmación citada** — cada afirmación procede de un fragmento de una
  política y se cita.
- **Respuesta basada en las políticas, con las fuentes enumeradas al final** —
  más sencilla; es más difícil detectar una frase inventada.
- **Conocimiento general permitido si se marca** — más rica; los empleados
  pueden confundir las normas generales con la política de Acme.

Cuándo comprobar, dado el texto progresivo:

- **Comprobar antes de mostrar** — nunca muestra texto sin comprobar; espera más
  larga.
- **Mostrar y comprobar al final** — fluida; una frase sin respaldo puede verse
  durante unos segundos antes de marcarse.
- **Comprobar frase a frase** — fluida y segura; la más compleja de construir.

## Decisión

- **Sin información suficiente, el asistente se abstiene** con un mensaje como
  «No he encontrado esto en las políticas vigentes; consulta a RR. HH.». Esto cubre
  también las preguntas sobre casos personales excluidas en la ADR 0003.
- **Toda afirmación se cita**: cada afirmación de una respuesta debe proceder de
  un fragmento de una política y hacer referencia a él.
- **Cada frase se comprueba antes de mostrarse**: la respuesta sigue apareciendo
  de forma progresiva, una frase verificada cada vez.

## Consecuencias

- El asistente necesita una forma de decidir que las pruebas son insuficientes;
  algunas preguntas que tienen respuesta se rechazarán, y esa tasa debe medirse.
- Las respuestas llevan citas por afirmación, lo que condiciona tanto la
  generación como la interfaz.
- La comprobación frase a frase añade un pequeño retraso por frase y es la
  opción más compleja; su coste y su viabilidad en el hardware elegido pesarán en
  las decisiones de tecnología.
- Nunca se muestra una frase sin respaldo; qué la sustituye (eliminarla, un
  mensaje de abstención) se decide durante el diseño.
