<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `desasignarDeTrabajo()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Personas*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `desasignarDeTrabajo()` |
| :---: |
| ![Especificación desasignarDeTrabajo()](/images/02-detalle-casos-uso/desasignarDeTrabajo/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/desasignarDeTrabajo/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/desasignarDeTrabajo/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` desvincular una persona de una propuesta o proyecto asignado desde la ficha de la persona o desde su vista de trabajos asignados (desasignación bidireccional acordada en la [Sesión 02](/documentos/sesiones/sesion02.md)).

* **Precondición:** El `Administrador` se encuentra en `PERSONA_ABIERTO` o en `PERSONA_TRABAJO_ABIERTO`.
* **Postcondición (éxito):** El sistema permanece en el estado de origen (`PERSONA_ABIERTO` o `PERSONA_TRABAJO_ABIERTO`) presentando los trabajos asignados a la persona actualizados tras la desasignación.
* **Postcondición (alternativo / excepción):** Si la persona no tiene trabajos asignados, el trabajo quedaría sin el responsable mínimo exigido por el Modelo del Dominio o el `Administrador` cancela la operación, el sistema presenta el aviso correspondiente (si aplica) y permanece en el estado de origen sin cambios.
* **Reglas de negocio:**
  * Debe respetarse la cardinalidad mínima definida en `diagrama-de-clases-formal.puml`:
    * Toda `Propuesta` debe conservar `1` `GestorDePropuesta` y al menos `1` `Investigador` (`1..*`).
    * Todo `Proyecto` debe conservar `1` `GestorDeProyecto` y al menos `1` `Investigador` (`1..*`).
  * Si la desasignación incumple la multiplicidad mínima, primero debe asignarse un sustituto antes de desvincular a la persona actual.
