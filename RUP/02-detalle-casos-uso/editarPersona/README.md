<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `editarPersona()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Personas*
* **Actor:** `Administrador`
* **Prioridad:** Baja ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `editarPersona()` |
| :---: |
| ![Especificación editarPersona()](/images/02-detalle-casos-uso/editarPersona/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/editarPersona/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/editarPersona/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` modificar los datos de una persona previamente registrada, diferenciando los campos editables según su subtipo (`Investigador` frente a `GestorDePropuesta` / `GestorDeProyecto`).

* **Precondición:** El `Administrador` se encuentra consultando la ficha de la persona en `PERSONA_ABIERTO`.
* **Postcondición (éxito):** El sistema permanece en `PERSONA_ABIERTO` presentando la persona con los datos actualizados.
* **Postcondición (alternativo / excepción):** Ante datos obligatorios faltantes, formato no válido o correo/ORCID perteneciente a otra persona, el sistema presenta el mensaje correspondiente y vuelve a permitir introducir los datos (o cancelar) sin abandonar el caso de uso. Si el `Administrador` solicita cancelar, el sistema retorna a `PERSONA_ABIERTO` sin aplicar cambios.
* **Reglas de negocio:**
  * Para `Investigador`, los campos editables son `nombre`, `apellidos`, `correo`, `genero`, `fechaDeNacimiento`, `estado`, `rol` y `ORCID`.
  * Para `GestorDePropuesta` y `GestorDeProyecto`, los campos editables son `nombre`, `apellidos`, `correo`, `genero`, `fechaDeNacimiento` y `estado`.
  * El `correo` (y el `ORCID` en `Investigador`) no pueden duplicar los valores ya registrados en otra persona.
