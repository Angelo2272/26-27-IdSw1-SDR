<div align=right>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `finalizarProyecto()`

* **Dimensión:** Proyectos · *Gestión de Proyectos*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `finalizarProyecto()` |
| :---: |
| ![Especificación finalizarProyecto()](/images/02-detalle-casos-uso/finalizarProyecto/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/finalizarProyecto/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/finalizarProyecto/wireframe.puml`.)*

---

## 3. Conversación detallada

### Flujo básico

| Paso | Actor | Acción | Sistema | Respuesta |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Administrador` | Solicita finalizar la ejecución del proyecto abierto. |  |  |
| 2 |  |  | `Sistema` | Presenta resumen y datos de ejecución para revisión. |
| 3 | `Administrador` | Solicita enviar el proyecto a revisión. |  |  |
| 4 |  |  | `Sistema` | Presenta el proyecto en estado `En revisión`. |

### Flujos alternativos y de excepción

* **F1 — Cancelación:** el administrador solicita cancelar; el proyecto permanece `En ejecución`.
* **F2 — Estado incompatible:** si el proyecto ya no está `En ejecución`, el sistema presenta que no puede iniciar la revisión y mantiene el estado vigente.

---

## 4. Notas y contrato

`finalizarProyecto()` termina la fase de ejecución y solicita la revisión; no declara completado el proyecto por sí sola. La decisión satisfactoria de revisión lleva a `Completado`; si se solicitan correcciones, vuelve a `En ejecución`.

* **Precondición:** El `Administrador` se encuentra en `PROYECTO_ABIERTO` y el proyecto está `En ejecución`.
* **Postcondición:** El proyecto queda `En revisión` y la ficha permanece en `PROYECTO_ABIERTO`. El cierre definitivo depende del resultado de revisión: `En revisión` → `Completado` o `En ejecución`.

---

## 5. Coherencia con los diagramas del proyecto

El caso conserva la transición de contexto `PROYECTO_ABIERTO` → `finalizarProyecto()` → `PROYECTO_ABIERTO`. En el ciclo de vida del dominio, la solicitud inicia la revisión (`En ejecución` → `En revisión`); la revisión satisfactoria del organismo externo lleva a `Completado`, mientras que una solicitud de correcciones devuelve a `En ejecución`.
