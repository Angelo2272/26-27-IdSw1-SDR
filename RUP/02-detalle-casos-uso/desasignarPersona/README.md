<div align=right>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `desasignarPersona()`

* **Dimensión:** Proyectos · *Gestión de Proyectos*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `desasignarPersona()` |
| :---: |
| ![Especificación desasignarPersona()](/images/02-detalle-casos-uso/desasignarPersona/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/desasignarPersona/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/desasignarPersona/wireframe.puml`.)*

---

## 3. Conversación detallada

### Flujo básico

| Paso | Actor | Acción | Sistema | Respuesta |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Administrador` | Solicita desasignar una persona del proyecto o propuesta abierta. |  |  |
| 2 |  |  | `Sistema` | Presenta las personas asociadas y sus roles. |
| 3 | `Administrador` | Introduce la selección de una persona y solicita desasignarla. |  |  |
| 4 |  |  | `Sistema` | Presenta el resultado de validar que se conserva al menos un investigador y el gestor requerido. |
| 5 |  |  | `Sistema` | Presenta las asociaciones actualizadas. |

### Flujos alternativos y de excepción

* **F1 — Cancelación:** el administrador solicita cancelar; no hay cambios.
* **F2 — Multiplicidad mínima:** si la persona es el único investigador o el único gestor requerido, el sistema presenta la restricción y permite volver a la lista. Primero debe solicitarse una asociación de reemplazo.
* **F3 — Persona no asociada:** el sistema presenta que no existe esa asociación y vuelve a mostrar la lista.

---

## 4. Notas y contrato

Permite al `Administrador` solicitar que una persona deje de estar asociada al proyecto o propuesta abierta.

* **Precondición:** El `Administrador` se encuentra en `PROYECTO_ABIERTO`, `PROPUESTA_ABIERTO` o `TRABAJO_PERSONA_ABIERTO`.
* **Postcondición:** La persona deja de estar asociada al trabajo si se mantiene la multiplicidad mínima; la ficha de trabajo permanece abierta.

---

## 5. Coherencia con el Diagrama de Contexto y el Modelo del Dominio

La operación aplica por igual a `Proyecto` y `Propuesta`, conserva un gestor del tipo requerido y al menos un investigador. La persona y su registro no se borran.
