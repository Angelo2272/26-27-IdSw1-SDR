<div align=left>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto)  [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md)  [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-0969da?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `crearPersona()`

* **Dimensión:** Convocatorias y Propuestas · *Gestión de Personas*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `crearPersona()` |
| :---: |
| ![Especificación crearPersona()](/images/02-detalle-casos-uso/crearPersona/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/crearPersona/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/crearPersona/wireframe.puml`).*

---

## 3. Notas y Contrato

Permite al `Administrador` registrar una nueva `Persona` en el sistema introduciendo su tipo (`Investigador`, `GestorDePropuesta` o `GestorDeProyecto`) y sus datos identificativos.

* **Precondición:** El `Administrador` se encuentra en `PERSONAS_ABIERTO`.
* **Postcondición (éxito):** El sistema transiciona a `PERSONA_ABIERTO` presentando la nueva persona creada y habilitando su edición, eliminación, asignación/desasignación a trabajos o el retorno al listado de personas.
* **Postcondición (alternativo / excepción):** Ante datos obligatorios faltantes, formato no válido o correo/ORCID duplicado, el sistema presenta el mensaje correspondiente y vuelve a permitir introducir los datos (o cancelar) sin abandonar el caso de uso. Si el `Administrador` solicita cancelar, el sistema retorna a `PERSONAS_ABIERTO` sin crear ningún registro.
* **Reglas de negocio:**
  * Atributos comunes de `Persona`: `nombre`, `apellidos`, `correo`, `genero`, `fechaDeNacimiento` y `estado` (por omisión `Activo`; posibles valores: `Activo`, `De baja`, `Desvinculado`).
  * Si el tipo introducido es `Investigador`, además se habilitan los atributos `rol` y `ORCID`.
  * No se permiten duplicados de `correo` ni de `ORCID` entre registros de personas.
