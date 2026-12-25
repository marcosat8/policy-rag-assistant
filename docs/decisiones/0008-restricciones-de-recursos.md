# ADR 0008 — Restricciones de recursos y de entorno

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

Las restricciones vienen de la realidad (dinero, tiempo, hardware) y descartan
opciones tecnológicas antes de compararlas. Hardware conocido: Intel i7-4770
(2013), 16 GB de RAM, NVIDIA GTX 650 con 2 GB, demasiado antigua para ejecutar
modelos de IA, así que cualquier modelo local se ejecutaría solo en la CPU. Un
modelo local pequeño en esta CPU genera unas pocas palabras por segundo; con la
verificación por frase de la ADR 0005, una respuesta completa podría tardar
decenas de segundos o más.

## Alternativas consideradas

- **Presupuesto:** cero (modelos locales o niveles gratuitos) / hasta ~5 €/mes /
  hasta ~20 €/mes.
- **Datos que salen de la máquina:** nunca (diseñar como lo haría una empresa
  real) / permitido porque los datos son simulados / permitido, pero el servicio
  externo debe poder sustituirse por uno local.
- **Dónde se ejecuta:** solo en el PC del responsable del proyecto / PC más
  demostración en línea / PC ahora, y la demostración en línea se decide más
  adelante.
- **Tiempo disponible:** unas pocas horas por semana / unas 10 h por semana /
  dedicación alta con fecha límite.

## Decisión

- **Presupuesto: hasta unos 5 € al mes** para servicios externos.
- **Se permiten servicios externos, pero deben poder sustituirse**: las políticas
  y las preguntas pueden enviarse a un servicio de IA externo, pero el sistema
  debe poder pasar a un modelo local sin reescribirse. En una empresa real con
  datos reales de RR. HH., la opción local sería la predeterminada.
- **Se ejecuta en el PC del responsable del proyecto.** Se diseña de forma que
  sea posible una demostración en línea; si se publica una se decide cuando el
  asistente funcione.
- **Tiempo: unas 20 horas por semana.** (Enmendada el 2026-12-18; registrado
  inicialmente como unas pocas horas por semana).

## Consecuencias

- La CPU deja de ser el cuello de botella para la generación: el trabajo pesado
  de los modelos puede usar un servicio externo barato, y los modelos locales
  siguen siendo una opción con la que comparar.
- El gasto debe poder observarse y tener un tope para que se mantenga dentro de
  ~5 €/mes (y para que una futura demostración pública no pueda agotarlo).
- Una capa de modelos sustituible es un requisito de diseño, no una
  optimización.
- Con unas 20 horas por semana, el alcance decidido en la fase 0 es viable en
  unos pocos meses; la estrategia de entrega (ADR 0010) decide cómo se
  secuencia.
- Al alojarse por ahora solo en local, no hay costes de alojamiento; una
  demostración en línea añadiría requisitos de seguridad y de control de costes.
