# Declaración de Uso Responsable de Inteligencia Artificial

Este documento recoge de forma transparente el uso de herramientas de Inteligencia Artificial (LLMs) por parte del equipo en el proyecto **Gestión OTRI (`26-27-IdSw1-SDR`)**, detallando qué se solicitó, qué se aceptó, qué se descartó, cómo se validó y la trazabilidad con el repositorio.

---

## 1. Herramientas utilizadas y fechas de uso

| Integrante | Herramienta / Modelo | Periodo de uso | Uso principal |
| :--- | :--- | :--- | :--- |
| **Carlos Alvarado** | Antigravity CLI (Gemini) | 2026-10-28 – 2026-12-03 | Estructura inicial del repositorio y plantillas, iteraciones del modelo del dominio (clases, relaciones, atributos, objetos), diagramas de actores y casos de uso, compilación PlantUML/SVG, coherencia de `README.md` y contraste de priorizaciones. |
| *[Integrante 2]* | *[Herramienta]* | *[Fechas]* | *[Uso principal]* |
| *[Integrante 3]* | *[Herramienta]* | *[Fechas]* | *[Uso principal]* |

---

## 2. Detalle por integrante

> *Nota para el equipo: cada integrante debe completar su propio bloque manteniendo esta estructura.*

### 2.1. Carlos Alvarado (`carlos-alvarado-25`)

* **Herramienta y acceso a la conversación:** Antigravity CLI (entorno local en terminal; no genera URL pública web como los chats en navegador, por lo que la trazabilidad se respalda directamente con el historial completo de commits y cambios revisados en el repositorio desde octubre hasta diciembre de 2026).
* **Organización inicial y flujo de trabajo:**
  * *Para qué se usó:* Creación de plantillas de issues/historias de usuario, estructura inicial de carpetas RUP (`RUP/`, `modelosUML/`, `images/`, `documentos/`), reglas de formato local y script auxiliar de compilación PlantUML a SVG.
  * *Qué se aceptó:* La organización modular de carpetas, las plantillas base de documentación y la automatización de exportación a `.svg`.
  * *Qué se rechazó:* Complejidad innecesaria o plantillas genéricas que no se ajustaban al flujo real de trabajo del equipo en GitHub.
* **Modelo del Dominio:**
  * *Para qué se usó:* Construcción iterativa del diagrama de clases desde la primera iteración hasta la formalización (clases, relaciones, eliminación de clases sin uso, refactorización de `Personal`, separación de atributos entre `Propuesta` y `Proyecto`, relación con `Convocatoria` e `Investigador`) y documentación del diagrama de objetos en `RUP/00-modelo-del-dominio/README.md`.
  * *Qué se aceptó:* Refactorizaciones de sintaxis PlantUML, limpieza de relaciones redundantes, normalización a minúsculas de `diagrama-de-objetos.svg` para compatibilidad con `scripts/compile-plantuml.py`, y ampliación del glosario de negocio.
  * *Qué se rechazó:* Atributos, entidades o multiplicidades genéricas sugeridas por la IA que no estaban respaldadas por las evidencias reales de la OTRI (`evidencias/sesion01/registro-propuestas-proyectos.csv`) ni por las minutas con el cliente.
* **Actores y Casos de Uso:**
  * *Para qué se usó:* Elaboración y refactorización de diagramas modulares de actores y casos de uso (incluyendo filtrado e informes), creación del concentrador `RUP/01-actores-casos-uso/README.md`, contraste de nomenclatura (`editarPersona` frente a `editarPerfil`, pertinencia de `asignarOrganismoExternoAConvocatoria`), integración del diagrama de contexto y comparación objetiva entre dos propuestas de priorización del equipo.
  * *Qué se aceptó:* Estructura modular de diagramas, alineación de nombres con el glosario del dominio y tabla comparativa de discrepancias entre listas de priorización.
  * *Qué se rechazó:* Casos de uso sobrantes o redundantes (como `eliminarOrganismoExterno`, eliminado tras revisión en el commit [`3344335`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/3344335)) y cualquier priorización automática sin consenso humano del equipo.
* **Documentación (`README.md`):**
  * *Para qué se usó:* Redacción y actualización continua de `README.md` raíz y de cada módulo RUP, estandarización de tablas, badges de navegación (`Diagrama de contexto`), enlaces relativos a `.puml`/`.svg` y mantenimiento de inventarios tras cada merge a `main`. *(No se usó para redactar ni resumir minutas de reuniones sin asistencia humana).*
  * *Qué se aceptó / rechazó:* Se aceptó el formato estructurado y la sincronización de enlaces; se corrigieron manualmente encabezados, descripciones o referencias que no coincidían con lo acordado en `main`.
* **Validación y errores detectados de la IA:**
  * *Validación:* Contraste directo contra `documentos/sesiones/sesion01.md`, las evidencias reales en `evidencias/`, la rúbrica de clase (RUP / IdSw) y revisión mediante Pull Requests entre miembros del equipo.
  * *Errores detectados:*
    1. La IA asumió inicialmente el encabezado `## Diagrama de Contexto de Navegación` cuando en `main` el equipo había usado `## Diagrama de Contexto`.
    2. Buscó `diagrama-de-objetos.svg` en minúsculas cuando en la rama del equipo estaba subido como `Diagrama-de-objetos.svg`, lo que habría roto el enlace en Linux/GitHub sin verificación previa.
    3. Tendencia inicial a proponer operaciones CRUD completas o atributos genéricos por defecto sin comprobar si aportaban valor real al flujo de la OTRI.
    4. En iteraciones previas, intentos de asumir estados o nombres de archivo sin verificar antes el contenido actual de `main` tras merges de otros compañeros.
* **Commits afectados:**
  * *Estructura y plantillas:* [`e069c38`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/e069c38), [`bc9effa`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/bc9effa), [`6788f22`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/6788f22), [`18afe19`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/18afe19)
  * *Modelo del Dominio:* [`d759342`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/d759342), [`7bcdfff`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/7bcdfff), [`a015cef`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/a015cef), [`de3b8d2`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/de3b8d2), [`2391b9e`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/2391b9e), [`f7c8d5e`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/f7c8d5e), [`bfd8a7b`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/bfd8a7b)
  * *Actores, Casos de Uso y Documentación:* [`63104b5`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/63104b5), [`43dafaa`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/43dafaa), [`ea43fa4`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/ea43fa4), [`42a4302`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/42a4302), [`efc0da9`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/efc0da9), [`3344335`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/3344335), [`7746faf`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/7746faf), [`8ddc77d`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/8ddc77d), [`cd0cca1`](https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/cd0cca1)

---

### 2.2. *[Nombre del Integrante 2]* (`[usuario-github]`)

* **Herramienta y enlace a la conversación completa:** *[Herramienta y URL pública compartida de la conversación]*
* **Modelo del Dominio:**
  * *Para qué se usó:* *[Completar]*
  * *Qué se aceptó:* *[Completar]*
  * *Qué se rechazó y por qué:* *[Completar]*
* **Casos de Uso:**
  * *Para qué se usó:* *[Completar]*
  * *Qué se aceptó:* *[Completar]*
  * *Qué se rechazó y por qué:* *[Completar]*
* **Documentación:**
  * *Para qué se usó:* *[Completar]*
  * *Qué se aceptó / rechazó:* *[Completar]*
* **Validación y errores detectados de la IA:**
  * *Validación:* *[Completar]*
  * *Errores detectados:* *[Completar]*
* **Commits afectados:** *[Enlaces a commits en `https://github.com/Angelo2272/26-27-IdSw1-SDR/commit/<hash>`]*

---

### 2.3. *[Nombre del Integrante 3]* (`[usuario-github]`)

*(Copiar la plantilla de 2.2 para cada integrante adicional que haya utilizado IA. Si algún integrante no utilizó IA, indicarlo brevemente aquí).*

---

## 3. Reflexión honesta del equipo

* **¿La IA ayudó o entorpeció?**
  * **Ayudó** en tareas repetitivas, técnicas y de verificación: depurar sintaxis PlantUML, mantener consistentes los enlaces y badges de los distintos `README.md`, contrastar listas de priorización entre compañeros y detectar incoherencias de nombres entre artefactos.
  * **Entorpeció** cuando se le pedían decisiones de alcance o de negocio sin contexto completo (tendía a rellenar con estándares genéricos ajenos a la OTRI) o cuando trabajaba sobre suposiciones de archivos que habían cambiado en otras ramas del equipo.
* **¿Qué no puede hacer la IA en el requisitado?**
  * No puede entrevistar al cliente ni captar matices, restricciones institucionales o prioridades reales de la OTRI (UNEATLANTICO).
  * No puede validar si un requisito es fiel a la realidad del negocio ni sustituir el criterio del equipo para decidir qué entra en el sistema y con qué prioridad.
  * *[Espacio para añadir matices o conclusiones de los demás integrantes del equipo]*.
