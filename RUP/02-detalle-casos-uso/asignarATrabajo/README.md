<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `asignarATrabajo()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Personas*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `asignarATrabajo()` |
| :---: |
| ![Especificación asignarATrabajo()](/images/02-detalle-casos-uso/asignarATrabajo/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/asignarATrabajo/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/asignarATrabajo/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` vincular una persona a una propuesta o proyecto compatible con su perfil desde la ficha de la persona o desde su vista de trabajos asignados (asignación bidireccional acordada en la [Sesión 02](/documentos/sesiones/sesion02.md)).

* **Precondición:** El `Administrador` se encuentra en `PERSONA_ABIERTO` o en `PERSONA_TRABAJO_ABIERTO`.
* **Postcondición (éxito):** El sistema transiciona a `PERSONA_TRABAJO_ABIERTO` (o permanece en él) presentando los trabajos asignados actualizados y habilitando nuevas asignaciones, desasignaciones o el retorno a la ficha de la persona.
* **Postcondición (alternativo / excepción):** Si la persona está `Desvinculado`, no existen trabajos compatibles disponibles, el trabajo introducido no es válido / ya está asignado o se cancela la operación, el sistema muestra el aviso correspondiente (si aplica) y retorna al estado de origen (`PERSONA_ABIERTO` o `PERSONA_TRABAJO_ABIERTO`) sin cambios.
* **Reglas de negocio:**
  * Compatibilidad según el Modelo del Dominio (`diagrama-de-clases-formal.puml`):
    * `Investigador`: presenta `Propuesta` (`0..* — 1..*`) y ejecuta `Proyecto` (`0..* — 1..*`).
    * `GestorDePropuesta`: expone `Propuesta` (`0..* — 1`).
    * `GestorDeProyecto`: coordina `Proyecto` (`0..* — 1`).
  * No se pueden asignar trabajos a personas cuyo `estado` sea `Desvinculado`.
