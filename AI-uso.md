# Declaración de Uso Responsable de Inteligencia Artificial

Este documento recoge de forma transparente el uso de herramientas de Inteligencia Artificial (LLMs) por parte del equipo en el proyecto **Gestión OTRI (`26-27-IdSw1-SDR`)**, detallando qué se solicitó, qué se aceptó, qué se descartó, cómo se validó y la trazabilidad con el repositorio.

---

## 1. Herramientas utilizadas y fechas de uso

| Integrante | Herramienta / Modelo | Periodo de uso | Uso principal |
| :--- | :--- | :--- | :--- |
| **Carlos Alvarado** | Antigravity CLI (Gemini) | 2026-10-28 – 2026-12-03 | Estructura inicial del repositorio y plantillas, iteraciones del modelo del dominio (clases, relaciones, atributos, objetos), diagramas de actores y casos de uso, compilación PlantUML/SVG, coherencia de `README.md` y contraste de priorizaciones. |
| **Nicolás Navas Suasnavas** | Gemini (y flujo asistido con Antigravity / herramientas de apoyo) | 2026-10 – 2026-12 | Modelado y refinamiento iterativo en PlantUML (modelo del dominio, diagramas de clases, objetos y estados), casos de uso (identificación de actores/casos, inclusión/extensión, priorización por riesgo técnico y valor de negocio), lenguaje ubicuo y validación frente a normativas RUP / `idsw1`. |
| **Gabriel Béjar Pizarro** | Gemini y Antigravity | 2026-10 – 2026-12 | Iteración y maquetación en PlantUML (diagramas de clases, estados y contexto), contraste de alcance y actores frente a la teoría RUP / `idsw1`, revisión de respuestas técnicas en debates del repositorio, preparación de preguntas para sesiones con el cliente y aplicación controlada de cambios en archivos `.puml` mediante Antigravity. |

---

## 2. Detalle por integrante

> *Nota para el equipo: cada integrante debe completar su propio bloque manteniendo esta estructura.*

### 2.1. Carlos Alvarado (`carlos-alvarado-25`)

- **Herramienta y acceso a la conversación:** Antigravity CLI (entorno local en terminal; no genera URL pública web como los chats en navegador, por lo que la trazabilidad se respalda directamente con el historial completo de commits y cambios revisados en el repositorio desde octubre hasta diciembre de 2026).
- **Organización inicial y flujo de trabajo:**
  - *Para qué se usó:* Creación de plantillas de issues/historias de usuario, estructura inicial de carpetas RUP (`RUP/`, `modelosUML/`, `images/`, `documentos/`), reglas de formato local y script auxiliar de compilación PlantUML a SVG.
  - *Qué se aceptó:* La organización modular de carpetas, las plantillas base de documentación y la automatización de exportación a `.svg`.
  - *Qué se rechazó:* Complejidad innecesaria o plantillas genéricas que no se ajustaban al flujo real de trabajo del equipo en GitHub.
- **Modelo del Dominio:**
  - *Para qué se usó:* Construcción iterativa del diagrama de clases desde la primera iteración hasta la formalización (clases, relaciones, eliminación de clases sin uso, refactorización de `Personal`, separación de atributos entre `Propuesta` y `Proyecto`, relación con `Convocatoria` e `Investigador`) y documentación del diagrama de objetos en `RUP/00-modelo-del-dominio/README.md`.
  - *Qué se aceptó:* Refactorizaciones de sintaxis PlantUML, limpieza de relaciones redundantes, normalización a minúsculas de `diagrama-de-objetos.svg` para compatibilidad con `scripts/compile-plantuml.py`, y ampliación del glosario de negocio.
  - *Qué se rechazó:* Atributos, entidades o multiplicidades genéricas sugeridas por la IA que no estaban respaldadas por las evidencias reales de la OTRI (`evidencias/sesion01/registro-propuestas-proyectos.csv`) ni por las minutas con el cliente.
- **Actores y Casos de Uso:**
  - *Para qué se usó:* Elaboración y refactorización de diagramas modulares de actores y casos de uso (incluyendo filtrado e informes), creación del concentrador `RUP/01-actores-casos-uso/README.md`, contraste de nomenclatura (`editarPersona` frente a `editarPerfil`, pertinencia de `asignarOrganismoExternoAConvocatoria`), integración del diagrama de contexto y comparación objetiva entre dos propuestas de priorización del equipo.
  - *Qué se aceptó:* Estructura modular de diagramas, alineación de nombres con el glosario del dominio y tabla comparativa de discrepancias entre listas de priorización.
  - *Qué se rechazó:* Casos de uso sobrantes o redundantes (como `eliminarOrganismoExterno`, eliminado tras revisión en el commit [`3344335`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/3344335)) y cualquier priorización automática sin consenso humano del equipo.
- **Documentación (`README.md`):**
  - *Para qué se usó:* Redacción y actualización continua de `README.md` raíz y de cada módulo RUP, estandarización de tablas, badges de navegación (`Diagrama de contexto`), enlaces relativos a `.puml`/`.svg` y mantenimiento de inventarios tras cada merge a `main`. *(No se usó para redactar ni resumir minutas de reuniones sin asistencia humana).*
  - *Qué se aceptó / rechazó:* Se aceptó el formato estructurado y la sincronización de enlaces; se corrigieron manualmente encabezados, descripciones o referencias que no coincidían con lo acordado en `main`.
- **Validación y errores detectados de la IA:**
  - *Validación:* Contraste directo contra `documentos/sesiones/sesion01.md`, las evidencias reales en `evidencias/`, la rúbrica de clase (RUP / IdSw) y revisión mediante Pull Requests entre miembros del equipo.
  - *Errores detectados:*
    1. La IA asumió inicialmente el encabezado `## Diagrama de Contexto de Navegación` cuando en `main` el equipo había usado `## Diagrama de Contexto`.
    2. Buscó `diagrama-de-objetos.svg` en minúsculas cuando en la rama del equipo estaba subido como `Diagrama-de-objetos.svg`, lo que habría roto el enlace en Linux/GitHub sin verificación previa.
    3. Tendencia inicial a proponer operaciones CRUD completas o atributos genéricos por defecto sin comprobar si aportaban valor real al flujo de la OTRI.
    4. En iteraciones previas, intentos de asumir estados o nombres de archivo sin verificar antes el contenido actual de `main` tras merges de otros compañeros.
- **Commits afectados:**
  - *Estructura y plantillas:* [`e069c38`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/e069c38), [`bc9effa`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/bc9effa), [`6788f22`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/6788f22), [`18afe19`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/18afe19)
  - *Modelo del Dominio:* [`d759342`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/d759342), [`7bcdfff`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/7bcdfff), [`a015cef`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/a015cef), [`de3b8d2`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/de3b8d2), [`2391b9e`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/2391b9e), [`f7c8d5e`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/f7c8d5e), [`bfd8a7b`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/bfd8a7b)
  - *Actores, Casos de Uso y Documentación:* [`63104b5`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/63104b5), [`43dafaa`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/43dafaa), [`ea43fa4`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/ea43fa4), [`42a4302`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/42a4302), [`efc0da9`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/efc0da9), [`3344335`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/3344335), [`7746faf`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/7746faf), [`8ddc77d`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/8ddc77d), [`cd0cca1`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/cd0cca1)

---

### 2.2. Nicolás Navas Suasnavas (`Dvgf8` / `ElNavas-8`)

- **Herramienta y enlace a la conversación completa:** Gemini (conversaciones y memoria de trabajo en ingeniería del software; no se adjunta URL pública de chat; los hashes exactos de commits en el repositorio no están verificados aquí y deben completarse desde el historial de Git).
- **Modelo del Dominio:**
  - *Para qué se usó:* Iterar y auditar artefactos en PlantUML (`.puml`), incluyendo modelo del dominio, diagramas de clases, objetos y estados, cuidando el lenguaje ubicuo y la coherencia técnica.
  - *Qué se aceptó:* Refinamientos de estructura UML, coherencia de términos con el dominio y revisiones tipo auditoría según criterios RUP y normativas de `idsw1`.
  - *Qué se rechazó y por qué:* Propuestas demasiado genéricas o desconectadas de las reglas reales del problema y del criterio del equipo.
- **Casos de Uso:**
  - *Para qué se usó:* Trabajar en actividades de casos de uso: identificación de actores y casos de uso, estructuración mediante relaciones de inclusión y extensión, detallado y priorización considerando riesgo técnico y valor de negocio.
  - *Qué se aceptó:* Organización clara de relaciones entre casos de uso y criterios explícitos de priorización para justificar decisiones frente al equipo y la evaluación.
  - *Qué se rechazó y por qué:* Enfoques automáticos o superficiales que no reflejaban el riesgo técnico real ni las prioridades acordadas.
- **Documentación:**
  - *Para qué se usó:* Mantener registro técnico y criterios de revisión de los artefactos de ingeniería del software alineados con RUP y `idsw1`.
  - *Qué se aceptó / rechazó:* Se aceptó la sistematización de criterios y observaciones técnicas; se descartó cualquier redacción que sonara a relleno sin respaldo en el modelo o en las decisiones del equipo.
- **Validación y errores detectados de la IA:**
  - *Validación:* Revisión crítica de cada propuesta frente a las normas RUP / `idsw1`, el modelo del dominio y el acuerdo del equipo.
  - *Errores detectados:* Tendencia a adelantarse a conclusiones o asumir detalles no confirmados cuando falta contexto específico, requiriendo verificación directa contra los artefactos reales y el repositorio.
- **Commits afectados:** *[Por confirmar y enlazar desde el historial de Git de `https://github.com/Angelo2272/26-27-IdSw1-SDR`]*

---

### 2.3. Gabriel Béjar Pizarro (`GabrielMBP`)

- **Herramienta y acceso a la conversación:** Gemini (interfaz web para análisis, modelado y revisión técnica) y Antigravity (entorno local utilizado principalmente para aplicar de forma segura los cambios en archivos `.puml` ya definidos y evitar errores manuales de edición o sintaxis). *[Añadire el enlace en cuanto termine su uso].*
- **Modelo del Dominio (Diagrama de Clases y Diagrama de Estados):**
  - *Para qué se usó:* Refactorizar iterativamente el diagrama de clases en PlantUML (eliminación de la herencia de `Convocatoria` y de la clase intermedia `Rol`, paso de relaciones a voz activa como `expone`, `revisa`, `coordina` y `refleja datos de`, eliminación de flechas redundantes y organización visual por capas jerárquicas) y construir el diagrama de estados de `Propuesta` a partir de bocetos de pizarra y del glosario oficial de estados acordado por el equipo (`EXPRESION_DE_INTERES`, `PROPUESTA`, `ENTREGADO`, `EN_VALIDACION`, `DESCARTADO`, `RECHAZADO`, `OBTENIDO`, `NO_ACEPTADO`).
  - *Qué se aceptó:* La limpieza visual y estructural en PlantUML, la eliminación de acrónimos ambiguos (`EI` sustituido por `EXPRESION_DE_INTERES`), el formato unificado en mayúsculas sin comentarios y la formalización de las relaciones en voz activa.
  - *Qué se rechazó y por qué:* Nombres ajenos al lenguaje ubicuo propuestos por la IA (como `Borrador` en lugar de `Propuesta` o el matiz `(Total o Parcial)` en la concesión), comentarios embebidos en el código `.puml`, puntas de flecha redundantes junto a verbos con indicador de dirección, y la sugerencia de unificar `Propuesta` y `Proyecto` en una sola clase tras acordarse con el equipo y el profesor mantener su diferenciación.
- **Actores, Casos de Uso y Diagrama de Contexto:**
  - *Para qué se usó:* Contrastar la dimensión *Convocatorias y Propuestas* frente a la teoría RUP (`idsw1`) y los ejemplos de referencia (`pySigHor` y `pyCelda`), debatir la frontera del sistema (sustitución ágil del Excel frente a capa de consulta/informes), justificar qué entidades del dominio no son actores directos del software, y construir/depurar el diagrama de contexto en PlantUML (alineación visual de ramas, separación de una flecha individual por caso de uso, corrección de postcondiciones de borrado desde detalle hacia listado, limpieza de desasignaciones duplicadas en estados intermedios, inclusión del bucle de credenciales inválidas en `iniciarSesion()` e incorporación de la rama `USUARIOS_ABIERTO` / `USUARIO_ABIERTO` / `USUARIO_TAREA_ABIERTO` solicitada por el cliente).
  - *Qué se aceptó:* La estructura de transiciones alineada con el estilo del profesor, la separación estricta de una transición por caso de uso, la corrección de los `eliminarX()` desde ficha individual hacia el listado y la fundamentación formal del bucle en `iniciarSesion()` para mantener trazabilidad 1-a-1 con el detallado de casos de uso.
  - *Qué se rechazó y por qué:* Modificaciones no solicitadas sobre nombres de casos de uso o reglas de borrado ya consensuadas por el equipo cuando el objetivo era únicamente reflejar el acuerdo grupal en PlantUML.
- **Comunicación técnica, preparación de sesiones y apoyo con Antigravity:**
  - *Para qué se usó:* Pulir y estructurar argumentos técnicos para responder en issues/PRs del repositorio, preparar un guion de preguntas orientado a negocio para la segunda reunión con la cliente (levantamiento de atributos, convivencia con Excel, política de borrados y filtros prioritarios) y delegar en Antigravity la aplicación directa de los `.puml` revisados sobre el repositorio local para minimizar fallos manuales.
  - *Qué se aceptó / rechazó:* Se aceptaron las mejoras de claridad y estructura para las discusiones del repositorio y las preguntas de elicitación; se ajustaron manualmente los matices que no reflejaban exactamente el estado actual del diagrama del equipo (como recordar que `coordina` ya figuraba en el diagrama de un compañero) y se verificó visualmente cada `.svg` generado tras pasar los archivos por Antigravity.
- **Validación y errores detectados de la IA:**
  - *Validación:* Contraste continuo con las minutas de sesiones, los acuerdos del equipo en GitHub, el temario de `idsw1`, los repositorios de referencia del profesor y la inspección visual de los diagramas compilados a `.svg`.
  - *Errores detectados:*
    1. Lectura inexacta de bocetos manuscritos en pizarra (interpretó `descarta` como `observación` y asumió un significado provisional para `EI` antes de recibir el glosario oficial del equipo).
    2. Tendencia a introducir términos fuera del dominio (`Borrador`) o a insistir en criterios propios (como unificar `Propuesta` y `Proyecto` o alterar transiciones ya consensuadas por el grupo), requiriendo acotar explícitamente sus cambios.
    3. Problemas iniciales de maquetación en PlantUML (la rama de `Proyectos` quedó desplazada al extremo derecho por la dirección por defecto de las flechas) y tendencia a incluir comentarios internos en los `.puml` que se debían retirar.
    4. Necesidad de contrastar manualmente el formato del diagrama de contexto con el segundo ejemplo de referencia del profesor para igualar la estructura de estados sin alias y la agrupación por módulos.

### 2.4. *[Nombre del Integrante 4]* (`[usuario-github]`)

*(Copiar la plantilla de 2.3 para cada integrante adicional que haya utilizado IA. Si algún integrante no utilizó IA, indicarlo brevemente aquí).*

---

## 3. Reflexión honesta del equipo

* **¿La IA ayudó o entorpeció?**
  * **Ayudó** en tareas repetitivas, técnicas y de verificación: depurar sintaxis PlantUML, mantener consistentes los enlaces y badges de los distintos `README.md`, contrastar listas de priorización entre compañeros, auditar artefactos frente a pautas RUP / `idsw1` y detectar incoherencias de nombres entre artefactos.
  * **Entorpeció** cuando se le pedían decisiones de alcance o de negocio sin contexto completo (tendía a rellenar con estándares genéricos ajenos a la OTRI), cuando se adelantaba a conclusiones sin datos suficientes o cuando trabajaba sobre suposiciones de archivos que habían cambiado en otras ramas del equipo.
* **¿Qué no puede hacer la IA en el requisitado?**
  * No puede entrevistar al cliente ni captar matices, restricciones institucionales o prioridades reales de la OTRI (UNEATLANTICO).
  * No puede validar si un requisito es fiel a la realidad del negocio ni sustituir el criterio del equipo para decidir qué entra en el sistema y con qué prioridad.
  * *[Espacio para añadir matices o conclusiones de los demás integrantes del equipo]*.
```[cite: 1]

Si quieres que luego revisemos tu borrador de diagramas o casos de uso del repositorio con lupa según las normas de `idsw1` y RUP, dime y lo vamos puliendo.
