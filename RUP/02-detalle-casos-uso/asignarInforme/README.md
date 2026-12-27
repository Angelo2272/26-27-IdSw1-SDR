<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `asignarInforme()`

* **Dimensión:** Filtrado e Informes · *Gestión de Organismos*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `asignarInforme()` |
| :---: |
| ![Especificación asignarInforme()](/images/02-detalle-casos-uso/asignarInforme/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/asignarInforme/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/asignarInforme/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` vincular un informe a un organismo externo desde la ficha del organismo o desde su vista de informes asignados (asignación bidireccional acordada en la [Sesión 02](/documentos/sesiones/sesion02.md)).

* **Precondición:** El `Administrador` se encuentra en `ORGANISMO_ABIERTO` o en `ORGANISMO_INFORME_ABIERTO`.
* **Postcondición (éxito):** El sistema transiciona a `ORGANISMO_INFORME_ABIERTO` (o permanece en él) presentando los informes asignados al organismo actualizados y habilitando nuevas asignaciones, desasignaciones o el retorno a la ficha del organismo.
* **Postcondición (alternativo / excepción):** Si el informe introducido no es válido o ya está asignado al organismo, el sistema presenta el mensaje correspondiente y vuelve a permitir introducir el informe (o cancelar) sin abandonar el caso de uso. Si no existen informes disponibles para asignar o el `Administrador` solicita cancelar, el sistema retorna al estado de origen (`ORGANISMO_ABIERTO` u `ORGANISMO_INFORME_ABIERTO`) sin cambios.
* **Reglas de negocio:**
  * Relación según el Modelo del Dominio (`diagrama-de-clases-formal.puml`): `OrganismoExterno "1" -- "0..*" Informe : solicita >`.
  * No se permite asignar dos veces el mismo informe al mismo organismo.
