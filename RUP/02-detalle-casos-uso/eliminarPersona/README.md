<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `eliminarPersona()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Personas*
* **Actor:** `Administrador`
* **Prioridad:** Baja ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `eliminarPersona()` |
| :---: |
| ![Especificación eliminarPersona()](/images/02-detalle-casos-uso/eliminarPersona/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/eliminarPersona/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/eliminarPersona/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` aplicar la baja lógica de una persona registrada (cambiando su estado laboral a `Desvinculado`), preservando su historial en el sistema conforme a la regla de negocio acordada en la [Sesión 02](/documentos/sesiones/sesion02.md).

* **Precondición:** El `Administrador` se encuentra en el listado general `PERSONAS_ABIERTO` o en el detalle de la persona `PERSONA_ABIERTO`.
* **Postcondición (éxito):** El sistema actualiza el estado de la persona a `Desvinculado` y permanece en el estado de origen (`PERSONAS_ABIERTO` o `PERSONA_ABIERTO`) presentando la vista actualizada.
* **Postcondición (alternativo / excepción):** Si la persona ya se encuentra `Desvinculado`, mantiene trabajos activos bloqueantes o el `Administrador` cancela la confirmación, el sistema presenta el aviso correspondiente (si aplica) y retorna al estado de origen sin cambios.
* **Reglas de negocio:**
  * El personal no se elimina físicamente de forma ordinaria: se conserva su registro histórico cambiando su `estado` a `Desvinculado` (`Activo`, `De baja` o `Desvinculado`).
  * Si la persona participa en propuestas o proyectos activos que impiden su desvinculación, dichos trabajos deben reasignarse o desasignarse previamente.
  * Coherente con las transiciones `PERSONAS_ABIERTO --> PERSONAS_ABIERTO : eliminarPersona()` y `PERSONA_ABIERTO --> PERSONA_ABIERTO : eliminarPersona()` del [Diagrama de Contexto](/modelosUML/01-actores-casos-uso/diagrama-de-contexto.puml).
