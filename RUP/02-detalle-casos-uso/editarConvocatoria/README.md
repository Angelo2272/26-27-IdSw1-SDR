<div align=center>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md)<br>[![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|:-:

</div>

# Caso de Uso: `editarConvocatoria()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Convocatorias*
* **Actor:** `Administrador`
* **Prioridad:** Baja ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `editarConvocatoria()` |
| :---: |
| ![Especificación editarConvocatoria()](/images/02-detalle-casos-uso/editarConvocatoria/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/editarConvocatoria/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/editarConvocatoria/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` modificar los datos de la convocatoria abierta.

* **Precondición:** El `Administrador` se encuentra en `CONVOCATORIA_ABIERTO`.
* **Postcondición (éxito):** El sistema permanece en `CONVOCATORIA_ABIERTO` presentando los datos actualizados de la convocatoria (`entidadFinanciera`, `codigoResolucion`, `nombre`, `ambito`, `año`, `fechaLimite`).
* **Postcondición (alternativo / excepción):** Si los datos obligatorios no son válidos o el `codigoResolucion` ya pertenece a otra convocatoria, el sistema presenta el mensaje correspondiente y vuelve a permitir introducir las modificaciones. Si el `Administrador` solicita cancelar, el sistema permanece en `CONVOCATORIA_ABIERTO` sin aplicar cambios.
* **Reglas de negocio:**
  * Relación según el Modelo del Dominio (`diagrama-de-clases-formal.puml`): `EntidadFinanciera "1" *-- "1..*" Convocatoria : abre`.
