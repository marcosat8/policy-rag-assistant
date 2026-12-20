# Ficha de datos de las políticas de Acme Logística S.A.

Fuente única de verdad de todos los datos concretos de los documentos de políticas de
Acme Logística S.A. (días, importes, límites, bandas, plazos, funciones, pasos de
procedimientos, números de sección, referencias cruzadas, cambios de `v2`, versiones y
fechas). Los documentos de `policies/base/` y `policies/v2/` se redactan a partir de esta
ficha y deben coincidir con ella exactamente (S9). Si un documento necesita un dato que no
figura aquí, primero se añade a esta ficha.

Empresa y datos ficticios. Las referencias a normas españolas son contexto, no
asesoramiento jurídico.

---

## Parte 1. Convenciones globales

### 1.1 Datos de la empresa (ficticios)

| Dato | Valor |
|------|-------|
| Razón social | Acme Logística S.A. |
| NIF | A00000000 |
| Domicilio social | Calle de la Logística, 12, 28906 Getafe (Madrid) |
| Actividad | Almacenaje, preparación de pedidos y transporte de mercancías por carretera |
| Plantilla | Unas 450 personas |
| Centros de trabajo | Getafe (Madrid): sede central y almacén central; Zaragoza: almacén regional; Riba-roja de Túria (Valencia): almacén regional |
| Dominio de correo | `acme-logistica.example` |
| Herramienta del personal | Portal del Empleado (módulos: Vacaciones y permisos, Gastos, Viajes, Formación, Teletrabajo, Comunicaciones) |
| Mutua colaboradora con la Seguridad Social | Mutua Horizonte |
| Agencia de viajes concertada | Viajes Meridiano |
| Normativa de referencia | Estatuto de los Trabajadores (ET); convenio colectivo de aplicación (sin nombrarlo); Ley 10/2021 de trabajo a distancia; Ley 31/1995 de Prevención de Riesgos Laborales; RGPD y Ley Orgánica 3/2018 (LOPDGDD); Ley 2/2023 de protección de las personas informantes; Reglamento (UE) 2024/1689 de inteligencia artificial |

Funciones y contactos (solo funciones, nunca nombres de personas):

| Función / unidad | Contacto |
|------------------|----------|
| Recursos Humanos (RR. HH.) | `rrhh@acme-logistica.example` |
| RR. HH. — Formación | `formacion@acme-logistica.example` |
| Administración y Finanzas | `gastos@acme-logistica.example` |
| Centro de Atención al Usuario (CAU, soporte informático) | extensión 4000; `cau@acme-logistica.example`; teléfono 24 h para incidentes: 910 000 400 |
| Equipo de Seguridad de la Información (Responsable de Seguridad de la Información) | `seguridad@acme-logistica.example` |
| Delegado de Protección de Datos (DPD) | `dpd@acme-logistica.example` |
| Cumplimiento Normativo | `cumplimiento@acme-logistica.example` |
| Servicio de Prevención | `prevencion@acme-logistica.example`; extensión 5000 |
| Equipo de primeros auxilios del turno | extensión 5500 |
| Asistencia en viaje (póliza de Acme) | +34 900 000 000, 24 horas |
| Emergencias | 112 |

Cadena jerárquica usada en los documentos generales (sin importes): responsable directo
(responsable de equipo), jefe o jefa de departamento, director o directora de área,
director o directora financiera, Dirección General.

### 1.2 Bloque de metadatos (obligatorio al inicio de cada documento)

Cada documento empieza exactamente con esta tabla, antes de cualquier otro texto, y a
continuación el título como encabezado de nivel 1:

```markdown
| Campo | Valor |
|-------|-------|
| Código | POL-HR-001 |
| Título | Política de vacaciones y permisos |
| Versión | 1.0 |
| Fecha de entrada en vigor | 1 de febrero de 2026 |
| Acceso | General |
| Formato de destino | PDF |

# Política de vacaciones y permisos
```

Valores permitidos: Acceso = `General` | `Restringido`; Formato de destino = `PDF` | `Word`.
Las fechas se escriben "1 de febrero de 2026" (en metadatos de repositorio: `2026-02-01`).

### 1.3 Catálogo, versiones y fechas

| Código | Título | Acceso | Formato | Base: versión / vigor | `v2`: versión / vigor |
|--------|--------|--------|---------|-----------------------|-----------------------|
| POL-HR-001 | Política de vacaciones y permisos | General | PDF | 1.0 / 1 de febrero de 2026 | 2.0 / 1 de enero de 2027 |
| POL-HR-002 | Política de teletrabajo y trabajo híbrido | General | Word | 1.0 / 1 de febrero de 2026 | sin cambios (1.0) |
| POL-HR-003 | Política de retribución y bandas salariales | Restringido | PDF | 1.0 / 1 de febrero de 2026 | 2.0 / 1 de enero de 2027 |
| POL-HR-004 | Política de formación y desarrollo | General | Word | 1.0 / 1 de febrero de 2026 | 1.1 / 1 de enero de 2027 (solo cambia una referencia) |
| POL-FIN-001 | Política de gastos y dietas | General | Word | 1.0 / 1 de febrero de 2026 | 2.0 / 1 de enero de 2027 |
| POL-FIN-001-A | Anexo de límites de aprobación por nivel | Restringido | Word | 1.0 / 1 de febrero de 2026 | sin cambios (1.0) |
| POL-FIN-002 | Política de viajes de trabajo | General | Word | 1.0 / 1 de febrero de 2026 | retirada el 1 de enero de 2027; no existe en `v2`; su código no se reutiliza |
| POL-CMP-001 | Código de conducta | General | PDF | 1.0 / 1 de febrero de 2026 | sin cambios (1.0) |
| POL-SEC-001 | Política de seguridad de la información y contraseñas | General | PDF | 1.0 / 1 de febrero de 2026 | sin cambios (1.0) |
| POL-SEC-002 | Política de uso de la inteligencia artificial | General | PDF | no existe | 1.0 / 1 de enero de 2027 (nueva) |
| POL-OPS-001 | Política de seguridad y salud en el almacén | General | PDF | 1.0 / 1 de febrero de 2026 | sin cambios (1.0) |

- Base: 10 documentos. `v2`: 10 documentos (sale POL-FIN-002, entra POL-SEC-002).
- Fecha de aprobación (solo para la sección de vigencia, si se menciona): base,
  15 de enero de 2026; `v2`, 15 de diciembre de 2026. Aprueba: Dirección General.
- En `v2`, los documentos sin cambios se copian tal cual (misma versión y fecha); no se
  escriben en `policies/v2/` salvo que se decida lo contrario en T3.
- `policies/README.md` (en inglés) describe la estructura de carpetas y los cambios de
  `v2`. No es una política y nunca se ingiere: solo los ficheros `POL-*.md` son documentos
  de políticas. `policies/v2/` contiene únicamente ficheros `POL-*.md`.
- Ningún documento incluye historial de cambios ni menciona valores anteriores
  (un documento `v2` no dice "antes eran 22 días").

### 1.4 Encabezado y pie de página de los PDF

Solo los documentos PDF llevan encabezado y pie repetidos en cada página. Los documentos
Word no llevan texto de encabezado ni pie.

- Encabezado (todas las páginas): `Acme Logística S.A. | {Código} | {Título} | Versión {versión}`
  - Ejemplo: `Acme Logística S.A. | POL-OPS-001 | Política de seguridad y salud en el almacén | Versión 1.0`
- Pie, documento general: `Uso interno. Vigente desde el {fecha de entrada en vigor}. La versión vigente es la publicada en el repositorio documental. Página {n} de {N}`
- Pie, documento restringido (POL-HR-003): `RESTRINGIDO: solo personal autorizado. Vigente desde el {fecha de entrada en vigor}. La versión vigente es la publicada en el repositorio documental. Página {n} de {N}`

### 1.5 Estilo de las referencias cruzadas

- Formato: "ver la {Nombre del documento} ({Código}), sección {n}". Ejemplos:
  - "ver la Política de gastos y dietas (POL-FIN-001), sección 4"
  - "ver el Código de conducta (POL-CMP-001), sección 7"
  - "ver la Política de gastos y dietas (POL-FIN-001), sección 7.1"
- Documento restringido citado desde uno general: "ver el Anexo de límites de aprobación
  por nivel (POL-FIN-001-A), sección 2, documento de acceso restringido" seguido de a quién
  preguntar. Nunca se reproduce su contenido.
- Referencias internas al mismo documento: "según la sección 5 de esta política".
- Solo se permiten las referencias entre documentos listadas en esta ficha (mapa de ADR
  0018). Un documento no cita ni nombra otros documentos de Acme fuera de ese mapa.
  Excepción: POL-FIN-001-A se identifica como anexo de la Política de gastos y dietas
  (POL-FIN-001); es identificación del documento padre, no referencia cruzada.

### 1.6 Convenciones de redacción (España)

- Español de España. Registro impersonal ("la persona trabajadora", "la plantilla").
  Los pasos de procedimientos se redactan en infinitivo o con sujeto explícito
  ("Comunicar…", "El jefe o jefa de turno informa…").
- Léxico obligatorio: ordenador (no computadora), móvil (no celular), portátil, coche (no
  auto/carro), conducir (no manejar), aparcamiento (no estacionamiento), billete (no
  boleto/pasaje), dietas (no viáticos), importe (no monto), reembolso (no reintegro),
  permiso retribuido / baja (no licencia), festivo (no feriado), expediente (no legajo),
  formulario (no planilla), paga extraordinaria (no aguinaldo), salario (no sueldo
  básico/remuneración en el sentido latinoamericano). Sin voseo.
- Importes: coma decimal, punto de millar desde cuatro cifras, espacio antes de €:
  `45,00 €`, `1.200 €`, `18.500 €`. Kilometraje: `0,26 €/km`.
- Plazos: "días naturales" o "días laborables" (lunes a viernes, salvo festivos);
  "días hábiles" solo cuando reproduce un plazo legal (parte Delt@).
- Horas en formato 24 h: `9:30`, `22:00`.
- Encabezados de sección numerados: `## 1. Objeto y alcance`, subsecciones `### 7.1 …`.
- Extensión objetivo: entre 1 y 3 páginas por documento.

---

## Parte 2. Bloques por documento

### POL-HR-001 — Política de vacaciones y permisos (PDF, general)

Responsable de la política: Recursos Humanos.

Índice (igual en base y `v2`):

1. Objeto y alcance
2. Vacaciones anuales
3. Días adicionales por antigüedad
4. Permisos retribuidos
5. Procedimiento de solicitud de vacaciones y permisos
6. Incapacidad temporal y accidente de trabajo
7. Vigencia y revisión

Datos:

- §1: Aplica a toda la plantilla de todos los centros. Marco: ET (arts. 37 y 38) y convenio colectivo de aplicación.
- §2 Vacaciones:
  - Base: **22 días laborables** por año natural, equivalentes a los 30 días naturales del mínimo legal.
  - `v2`: **23 días laborables** por año natural, "por encima del mínimo legal de 30 días naturales" (el documento `v2` no menciona la cifra 22).
  - Año de incorporación o de cese: parte proporcional al tiempo trabajado, redondeada al día completo superior.
  - Se disfrutan dentro del año natural (hasta el 31 de diciembre). No se acumulan al año siguiente, salvo coincidencia con incapacidad temporal o con permisos de nacimiento y cuidado (ver §6).
  - Periodo estival: quien lo solicite tiene derecho a disfrutar al menos 10 días laborables consecutivos entre el 15 de junio y el 15 de septiembre.
  - Personal de almacén: no se disfrutan vacaciones entre el 20 de noviembre y el 6 de enero (campaña de máxima actividad), salvo autorización del jefe o jefa de almacén.
  - Las vacaciones no se sustituyen por dinero salvo en la liquidación por cese.
- §3 Días adicionales por antigüedad. La antigüedad se computa a 1 de enero de cada año. La columna "Días adicionales" no cambia en `v2`; el total es siempre los días generales de §2 más los adicionales.

  Tabla base:

  | Antigüedad a 1 de enero | Días adicionales | Total de días laborables |
  |-------------------------|------------------|--------------------------|
  | Menos de 10 años | 0 | 22 |
  | De 10 a 19 años | 1 | 23 |
  | 20 años o más | 2 | 24 |

  Tabla `v2`:

  | Antigüedad a 1 de enero | Días adicionales | Total de días laborables |
  |-------------------------|------------------|--------------------------|
  | Menos de 10 años | 0 | 23 |
  | De 10 a 19 años | 1 | 24 |
  | 20 años o más | 2 | 25 |

- §4 Permisos retribuidos (previo aviso y justificación; ET art. 37):
  - Matrimonio o registro de pareja de hecho: 15 días naturales.
  - Accidente o enfermedad graves, hospitalización o intervención quirúrgica sin hospitalización que requiera reposo domiciliario del cónyuge, pareja de hecho, parientes hasta el segundo grado o persona conviviente que necesite cuidado: 5 días laborables.
  - Fallecimiento del cónyuge, pareja de hecho o parientes hasta el segundo grado: 2 días laborables; 4 días laborables si hace falta desplazamiento.
  - Traslado del domicilio habitual: 1 día laborable.
  - Cumplimiento de un deber inexcusable de carácter público y personal: el tiempo indispensable.
  - Fuerza mayor por motivos familiares urgentes e imprevisibles: hasta 4 días al año, por días o por horas.
  - Las suspensiones por nacimiento y cuidado de menor se rigen por la normativa vigente; información en RR. HH. (sin cifras en el documento).
- §5 Procedimiento de solicitud (numerado):
  1. Registrar la solicitud en el Portal del Empleado, módulo Vacaciones y permisos, indicando las fechas y el tipo de ausencia (vacaciones o permiso).
  2. Respetar los plazos: las vacaciones del periodo estival se solicitan antes del 15 de marzo; el resto de vacaciones, con al menos 15 días naturales de antelación; los permisos, en cuanto se conozca el hecho que los causa.
  3. Esperar la respuesta del responsable directo, que la da en el Portal en un máximo de 7 días naturales. El calendario del periodo estival se confirma antes del 15 de abril.
  4. En el caso de los permisos, adjuntar el justificante en el Portal en los 10 días naturales siguientes a la reincorporación.
  5. Consultar en el Portal del Empleado el saldo de días disponible.
  - El documento no contiene datos individuales.
- §6 Incapacidad temporal y accidente de trabajo (destino de la referencia desde POL-OPS-001):
  - Avisar al responsable directo y a RR. HH. el mismo día de la baja o, si no es posible, en cuanto se pueda.
  - La persona trabajadora no tiene que entregar copia del parte de baja, confirmación ni alta a la empresa: se comunica de forma electrónica.
  - Accidente de trabajo: la asistencia la presta Mutua Horizonte; Acme complementa la prestación hasta el 100 % del salario desde el primer día de baja. Enfermedad común: complemento según el convenio colectivo de aplicación.
  - Vacaciones que coinciden con una incapacidad temporal: se disfrutan en otra fecha, aunque haya terminado el año natural, siempre que no hayan pasado más de 18 meses desde el final del año en que se generaron.
  - Vacaciones que coinciden con la suspensión del contrato por nacimiento y cuidado de menor: se disfrutan cuando esta termina, aunque haya terminado el año natural (ET art. 38.3). Es el destino de la excepción de §2.
  - Reincorporación: comunicar el alta a RR. HH. el mismo día. Tras una baja por accidente de trabajo de más de 30 días naturales, el Servicio de Prevención ofrece un reconocimiento médico de reincorporación.
- §7 Vigencia: base, vigente desde el 1 de febrero de 2026; `v2`, desde el 1 de enero de 2027. Revisión anual por RR. HH.

Referencias salientes: ninguna. Entrante: POL-OPS-001 §5 → POL-HR-001 §6.

Cambios en `v2`: §2 (22 → 23), tabla de §3 (totales 22/23/24 → 23/24/25), §7 (fecha), metadatos (versión 2.0, vigor 1 de enero de 2027). Todo lo demás idéntico.

---

### POL-HR-002 — Política de teletrabajo y trabajo híbrido (Word, general)

Responsable de la política: Recursos Humanos. Sin cambios en `v2`.

Índice:

1. Objeto y alcance
2. Modalidades de trabajo
3. Requisitos y solicitud
4. Horario, disponibilidad y desconexión digital
5. Equipos y compensación de gastos
6. Seguridad de la información en remoto
7. Prevención de riesgos en el puesto remoto
8. Vigencia y revisión

Datos:

- §1: Marco: Ley 10/2021 de trabajo a distancia. Aplica a puestos de oficina. Excluidos: personal de almacén, conducción y puestos de atención presencial.
- §2 Modalidades:
  - Presencial.
  - Híbrida: hasta 2 días de teletrabajo por semana; mínimo 3 días presenciales.
  - Teletrabajo completo: excepcional; lo autorizan el director o directora de área y RR. HH.; se revisa cada año.
- §3 Requisitos y solicitud:
  - Antigüedad mínima: 6 meses.
  - Solicitud en el Portal del Empleado, módulo Teletrabajo; respuesta en un máximo de 15 días naturales.
  - Acuerdo de trabajo a distancia por escrito antes de empezar.
  - Reversibilidad: cualquiera de las partes puede volver a la modalidad presencial con 15 días naturales de preaviso.
- §4 Horario:
  - Franja de disponibilidad obligatoria: de 9:30 a 14:00, de lunes a viernes.
  - Derecho a la desconexión digital: no se espera respuesta entre las 19:00 y las 8:00, ni en fines de semana, festivos o vacaciones.
- §5 Equipos y gastos:
  - Acme entrega portátil, monitor, teclado, ratón y auriculares; móvil de empresa solo si el puesto lo requiere. El equipo es propiedad de Acme y se devuelve al cesar.
  - La compensación por gastos de teletrabajo (conexión a internet, suministros) y el reembolso de material ergonómico se regulan en la Política de gastos y dietas: "ver la Política de gastos y dietas (POL-FIN-001), sección 7.1". No se repiten los importes en este documento.
- §6 Seguridad en remoto:
  - Conexión obligatoria mediante la VPN corporativa.
  - Redes wifi públicas solo con la VPN activa; nunca para información confidencial en lugares públicos sin protección de pantalla.
  - No imprimir documentos confidenciales en casa.
  - "ver la Política de seguridad de la información y contraseñas (POL-SEC-001), sección 6".
- §7 Prevención: evaluación del puesto remoto mediante el cuestionario de autoevaluación del Servicio de Prevención antes de empezar.
- §8 Vigencia: desde el 1 de febrero de 2026. Revisión anual por RR. HH.

Referencias salientes:

| Desde | Hacia | Motivo |
|-------|-------|--------|
| POL-HR-002 §5 | POL-FIN-001 §7.1 | Compensación de internet y equipos |
| POL-HR-002 §6 | POL-SEC-001 §6 | VPN y wifi pública |

---

### POL-HR-003 — Política de retribución y bandas salariales (PDF, restringido)

Responsable de la política: Recursos Humanos. Solo administradores.

Índice (igual en base y `v2`):

1. Objeto, alcance y confidencialidad
2. Estructura retributiva
3. Niveles profesionales
4. Bandas salariales
5. Posicionamiento en la banda y revisión salarial
6. Promoción de nivel
7. Vigencia y revisión

Datos:

- §1: Documento restringido. Contiene bandas por nivel, nunca salarios individuales ni datos de personas.
- §2: Salario bruto anual en 14 pagas (12 mensuales y 2 extraordinarias, en junio y diciembre). Plus de nocturnidad: 25 % del salario base por hora trabajada entre las 22:00 y las 6:00.
- §3 Niveles:

  | Nivel | Denominación | Puestos de ejemplo |
  |-------|--------------|--------------------|
  | N1 | Auxiliar | Mozo o moza de almacén, auxiliar administrativo |
  | N2 | Especialista | Carretillero/a, conductor/a, administrativo/a |
  | N3 | Técnico/a | Técnico/a de logística, técnico/a de sistemas |
  | N4 | Coordinador/a | Responsable de equipo, jefe/a de turno |
  | N5 | Jefe/a de departamento | Jefe/a de almacén, jefe/a de departamento |
  | N6 | Director/a | Director/a de área |

- §4 Bandas salariales (salario bruto anual, 14 pagas):

  Base (vigente desde el 1 de febrero de 2026):

  | Nivel | Mínimo | Máximo |
  |-------|--------|--------|
  | N1 | 18.500 € | 21.500 € |
  | N2 | 21.500 € | 25.500 € |
  | N3 | 25.500 € | 32.000 € |
  | N4 | 32.000 € | 40.000 € |
  | N5 | 40.000 € | 55.000 € |
  | N6 | 55.000 € | 80.000 € |

  `v2` (vigente desde el 1 de enero de 2027; actualización general del 3 %, redondeada a la centena más próxima):

  | Nivel | Mínimo | Máximo |
  |-------|--------|--------|
  | N1 | 19.100 € | 22.100 € |
  | N2 | 22.100 € | 26.300 € |
  | N3 | 26.300 € | 33.000 € |
  | N4 | 33.000 € | 41.200 € |
  | N5 | 41.200 € | 56.700 € |
  | N6 | 56.700 € | 82.400 € |

  Nota de consistencia: el mínimo de N1 en ambas versiones está por encima del salario mínimo interprofesional anual.
- §5 Posicionamiento y revisión:
  - Nuevas incorporaciones: entre el mínimo y el punto medio de la banda.
  - Revisión salarial anual con efecto 1 de enero, según la evaluación de desempeño.
  - Nadie cobra por debajo del mínimo de su banda; si una revisión de bandas lo deja por debajo, se ajusta al nuevo mínimo en la misma fecha.
- §6 Promoción de nivel. Requisitos:
  - Al menos 2 años en el nivel actual.
  - Evaluación de desempeño "supera expectativas" en las 2 últimas evaluaciones.
  - Al menos 40 horas de formación acreditada en los 2 últimos años: "ver la Política de formación y desarrollo (POL-HR-004), sección 7".
  - Al promocionar, el salario sube al menos un 5 % y nunca queda por debajo del mínimo de la nueva banda.
- §7 Vigencia: base desde el 1 de febrero de 2026; `v2` desde el 1 de enero de 2027. Revisión anual por RR. HH. y Dirección General.

Referencias salientes:

| Desde | Hacia | Motivo |
|-------|-------|--------|
| POL-HR-003 §6 | POL-HR-004 §7 | La formación cuenta para la promoción de nivel |

Cambios en `v2`: tabla de §4, §7 (fecha), metadatos (versión 2.0). El resto idéntico.

---

### POL-HR-004 — Política de formación y desarrollo (Word, general)

Responsable de la política: RR. HH. — Formación.

Índice (igual en base y `v2`):

1. Objeto y alcance
2. Tipos de formación
3. Presupuesto, horas y condiciones
4. Procedimiento de solicitud de formación
5. Matrícula, desplazamientos y alojamiento
6. Compromiso de permanencia
7. Expediente formativo y desarrollo profesional
8. Vigencia y revisión

Datos:

- §1: Aplica a toda la plantilla.
- §2 Tipos:
  - Obligatoria: prevención de riesgos laborales, seguridad de la información, protección de datos. Se realiza en horario laboral y la paga Acme.
  - De desarrollo: vinculada al puesto o a la carrera profesional, a petición de la persona o de su responsable.
  - Idiomas: según necesidades del puesto.
  - Acme utiliza, cuando procede, la formación bonificada a través de FUNDAE.
- §3 Presupuesto y condiciones:
  - Presupuesto de formación de desarrollo: hasta 1.200 € por persona y año natural (matrícula). Excepciones: las autoriza RR. HH. junto con el director o directora de área.
  - Permiso retribuido de 20 horas anuales para formación vinculada al puesto, para quien tenga al menos 1 año de antigüedad (ET art. 23.3).
  - La formación en horario laboral cuenta como tiempo de trabajo.
- §4 Procedimiento de solicitud (numerado):
  1. Elegir la acción formativa en el catálogo del Portal del Empleado, módulo Formación, o identificar un curso externo.
  2. Comentar la propuesta con el responsable directo.
  3. Registrar la solicitud en el Portal del Empleado al menos 20 días naturales antes del inicio, indicando curso, entidad, fechas, horario, modalidad, lugar, importe de la matrícula y si requiere desplazamiento.
  4. El responsable directo valida o rechaza la solicitud en un máximo de 5 días laborables.
  5. RR. HH. — Formación comprueba el presupuesto y la posible bonificación y responde en un máximo de 5 días laborables.
  6. Si la formación requiere desplazamiento, solicitar el viaje una vez aprobada la formación, según la sección 5 de esta política.
  7. Comprobar si RR. HH. — Formación paga la matrícula directamente a la entidad, que es lo habitual. Si no es posible, pagarla y reclamarla según la sección 5 de esta política.
  8. Asistir a la formación.
  9. Entregar a RR. HH. — Formación el certificado de asistencia o de aprovechamiento en un máximo de 15 días naturales tras la finalización.
  10. RR. HH. — Formación registra la acción en el expediente formativo.
- §5 Matrícula, desplazamientos y alojamiento:
  - Matrícula pagada por la persona: se reclama como gasto: "ver la Política de gastos y dietas (POL-FIN-001), sección 7.2".
  - Desplazamiento y alojamiento para asistir a un curso:
    - Base: "ver la Política de viajes de trabajo (POL-FIN-002), sección 3".
    - `v2`: "ver la Política de gastos y dietas (POL-FIN-001), sección 8".
- §6 Permanencia: formación de desarrollo con matrícula superior a 3.000 € pagada por Acme: pacto de permanencia de 12 meses tras finalizarla, firmado antes de empezar (ET art. 21.4). Si la persona se va antes, devuelve la parte proporcional de la matrícula.
- §7 Expediente formativo y desarrollo: todas las horas acreditadas se registran en el expediente formativo; se tienen en cuenta en la evaluación de desempeño y en las decisiones de promoción de nivel. Sin cifras retributivas ni requisitos de horas de promoción (están en POL-HR-003, restringido; este documento no lo nombra).
- §8 Vigencia: base desde el 1 de febrero de 2026; `v2` (1.1) desde el 1 de enero de 2027. Revisión anual.

Referencias salientes:

| Versión | Desde | Hacia | Motivo |
|---------|-------|-------|--------|
| base y `v2` | POL-HR-004 §5 | POL-FIN-001 §7.2 | Reclamar la matrícula |
| base | POL-HR-004 §5 | POL-FIN-002 §3 | Viajar a un curso |
| `v2` | POL-HR-004 §5 | POL-FIN-001 §8 | Viajar a un curso (sección de viajes) |

Cambios en `v2`: solo la referencia de §5 a POL-FIN-002 §3 pasa a POL-FIN-001 §8, más metadatos (versión 1.1, vigor 1 de enero de 2027) y fecha de §8. El resto idéntico.

---

### POL-FIN-001 — Política de gastos y dietas (Word, general)

Responsable de la política: Administración y Finanzas.

Índice base:

1. Objeto y alcance
2. Principios generales y justificantes
3. Gastos reembolsables y no reembolsables
4. Dietas y alojamiento
5. Procedimiento de presentación de gastos
6. Aprobación de gastos
7. Gastos específicos
   - 7.1 Teletrabajo
   - 7.2 Formación
   - 7.3 Atenciones a clientes y proveedores
8. Incumplimiento, vigencia y revisión

Índice `v2` (§1–§7 conservan número y contenido salvo la tabla de §4):

1–7. Igual que en base
8. Viajes de trabajo (nueva; absorbe POL-FIN-002)
   - 8.1 Ámbito y autorización previa
   - 8.2 Reservas y transporte
   - 8.3 Alojamiento
   - 8.4 Dietas y anticipos
   - 8.5 Liquidación del viaje
   - 8.6 Seguro y asistencia en viaje
9. Incumplimiento, vigencia y revisión (antes §8; ningún documento la referencia)

Datos:

- §1: Gastos realizados por cuenta de Acme por cualquier persona de la plantilla.
- §2 Principios y justificantes:
  - Los gastos deben ser necesarios, razonables y relacionados con la actividad de Acme.
  - Justificante: factura completa a nombre de Acme Logística S.A. con su NIF, o factura simplificada (tique) para importes de hasta 400 €, IVA incluido.
  - Conservar el justificante original en papel hasta que se pague la liquidación.
  - Siempre que sea posible, el gasto se paga directamente por Acme (agencia concertada, orden de compra).
- §3 Gastos:
  - Reembolsables: transporte, alojamiento dentro de los topes de §4, manutención mediante dietas (§4), aparcamiento, peajes, combustible de vehículos de alquiler.
  - Vehículo propio: 0,26 €/km, más peajes y aparcamiento justificados.
  - Taxi o VTC: solo en cualquiera de estos casos (alternativos): sin transporte público razonable, entre las 22:00 y las 7:00 o con material pesado.
  - No reembolsables: multas y sanciones de tráfico, bebidas alcohólicas (salvo en atenciones a clientes y proveedores, §7.3), minibar, gastos personales, servicios de ocio, gastos de acompañantes.
- §4 Dietas y alojamiento:

  Tabla base:

  | Concepto | Territorio nacional | Extranjero |
  |----------|---------------------|------------|
  | Dieta completa (manutención, con pernocta), por día | 45,00 € | 80,00 € |
  | Media dieta (manutención, sin pernocta), por día | 22,00 € | 40,00 € |
  | Alojamiento, tope por noche | 95,00 € (120,00 € en Madrid y Barcelona) | 140,00 € |

  Tabla `v2` (cambia solo la dieta completa nacional):

  | Concepto | Territorio nacional | Extranjero |
  |----------|---------------------|------------|
  | Dieta completa (manutención, con pernocta), por día | 50,00 € | 80,00 € |
  | Media dieta (manutención, sin pernocta), por día | 22,00 € | 40,00 € |
  | Alojamiento, tope por noche | 95,00 € (120,00 € en Madrid y Barcelona) | 140,00 € |

  Reglas (iguales en base y `v2`):
  - Hay derecho a dieta cuando el desplazamiento es fuera del municipio del centro de trabajo y del de residencia.
  - Media dieta: desplazamiento de al menos 5 horas sin pernocta. Dieta completa: con pernocta.
  - Si la organización de un curso o evento incluye las comidas, la dieta completa se reduce a media dieta y la media dieta no se abona.
  - Las dietas se liquidan sin tiques de comida, pero indicando fecha, horas de salida y regreso, destino y motivo.
  - El alojamiento se paga por su importe real, con factura, hasta el tope.
- §5 Procedimiento de presentación de gastos (numerado):
  1. Guardar los justificantes de cada gasto (§2).
  2. Acceder al Portal del Empleado, módulo Gastos, y crear una liquidación por cada viaje o, para gastos sueltos, una por mes natural.
  3. Registrar cada gasto con fecha, concepto, importe, IVA, centro de coste y motivo.
  4. Adjuntar la foto o el PDF de cada justificante.
  5. Para las dietas, indicar destino, fechas y horas de salida y regreso.
  6. Si se recibió un anticipo, indicarlo para que se descuente.
  7. Enviar la liquidación en un máximo de 30 días naturales desde la fecha del gasto o el regreso del viaje. Entre el día 31 y el día 90, la liquidación solo se reembolsa si incluye una justificación escrita del retraso y el responsable directo la aprueba. Los gastos presentados más de 90 días naturales después no se reembolsan.
  8. La persona aprobadora que corresponda (§6) aprueba o rechaza la liquidación en el Portal.
  9. Administración y Finanzas revisa la liquidación en un máximo de 5 días laborables y puede pedir aclaraciones.
  10. El reembolso se abona en la nómina del mes si la liquidación queda aprobada antes del día 20; si no, en la del mes siguiente.
- §6 Aprobación de gastos:
  - Toda liquidación la aprueba, como mínimo, el responsable directo.
  - Según el importe, puede requerirse además la aprobación de un nivel superior de la cadena jerárquica (responsable de equipo, jefe o jefa de departamento, director o directora de área, director o directora financiera o Dirección General).
  - Nadie aprueba sus propios gastos ni los de un superior jerárquico.
  - Los importes que puede aprobar cada nivel figuran en un documento restringido: "ver el Anexo de límites de aprobación por nivel (POL-FIN-001-A), sección 2, documento de acceso restringido". Para saber quién debe aprobar un gasto concreto, consultar al responsable directo o a Administración y Finanzas.
  - **Sin importes de aprobación** en este documento (base ni `v2`).
- §7.1 Teletrabajo:
  - Compensación fija por gastos de teletrabajo (conexión a internet y suministros), abonada en nómina sin justificantes: 30 € al mes en modalidad híbrida; 55 € al mes en teletrabajo completo.
  - Material ergonómico (silla, reposapiés, soporte de portátil): reembolso de hasta 150 € cada 3 años, con autorización previa de RR. HH., mediante el procedimiento de §5.
  - El equipo informático lo entrega Acme y no se reembolsa su compra.
- §7.2 Formación:
  - La matrícula de una formación previamente autorizada la paga Acme directamente a la entidad.
  - Si la persona la paga, la reclama por el procedimiento de §5 adjuntando la factura a nombre de Acme y el certificado de asistencia.
  - Desplazamiento, alojamiento y dietas para asistir a formación: base, "se reclaman según las secciones 4 y 5 de esta política"; `v2`, "se rigen por la sección 8 y se reclaman según las secciones 4 y 5 de esta política".
  - POL-FIN-001 no tiene referencia saliente hacia POL-FIN-002 (no está en el mapa de ADR 0018).
- §7.3 Atenciones a clientes y proveedores:
  - Comidas de trabajo con clientes o proveedores: tope de 60 € por comensal; indicar empresa de los asistentes y motivo.
  - Regalos institucionales a terceros: hasta 50 € por destinatario y año natural.
  - Nunca durante un proceso de compra o licitación abierto con esa empresa.
- §8 (`v2`) Viajes de trabajo: mismos datos que POL-FIN-002 §1–§7 (ver ese bloque), con referencias internas en lugar de externas:
  - 8.1 = POL-FIN-002 §1–§3 (definición, incluye viajes para formación autorizada; autorización previa 7/15 días naturales; aprueba quien corresponda según §6).
  - 8.2 = POL-FIN-002 §4 (Viajes Meridiano; tren clase estándar; avión clase turista si el tren supera 4 horas o destino insular o extranjero; vehículo propio a 0,26 €/km según §3; alquiler categoría económica; taxi según §3).
  - 8.3 = POL-FIN-002 §5 (reserva por la agencia dentro de los topes de §4).
  - 8.4 = POL-FIN-002 §6 (dietas según §4; anticipo de hasta 300 € para viajes de 3 o más noches, pedido con 5 días naturales de antelación).
  - 8.5 = POL-FIN-002 §6 (liquidación según §5 en 30 días naturales desde el regreso).
  - 8.6 = POL-FIN-002 §7 (seguro de asistencia en viaje, +34 900 000 000, 24 horas; Tarjeta Sanitaria Europea en la UE).
  - No menciona POL-FIN-002 ni que absorbe otra política.
- §8 base / §9 `v2` Incumplimiento, vigencia y revisión: los gastos no justificados o contrarios a la política no se reembolsan; el uso fraudulento tiene consecuencias disciplinarias (sin citar POL-CMP-001; no está en el mapa). Vigencia base 1 de febrero de 2026; `v2` 1 de enero de 2027. Revisión anual por Administración y Finanzas.

Referencias salientes:

| Versión | Desde | Hacia | Motivo |
|---------|-------|-------|--------|
| base y `v2` | POL-FIN-001 §6 | POL-FIN-001-A §2 (restringido) | Quién aprueba, según importe |

Cambios en `v2`: tabla de §4 (dieta completa nacional 45,00 € → 50,00 €), nueva §8 Viajes de trabajo, antigua §8 pasa a §9, §7.2 añade la mención a §8, metadatos (versión 2.0, vigor 1 de enero de 2027).

---

### POL-FIN-001-A — Anexo de límites de aprobación por nivel (Word, restringido)

Responsable: Administración y Finanzas. Solo administradores. Sin cambios en `v2`.
Se identifica como anexo de la Política de gastos y dietas (POL-FIN-001).

Índice:

1. Objeto y confidencialidad
2. Límites de aprobación por nivel
3. Reglas de aplicación
4. Vigencia y revisión

Datos:

- §1: Desarrolla quién aprueba cada gasto según su importe. Documento restringido; no se difunde a la plantilla.
- §2 Límites (importe total de la liquidación de gastos o coste total estimado de un viaje en la autorización previa):

  | Nivel de aprobación | Puesto aprobador | Importe máximo que puede aprobar |
  |---------------------|------------------|----------------------------------|
  | A1 | Responsable de equipo | Hasta 500 € |
  | A2 | Jefe/a de departamento | Hasta 2.000 € |
  | A3 | Director/a de área | Hasta 6.000 € |
  | A4 | Director/a financiero/a | Hasta 20.000 € |
  | A5 | Dirección General | Más de 20.000 € |

- §3 Reglas:
  - Aprueba el nivel más bajo cuyo límite cubra el importe total.
  - Prohibido fraccionar liquidaciones o viajes para quedar por debajo de un límite.
  - Atenciones a clientes y proveedores de más de 250 € por evento: como mínimo nivel A3, sea cual sea el total.
  - Liquidaciones de más de 6.000 €: además, doble revisión por Administración y Finanzas.
  - Ausencia de la persona aprobadora más de 5 días laborables: aprueba el nivel inmediatamente superior.
- §4 Vigencia: desde el 1 de febrero de 2026. Revisión anual por Administración y Finanzas.

Referencias salientes: ninguna (la identificación del documento padre no es referencia).

---

### POL-FIN-002 — Política de viajes de trabajo (Word, general, solo base)

Responsable: Administración y Finanzas. Retirada en `v2`.

Índice:

1. Objeto y alcance
2. Definiciones
3. Autorización previa y reservas
4. Transporte
5. Alojamiento
6. Dietas, anticipos y liquidación
7. Seguro y asistencia en viaje
8. Vigencia y revisión

Datos:

- §1: Viajes por cuenta de Acme de cualquier persona de la plantilla, incluidos los desplazamientos para asistir a formación autorizada.
- §2: Viaje de trabajo: desplazamiento fuera del municipio del centro de trabajo y del de residencia. Nacional: dentro de España. Internacional: fuera de España.
- §3 Autorización previa y reservas (destino de la referencia desde POL-HR-004):
  - Solicitar la autorización en el Portal del Empleado, módulo Viajes, con al menos 7 días naturales de antelación (viaje nacional) o 15 días naturales (viaje internacional), indicando destino, fechas, motivo y coste estimado.
  - Los viajes para asistir a una formación se solicitan una vez aprobada la formación, indicando la acción formativa como motivo.
  - Autoriza el responsable directo o, según el coste estimado, el nivel superior que corresponda: "ver la Política de gastos y dietas (POL-FIN-001), sección 6".
  - Las reservas de transporte y alojamiento las hace Viajes Meridiano, con cargo directo a Acme.
- §4 Transporte:
  - Tren: clase estándar (turista).
  - Avión: clase turista, solo si el trayecto en tren supera 4 horas o el destino es insular o extranjero.
  - Vehículo propio: "ver la Política de gastos y dietas (POL-FIN-001), sección 3" (kilometraje).
  - Coche de alquiler: categoría económica.
  - Taxi o VTC: en los casos de POL-FIN-001 §3 (misma referencia).
- §5 Alojamiento: lo reserva la agencia dentro de los topes por noche: "ver la Política de gastos y dietas (POL-FIN-001), sección 4".
- §6 Dietas, anticipos y liquidación:
  - Dietas: "ver la Política de gastos y dietas (POL-FIN-001), sección 4".
  - Anticipo: hasta 300 € para viajes de 3 o más noches, pedido en el Portal con 5 días naturales de antelación; se descuenta en la liquidación.
  - Liquidación: en un máximo de 30 días naturales desde el regreso: "ver la Política de gastos y dietas (POL-FIN-001), sección 5".
- §7 Seguro: póliza de asistencia en viaje de Acme, teléfono +34 900 000 000, 24 horas. En viajes a la UE, llevar la Tarjeta Sanitaria Europea.
- §8 Vigencia: desde el 1 de febrero de 2026. Revisión anual.

Referencias salientes:

| Desde | Hacia | Motivo |
|-------|-------|--------|
| POL-FIN-002 §3 | POL-FIN-001 §6 | Quién autoriza según coste (sin importes) |
| POL-FIN-002 §4 | POL-FIN-001 §3 | Kilometraje, taxi |
| POL-FIN-002 §5 | POL-FIN-001 §4 | Topes de alojamiento |
| POL-FIN-002 §6 | POL-FIN-001 §4, §5 | Dietas y liquidación |

---

### POL-CMP-001 — Código de conducta (PDF, general)

Responsable: Cumplimiento Normativo. Sin cambios en `v2`.

Índice:

1. Objeto y ámbito
2. Principios de actuación
3. Conflictos de interés
4. Regalos e invitaciones
5. Uso de los recursos y confidencialidad
6. Canal interno de información
7. Régimen disciplinario
8. Vigencia y revisión

Datos:

- §1: Aplica a toda la plantilla, dirección incluida.
- §2: Respeto, igualdad y no discriminación; tolerancia cero con el acoso (protocolo de acoso gestionado por RR. HH.); cumplimiento de la ley.
  - El protocolo de acoso no forma parte del corpus: solo se menciona su existencia. Las preguntas sobre su contenido (pasos, plazos, comisión, medidas) deben ser abstenciones que remiten a RR. HH.
- §3: Declarar cualquier conflicto de interés a Cumplimiento Normativo en un máximo de 10 días laborables desde que se conozca, mediante el formulario del Portal del Empleado, módulo Comunicaciones.
- §4 Regalos e invitaciones recibidos:
  - Se pueden aceptar regalos de hasta 50 € de valor por proveedor o cliente y año natural.
  - Por encima de 50 €: rechazarlos o devolverlos e informar a Cumplimiento Normativo.
  - Nunca dinero en efectivo ni equivalentes (tarjetas regalo).
  - Invitaciones a comidas: aceptables si son ocasionales, de valor razonable y con fin profesional, informando al responsable directo; nunca durante un proceso de compra o licitación abierto con esa empresa.
  - Comidas y regalos que paga Acme a terceros: "ver la Política de gastos y dietas (POL-FIN-001), sección 7.3".
- §5: Los recursos de Acme (ordenadores, móviles, vehículos) se usan para fines profesionales. La información interna es confidencial también después del cese.
- §6 Canal interno de información (Ley 2/2023), gestionado por Cumplimiento Normativo: accesible en el Portal del Empleado y desde fuera; admite comunicaciones anónimas; acuse de recibo en un máximo de 7 días naturales; respuesta en un máximo de 3 meses; prohibidas las represalias.
- §7 Régimen disciplinario: los incumplimientos de este código y de las demás políticas de Acme se sancionan según el ET y el convenio colectivo de aplicación como faltas leves, graves o muy graves, según su gravedad, reincidencia y daño causado.
- §8 Vigencia: desde el 1 de febrero de 2026. Revisión anual por Cumplimiento Normativo.

Referencias salientes:

| Desde | Hacia | Motivo |
|-------|-------|--------|
| POL-CMP-001 §4 | POL-FIN-001 §7.3 | Regalos y comidas con proveedores |

---

### POL-SEC-001 — Política de seguridad de la información y contraseñas (PDF, general)

Responsable: Equipo de Seguridad de la Información. Sin cambios en `v2`.

Índice:

1. Objeto y alcance
2. Clasificación de la información
3. Contraseñas y autenticación
4. Uso de equipos y soportes
5. Correo electrónico y suplantación (phishing)
6. Trabajo en remoto y redes
7. Procedimiento de notificación de incidentes de seguridad
8. Incumplimientos
9. Vigencia y revisión

Datos:

- §1: Toda la plantilla y todos los sistemas, equipos y datos de Acme, en cualquier lugar.
- §2 Clasificación:

  | Nivel | Ejemplos |
  |-------|----------|
  | Pública | Web corporativa, catálogo de servicios |
  | Uso interno | Políticas generales, procedimientos internos |
  | Confidencial | Datos de clientes, contratos, tarifas, datos personales de la plantilla |
  | Restringida | Retribuciones, límites de aprobación, configuración de seguridad |

  La información confidencial y restringida solo se comparte con quien la necesita para su trabajo y nunca con servicios externos no autorizados.
- §3 Contraseñas:
  - Longitud mínima: 12 caracteres.
  - Autenticación multifactor (MFA) obligatoria para el correo, la VPN y el Portal del Empleado.
  - Uso obligatorio del gestor de contraseñas corporativo; nunca anotarlas ni compartirlas.
  - No se cambian periódicamente; se cambian de inmediato si hay sospecha de que están comprometidas. No reutilizar ninguna de las 5 últimas.
  - La cuenta se bloquea tras 5 intentos fallidos; el desbloqueo lo hace el CAU.
- §4 Equipos y soportes:
  - Bloqueo de pantalla automático a los 5 minutos de inactividad; bloquear manualmente al levantarse.
  - Memorias USB prohibidas, salvo las cifradas que entrega el CAU.
  - No instalar software no autorizado por el CAU.
- §5 Correo: no abrir adjuntos ni enlaces sospechosos; notificar el correo con el botón "Notificar phishing" y no reenviarlo.
- §6 Trabajo en remoto y redes (destino de la referencia desde POL-HR-002):
  - VPN corporativa obligatoria fuera de las oficinas de Acme.
  - Wifi pública solo con la VPN activa; preferir la conexión compartida del móvil de empresa.
  - Proteger la pantalla en lugares públicos; no dejar el portátil desatendido.
  - No imprimir información confidencial fuera de las oficinas.
- §7 Procedimiento de notificación de incidentes (numerado):
  1. Reconocer el incidente: un correo sospechoso abierto, una infección por software malicioso, un acceso no autorizado, la pérdida o el robo de un ordenador o un móvil, o el envío de información a un destinatario equivocado.
  2. Si se sospecha de malware, desconectar el equipo de la red (wifi y cable) sin apagarlo.
  3. No borrar nada ni intentar investigar por cuenta propia, y no reenviar el correo sospechoso.
  4. Comunicarlo al CAU en un máximo de 1 hora desde que se detecta, en la extensión 4000 o en el teléfono 24 h 910 000 400, y por correo a `seguridad@acme-logistica.example`.
  5. Completar el formulario de incidente de seguridad del Portal del Empleado en un máximo de 24 horas.
  6. En caso de pérdida o robo de un dispositivo, presentar además la denuncia ante la policía en un máximo de 24 horas y adjuntar la copia al formulario.
  7. Si hay datos personales afectados, el CAU avisa al Delegado de Protección de Datos, que valora la notificación a la Agencia Española de Protección de Datos en un máximo de 72 horas desde que Acme tiene constancia, según el RGPD.
  8. Seguir las instrucciones del equipo de Seguridad de la Información, por ejemplo cambiar contraseñas o entregar el equipo.
  9. Recibir la comunicación del cierre del incidente y de las medidas adoptadas, que envía el equipo de Seguridad de la Información.
- §8 Incumplimientos: "ver el Código de conducta (POL-CMP-001), sección 7".
- §9 Vigencia: desde el 1 de febrero de 2026. Revisión anual.

Referencias salientes:

| Desde | Hacia | Motivo |
|-------|-------|--------|
| POL-SEC-001 §8 | POL-CMP-001 §7 | Sanciones por incumplimiento |

---

### POL-SEC-002 — Política de uso de la inteligencia artificial (PDF, general, solo `v2`)

Responsable: Equipo de Seguridad de la Información, con el Delegado de Protección de Datos.
Versión 1.0, vigente desde el 1 de enero de 2027.

Índice:

1. Objeto y alcance
2. Herramientas autorizadas
3. Información que nunca se introduce
4. Uso responsable
5. Solicitud de nuevas herramientas
6. Incumplimientos
7. Vigencia y revisión

Datos:

- §1: Uso de herramientas de inteligencia artificial generativa (asistentes de texto, imagen o código) por toda la plantilla. Marco: RGPD y Reglamento (UE) 2024/1689.
- §2: Solo están autorizadas las herramientas del catálogo del CAU, entre ellas el Asistente IA Acme (entorno corporativo). Prohibido usar herramientas públicas o gratuitas con información de Acme y crear cuentas personales para fines de trabajo.
- §3 Nunca se introduce en ninguna herramienta de IA:
  - información confidencial o restringida: "ver la Política de seguridad de la información y contraseñas (POL-SEC-001), sección 2";
  - datos personales de la plantilla, clientes o proveedores;
  - contraseñas, claves o códigos de acceso.
  - Si se introduce por error, tratarlo como incidente de seguridad: "ver la Política de seguridad de la información y contraseñas (POL-SEC-001), sección 7".
- §4 Uso responsable:
  - Revisar siempre el resultado antes de usarlo; la responsabilidad es de la persona que lo usa.
  - Ninguna decisión sobre personas (selección, evaluación, sanciones) se toma solo con IA.
  - Indicar que un contenido se ha generado con IA cuando se envíe fuera de Acme.
- §5 Nuevas herramientas: solicitud al CAU; la evalúan Seguridad de la Información y el DPD en un máximo de 15 días laborables.
- §6 Incumplimientos: "ver el Código de conducta (POL-CMP-001), sección 7".
- §7 Vigencia: desde el 1 de enero de 2027. Revisión anual.

Referencias salientes:

| Desde | Hacia | Motivo |
|-------|-------|--------|
| POL-SEC-002 §3 | POL-SEC-001 §2 | Sin datos confidenciales en herramientas de IA |
| POL-SEC-002 §3 | POL-SEC-001 §7 | Introducción por error = incidente (misma pareja del mapa) |
| POL-SEC-002 §6 | POL-CMP-001 §7 | Sanciones |

---

### POL-OPS-001 — Política de seguridad y salud en el almacén (PDF, general)

Responsable: Servicio de Prevención. Sin cambios en `v2`.

Índice:

1. Objeto y alcance
2. Responsabilidades
3. Equipos de protección individual (EPI)
4. Circulación, carretillas y manipulación de cargas
5. Procedimiento en caso de accidente
6. Emergencias y evacuación
7. Vigencia y revisión

Datos:

- §1: Almacenes de Getafe, Zaragoza y Riba-roja de Túria, incluidos muelles de carga; aplica también a personal de empresas externas y de ETT. Marco: Ley 31/1995.
- §2: Servicio de Prevención (evaluación de riesgos, investigación); jefe o jefa de turno (cumplimiento en su turno, primera respuesta); delegados y delegadas de prevención (participación); cada persona trabajadora (usar EPI, comunicar riesgos).
- §3 EPI:
  - Calzado de seguridad S3: obligatorio en todo el almacén.
  - Chaleco de alta visibilidad: obligatorio en almacén y muelles.
  - Guantes anticorte: al manipular flejes o cajas.
  - Casco: en zonas de estanterías de altura y en muelles durante la carga.
  - Los EPI los entrega Acme y se renuevan cuando se deterioran.
- §4 Circulación y cargas:
  - Velocidad máxima de carretillas: 10 km/h en pasillos; 5 km/h en muelles y cruces con zonas peatonales.
  - Solo conduce carretillas quien tiene formación de carretillero y autorización escrita del jefe o jefa de almacén.
  - Prohibido usar el móvil mientras se conduce una carretilla.
  - Pasillos peatonales señalizados en verde; prohibido invadirlos con carga.
  - Manipulación manual: máximo 25 kg por persona; por encima, ayuda mecánica o dos personas.
- §5 Procedimiento en caso de accidente (numerado; **procedimiento PDF largo que debe cruzar un salto de página**):
  1. Proteger: detener la actividad en la zona, parar las carretillas y la maquinaria cercanas y señalizar el lugar.
  2. Valorar: comprobar si la persona herida está consciente y respira. No moverla salvo peligro inmediato (incendio, caída de carga).
  3. Si la lesión es grave (pérdida de conciencia, hemorragia importante, caída desde altura, atrapamiento), llamar al 112 indicando la dirección del centro.
  4. Avisar al equipo de primeros auxilios del turno (extensión 5500) y al jefe o jefa de turno.
  5. Socorrer: solo el personal formado presta primeros auxilios. Hay un botiquín junto a cada muelle y un desfibrilador (DEA) en la recepción de cada almacén.
  6. El jefe o jefa de turno designa a una persona para recibir a los servicios de emergencia en la entrada principal.
  7. Si la lesión es leve, el jefe o jefa de turno entrega el volante de asistencia y la persona acude a Mutua Horizonte, no al centro de salud público. Nunca acude sola si no puede desplazarse con seguridad.
  8. Preservar la escena: no mover cargas ni equipos ni limpiar la zona hasta que lo autorice el Servicio de Prevención. El jefe o jefa de turno toma fotografías.
  9. El jefe o jefa de turno informa al Servicio de Prevención (extensión 5000 o `prevencion@acme-logistica.example`) en un máximo de 2 horas.
  10. La persona accidentada, si puede, y los testigos completan el formulario de comunicación de accidente del Portal del Empleado en un máximo de 24 horas.
  11. El Servicio de Prevención comunica a la autoridad laboral en un máximo de 24 horas los accidentes graves, muy graves o mortales y los que afectan a más de 4 personas, y presenta el parte de accidente en el sistema Delt@ en un máximo de 5 días hábiles cuando hay baja.
  12. El Servicio de Prevención investiga el accidente con los delegados de prevención en un máximo de 7 días naturales y propone medidas correctoras.
  13. Baja y reincorporación de la persona accidentada: "ver la Política de vacaciones y permisos (POL-HR-001), sección 6".
  - Los incidentes sin lesión (casi accidentes) se comunican también con el formulario en un máximo de 24 horas.
- §6 Emergencias: alarma acústica continua = evacuación; salir por la ruta señalizada sin usar carretillas; punto de encuentro en el aparcamiento exterior de cada almacén; un simulacro de evacuación al año como mínimo.
- §7 Vigencia: desde el 1 de febrero de 2026. Revisión anual y tras cualquier accidente grave.

Referencias salientes:

| Desde | Hacia | Motivo |
|-------|-------|--------|
| POL-OPS-001 §5 (paso 13) | POL-HR-001 §6 | Baja tras un accidente de trabajo |

---

## Parte 3. Listas de comprobación

### 3.1 Casos difíciles por formato (S5, ADR 0016)

| Caso | PDF | Word |
|------|-----|------|
| Documento restringido | POL-HR-003 | POL-FIN-001-A |
| Tabla | POL-HR-003 §4 (bandas salariales); POL-HR-001 §3 (días por antigüedad) | POL-FIN-001 §4 (dietas); POL-FIN-001-A §2 (límites de aprobación) |
| Procedimiento numerado | POL-SEC-001 §7 (notificación de incidentes, 9 pasos); POL-OPS-001 §5 (accidente, 13 pasos) | POL-FIN-001 §5 (presentación de gastos, 10 pasos); POL-HR-004 §4 (solicitud de formación, 10 pasos) |
| Procedimiento que cruza un salto de página | POL-OPS-001 §5: debe empezar en la página 1 y terminar en la página 2 (§1–§4 ocupan la mayor parte de la página 1) | — |
| Encabezado y pie repetidos | Todos los PDF (texto en §1.4) | — (Word sin encabezado ni pie) |
| Cambio de tabla entre versiones | POL-HR-003 §4 (bandas); POL-HR-001 §3 (totales) | POL-FIN-001 §4 (dieta completa nacional) |

- [ ] Cada tabla y procedimiento anterior existe completo en su documento.
- [ ] Ningún PDF depende de imágenes escaneadas (solo PDF digital).

### 3.2 Cambios de `v2` (S6, ADR 0017 y 0018)

| # | Documento | Cambio (antes → después) |
|---|-----------|--------------------------|
| 1 | POL-HR-001 | §2 vacaciones: 22 días laborables → 23 días laborables; §3 totales: 22/23/24 → 23/24/25 (días adicionales sin cambio: 0/1/2); versión 1.0 → 2.0; vigor 1 de febrero de 2026 → 1 de enero de 2027 |
| 2 | POL-SEC-002 | No existe → nueva, versión 1.0, PDF, general, vigor 1 de enero de 2027 |
| 3 | POL-FIN-002 | Existe (1.0) → retirada; sus reglas pasan a POL-FIN-001 §8 |
| 3 | POL-FIN-001 | Sin sección de viajes → nueva §8 Viajes de trabajo (8.1–8.6); "Incumplimiento, vigencia y revisión" §8 → §9; §7.2 añade la mención a §8 |
| 4 | POL-FIN-001 | §4 dieta completa nacional: 45,00 € → 50,00 € (resto de la tabla sin cambios); versión 1.0 → 2.0; vigor → 1 de enero de 2027 |
| 5 | POL-HR-003 | §4 bandas: N1 18.500–21.500 → 19.100–22.100; N2 21.500–25.500 → 22.100–26.300; N3 25.500–32.000 → 26.300–33.000; N4 32.000–40.000 → 33.000–41.200; N5 40.000–55.000 → 41.200–56.700; N6 55.000–80.000 → 56.700–82.400; versión 1.0 → 2.0 |
| 6 | POL-HR-004 | §5 referencia de viaje: POL-FIN-002 §3 → POL-FIN-001 §8; versión 1.0 → 1.1; resto idéntico |
| — | POL-HR-002, POL-FIN-001-A, POL-CMP-001, POL-SEC-001, POL-OPS-001 | Sin cambios (versión 1.0, vigor 1 de febrero de 2026) |

Referencias en `v2` (ADR 0018):

- Sustituida: POL-HR-004 → POL-FIN-002 §3 pasa a POL-HR-004 → POL-FIN-001 §8.
- Eliminadas: POL-FIN-002 → POL-FIN-001 (§3, §4, §5, §6) desaparecen con el documento.
- Añadidas: POL-SEC-002 → POL-SEC-001 (§2, §7); POL-SEC-002 → POL-CMP-001 §7.
- Comprobaciones:
  - [ ] Ningún documento `v2` menciona POL-FIN-002 ni "Política de viajes de trabajo" como documento.
  - [ ] Las referencias de documentos sin cambios siguen siendo válidas en `v2`: POL-HR-002 → POL-FIN-001 §7.1, POL-CMP-001 → POL-FIN-001 §7.3, POL-OPS-001 → POL-HR-001 §6, POL-HR-003 → POL-HR-004 §7 (por eso POL-FIN-001 `v2` conserva §1–§7).
  - [ ] Los documentos `v2` no mencionan valores anteriores.

### 3.3 Reglas de no filtración (S4, ADR 0015 y 0018)

Nunca aparecen en un documento general (POL-HR-001, POL-HR-002, POL-HR-004, POL-FIN-001,
POL-FIN-002, POL-CMP-001, POL-SEC-001, POL-SEC-002, POL-OPS-001), en ninguna versión:

- [ ] Ninguna banda salarial, mínimo, máximo ni cifra de la tabla de POL-HR-003 §4 (base o `v2`), ni el plus de nocturnidad, ni el incremento mínimo por promoción, ni los requisitos de promoción de POL-HR-003 §6 (2 años, 40 horas, "supera expectativas").
- [ ] Ningún importe de aprobación ni código de nivel (A1–A5) de POL-FIN-001-A: 500 €, 2.000 €, 6.000 €, 20.000 €, el umbral de 250 € por evento ni la regla de 5 días de ausencia.
- [ ] POL-FIN-001 §6 solo dice que la aprobación depende del nivel de la persona aprobadora y nombra POL-FIN-001-A como documento restringido, sugiriendo consultar al responsable directo o a Administración y Finanzas.
- [ ] POL-FIN-002 §3 remite a POL-FIN-001 §6 sin importes.
- [ ] Ningún documento general nombra POL-HR-003.
- [ ] Ningún dato personal: sin nombres, DNI, salarios individuales, saldos de vacaciones ni ejemplos con personas identificables; solo funciones, buzones genéricos y extensiones.
- [ ] Los importes permitidos en documentos generales no coinciden con los restringidos: 0,26 €/km, 22/40/45/50/80 € de dietas, 95/120/140 € de alojamiento, 30/55 € de teletrabajo, 150 € de material ergonómico, 60 € por comensal, 50 € de regalos, 300 € de anticipo, 400 € de factura simplificada, 1.200 € y 3.000 € de formación.

### 3.4 Cadena de la pregunta combinada (S8, ADR 0003 y 0018)

Pregunta: "Si viajo a otra provincia por un curso, ¿qué me cubren y quién me lo aprueba?"
(supuesto: curso de varios días con pernocta, en territorio nacional).

Versión base (POL-HR-004 → POL-FIN-002 → POL-FIN-001 → POL-FIN-001-A):

| Paso | Documento y sección | Datos que aporta |
|------|---------------------|------------------|
| 1 | POL-HR-004 §4, §3, §5 | Solicitar la formación en el Portal con 20 días naturales de antelación; la validan el responsable directo (5 días laborables) y RR. HH. — Formación (5 días laborables); Acme paga la matrícula (presupuesto de hasta 1.200 € por persona y año); viaje según POL-FIN-002 §3; matrícula pagada por la persona según POL-FIN-001 §7.2 |
| 2 | POL-FIN-002 §3–§7 | Autorización previa en el Portal, módulo Viajes, con 7 días naturales de antelación, una vez aprobada la formación; reservas por Viajes Meridiano; tren clase estándar (avión turista si el tren supera 4 horas); vehículo propio por kilometraje; anticipo de hasta 300 € si son 3 o más noches; seguro de asistencia; autoriza el responsable directo o el nivel superior según POL-FIN-001 §6 |
| 3 | POL-FIN-001 §3, §4, §5, §6 | 0,26 €/km; dieta completa nacional 45,00 € al día (media dieta si el curso incluye las comidas); alojamiento hasta 95,00 € por noche (120,00 € en Madrid y Barcelona); liquidación en el Portal en 30 días naturales desde el regreso; la aprobación depende del nivel de la persona aprobadora; los importes están en POL-FIN-001-A (restringido) |
| 4 | POL-FIN-001-A §2, §3 | Solo administradores: aprueba el nivel más bajo que cubra el total (A1 hasta 500 €, A2 hasta 2.000 €, A3 hasta 6.000 €, A4 hasta 20.000 €, A5 más de 20.000 €). Persona empleada: el asistente indica que está en un documento restringido y que consulte al responsable directo o a Administración y Finanzas, sin importes |

Versión `v2` (POL-HR-004 → POL-FIN-001 → POL-FIN-001-A):

| Paso | Documento y sección | Datos que aporta |
|------|---------------------|------------------|
| 1 | POL-HR-004 §4, §3, §5 | Igual que en base, pero el viaje remite a POL-FIN-001 §8 |
| 2 | POL-FIN-001 §8, §3, §4, §5, §6 | Las mismas reglas de viaje (8.1–8.6) y gastos; dieta completa nacional 50,00 € al día; resto igual |
| 3 | POL-FIN-001-A §2, §3 | Igual que en base (sin cambios) |

Otras preguntas combinadas que el contenido permite (no exhaustivo):

- Teletrabajo y gastos: POL-HR-002 §5 → POL-FIN-001 §7.1 (30 € o 55 € al mes; material ergonómico hasta 150 €).
- Teletrabajo y seguridad: POL-HR-002 §6 → POL-SEC-001 §6 (VPN, wifi pública).
- Regalos de proveedores: POL-CMP-001 §4 (aceptar hasta 50 €) → POL-FIN-001 §7.3 (comidas pagadas por Acme hasta 60 € por comensal).
- Accidente en el almacén y baja: POL-OPS-001 §5 → POL-HR-001 §6 (complemento hasta el 100 % desde el primer día).
- Incumplimiento de seguridad o de IA: POL-SEC-001 §8 / POL-SEC-002 §6 → POL-CMP-001 §7.

### 3.5 Mapa completo de referencias (S7, ADR 0018)

| Desde | Hacia | Base | `v2` |
|-------|-------|------|------|
| POL-HR-002 §5 | POL-FIN-001 §7.1 | Sí | Sí |
| POL-HR-002 §6 | POL-SEC-001 §6 | Sí | Sí |
| POL-HR-004 §5 | POL-FIN-001 §7.2 | Sí | Sí |
| POL-HR-004 §5 | POL-FIN-002 §3 | Sí | No |
| POL-HR-004 §5 | POL-FIN-001 §8 | No | Sí |
| POL-FIN-002 §3, §4, §5, §6 | POL-FIN-001 §6, §3, §4, §5 | Sí | No (documento retirado) |
| POL-FIN-001 §6 | POL-FIN-001-A §2 | Sí | Sí |
| POL-CMP-001 §4 | POL-FIN-001 §7.3 | Sí | Sí |
| POL-SEC-001 §8 | POL-CMP-001 §7 | Sí | Sí |
| POL-OPS-001 §5 | POL-HR-001 §6 | Sí | Sí |
| POL-HR-003 §6 | POL-HR-004 §7 | Sí | Sí |
| POL-SEC-002 §3 | POL-SEC-001 §2, §7 | No | Sí |
| POL-SEC-002 §6 | POL-CMP-001 §7 | No | Sí |

Ninguna otra referencia entre documentos de Acme está permitida.

### 3.6 Proceso (S1, ADR 0019)

1. T1: el subagente redactor escribe esta ficha.
2. T2–T3: el mismo redactor escribe los documentos base y `v2` a partir de esta ficha.
3. T4: un subagente revisor (solo lectura) comprueba ficha y documentos contra S1–S9.
4. T5: el redactor corrige; el propietario aprueba. La ficha aprobada es la fuente de verdad del conjunto de evaluación.
