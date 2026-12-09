<div align=right>

|[![](https://img.shields.io/badge/-Inicio-24292e?style=flat&logo=Emlakjet&logoColor=white)](/README.md) [![](https://img.shields.io/badge/-RUP-24292e?style=flat&logo=Elsevier&logoColor=white)](/RUP/README.md) [![](https://img.shields.io/badge/-Modelo_del_dominio-24292e?style=flat&logo=freedesktop.org&logoColor=white)](/RUP/00-modelo-del-dominio/README.md) [![](https://img.shields.io/badge/-Diagrama_de_contexto-24292e?style=flat&logo=thealgorithms&logoColor=white)](/RUP/01-actores-casos-uso/README.md#diagrama-de-contexto) [![](https://img.shields.io/badge/-Actores_&_Casos_de_Uso-24292e?style=flat&logo=crewunited&logoColor=white)](/RUP/01-actores-casos-uso/README.md) [![](https://img.shields.io/badge/-Detalle_Casos_de_Uso-24292e?style=flat&logo=readthedocs&logoColor=white)](/RUP/02-detalle-casos-uso/README.md) [![](https://img.shields.io/badge/-Sesiones-24292e?style=flat&logo=buffer&logoColor=white)](/documentos/sesiones/README.md) [![](https://img.shields.io/badge/-Evidencias-24292e?style=flat&logo=googlesheets&logoColor=white)](/evidencias/sesion01/) [![](https://img.shields.io/badge/-Priorización-24292e?style=flat&logo=ticktick&logoColor=white)](/RUP/01-actores-casos-uso/priorizacion.md) [![](https://img.shields.io/badge/-Uso_de_IA-24292e?style=flat&logo=probot&logoColor=white)](/AI-uso.md)
|-:

</div>

# Modelo del Dominio

## Información del artefacto
* **Proyecto:** 26-27-IdSw1-SDR · Gestión OTRI
* **Fase RUP:** Inicio (Inception) / Modelo del Dominio
* **Versión:** 1.1
* **Estado:** Validado formalmente

---

## 1. Diagrama de Clases del Negocio

### 1.1. Diagrama de Clases

<div align="center">

| Diagrama de Clases |
| :---: |
| ![](/images/00-modelo-del-dominio/diagrama-de-clases.svg) |
| *Fuente: [diagrama-de-clases.puml](/modelosUML/00-modelo-del-dominio/diagrama-de-clases.puml)* |

</div>

### 1.2. Diagrama de Clases Formal

<div align="center">

| Diagrama de Clases Formal |
| :---: |
| ![](/images/00-modelo-del-dominio/diagrama-de-clases-formal.svg) |
| *Fuente: [diagrama-de-clases-formal.puml](/modelosUML/00-modelo-del-dominio/diagrama-de-clases-formal.puml)* |

</div>

---

## 2. Diagrama de Objetos

Instanciación concreta del modelo del dominio que ejemplifica la operativa real de la OTRI a partir del registro de convocatorias y propuestas (caso real basado en SODERCAN y el proyecto *Proteína Circular - PROCI*). Muestra cómo interactúan las instancias de entidades, el personal asignado (gestores, investigadores y auditores) y los informes emitidos y solicitados.

<div align="center">

| Diagrama de Objetos |
| :---: |
| ![](/images/00-modelo-del-dominio/Diagrama-de-objetos.svg) |
| *Fuente: [diagrama-de-objetos.puml](/modelosUML/00-modelo-del-dominio/diagrama-de-objetos.puml)* |

</div>

---

## 3. Ciclos de Vida y Diagramas de Estados

### 3.1. Estados de la Propuesta
Modela las transiciones que experimenta una propuesta desde su registro preliminar (`Expresión de interés`), pasando por su entrega formal a convocatoria, hasta su resolución (`Obtenido`, `Rechazado`, `Descartado`, `No aceptado`). Al ser aprobada (`Obtenido`), pasa a considerarse Proyecto.

<div align="center">

| Diagrama de Estados — Propuesta |
| :---: |
| ![](/images/00-modelo-del-dominio/diagrama-de-estados-propuesta.svg) |
| *Fuente: [diagrama-de-estados-propuesta.puml](/modelosUML/00-modelo-del-dominio/diagrama-de-estados-propuesta.puml)* |

</div>

### 3.2. Estados del Informe
Modela el flujo de tramitación de los informes solicitados por organismos externos de acreditación y estadística (`Solicitado` $\rightarrow$ `En elaboración` $\rightarrow$ `En revisión` $\rightarrow$ `Entregado`).

<div align="center">

| Diagrama de Estados — Informe |
| :---: |
| ![](/images/00-modelo-del-dominio/diagrama-de-estados-informe.svg) |
| *Fuente: [diagrama-de-estados-informe.puml](/modelosUML/00-modelo-del-dominio/diagrama-de-estados-informe.puml)* |

</div>

### 3.3. Estados del Proyecto
Modela el ciclo de vida de un proyecto desde la aprobación de la propuesta hasta su cierre definitivo tras superar la revisión correspondiente (`En ejecución` $\rightarrow$ `En revisión` $\rightarrow$ `Completado`).

<div align="center">

| Diagrama de Estados — Proyecto |
| :---: |
| ![](/images/00-modelo-del-dominio/diagrama-de-estados-proyecto.svg) |
| *Fuente: [diagrama-de-estados-proyecto.puml](/modelosUML/00-modelo-del-dominio/diagrama-de-estados-proyecto.puml)* |

</div>

---

## 4. Glosario

### 4.1. Entidades del Dominio

| Entidad | Definición de Negocio |
| :--- | :--- |
| **`Propuesta`** | Iniciativa de investigación postulada a una convocatoria pendiente de resolución. |
| **`Proyecto`** | Propuesta formalmente concedida que cuenta con financiación, cronograma y equipo ejecutor. |
| **`Convocatoria`** | Marco competitivo (regional, nacional o internacional) abierto por una entidad financiadora. |
| **`EntidadFinanciera`** | Organismo externo que oferta fondos públicos o privados y evalúa las propuestas. |
| **`OrganismoExterno`** | Ente colectivo externo a la universidad (financiador o evaluador) que interactúa con la OTRI. |
| **`OrganismoInstitucional`** | Organismo público de acreditación y estadística (ANECA, INE, etc.) que solicita informes. |
| **`Personal`** | Censo de empleados de la universidad (PDI y PAS) que desempeñan roles de investigación, gestión o auditoría. |
| **`Investigador`** | Personal docente e investigador (PDI) que formaliza la postulación científica y ejecuta los proyectos concedidos. |
| **`Auditor`** | Perfil responsable de la inspección, control y validación de las cuentas y justificaciones de proyectos. |
| **`Informe`** | Documento estructurado emitido por la OTRI para justificaciones, auditorías o estadísticas. |

### 4.2. Relaciones del Negocio

| Relación | Entidades | Definición y Alcance |
| :--- | :---: | :--- |
| **`presenta y coordina`** | `Investigador` — `Propuesta` | Vincula al investigador con la propuesta. La **presentación** comprende la elaboración y justificación técnica, científica y presupuestaria de la propuesta, mientras que su posterior **coordinación** abarca la articulación del equipo investigador y el seguimiento del expediente durante su tramitación ante la OTRI. |
