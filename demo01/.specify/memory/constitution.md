<!--
Sync Impact Report
- Version change: none -> 1.0.0
- Modified principles: none; initial constitution established
- Added sections: Core Principles, Additional Constraints, Development Workflow,
  Governance
- Removed sections: none
- Follow-up TODOs: confirm the original ratification date
-->

# Demo01 Constitution

## Core Principles

### I. Código limpio y mantenible
El código MUST ser claro, cohesivo y fácil de modificar. Las funciones y módulos
MUST tener responsabilidades delimitadas, evitar duplicación innecesaria y usar
nombres descriptivos. Los comentarios MUST estar en español y explicar decisiones
o reglas no evidentes, no repetir literalmente el código.

Rationale: una base de código comprensible reduce el coste de mantenimiento y
permite que el proyecto sea evolucionado por distintas personas.

### II. Interfaz accesible y responsiva
La interfaz MUST diseñarse mobile-first y MUST funcionar en las resoluciones
objetivo sin desplazamiento horizontal accidental. Toda interacción MUST poder
realizarse con teclado, conservar un orden de foco lógico y exponer nombres,
estados y mensajes comprensibles para tecnologías de asistencia. El contraste,
los tamaños de interacción y los estados de error MUST ser verificables durante
la revisión manual.

Rationale: la accesibilidad y la adaptación a pantallas pequeñas son requisitos
funcionales, no mejoras posteriores.

### III. Simplicidad tecnológica
El proyecto MUST usar únicamente HTML, CSS y JavaScript vanilla, salvo una
decisión de gobierno posterior que modifique esta constitución. No se añadirán
frameworks, librerías ni herramientas externas cuando la plataforma web nativa
resuelva el requisito con complejidad razonable.

Rationale: limitar la superficie tecnológica facilita el aprendizaje, la
portabilidad y la ejecución del proyecto.

### IV. Persistencia local
Los datos de la aplicación MUST persistir en `localStorage` para simular una base
de datos. Las operaciones de lectura y escritura MUST centralizarse en una capa
identificable, manejar datos ausentes o inválidos sin romper la interfaz y
mantener un formato serializable y versionable.

Rationale: una frontera explícita de persistencia permite sustituir el simulador
por un servicio real sin mezclar almacenamiento con la presentación.

### V. Pruebas manuales de operaciones críticas
El 100% de las funciones críticas de creación, lectura, actualización y borrado
(CRUD) MUST contar con pruebas manuales documentadas. Cada prueba MUST indicar
precondiciones, pasos, datos usados y resultado esperado, y MUST cubrir al menos
el caso exitoso, datos inválidos y persistencia tras recargar cuando aplique.

Rationale: las pruebas documentadas hacen reproducible la verificación de los
flujos que pueden alterar o perder datos.

### VI. Autocontención y ausencia de dependencias externas
El proyecto MUST ejecutarse con sus archivos versionados y las capacidades
estándar del navegador, sin CDN, paquetes descargados en tiempo de ejecución,
servicios externos ni dependencias no versionadas. Los recursos necesarios MUST
estar incluidos localmente y el funcionamiento básico MUST permanecer disponible
sin conexión a Internet.

Rationale: la autocontención garantiza instalaciones reproducibles y reduce
riesgos operativos y de disponibilidad.

## Additional Constraints

La estructura del proyecto MUST separar, como mínimo, el marcado, los estilos y
la lógica cuando su tamaño lo justifique. Los datos almacenados en el navegador
MUST tratarse como datos locales no sensibles; nunca se almacenarán secretos,
credenciales ni información que requiera protección fuera de un entorno local.

## Development Workflow

Cada cambio MUST comprobar su impacto en los seis principios. Antes de dar por
terminada una funcionalidad CRUD, la persona responsable MUST ejecutar y
documentar sus pruebas manuales. La revisión MUST incluir teclado, foco,
mensajes de estado, viewport móvil y persistencia tras recarga. Las decisiones
que introduzcan complejidad o una excepción tecnológica MUST registrar su motivo
y alcance en la documentación del cambio.

## Governance

Esta constitución prevalece sobre prácticas informales del proyecto. Toda
enmienda MUST describir el motivo, el impacto, los principios afectados y la
migración necesaria; además, MUST actualizar este documento y su informe de
impacto en el mismo cambio. La revisión de cumplimiento MUST realizarse antes
de integrar cambios funcionales y MUST verificar accesibilidad, simplicidad,
persistencia, pruebas CRUD y autocontención según corresponda.

Las versiones siguen SemVer: MAJOR para eliminar o redefinir de forma
incompatible un principio; MINOR para añadir un principio o ampliar
materialmente el gobierno; PATCH para aclaraciones o correcciones sin cambio
semántico. La fecha de última enmienda se actualiza en cada cambio efectivo.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): confirmar fecha de adopción original | **Last Amended**: 2026-08-27
