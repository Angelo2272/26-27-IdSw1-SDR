# Minuta de Sesión de Requisitado

**Proyecto / Sistema:** Por resolver

**Fecha:** 2026-12-10 | **Hora Inicio:** 10:05 | **Hora Fin:** 11:07

**Lugar :** Aula 1.6

---

## 1. Asistentes

**Cliente:**

* Mar Pacheco

**Equipo:**

* Carlos Alvarado
* Gabriel Béjar
* Jimena Calderón
* Nicolás Navas
* Miguel Rivas
* Chao Zhen

## 2. Objetivo de la Sesión

* Validar el progreso y enfoque actual abordado por el equipo, con tal de asegurar una correcta interpretación de los requerimientos y visión del cliente mediante la exposición de los artefactos desarrollados según el entendimiento actual del equipo.

---

## 3. Desarrollo

### 3.1. Contexto y Procesos de Negocio

* Los organismos externos a la universidad se agrupan en dos subcategorías según su función: entidades financieras, que abren convocatorias y financian proyectos, y organismos institucionales como ANECA o CRUE, que solicitan informes pero habitualmente no financian proyectos. De forma excepcional, un mismo organismo puede desempeñar ambos papeles.
* Dentro del personal de la institución se distinguen los investigadores (en plural, al poder participar varios en una misma iniciativa), el gestor de propuesta y el gestor de proyecto. En esta entidad, el gestor de propuesta suele ser una persona distinta del investigador y se encarga de redactarla, mientras que el gestor de proyecto interviene una vez concedida la financiación. Por su parte, el investigador participa en la preparación de la propuesta y normalmente ejecuta el proyecto cuando resulta aprobado.
* La figura del auditor no corresponde a la supervisión interna, ya que una auditoría implica una revisión externa. En el ámbito interno existen otros actores institucionales (rector, vicerrectores, gestoría y departamento financiero) que pueden consultar la información o involucrarse en los proyectos aunque no operen directamente en el sistema.
* La universidad participa mayoritariamente en convocatorias de concurrencia competitiva (regionales, nacionales o internacionales), sujetas a bases y fechas límite. En este contexto, la expresión de interés refleja habitualmente una decisión interna de preparar una propuesta; solo en casos menos frecuentes (concurrencia no competitiva) surgen iniciativas a partir de empresas o conversaciones previas con consejerías.
* Una propuesta se registra desde la expresión de interés interna, pasa a preparación y se presenta a convocatoria (pudiendo descartarse en fases previas). Tras la evaluación, puede resultar rechazada, no aceptada por renuncia o concedida; la concesión de la financiación constituye el paso que transforma la propuesta en proyecto.
* Una vez concedido, el proyecto pasa a fase de ejecución y puede atravesar revisiones y correcciones hasta su finalización y entrega. Los informes, en cambio, siguen un flujo de solicitud, asignación, elaboración, revisión interna (por dirección) y entrega al organismo solicitante; al tratarse de peticiones de datos objetivos, no suelen ser rechazados por las agencias.
* En el registro de propuestas se diferencia el seguimiento de expediente (anotaciones administrativas entre presentación y resolución, como subsanaciones, retrasos o puntuaciones) de las observaciones (notas internas reservadas sobre acuerdos económicos con investigadores, cambios de participación o descargas docentes). La fecha clave funciona como referencia interna ligada a la fecha de resolución para contabilizar propuestas por periodo, y los campos líder y socios identifican a las instituciones participantes, no a investigadores individuales.
* La modalidad de desembolso varía según la convocatoria, pero toda la gestión económica y el registro de pagos corresponden exclusivamente al departamento de Gerencia, al margen del departamento de Proyectos.

### 3.2. Problemas Identificados

* La figura de auditor planteada inicialmente en el modelo no se ajusta a la realidad interna de la universidad, al corresponder en la práctica a un revisor externo.
* En el diagrama de contexto presentado, el flujo de asignación y desasignación de personal en propuestas y proyectos resultaba confuso, al mostrar la opción de desasignar sin dejar claro que existía personal previamente asignado.
* El concepto de expresión de interés se había interpretado erróneamente como una iniciativa externa de las entidades, cuando en la operativa habitual surge de manera interna.
* En el diseño preliminar de los informes no figuraba de forma explícita ni el organismo solicitante ni el objeto de la solicitud, ni se contemplaba un mecanismo para delegar su elaboración, tarea que actualmente recae en una sola persona dentro de la oficina.

### 3.3. Necesidades y Expectativas

* Poder asignar a otro miembro de la oficina con acceso al sistema (usuario administrador) la tarea de elaborar un informe, así como desasignarlo si fuera necesario, dejando constancia de la actividad en el historial de trazabilidad.
* Disponer de una vista de filtrado previo de registros (por años, convocatorias, organismos, investigadores u otros parámetros) que permita consultar la información en pantalla y decidir posteriormente si se genera un informe o si únicamente se revisan los datos.
* Diferenciar la generación del informe dentro de la herramienta y su posterior descarga en un formato presentable.
* Permitir la asignación y desasignación bidireccional de registros: gestionar la vinculación de personal tanto desde la propuesta o proyecto como desde la ficha individual de la persona, y de forma análoga la de informes desde el organismo o desde el propio informe.
* Validar y completar los atributos de cada entidad para facilitar la identificación única y el filtrado, destacando el estado laboral, género, fecha de nacimiento y código ORCID en personal; la separación de nombre completo y siglas en organismos externos; el indicador opcional de concurrencia competitiva en convocatorias; y la visibilidad del solicitante y el objeto en informes.

### 3.4. Reglas de Negocio

* Las propuestas se registran desde el momento en que existe la decisión interna de presentarlas (expresión de interés); en caso de no prosperar o cancelarse antes de la entrega, pasan al estado descartada.
* Una vez concedida una propuesta y convertida en proyecto, la entidad líder, las entidades socias y los objetivos comprometidos no pueden modificarse de forma ordinaria, salvo autorización expresa de la entidad financiadora.
* Las propuestas, los proyectos y el personal no se borran de forma ordinaria. Cuando una persona se desvincula de la universidad, se conserva su registro histórico cambiando su estado laboral (activo, de baja o desvinculado).
* Existen campos mínimos obligatorios para crear registros: en propuestas (título, convocatoria de destino y fecha límite, siendo deseables entidad líder y socios desde el inicio); en convocatorias (nombre, promotor y año); y en informes (quién lo solicita y el objeto o propósito de la petición).
* La asignación de un informe como tarea solo puede dirigirse a usuarios con acceso administrativo al sistema (personal de la oficina), no a personas registradas únicamente como participantes de propuestas o proyectos.

### 3.5. Restricciones y Entorno

* La gestión financiera, los pagos y el control presupuestario efectivo quedan fuera del alcance del sistema, al ser responsabilidad exclusiva del departamento de Gerencia.
* Para la primera versión se mantendrán flujos de estado simplificados en proyectos e informes, dejando fuera escenarios complejos posteriores a la entrega.
* La delegación de trabajo se limita en esta fase únicamente a la asignación de informes entre usuarios de la oficina, sin incorporar un módulo general de tareas ni delegar acciones críticas como la presentación de propuestas.

---

## 4. Acuerdos y Decisiones Tomadas

* **Aprobado:** Mantener organismo externo como categoría general subdividida en entidades financieras y organismos institucionales, y modelar la concesión de la financiación como el paso que transforma la propuesta en proyecto.
* **Aprobado:** Implementar la asignación y desasignación de relaciones de forma bidireccional (desde propuestas/proyectos y desde la ficha de persona, así como entre organismos e informes).
* **Aprobado:** Permitir la asignación de informes como tarea a miembros de la oficina con acceso al sistema, con registro en el historial de trazabilidad.
* **Aprobado:** Tabla de priorización de acciones del sistema, validando prioridad alta para la generación y descarga de informes y prioridad baja para consultas secundarias como abrir convocatorias o abrir personas.
* **Fuera de alcance:** Inclusión de la gestión económica y el registro de pagos dentro del sistema.
* **Descartado:** Modelado de flujos complejos de rechazo externo de informes o incidencias posteriores a la entrega de proyectos dentro del alcance inicial.
