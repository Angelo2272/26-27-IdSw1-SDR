<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `desasignarInforme()`

* **Dimensión:** Filtrado e Informes · *Gestión de Organismos*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `desasignarInforme()` |
| :---: |
| ![Especificación desasignarInforme()](/images/02-detalle-casos-uso/desasignarInforme/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/desasignarInforme/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/desasignarInforme/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` desvincular un informe asignado a un organismo externo desde la ficha del organismo o desde su vista de informes asignados (desasignación bidireccional acordada en la [Sesión 02](/documentos/sesiones/sesion02.md)).

* **Precondición:** El `Administrador` se encuentra en `ORGANISMO_ABIERTO` o en `ORGANISMO_INFORME_ABIERTO`.
* **Postcondición (éxito):** El sistema permanece en el estado de origen (`ORGANISMO_ABIERTO` u `ORGANISMO_INFORME_ABIERTO`) presentando los informes del organismo actualizados tras la desasignación.
* **Postcondición (alternativo / excepción):** Si el informe introducido no es válido o ya se encuentra en estado `Entregado`, el sistema presenta el aviso correspondiente y vuelve a permitir introducir el informe (o cancelar) sin abandonar el caso de uso. Si el organismo no tiene informes asignados o el `Administrador` solicita cancelar, el sistema permanece en el estado de origen sin cambios.
* **Reglas de negocio:**
  * No se permite desasignar informes que ya se encuentren en estado `Entregado` ([diagrama de estados del informe](/modelosUML/00-modelo-del-dominio/diagrama-de-estados-informe.puml)) para preservar la trazabilidad histórica.
  * Coherente con las transiciones `ORGANISMO_ABIERTO --> ORGANISMO_ABIERTO : desasignarInforme()` y `ORGANISMO_INFORME_ABIERTO --> ORGANISMO_INFORME_ABIERTO : desasignarInforme()` del [Diagrama de Contexto](/modelosUML/01-actores-casos-uso/diagrama-de-contexto.puml).
