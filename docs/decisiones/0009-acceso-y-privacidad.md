# ADR 0009 — Control de acceso y privacidad de las trazas

- Estado: Aceptada
- Fecha: 2026-12-18
- Decidido por: responsable del proyecto

## Contexto

La ADR 0002 incluye los documentos internos en el alcance, la ADR 0004 añade un
administrador que puede forzar actualizaciones y la ADR 0006 registra trazas
completas con acceso restringido y un periodo de conservación. Quedaron abiertos
quién es quién, quién lee las trazas y durante cuánto tiempo se conservan.

## Alternativas consideradas

Identificación de los usuarios:

- **Usuarios simulados con inicio de sesión** — unos pocos usuarios de prueba
  (empleado, administrador); muestra el control de acceso sin servicios
  externos.
- **Inicio de sesión corporativo (Google, Microsoft)** — lo que usaría una
  empresa real; configuración considerable.
- **Sin inicio de sesión, selector de rol** — esfuerzo mínimo; no protege nada.

Quién lee las trazas:

- **Solo los administradores** — un único rol con privilegios.
- **Un rol de auditoría independiente** — mínimo privilegio; un rol más.
- **Nadie a través de la interfaz** — las trazas solo se leen desde el
  almacenamiento.

Conservación:

- **30 días** — lo más respetuoso con la privacidad; poco historial.
- **90 días** — equilibrio habitual entre auditoría y privacidad.
- **1 año** — historial largo; se acumulan muchos datos personales.

## Decisión

- **Usuarios simulados con inicio de sesión**: un pequeño conjunto de usuarios de
  prueba con dos roles, empleado y administrador. En una empresa real se
  sustituiría por el inicio de sesión corporativo.
- **Solo los administradores leen las trazas.** Los administradores también
  fuerzan las actualizaciones (ADR 0004).
- **Las trazas se eliminan a los 90 días.**

## Consecuencias

- La recuperación y las respuestas deben respetar el rol: los documentos
  internos solo se usan para los usuarios que tienen permiso para verlos.
- Los usuarios de prueba y sus credenciales son datos de prueba para el
  desarrollo y nunca deben ser credenciales reales ni secretos incluidos en el
  repositorio.
- La eliminación de las trazas a los 90 días debe hacerse automáticamente, no a
  mano.
- Un mismo rol reúne la administración y la auditoría; separarlas es una posible
  mejora posterior.
