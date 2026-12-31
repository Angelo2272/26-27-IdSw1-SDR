<div align=right>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `asignarPersona()`

* **Dimensión:** Proyectos · *Gestión de Proyectos*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `asignarPersona()` |
| :---: |
| ![Especificación asignarPersona()](/images/02-detalle-casos-uso/asignarPersona/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/asignarPersona/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/asignarPersona/wireframe.puml`.)*

---

## 3. Conversación detallada

### Flujo básico

| Paso | Actor | Acción | Sistema | Respuesta |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Administrador` | Solicita asignar una persona al proyecto o propuesta abierta. |  |  |
| 2 |  |  | `Sistema` | Presenta personas activas, sus roles y el cupo disponible; permite buscar una persona registrada o introducir sus datos identificativos. |
| 3 | `Administrador` | Introduce la selección de la persona y el rol que desempeñará. |  |  |
| 4 |  |  | `Sistema` | Presenta el resultado de validar estado activo, rol compatible, ausencia de duplicados y multiplicidad. |
| 5 |  |  | `Sistema` | Presenta la lista actualizada de personas asociadas y mantiene `TRABAJO_PERSONA_ABIERTO`. |

### Flujos alternativos y de excepción

* **F1 — Persona inactiva, rol incompatible o duplicado:** el sistema presenta el problema y permite introducir otra selección o solicitar cancelar.
* **F2 — Multiplicidad:** se impide asignar un segundo gestor del mismo tipo. Proyecto y propuesta requieren un gestor del rol correspondiente y al menos un investigador; ambos admiten varios investigadores.
* **F3 — Validación de datos:** el sistema presenta campos inválidos y permite introducir valores corregidos.
* **F4 — Cancelación:** el administrador solicita cancelar; no se realiza la asociación y se presenta el estado de trabajo anterior.

---

## 4. Notas y contrato

Permite al `Administrador` identificar una persona ya registrada para asociarla con el proyecto que está gestionando. El Modelo del Dominio relaciona `Proyecto` con `Investigador` (ejecuta) y con `GestorDeProyecto` (coordina), ambos especializados a partir de `Personal`.

* **Precondición:** El `Administrador` está en `PROYECTO_ABIERTO`, `PROPUESTA_ABIERTO` o `TRABAJO_PERSONA_ABIERTO`; el proyecto o propuesta está activo.
* **Postcondición:** Una asignación válida queda asociada al trabajo y el sistema permanece en `TRABAJO_PERSONA_ABIERTO`. Se puede asignar o desasignar otra persona, o volver a la ficha de proyecto o propuesta.

---

## 5. Coherencia con el Diagrama de Contexto y el Modelo del Dominio

El caso conserva las transiciones declaradas en el contexto:

* `PROYECTO_ABIERTO` o `PROPUESTA_ABIERTO` → `asignarPersona()` → `TRABAJO_PERSONA_ABIERTO`
* `TRABAJO_PERSONA_ABIERTO` → `asignarPersona()` → `TRABAJO_PERSONA_ABIERTO`
* Desde `TRABAJO_PERSONA_ABIERTO` se puede volver con `abrirProyecto()` o `abrirPropuesta()`.

La asociación se expresa como vínculo entre el proyecto o propuesta abierta y la persona seleccionada, respetando la multiplicidad del Modelo del Dominio.
