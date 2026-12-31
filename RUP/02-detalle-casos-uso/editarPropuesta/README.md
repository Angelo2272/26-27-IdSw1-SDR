# Caso de Uso: `editarPropuesta()`

* **Dimensión:** Convocatorias y Propuestas
* **Actor:** `Administrador`
* **Prioridad:** Media ([ver priorización](/RUP/01-actores-casos-uso/priorizacion.md))

## Especificación formal

| Especificación — `editarPropuesta()` |
| :---: |
| ![Especificación editarPropuesta()](/images/02-detalle-casos-uso/editarPropuesta/especificacion.svg) |
| *Fuente: [especificacion.puml](/modelosUML/02-detalle-casos-uso/editarPropuesta/especificacion.puml)* |

## Conversación detallada

### Flujo básico

| Paso | Actor | Acción | Sistema | Respuesta |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Administrador | Solicita editar la propuesta abierta. | | |
| 2 | | | Sistema | Presenta los atributos editables: título, título en otro idioma, descripción, tipo, tipo de contrato, área temática, palabras clave, programas de doctorado, curso, país, fechas de entrega y resolución, entidad líder, socios, presupuestos y observaciones. |
| 3 | Administrador | Introduce cambios en uno o varios atributos y solicita aplicarlos. | | |
| 4 | | | Sistema | Presenta el resultado de validar campos obligatorios, formatos y coherencia de fechas. Si son válidos, presenta la ficha actualizada. |

### Flujos alternativos y de excepción

* **F1 — Error de validación:** el sistema presenta los campos inválidos y permite introducir valores corregidos.
* **F2 — Cancelación:** el administrador solicita cancelar; el sistema presenta la propuesta original sin cambios.
* **F3 — Propuesta convertida en proyecto:** líder, socios y objetivos comprometidos no se modifican de forma ordinaria. La minuta de sesión 02 requiere autorización expresa de la entidad financiadora; el proceso para acreditar esa autorización está pendiente de definición.

## Notas y contrato

* **Precondición:** el administrador está en `PROPUESTA_ABIERTO` y la propuesta no tiene baja lógica.
* **Postcondición:** los atributos válidos quedan actualizados; el estado del ciclo de vida no cambia y se permanece en `PROPUESTA_ABIERTO`.

La operación no altera los estados de la propuesta (`Expresión de interés`, `En preparación`, `Entregado`, `En evaluación`, etc.).
