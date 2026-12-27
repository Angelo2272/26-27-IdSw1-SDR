<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `eliminarOrganismo()`

* **Dimensión:** Filtrado e Informes · *Gestión de Organismos*
* **Actor:** `Administrador`
* **Prioridad:** Baja ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `eliminarOrganismo()` |
| :---: |
| ![Especificación eliminarOrganismo()](/images/02-detalle-casos-uso/eliminarOrganismo/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/eliminarOrganismo/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/eliminarOrganismo/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` eliminar un `OrganismoExterno` registrado cuando no mantiene convocatorias, proyectos ni informes asociados en el sistema.

* **Precondición:** El `Administrador` se encuentra en el listado general `ORGANISMOS_ABIERTO` o en el detalle del organismo `ORGANISMO_ABIERTO`.
* **Postcondición (éxito):** El sistema elimina el organismo y permanece en el estado de origen (`ORGANISMOS_ABIERTO` o `ORGANISMO_ABIERTO`) presentando la vista actualizada.
* **Postcondición (alternativo / excepción):** Si el organismo mantiene convocatorias, proyectos o informes asociados, o el `Administrador` cancela la confirmación, el sistema presenta el aviso correspondiente (si aplica) y retorna al estado de origen sin cambios.
* **Reglas de negocio:**
  * Conforme al Modelo del Dominio (`diagrama-de-clases-formal.puml`), solo puede eliminarse un organismo que no mantenga asociaciones con `Convocatoria` (`1 — 1..*`), `Proyecto` (`1..* — 0..*`) ni `Informe` (`1 — 0..*`).
  * Coherente con las transiciones `ORGANISMOS_ABIERTO --> ORGANISMOS_ABIERTO : eliminarOrganismo()` y `ORGANISMO_ABIERTO --> ORGANISMO_ABIERTO : eliminarOrganismo()` del [Diagrama de Contexto](/modelosUML/01-actores-casos-uso/diagrama-de-contexto.puml).
