<div align=right>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `editarProyecto()`

* **Dimensión:** Proyectos · *Gestión de Proyectos*
* **Actor:** `Administrador`
* **Prioridad:** Baja ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `editarProyecto()` |
| :---: |
| ![Especificación editarProyecto()](/images/02-detalle-casos-uso/editarProyecto/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/editarProyecto/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/editarProyecto/wireframe.puml`.)*

---

## 3. Conversación detallada

### Flujo básico

| Paso | Actor | Acción | Sistema | Respuesta |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Administrador` | Solicita editar el proyecto abierto. |  |  |
| 2 |  |  | `Sistema` | Presenta los datos del proyecto y permite introducir cambios en ellos. |
| 3 | `Administrador` | Introduce cambios en uno o más datos del proyecto. |  |  |
| 4 |  |  | `Sistema` | Presenta los datos actualizados del proyecto. |

### Flujos alternativos y de excepción

**F1 — Cambios sujetos a autorización.** La minuta de sesión 02 indica que la entidad líder, las entidades socias y los objetivos comprometidos no se modifican de forma ordinaria; para cambiarlos se requiere autorización expresa de la entidad financiadora. Los artefactos no definen cómo se aporta o verifica esa autorización, así que esta ficha no inventa esos pasos.

---

## 4. Notas y contrato

Permite al `Administrador` modificar los datos del proyecto abierto. El Modelo del Dominio define para `Proyecto` los datos `codigo`, `titulo`, `fechaInicio`, `fechaFin`, `presupuestoConcedido`, `subvencionObtenida`, `prestamoObtenido`, `actividadesPropias` y `observaciones`. El atributo `estado` sigue el Diagrama de Estados del Proyecto y no se modifica libremente desde este caso de uso.

La minuta de sesión 02 deja la gestión financiera, los pagos y el control presupuestario efectivo fuera del alcance del sistema; esta especificación no define operaciones financieras.

* **Precondición:** El `Administrador` se encuentra en `PROYECTO_ABIERTO`.
* **Postcondición:** El sistema presenta el proyecto con los cambios introducidos en sus datos editables y permanece en `PROYECTO_ABIERTO`.

---

## 5. Coherencia con el Diagrama de Contexto y el Modelo del Dominio

El caso conserva la transición declarada: `PROYECTO_ABIERTO` → `editarProyecto()` → `PROYECTO_ABIERTO`. La especificación utiliza los atributos definidos para `Proyecto` y no añade validaciones ni reglas de modificación que no estén documentadas en el Modelo del Dominio.
