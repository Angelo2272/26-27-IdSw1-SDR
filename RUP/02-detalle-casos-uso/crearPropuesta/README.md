<div align=center>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md)<br>[![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|:-:

</div>

# Caso de Uso: `crearPropuesta()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Propuestas*
* **Actor:** `Administrador`
* **Prioridad:** Alta ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `crearPropuesta()` |
| :---: |
| ![Especificación crearPropuesta()](../../../images/02-detalle-casos-uso/crearPropuesta/especificacion.svg) |
| *Fuente: [especificacion.puml](../../../modelosUML/02-detalle-casos-uso/crearPropuesta/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `modelosUML/02-detalle-casos-uso/crearPropuesta/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` registrar una nueva propuesta en el sistema, introduciendo la información necesaria para iniciar su gestión.

* **Precondición:** El `Administrador` se encuentra autenticado y situado en `PROPUESTAS_ABIERTO`.
* **Postcondición:** Si los datos introducidos son válidos, el sistema registra la nueva propuesta en estado `ExpresionDeInteres` y transiciona a `PROPUESTA_ABIERTO`, mostrando su información. Si se cancela la operación o se produce un error de validación, la propuesta no se registra y se mantiene el listado de propuestas.
