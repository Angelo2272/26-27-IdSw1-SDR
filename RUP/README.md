<div align=center>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-0969da?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md)<br>[![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|:-:

</div>

</div>

# Proceso Unificado RUP

## Información del proceso
* **Proyecto:** 26-27-IdSw1-SDR · Gestión OTRI
* **Asignatura:** Ingeniería del Software I · UNEATLANTICO
* **Metodología:** RUP iterativo e incremental con trazabilidad bidireccional

---

## 1. Disciplinas y Fases RUP

<div align="center">

| Fase / Disciplina | Artefacto Concentrador | Contenido Clave | Estado Actual |
| :--- | :--- | :--- | :---: |
| **00 · Modelo del Dominio** | [00-modelo-del-dominio/](/RUP/00-modelo-del-dominio/README.md) | Diagrama de clases del negocio, diagrama de objetos, autómatas de estados y glosario conceptual. | Validado (sujeto a cambios) |
| **01 · Requisitos** | [01-actores-casos-uso/](/RUP/01-actores-casos-uso/README.md) | Delimitación de actores, catálogo de casos de uso, [priorización](/RUP/01-actores-casos-uso/priorizacion.md), especificación formal y prototipos Salt. | En curso (Actividad 3: Detallar casos de uso) |
| **02 · Análisis** | *02-analisis/* | Clases de análisis (*boundary, control, entity*) y diagramas de colaboración. | Planificado |
| **03 · Diseño** | *03-diseno/* | Arquitectura del software, diagramas de secuencia, diseño de clases y persistencia. | Planificado |
| **04 · Implementación** | *04-implementacion/* | Construcción de componentes, integración y pruebas de software. | Planificado |

</div>

---

## 2. Trazabilidad de Casos de Uso

Matriz de trazabilidad caso por caso sincronizada con [01-actores-casos-uso/](/RUP/01-actores-casos-uso/README.md), [priorizacion.md](/RUP/01-actores-casos-uso/priorizacion.md) y [02-detalle-casos-uso/](/RUP/02-detalle-casos-uso/README.md).

<div align="center">

| Caso de uso | Actor | Dimensión · Paquete | Prioridad | Especificación | Ficha | Prototipo |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **`iniciarSesion()`** | `UsuarioNoLogueado` | Convocatorias y Propuestas · Acceso al Sistema | Alta | *Pendiente* | *Pendiente* | *Pendiente* |
| **`cerrarSesion()`** | `Administrador` | Convocatorias y Propuestas · Acceso al Sistema | Alta | *Pendiente* | *Pendiente* | *Pendiente* |
| **`abrirConvocatoria()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Convocatorias | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirConvocatoria/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirConvocatoria/README.md) | *Pendiente* |
| **`abrirConvocatorias()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Convocatorias | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirConvocatorias/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirConvocatorias/README.md) | *Pendiente* |
| **`crearConvocatoria()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Convocatorias | Media | [especificacion.puml](/modelosUML/02-detalle-casos-uso/crearConvocatoria/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/crearConvocatoria/README.md) | *Pendiente* |
| **`editarConvocatoria()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Convocatorias | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/editarConvocatoria/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/editarConvocatoria/README.md) | *Pendiente* |
| **`eliminarConvocatoria()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Convocatorias | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/eliminarConvocatoria/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/eliminarConvocatoria/README.md) | *Pendiente* |
| **`abrirPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Alta | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirPropuesta/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirPropuesta/README.md) | *Pendiente* |
| **`abrirPropuestas()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Alta | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirPropuestas/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirPropuestas/README.md) | *Pendiente* |
| **`crearPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Alta | *Pendiente* | *Pendiente* | *Pendiente* |
| **`editarPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`eliminarPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`asignarPersona()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`desasignarPersona()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`concederPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Alta | *Pendiente* | *Pendiente* | *Pendiente* |
| **`descartarPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`rechazarPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`entregarPropuesta()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Propuestas | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`abrirPersona()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Persona | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirPersona/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirPersona/README.md) | *Pendiente* |
| **`abrirPersonas()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Persona | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirPersonas/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirPersonas/README.md) | *Pendiente* |
| **`crearPersona()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Persona | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`editarPersona()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Persona | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`eliminarPersona()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Persona | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`asignarATrabajo()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Persona | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`desasignarDeTrabajo()`** | `Administrador` | Convocatorias y Propuestas · Gestión de Persona | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`abrirProyecto()`** | `Administrador` | Proyectos · Gestión de Proyectos | Alta | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirProyecto/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirProyecto/README.md) | *Pendiente* |
| **`abrirProyectos()`** | `Administrador` | Proyectos · Gestión de Proyectos | Alta | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirProyectos/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirProyectos/README.md) | *Pendiente* |
| **`editarProyecto()`** | `Administrador` | Proyectos · Gestión de Proyectos | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`eliminarProyecto()`** | `Administrador` | Proyectos · Gestión de Proyectos | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`finalizarProyecto()`** | `Administrador` | Proyectos · Gestión de Proyectos | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`abrirHistorial()`** | `Administrador` | Proyectos · Gestión de Proyectos | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`crearOrganismo()`** | `Administrador` | Filtrado e Informes · Gestión de Organismos | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`abrirOrganismo()`** | `Administrador` | Filtrado e Informes · Gestión de Organismos | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirOrganismo/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirOrganismo/README.md) | *Pendiente* |
| **`abrirOrganismos()`** | `Administrador` | Filtrado e Informes · Gestión de Organismos | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirOrganismos/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirOrganismos/README.md) | *Pendiente* |
| **`editarOrganismo()`** | `Administrador` | Filtrado e Informes · Gestión de Organismos | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`eliminarOrganismo()`** | `Administrador` | Filtrado e Informes · Gestión de Organismos | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`asignarInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Organismos | Media | [especificacion.puml](/modelosUML/02-detalle-casos-uso/asignarInforme/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/asignarInforme/README.md) | *Pendiente* |
| **`desasignarInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Organismos | Media | [especificacion.puml](/modelosUML/02-detalle-casos-uso/desasignarInforme/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/desasignarInforme/README.md) | *Pendiente* |
| **`abrirUsuarios()`** | `Administrador` | Filtrado e Informes · Gestión de Usuarios | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`crearUsuario()`** | `Administrador` | Filtrado e Informes · Gestión de Usuarios | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`abrirUsuario()`** | `Administrador` | Filtrado e Informes · Gestión de Usuarios | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`editarUsuario()`** | `Administrador` | Filtrado e Informes · Gestión de Usuarios | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`eliminarUsuario()`** | `Administrador` | Filtrado e Informes · Gestión de Usuarios | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`abrirInformes()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirInformes/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirInformes/README.md) | *Pendiente* |
| **`abrirInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Baja | [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirInforme/especificacion.puml) | [Ver ficha](/RUP/02-detalle-casos-uso/abrirInforme/README.md) | *Pendiente* |
| **`solicitarInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`generarInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Alta | *Pendiente* | *Pendiente* | *Pendiente* |
| **`editarInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`eliminarInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Baja | *Pendiente* | *Pendiente* | *Pendiente* |
| **`descargarInforme()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Alta | *Pendiente* | *Pendiente* | *Pendiente* |
| **`asignarResponsable()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`desasignarResponsable()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`asignarAOrganismo()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`desasignarDeOrganismo()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Media | *Pendiente* | *Pendiente* | *Pendiente* |
| **`filtrarRegistros()`** | `Administrador` | Filtrado e Informes · Gestión de Informes | Alta | *Pendiente* | *Pendiente* | *Pendiente* |

</div>
