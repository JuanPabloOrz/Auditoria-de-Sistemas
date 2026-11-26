# Informe de auditoría y plan de acción: cuentas de Windows compartidas en el front del laboratorio (R-01)

> **Ejercicio simulado.** La prueba de este informe se ejecutó con un conjunto pequeño de **datos ficticios**, coherente con el caso y marcado como simulado. Demuestra cómo se aplicaría la prueba; **no demuestra el cumplimiento ni el incumplimiento real del CPO**.

## 1. Identificación

| Campo | Detalle |
| --- | --- |
| **Integrantes** | Manuela Castaño García · Juan Pablo Orozco Motta |
| **Asignatura** | Auditoría de Sistemas (ET0114) · Docente: Juan Guillermo Duque |
| **Organización o caso** | Laboratorio clínico del Centro Policlínico del Olaya (CPO), que en Medellín presta servicio a la EPS Salud Total |
| **Riesgo** | R-01 · Cuentas de Windows compartidas (nivel 20, Crítico) |
| **Fecha** | 29 de noviembre de 2026 |

## 2. Resumen ejecutivo

- **Riesgo:** en el front del laboratorio, auxiliares y bacteriólogas usan las cuentas de Windows de los transcriptores, por lo que una sesión podría no atribuirse a la persona que realmente la usó ([matriz](Matriz%20de%20riesgos%20CPO.xlsx), fila R-01).
- **Trabajo realizado:** se ejecutó la prueba **P3** del [plan de auditoría](Plan%20de%20auditor%C3%ADa%20cuentas%20de%20Windows%20compartidas%20en%20el%20front%20del%20laboratorio.md), que compara cada inicio o desbloqueo de sesión con el turno del titular de la cuenta. Se usaron **16 eventos simulados** de dos días hábiles, en los cuatro equipos del front.
- **Resultado principal:** **5 de los 16 eventos simulados** son excepciones: la cuenta se usó cuando su titular no estaba en turno o tenía una ausencia registrada; en uno de ellos la misma cuenta estaba activa en dos equipos a la vez. Esto se registra como el hallazgo **H-01 (simulado)**. La causa queda pendiente de confirmar.
- **Acción propuesta:** confirmar la causa con la conciliación de personas y cuentas (P2), crear cuentas individuales para el personal que usa los equipos, emitir una política que prohíba el uso de cuentas ajenas y repetir la prueba con registros reales.

## 3. Objetivo y alcance

**Continuidad.** Se mantienen el caso, la [matriz de riesgos](Matriz%20de%20riesgos%20CPO.xlsx) y el [plan de auditoría](Plan%20de%20auditor%C3%ADa%20cuentas%20de%20Windows%20compartidas%20en%20el%20front%20del%20laboratorio.md) de los entregables anteriores. El control elegido es el **uso exclusivo de la propia cuenta** (criterio C-2 del plan): si cada persona usa solo su cuenta, cada sesión se puede atribuir a una persona, que es justamente lo que el riesgo R-01 pone en duda.

**Objetivo de la prueba:** comprobar si, en los días de la muestra, cada inicio o desbloqueo de sesión en los equipos del front se hizo con la cuenta de una persona que estaba en turno a esa hora.

| Límite | Definición |
| --- | --- |
| **Proceso** | Uso de cuentas de dominio para iniciar sesión en Windows en el front. |
| **Sistema** | Cuatro computadores del front (EQ-01 a EQ-04) y las cuentas de los transcriptores en el dominio `SaludTotal` (TR01 a TR04). |
| **Periodo** | 1 de agosto a 31 de octubre de 2026, como en el plan. |
| **Población** | Todos los inicios (evento 4624) y desbloqueos (evento 4801) de sesión de los cuatro equipos en el periodo. **El tamaño real es desconocido.** |
| **Muestra** | Dos días hábiles simulados: martes 8 de septiembre y miércoles 14 de octubre de 2026, con todos sus eventos (16 en total). |
| **Inclusiones** | Todos los eventos de esos días en los cuatro equipos, en todo el horario. |
| **Exclusiones** | Las pruebas P1 (diseño) y P2 (personas y cuentas); las acciones dentro de Tharsis, caja, agenda y el aplicativo de Salud Total (R-03 y R-04); las contraseñas en papel (R-02); las bajas de personal. |

**Cambios respecto al plan y por qué:**

| Cambio | Razón |
| --- | --- |
| Solo se ejecutó P3 | El enunciado pide al menos una prueba de un control, y P3 es la que más directamente muestra el uso compartido de cuentas. |
| Datos simulados | No hay autorización para consultar ni compartir registros reales del CPO, que además identifican a trabajadores. |
| Muestra reducida a dos días | El plan proponía dos días por semana; para el ejercicio basta un conjunto pequeño que muestre el método. |
| Criterio ficticio | La política real del CPO o de Salud Total no se ha obtenido (estaba «por confirmar» en el plan). |

## 4. Criterios y metodología

**Criterio (ficticio para el ejercicio):** según la *política simulada de control de acceso PCA-SIM-01*, «cada persona inicia sesión únicamente con la cuenta asignada a su nombre; las credenciales no se comparten». Como referentes reales que justifican esta condición se usan ISO/IEC 27001:2022, controles 5.16 «Gestión de identidades» y 5.17 «Información de autenticación». **La política PCA-SIM-01 no existe en el CPO; se inventó para la prueba.**

**Procedimiento aplicado** (P3 del plan; detalle en el [Anexo A](#anexo-a-papel-de-trabajo-de-la-prueba-p3-simulado)):

1. Obtener el extracto simulado del registro de seguridad de Windows de los dos días: equipo, cuenta, evento, fecha y hora.
2. Obtener los cuadros de turnos simulados de esos días, con las ausencias y los cambios de turno documentados.
3. Para cada evento, identificar al titular de la cuenta y verificar si estaba en turno a esa hora.
4. Buscar la misma cuenta activa en dos equipos al mismo tiempo.
5. Para cada diferencia, buscar un registro que la explique (por ejemplo, un cambio de turno documentado), sin aceptar solo explicaciones verbales.
6. Clasificar cada evento como **conforme**, **diferencia aclarada** o **excepción**, y conservar la hoja de resultados.

**Evidencia examinada (toda simulada):** extracto de eventos 4624 y 4801 (Anexo A, tabla A.3), cuadro de turnos y ausencias (tabla A.2) y un registro de cambio de turno (tabla A.2). Se supuso, para el ejercicio, que el registro de inicios de sesión está habilitado y que los relojes de los equipos están sincronizados con el dominio (criterio C-3 del plan).

## 5. Resultados y hallazgos

| Resultado (muestra simulada) | Eventos | IDs |
| --- | --- | --- |
| Conformes: el titular estaba en turno | 10 | E01–E05, E08–E11, E16 |
| Diferencia aclarada con un registro | 1 | E15 (cambio de turno documentado) |
| **Excepciones** | **5** | E06, E07, E12, E13, E14 |
| **Total revisado** | **16** | |

Las cinco excepciones son: cuenta usada después de que su titular terminó el turno (E06, E07, E13), cuenta usada mientras su titular tenía vacaciones registradas (E12) y cuenta usada fuera de turno y al mismo tiempo en dos equipos (E14, junto con la sesión de E13).

### H-01 (simulado) · Uso de cuentas de transcriptores cuando su titular no estaba en turno

| Componente | Contenido |
| --- | --- |
| **Criterio** | Cada persona inicia sesión solo con la cuenta asignada a su nombre y no comparte credenciales (política simulada PCA-SIM-01; referentes ISO/IEC 27001:2022, 5.16 y 5.17). |
| **Condición** | En 5 de los 16 eventos simulados (Anexo A, tabla A.3), la cuenta de un transcriptor se usó cuando su titular había terminado el turno o estaba de vacaciones. En el caso E13–E14, la cuenta TR01 estaba activa en EQ-01 y EQ-03 al mismo tiempo, lo que indica que al menos dos personas conocían la credencial. |
| **Causa** | **Pendiente de confirmar.** La prueba no la establece. Según el contexto del caso, auxiliares y bacteriólogas no tendrían usuario propio, pero eso debe comprobarse con la conciliación de personas y cuentas (P2), que no se ejecutó. |
| **Efecto o riesgo** | *Posible:* esas sesiones no se pueden atribuir a la persona que las usó, lo que impediría investigar un incidente o asignar responsabilidades sobre datos de pacientes, resultados o caja. *Observado:* ninguno. La prueba no demuestra que alguien haya consultado o modificado información indebidamente. |
| **Recomendación** | Confirmar la causa con P2; asignar cuentas individuales a todo el personal que usa los equipos del front; formalizar la prohibición de usar cuentas ajenas; y repetir la prueba con registros reales. |

## 6. Conclusión y limitaciones

**Conclusión.** En la muestra simulada de 16 eventos, el control «uso exclusivo de la propia cuenta» **no operó en 5 casos**, por lo que en esa muestra no todas las sesiones se pueden atribuir a una sola persona. La prueba también muestra que el método es aplicable: con el registro de inicios de sesión y los turnos se pueden detectar usos de cuentas fuera del turno de su titular. **Este resultado corresponde solo a datos ficticios: no describe al CPO real, no se puede extrapolar a la población y no da respuesta al objetivo de auditoría del plan.**

**Limitaciones:**

- Datos simulados: para concluir sobre el CPO hace falta ejecutar la prueba con registros reales autorizados.
- Un evento «conforme» solo indica que el titular estaba en turno; no prueba que fuera él quien usó la sesión (por ejemplo, E05 podría haberlo usado otra persona). La prueba detecta usos fuera de turno, no todos los usos compartidos.
- No se ejecutaron P1 ni P2: no se evaluó si existe una política real, quién aprueba las cuentas ni si cada persona tiene su cuenta (C-1, C-4).
- Se supuso que el registro está habilitado y que los relojes están sincronizados (C-3); si no fuera así, la prueba real daría «evidencia insuficiente».
- La conclusión se limita a la sesión de Windows, no a las acciones dentro de las aplicaciones.
- **Independencia:** Juan Pablo trabaja en el área; en una ejecución real, Manuela revisaría la evidencia y él no revisaría eventos o turnos en los que aparezca.

**Queda pendiente:** obtener la política vigente, ejecutar P1 y P2, y repetir P3 con registros reales.

## 7. Plan de acción

Responsables y plazos **propuestos**: no se han acordado con el CPO y ninguna acción está aprobada ni implementada.

| ID del hallazgo | Acción propuesta | Responsable propuesto | Prioridad y justificación | Plazo propuesto | Evidencia de cierre |
| --- | --- | --- | --- | --- | --- |
| H-01 (A1) | Ejecutar la conciliación de personas y cuentas (P2) para confirmar si auxiliares y bacteriólogas tienen cuenta propia. | Equipo auditor con el administrador del dominio (TI) | Alta: la causa está pendiente y de ella dependen A2 y A3. | 15 días, sujeto a acuerdo | Hoja de conciliación con listados fechados y causa confirmada o descartada. |
| H-01 (A2) | Crear una cuenta de dominio individual para cada persona que usa los equipos del front, con solicitud aprobada. | Coordinación del laboratorio (solicita) y TI (crea) | Alta: R-01 es crítico (nivel 20) y sin cuentas propias no se puede dejar de compartir. | 30 días, sujeto a acuerdo | Listado de cuentas con titular único, solicitudes aprobadas y conciliación sin personas sin cuenta. |
| H-01 (A3) | Emitir y socializar una política escrita que prohíba usar cuentas ajenas, una vez existan las cuentas de A2. | Dirección del CPO con coordinación del laboratorio | Alta: da el criterio real que hoy no existe o no se conoce. | 30 días, sujeto a acuerdo | Política aprobada con versión y fecha, y registro de socialización firmado por el personal. |
| H-01 (A4) | Repetir la prueba P3 con registros reales de un periodo posterior a A2 y A3. | Equipo auditor con TI | Media: verifica que las acciones funcionan. | 90 días, sujeto a acuerdo | Papel de trabajo de la prueba posterior, sin excepciones o con excepciones explicadas. |

## 8. Referencias y anexos

- **Matriz de riesgos:** [Matriz de riesgos CPO.xlsx](Matriz%20de%20riesgos%20CPO.xlsx), fila R-01.
- **Plan de auditoría:** [Plan de auditoría cuentas de Windows compartidas en el front del laboratorio](Plan%20de%20auditor%C3%ADa%20cuentas%20de%20Windows%20compartidas%20en%20el%20front%20del%20laboratorio.md).
- **Entregables anteriores:** [Elección de marcos](Elecci%C3%B3n%20de%20marcos%20para%20auditor%C3%ADa%20de%20sistemas.md) y [Matriz inicial de riesgos](Taller%20matriz%20inicial%20de%20riesgos%20de%20sistemas.md).
- **Papel de trabajo:** Anexo A de este documento.
- **Fuentes:** ISO/IEC 27001:2022, Anexo A (5.16, 5.17) · Ley 1581 de 2012, art. 4, lit. g · Microsoft, eventos de auditoría de seguridad de Windows (4624, 4801).

---

## Anexo A. Papel de trabajo de la prueba P3 (simulado)

> **Todos los datos de este anexo son ficticios.** Los códigos (T1–T4, EQ-01–EQ-04, TR01–TR04) no corresponden a personas, equipos ni cuentas reales.

| Campo | Contenido |
| --- | --- |
| **Prueba** | P3 · Inicios de sesión frente a turnos |
| **Control** | Uso exclusivo de la propia cuenta (C-2); responsable del control: coordinación del laboratorio y TI |
| **Objetivo** | Comprobar si cada inicio o desbloqueo de sesión de la muestra se hizo con la cuenta de una persona que estaba en turno |
| **Criterio y fuente** | Política simulada PCA-SIM-01 (ficticia); referentes ISO/IEC 27001:2022, 5.16 y 5.17 |
| **Población** | Inicios y desbloqueos de sesión en EQ-01 a EQ-04, del 1 de agosto al 31 de octubre de 2026; tamaño real desconocido |
| **Muestra y selección** | Dos días hábiles elegidos por sorteo entre los del periodo (simulado): 8 de septiembre y 14 de octubre de 2026; se revisan todos sus eventos (16) |
| **Excepción** | Cuenta usada cuando su titular no estaba en turno o tenía una ausencia registrada; misma cuenta activa en dos equipos a la vez |
| **Elaborado por / revisado por** | Juan Pablo Orozco (preparación de datos) / Manuela Castaño (revisión) |

**Tabla A.1 · Cuentas revisadas (simulado)**

| Cuenta | Titular | Equipo asignado |
| --- | --- | --- |
| SaludTotal\TR01 | T1 (transcriptor) | EQ-01 |
| SaludTotal\TR02 | T2 (transcriptor) | EQ-02 |
| SaludTotal\TR03 | T3 (transcriptor) | EQ-03 |
| SaludTotal\TR04 | T4 (transcriptor) | EQ-04 |

**Tabla A.2 · Turnos de los titulares (simulado)**

| Titular | 8 sep 2026 | 14 oct 2026 |
| --- | --- | --- |
| T1 | 06:00–14:00 | 06:00–11:00 |
| T2 | 06:00–14:00 | 06:00–14:00 |
| T3 | 06:00–11:00 | 06:00–14:00 (cambio de turno documentado CT-014; turno original 06:00–11:00) |
| T4 | 06:00–11:00 | Vacaciones registradas |

**Tabla A.3 · Eventos revisados y resultado (simulado)**

| ID | Fecha | Hora | Equipo | Cuenta | Evento | ¿Titular en turno? | Resultado |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E01 | 8 sep | 06:02 | EQ-01 | TR01 | 4624 Inicio | Sí | Conforme |
| E02 | 8 sep | 06:05 | EQ-02 | TR02 | 4624 Inicio | Sí | Conforme |
| E03 | 8 sep | 06:07 | EQ-03 | TR03 | 4624 Inicio | Sí | Conforme |
| E04 | 8 sep | 06:10 | EQ-04 | TR04 | 4624 Inicio | Sí | Conforme |
| E05 | 8 sep | 10:41 | EQ-01 | TR01 | 4801 Desbloqueo | Sí | Conforme |
| E06 | 8 sep | 11:35 | EQ-03 | TR03 | 4801 Desbloqueo | No (terminó 11:00) | **Excepción** |
| E07 | 8 sep | 12:20 | EQ-04 | TR04 | 4801 Desbloqueo | No (terminó 11:00) | **Excepción** |
| E08 | 8 sep | 13:05 | EQ-02 | TR02 | 4801 Desbloqueo | Sí | Conforme |
| E09 | 14 oct | 06:03 | EQ-01 | TR01 | 4624 Inicio | Sí | Conforme |
| E10 | 14 oct | 06:04 | EQ-02 | TR02 | 4624 Inicio | Sí | Conforme |
| E11 | 14 oct | 06:08 | EQ-03 | TR03 | 4624 Inicio | Sí | Conforme |
| E12 | 14 oct | 06:12 | EQ-04 | TR04 | 4624 Inicio | No (vacaciones) | **Excepción** |
| E13 | 14 oct | 11:48 | EQ-01 | TR01 | 4801 Desbloqueo | No (terminó 11:00) | **Excepción** |
| E14 | 14 oct | 11:50 | EQ-03 | TR01 | 4624 Inicio | No (terminó 11:00); TR01 activa también en EQ-01 | **Excepción** |
| E15 | 14 oct | 12:30 | EQ-03 | TR03 | 4801 Desbloqueo | Sí, según cambio CT-014 | Diferencia aclarada |
| E16 | 14 oct | 13:15 | EQ-02 | TR02 | 4801 Desbloqueo | Sí | Conforme |

**Resumen del papel de trabajo:** 16 eventos revisados; 10 conformes; 1 diferencia aclarada con registro; 5 excepciones (E06, E07, E12, E13, E14). Resultado válido solo para estos datos simulados.
