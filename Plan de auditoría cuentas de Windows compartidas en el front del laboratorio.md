# Plan de auditoría: cuentas de Windows compartidas en el front del laboratorio (R-01)

**Integrantes:** Manuela Castaño García · Juan Pablo Orozco Motta
**Asignatura:** Auditoría de Sistemas (ET0114) · **Docente:** Juan Guillermo Duque
**Matriz de riesgos vigente (anexo en Excel):** [Matriz de riesgos CPO.xlsx](Matriz%20de%20riesgos%20CPO.xlsx)

---

## 1. Equipo, caso y continuidad

Continuamos con el mismo equipo y caso: el **laboratorio clínico del Centro Policlínico del Olaya (CPO)**, que en Medellín presta servicio a la EPS Salud Total, con foco en el **control de acceso y la gestión de identidades en los computadores del front**, como en el [taller de elección de marcos](Elecci%C3%B3n%20de%20marcos%20para%20auditor%C3%ADa%20de%20sistemas.md) y el [taller de matriz de riesgos](Taller%20matriz%20inicial%20de%20riesgos%20de%20sistemas.md).

- **Matriz:** sin cambios de fondo; se conservan los identificadores R-01 a R-05, los valores y los controles. Solo se pasó a Excel y se corrigió ortografía.
- **Marcos:** se usa **ISO/IEC 27001** como referente principal y **COBIT** para las responsabilidades sobre identidades. **ITIL no se usa** porque el riesgo trata de identidades y trazabilidad, no de incidentes (ITIL sigue aplicando a R-05).
- **Exposición del 30 de octubre:** no se recibieron correcciones; se mantiene el enfoque presentado.

## 2. Contexto y riesgo seleccionado

En el front trabajan cuatro transcriptores, cada uno con un computador y un usuario en el dominio `SaludTotal\usuario`, administrado por TI con soporte remoto. De 6:00 a 10:00 a. m. reciben pacientes, facturan y los envían a toma de muestras. Después de las 10:00 a. m., auxiliares y bacteriólogas usan los mismos equipos con las cuentas de los transcriptores, porque no tienen usuario propio.

| Campo | R-01 · Cuentas de Windows compartidas (fila de la matriz vigente) |
| --- | --- |
| **Activo** | Cuentas de usuario de Windows de los computadores del front (A1). |
| **Amenaza** | Auxiliares, bacteriólogas o cualquier persona con acceso al equipo operan con la cuenta de un transcriptor. |
| **Vulnerabilidad** | Auxiliares y bacteriólogas no tienen usuario propio; la práctica habitual es usar las cuentas de los transcriptores. |
| **Consecuencia** | Un dato de paciente, un resultado o un movimiento de caja podría consultarse o modificarse sin saber quién lo hizo, lo que impide investigar incidentes y asignar responsabilidades. |
| **P × I = nivel** | 5 (ocurre a diario) × 4 (expone información sensible y rompe la trazabilidad) = **20, Crítico**. |
| **Control actual** | Un usuario por transcriptor, no por persona que usa el equipo; no se conoce un control compensatorio. |
| **Control propuesto** | Cuenta individual para cada auxiliar y bacterióloga según su rol, y política escrita que prohíba usar cuentas ajenas. |

## 3. Justificación y objetivo

Además de ser el riesgo de mayor nivel, R-01 es la **causa de fondo de R-02, R-03 y R-04**: la sesión de Windows es la entrada a caja, Tharsis, el aplicativo de Salud Total y la agenda; si no se sabe quién la abrió, no se sabe quién actuó después. El control es **concreto** (una cuenta de dominio por persona y el registro de inicios de sesión), el ámbito es **acotado** (cuatro equipos, tres cargos, un horario conocido) y hay **evidencia que se puede pedir** a TI y a la coordinación (cuentas, configuración, registros y turnos).

> **Objetivo:** determinar si cada persona que operó los cuatro computadores del front del laboratorio del CPO entre el 1 de agosto y el 31 de octubre de 2026 inició sesión con una cuenta de dominio individual asignada a su nombre, de forma que cada inicio de sesión del periodo pueda atribuirse a una sola persona.

## 4. Alcance funcional y exclusiones

| Límite | Definición |
| --- | --- |
| **Proceso** | Asignación y uso de cuentas de dominio para iniciar sesión en Windows en los equipos del front. |
| **Sistema** | Los cuatro computadores del front, las cuentas del dominio `SaludTotal` habilitadas en ellos, la configuración del dominio que define quién inicia sesión y qué se registra, y el registro de seguridad de Windows. |
| **Población** | (a) Personas que operaron los equipos (transcriptores, auxiliares, bacteriólogas); (b) cuentas con permiso o actividad en los equipos; (c) inicios y desbloqueos de sesión del periodo. |
| **Periodo** | 1 de agosto a 31 de octubre de 2026: trimestre reciente que cubre varias rotaciones de turno. Si la retención de registros es menor, se reduce y se declara como limitación. |
| **Responsables** | Coordinación del laboratorio (turnos y uso de equipos), TI (cuentas, configuración, registros), talento humano (planta y cargos). |

| Exclusión | Razón | ¿Limita la conclusión? |
| --- | --- | --- |
| Accesos dentro de Tharsis, caja, agenda y aplicativo de Salud Total | Son R-03 y R-04, con otros controles y responsables. | Sí: solo se sabrá quién abrió la sesión de Windows, no quién hizo cada acción en las aplicaciones. |
| Contraseñas escritas en papel (R-02) | Es otro riesgo y otro control. | No. Si se observan, se anotan como indicio, sin copiarlas. |
| Bajas y retiro de personal (A5) | No hace parte de R-01. | Parcialmente: no se evaluará la desactivación de cuentas de retirados. |
| Equipos de otras áreas y contenido clínico | Fuera del front; los registros pedidos no contienen datos de pacientes. | No. |

## 5. Criterios de evaluación

ISO/IEC 27001:2022 (Anexo A) y COBIT 2019 explican por qué se espera cada condición; la regla operativa debe venir de la política interna, que aún no conocemos. No se atribuyen plazos ni porcentajes a ningún marco.

| ID | Control | Condición esperada | Fuente | Estado |
| --- | --- | --- | --- | --- |
| C-1 | Identidad individual | Cada persona que usa los equipos tiene una cuenta propia y nominativa; una cuenta compartida solo existe si está autorizada y documentada. | Política de control de acceso del CPO o del dominio. Referentes: ISO 27001 5.16; COBIT DSS05.04. | Por confirmar mediante solicitud de la política vigente. |
| C-2 | Credenciales personales | Cada persona usa solo su cuenta; las credenciales no se comparten. | Política de contraseñas o uso aceptable. Referente: ISO 27001 5.17. | Por confirmar mediante solicitud de la política vigente. |
| C-3 | Registro de inicios de sesión | Cada inicio de sesión queda registrado con cuenta, equipo y hora, y se conserva durante el periodo. | Política de registro y retención o configuración del dominio. Referentes: ISO 27001 8.15 y 8.17. | Por confirmar mediante solicitud de la política y la configuración. |
| C-4 | Aprobación de cuentas | Un responsable definido solicita y aprueba las cuentas del personal del laboratorio. | Matriz de roles de TI. Referente: COBIT DSS05.04. | Por confirmar mediante solicitud de la matriz de roles. |

Estos criterios aplican porque el laboratorio trata datos de salud: la Ley 1581 de 2012 (art. 4, lit. g) exige medidas para evitar el acceso no autorizado, y sin identidades individuales no se puede demostrar quién accedió.

## 6. Programa de trabajo

| | **P1 · Diseño del control** | **P2 · Operación: personas ↔ cuentas** | **P3 · Operación: inicios de sesión ↔ turnos** |
| --- | --- | --- | --- |
| **Qué se obtiene** | Políticas vigentes (versión, responsable), procedimiento de solicitud de cuentas, matriz de roles y configuración del dominio para los cuatro equipos (quién puede iniciar sesión, auditoría de inicios habilitada, retención). | Listado del personal que operó los equipos, con cargo y fechas; listado de cuentas habilitadas en los equipos (titular, estado, creación, último inicio); solicitudes de cuenta aprobadas. | Extracto del registro de seguridad de Windows del periodo (p. ej., eventos 4624 de inicio de sesión y 4801 de desbloqueo); cuadros de turnos y ausencias registradas. |
| **Qué hace el auditor** | Entrevista a coordinación y TI, recorre el front después de las 10:00 a. m. sin registrar contraseñas ni datos de pacientes, y compara política, configuración y práctica observada. | Une ambos listados con un código por persona, busca una cuenta propia para cada persona, un único titular para cada cuenta y su aprobación. | Confirma la sincronización de relojes, toma cada inicio de sesión de la muestra, identifica al titular de la cuenta y verifica si estaba en turno; busca sesiones simultáneas de una cuenta en dos equipos. Corrobora cada diferencia con un registro, no solo con explicaciones verbales. |
| **Criterio** | C-1 a C-4 | C-1 y C-4 | C-1, C-2 y C-3 |
| **Población o muestra** | Cuatro equipos y documentos vigentes en el periodo. | Población completa (área acotada; supuesto por confirmar). | Todos los inicios y desbloqueos del periodo. Muestra propuesta: dos días hábiles por semana al azar, incluyendo días con cambio de turno, revisando todos sus eventos; si TI entrega el extracto completo, se revisa toda la población. No se conoce aún el número de eventos. |
| **Evidencia conservada** | Políticas con fecha de vigencia, extracto de configuración con fecha y responsable, notas de entrevista y recorrido. | Listados originales con fecha de extracción y hoja de conciliación. | Extracto del registro con fecha y filtros, turnos usados, hoja de resultados por evento. |
| **Excepciones** | No hay política o no trata cuentas compartidas; no hay responsable; la auditoría de inicios no está habilitada o la retención no cubre el periodo (P3 queda sin evidencia); la práctica difiere de la política. | Persona sin cuenta propia; cuenta genérica o sin titular; titular fuera de la planta; cuenta compartida no autorizada; cuenta sin aprobación. | Cuenta de un transcriptor usada cuando no estaba en turno o tenía ausencia registrada; sesiones simultáneas; días sin registros; diferencias de hora que impiden comparar. |

La entrevista de P1 sirve para entender el proceso; ninguna conclusión sobre la operación se apoya solo en ella, porque P2 y P3 la corroboran con listados, configuración y registros.

**Trazabilidad**

| Riesgo | Control | Criterio y fuente | Procedimiento | Población o muestra | Evidencia esperada |
| --- | --- | --- | --- | --- | --- |
| R-01 | Cuenta individual por persona | C-1 · política de acceso (por confirmar); ISO 27001 5.16 | P1, P2 | Personas y cuentas del periodo | Política, listados de personal y cuentas, conciliación |
| R-01 | Uso exclusivo de la propia cuenta | C-2 · política de contraseñas (por confirmar); ISO 27001 5.17 | P3 | Inicios de sesión de los días de la muestra | Registro de seguridad, turnos, resultados por evento |
| R-01 | Registro conservado | C-3 · política de registro (por confirmar); ISO 27001 8.15, 8.17 | P1, P3 | Configuración de los equipos; días de la muestra | Configuración de auditoría y retención, constancia de relojes |
| R-01 | Aprobación de cuentas | C-4 · matriz de roles (por confirmar); COBIT DSS05.04 | P1, P2 | Cuentas habilitadas | Matriz de roles, solicitudes aprobadas |

## 7. Responsables, cronograma, supuestos y limitaciones

**Responsables:** Manuela Castaño coordina el plan, ejecuta las conciliaciones de P2 y P3 y hace la revisión cruzada. Juan Pablo Orozco solicita la evidencia, es el enlace con la coordinación y TI, y prepara el recorrido y las plantillas.
**Dependencias:** autorización de la dirección del CPO (y posiblemente de Salud Total, dueña del nombre del dominio; por confirmar), TI, talento humano y coordinación.
**Recursos:** carta de solicitud, hoja de cálculo, acceso de solo lectura a los extractos y carpeta de papeles de trabajo con acceso controlado.

| Fase | Semana | Actividad y salida | Responsable |
| --- | --- | --- | --- |
| Preparación | 1 | Confirmar objetivo, alcance y criterios; carta de solicitud y plantillas. | Manuela, Juan Pablo |
| Solicitud | 1–2 | Enviar la solicitud, recibir evidencia, entrevistas y recorrido (P1). | Juan Pablo |
| Revisión | 3 | Ejecutar P2 y P3; registrar y corroborar excepciones. | Manuela, Juan Pablo |
| Cierre | 4 | Revisión cruzada; documentar limitaciones y base para una conclusión futura. | Manuela |

**Qué se puede hacer y qué queda como planificación:** podemos describir el proceso, hacer el recorrido (Juan Pablo trabaja en el área) y preparar la solicitud y las plantillas. Obtener políticas, configuración, cuentas, registros y turnos queda como planificación porque requiere autorización y acceso que hoy no tenemos.

| Tipo | Contenido |
| --- | --- |
| **Hecho del caso** (observación de un integrante que trabaja en el área, documentada en entregas anteriores; falta corroborar con documentos) | Cuatro transcriptores con usuario en el dominio `SaludTotal`, administrado por TI con soporte remoto; atención de 6:00 a 10:00 a. m.; después, auxiliares y bacteriólogas usan las cuentas de los transcriptores; contraseñas escritas en las pantallas. |
| **Supuesto** | La auditoría de inicios de sesión está habilitada, la retención cubre el periodo, existen turnos y asistencia del periodo, TI puede filtrar por equipo, los relojes están sincronizados y la población es pequeña. |
| **Información por solicitar** | Políticas de acceso, contraseñas y registro; procedimiento de cuentas; matriz de roles; configuración del dominio; listado de cuentas; registro de seguridad; planta; turnos y ausencias; qué entidad administra el dominio. |
| **Propuesta del equipo** | Objetivo, alcance, periodo, criterios C-1 a C-4, procedimientos P1 a P3, muestra y cronograma. |

**Limitaciones:**

- Es un plan: la evidencia descrita es esperada, no obtenida. No se emiten hallazgos, porcentajes ni conclusiones sobre la eficacia del control.
- La conclusión futura se limita a la sesión de Windows, no a las acciones dentro de las aplicaciones.
- Si la auditoría de inicios no está habilitada o la retención es corta, P3 no se puede ejecutar y la operación quedaría como «evidencia insuficiente».
- **Independencia:** Juan Pablo trabaja en el área; por eso Manuela revisa la evidencia y Juan Pablo no revisa eventos o turnos en los que aparezca.
- Los turnos y registros identifican a trabajadores; se usarán códigos en lugar de nombres.

## 8. Fuentes y referencia a la matriz

- **Matriz vigente:** [Matriz de riesgos CPO.xlsx](Matriz%20de%20riesgos%20CPO.xlsx), fila **R-01**.
- Entregas anteriores: [Elección de marcos](Elecci%C3%B3n%20de%20marcos%20para%20auditor%C3%ADa%20de%20sistemas.md) y [Matriz inicial de riesgos](Taller%20matriz%20inicial%20de%20riesgos%20de%20sistemas.md).
- ISO/IEC 27001:2022, Anexo A (5.16, 5.17, 8.15, 8.17) · ISACA, COBIT 2019 (DSS05.04) · Ley 1581 de 2012, art. 4, lit. g · Microsoft, eventos de auditoría de seguridad de Windows (4624, 4801).
