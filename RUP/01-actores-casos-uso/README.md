<div align=center>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-0969da?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md)<br>[![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|:-:

</div>

# Actores y casos de uso

## Información del artefacto
* **Proyecto:** 26-27-IdSw1-SDR · Gestión OTRI
* **Fase RUP:** Inicio (Inception) / Requisitos — Actores y casos de uso
* **Estado:** En curso (Actividad 3: Detallar casos de uso)

---

<div align=center>

|Propuestas y Convocatorias|Filtrado e Informes|
|:-:|:-:|
|![Actores y Casos de Uso — Dimensión Propuesta](/images/01-actores-casos-uso/dimension-propuesta/actores-casos-uso.svg)|![Actores y Casos de Uso — Dimensión Filtrado e Informes](/images/01-actores-casos-uso/dimension-filtrado-informe/actores-casos-uso.svg)|
|<div align=right><sup><i>[Código fuente](/modelosUML/01-actores-casos-uso/dimension-propuesta/actores-casos-uso.puml)</i></sup></div>|<div align=right><sup><i>[Código fuente](/modelosUML/01-actores-casos-uso/dimension-filtrado-informe/actores-casos-uso.puml)</i></sup></div>|

|Proyectos y Usuarios|
|:-:|
|![Actores y Casos de Uso — Dimensión Proyectos y Usuarios](/images/01-actores-casos-uso/dimension-usuario-proyecto/actores-casos-uso.svg)|
|<div align=right><sup><i>[Código fuente](/modelosUML/01-actores-casos-uso/dimension-usuario-proyecto/actores-casos-uso.puml)</i></sup></div>|

</div>

---

## Diagrama de Contexto

<div align="center">

| |
| :---: |
| ![](/images/01-actores-casos-uso/diagrama-de-contexto.svg) |
| *Fuente: [diagrama-de-contexto.puml](/modelosUML/01-actores-casos-uso/diagrama-de-contexto.puml)* |

</div>

---

## Inventario por dimensión

| Dimensión | Actores | Paquetes | Casos de uso |
| :--- | :--- | :--- | :--- |
| **Convocatorias y Propuestas** | `UsuarioNoLogueado`<br>`Administrador` | Acceso al Sistema | `iniciarSesion()`, `cerrarSesion()` |
| | `Administrador` | Gestión de Convocatorias | `abrirConvocatoria()`, `abrirConvocatorias()`, `crearConvocatoria()`, `editarConvocatoria()`, `eliminarConvocatoria()` |
| | `Administrador` | Gestión de Propuestas | `abrirPropuesta()`, `abrirPropuestas()`, `crearPropuesta()`, `editarPropuesta()`, `eliminarPropuesta()`, `asignarPersona()`, `desasignarPersona()`, `concederPropuesta()`, `descartarPropuesta()`, `rechazarPropuesta()`, `entregarPropuesta()` |
| | `Administrador` | Gestión de Persona | `abrirPersona()`, `abrirPersonas()`, `crearPersona()`, `editarPersona()`, `eliminarPersona()`, `asignarATrabajo()`, `desasignarDeTrabajo()` |
| **Proyectos y Usuarios** | `Administrador` | Gestión de Proyectos | `abrirProyecto()`, `abrirProyectos()`, `editarProyecto()`, `eliminarProyecto()`, `finalizarProyecto()`, `abrirHistorial()` |
| | `Administrador` | Gestión de Usuarios | `abrirUsuarios()`, `crearUsuario()`, `abrirUsuario()`, `editarUsuario()`, `eliminarUsuario()` |
| **Filtrado e Informes** | `Administrador` | Gestión de Organismos | `crearOrganismo()`, `abrirOrganismo()`, `abrirOrganismos()`, `editarOrganismo()`, `eliminarOrganismo()`, `asignarInforme()`, `desasignarInforme()` |
| | `Administrador` | Gestión de Informes | `abrirInformes()`, `abrirInforme()`, `solicitarInforme()`, `generarInforme()`, `editarInforme()`, `eliminarInforme()`, `descargarInforme()`, `asignarResponsable()`, `desasignarResponsable()`, `asignarAOrganismo()`, `desasignarDeOrganismo()`, `filtrarRegistros()` |

---

## Priorización de Casos de Uso

La clasificación completa de prioridades (**Alta**, **Media** y **Baja**) sincronizada con el diagrama de contexto puede consultarse en:
* **[Tabla de priorización de casos de uso](/RUP/01-actores-casos-uso/priorizacion.md)**

---

## Delimitación de Actores del Sistema

| Actor | Tipo | Descripción y Alcance |
| :--- | :---: | :--- |
| **`UsuarioNoLogueado`** | Humano (Iniciador) | Usuario que accede a la plataforma sin credenciales activas. Su única acción permitida es `iniciarSesion()`. |
| **`Administrador`** | Humano (Principal) | Técnico o gestor de la OTRI autenticado. Tiene el control operativo integral sobre convocatorias, propuestas, proyectos, organismos, informes y directorio de personal. |
