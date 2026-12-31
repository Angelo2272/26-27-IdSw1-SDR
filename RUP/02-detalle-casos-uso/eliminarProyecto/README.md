<div align=right>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `eliminarProyecto()`

* **Dimensión:** Proyectos · *Gestión de Proyectos*
* **Actor:** `Administrador`
* **Prioridad:** Baja ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `eliminarProyecto()` |
| :---: |
| ![Especificación eliminarProyecto()](/images/02-detalle-casos-uso/eliminarProyecto/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/eliminarProyecto/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/eliminarProyecto/wireframe.puml`.)*

---

## 3. Conversación detallada

### Flujo básico

| Paso | Actor | Acción | Sistema | Respuesta |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Administrador` | Solicita eliminar un proyecto desde el listado, o el proyecto que ya está abierto. |  |  |
| 2 |  |  | `Sistema` | Presenta el proyecto objetivo del contexto y la confirmación de eliminación. |
| 3 | `Administrador` | Solicita continuar con la eliminación. |  |  |
| 4 |  |  | `Sistema` | Presenta el listado activo sin el proyecto. El registro histórico se conserva; desde la ficha abierta, presenta el listado de proyectos. |

### Flujos alternativos y de excepción

* **F1 — Cancelación:** el administrador solicita cancelar; el sistema presenta el estado de origen sin cambios.
* **F2 — Registro inexistente o ya eliminado:** el sistema presenta que el proyecto no está disponible y conserva su información histórica.

---

## 4. Notas y contrato

Permite al `Administrador` eliminar un proyecto identificado, ya sea desde el listado general o desde la ficha del proyecto.

* **Precondición:** El `Administrador` se encuentra en `PROYECTOS_ABIERTO` o `PROYECTO_ABIERTO`.
* **Postcondición:** El proyecto deja de aparecer en listados activos y su información histórica se conserva. Si se invoca desde `PROYECTO_ABIERTO`, el sistema presenta `PROYECTOS_ABIERTO` sin volver a pedir selección.

---

## 5. Coherencia con el Diagrama de Contexto

El caso conserva las dos transiciones declaradas:

* `PROYECTOS_ABIERTO` → `eliminarProyecto()` → `PROYECTOS_ABIERTO`
* `PROYECTO_ABIERTO` → `eliminarProyecto()` → `PROYECTOS_ABIERTO`

La operación es una baja lógica: conserva el registro y sus relaciones para trazabilidad, sin borrado físico. El proyecto abierto es el objetivo de la acción; no se vuelve a presentar una selección de proyectos.
