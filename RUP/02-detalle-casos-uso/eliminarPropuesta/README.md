<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `eliminarPropuesta()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Propuestas*
* **Actor:** `Administrador`
* **Prioridad:** Baja ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `eliminarPropuesta()` |
| :---: |
| ![Especificación eliminarPropuesta()](../../../images/02-detalle-casos-uso/eliminarPropuesta/especificacion.svg) |
| *Fuente: [especificacion.puml](../../../modelosUML/02-detalle-casos-uso/eliminarPropuesta/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `modelosUML/02-detalle-casos-uso/eliminarPropuesta/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` eliminar una propuesta registrada en el sistema, ya sea desde el listado general o desde su ficha de detalle.

* **Precondición:** El `Administrador` se encuentra en `PROPUESTAS_ABIERTO` o `PROPUESTA_ABIERTO`, y la propuesta seleccionada existe en el sistema.
* **Postcondición:** Si se confirma la operación, la propuesta deja de estar registrada en el sistema y se vuelve al listado de propuestas. Si se cancela la operación o se produce un error, la propuesta permanece registrada.
