<div align=right>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Caso de Uso: `abrirHistorial()`

* **Dimensión:** Proyectos · *Gestión de Proyectos*
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

---

## 1. Especificación Formal

<div align="center">

| Especificación — `abrirHistorial()` |
| :---: |
| ![Especificación abrirHistorial()](/images/02-detalle-casos-uso/abrirHistorial/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/abrirHistorial/especificacion.puml)* |

</div>

---

## 2. Prototipo de Interfaz (Wireframe)

*(Pendiente de la fase de prototipado — aquí se mostrará `wireframe.svg` desde `/modelosUML/02-detalle-casos-uso/abrirHistorial/wireframe.puml`.)*

---

## 3. Conversación detallada

### Flujo básico

| Paso | Actor | Acción | Sistema | Respuesta |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Administrador` | Solicita abrir el historial. |  |  |
| 2 |  |  | `Sistema` | Presenta el historial disponible. |

### Flujos alternativos y de excepción

El Diagrama de Contexto no define condiciones alternativas o de excepción para la apertura del historial. Por ello, esta especificación documenta el flujo de apertura definido.

---

## 4. Notas y contrato

Permite al `Administrador` consultar el historial disponible en el sistema. Los artefactos actuales no especifican filtros, atributos de los registros ni una asociación exclusiva con un proyecto.

* **Precondición:** El `Administrador` se encuentra en `SISTEMA_DISPONIBLE`.
* **Postcondición:** El sistema transiciona a `HISTORIAL_ABIERTO` y presenta el historial disponible. Desde este estado, el contexto permite solicitar `completarGestion()` para volver a `SISTEMA_DISPONIBLE`.

---

## 5. Coherencia con el Diagrama de Contexto

El caso conserva las transiciones declaradas:

* `SISTEMA_DISPONIBLE` → `abrirHistorial()` → `HISTORIAL_ABIERTO`
* `HISTORIAL_ABIERTO` → `completarGestion()` → `SISTEMA_DISPONIBLE`

La especificación no agrega una transición de apertura desde `PROYECTO_ABIERTO`, porque esa ruta no aparece en el Diagrama de Contexto.
