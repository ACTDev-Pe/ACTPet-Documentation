# Capítulo IV: Product Implementation & Validation

## 4. Product Implementation & Validation

## 4.1. Software Configuration Management

### 4.1.1. Software Development Environment Configuration

El equipo de ACTDev desarrolla ACTPet con las herramientas de la siguiente tabla, agrupadas por actividad del ciclo de vida. La aplicación web usa Vue 3 en el frontend, ASP.NET Core con C# en los servicios RESTful y PostgreSQL como base de datos; el landing page se construye con HTML, CSS y JavaScript.

<table>
  <caption>Herramientas del entorno de desarrollo por actividad del ciclo de vida</caption>
  <colgroup><col width="22%"><col width="23%"><col width="55%"></colgroup>
  <thead>
    <tr>
      <th>Actividad</th>
      <th>Producto</th>
      <th>Propósito en ACTPet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2">Project Management</td>
      <td>Trello</td>
      <td>Gestión del Product Backlog y de cada Sprint Backlog, con el estado de las User Stories y sus tareas.</td>
    </tr>
    <tr>
      <td>GitHub</td>
      <td>Organización del equipo: repositorios, Pull Requests, revisión de código y analíticos de colaboración.</td>
    </tr>
    <tr>
      <td rowspan="3">Requirements Management</td>
      <td>Miro</td>
      <td>EventStorming, descubrimiento de bounded contexts y flujos de mensajes.</td>
    </tr>
    <tr>
      <td>UXPressia</td>
      <td>User Personas, Empathy Maps, User Journey Maps e Impact Maps.</td>
    </tr>
    <tr>
      <td>Trello</td>
      <td>Registro y priorización de User Stories, Technical Stories y Spike Stories.</td>
    </tr>
    <tr>
      <td>Product UX/UI Design</td>
      <td>Figma</td>
      <td>Guía de estilo, wireframes, mock-ups y prototipo navegable del landing page y la aplicación web.</td>
    </tr>
    <tr>
      <td rowspan="8">Software Development</td>
      <td>Git</td>
      <td>Control de versiones local de los repositorios.</td>
    </tr>
    <tr>
      <td>Visual Studio Code</td>
      <td>Desarrollo del landing page (HTML5, CSS3 y JavaScript) y del frontend.</td>
    </tr>
    <tr>
      <td>JetBrains Rider</td>
      <td>Desarrollo de los servicios RESTful en C#.</td>
    </tr>
    <tr>
      <td>Node.js y Vite</td>
      <td>Entorno de ejecución, gestión de dependencias y compilación del frontend.</td>
    </tr>
    <tr>
      <td>Vue 3 y PrimeVue</td>
      <td>Interfaz de la aplicación: agenda, pacientes, historias clínicas, vacunas e inventario.</td>
    </tr>
    <tr>
      <td>.NET SDK y ASP.NET Core</td>
      <td>Lógica de negocio, API REST y control de acceso por rol.</td>
    </tr>
    <tr>
      <td>Entity Framework Core</td>
      <td>Mapeo objeto-relacional y acceso a la base de datos.</td>
    </tr>
    <tr>
      <td>PostgreSQL</td>
      <td>Almacenamiento de dueños, mascotas, citas, historias clínicas, vacunas e inventario.</td>
    </tr>
    <tr>
      <td rowspan="4">Software Testing</td>
      <td>xUnit</td>
      <td>Pruebas unitarias y de integración de los servicios.</td>
    </tr>
    <tr>
      <td>Gherkin</td>
      <td>Redacción de los criterios y escenarios de aceptación.</td>
    </tr>
    <tr>
      <td>Vitest</td>
      <td>Pruebas unitarias del frontend.</td>
    </tr>
    <tr>
      <td>Swagger UI</td>
      <td>Prueba manual de los endpoints con datos ficticios.</td>
    </tr>
    <tr>
    <tr>
      <td rowspan="6">Software Development</td>
      <td>Git</td>
      <td>Control de versiones local de los repositorios.</td>
    </tr>
    <tr>
      <td>Visual Studio Code</td>
      <td>Desarrollo del landing page (HTML5, CSS3 y JavaScript) y de la aplicación web en Vue 3 con PrimeVue.</td>
    </tr>
    <tr>
      <td>Node.js</td>
      <td>Entorno para gestionar las dependencias y compilar el frontend con Vite.</td>
    </tr>
    <tr>
      <td>JetBrains Rider</td>
      <td>Desarrollo de los servicios RESTful en C# con ASP.NET Core y Entity Framework Core.</td>
    </tr>
    <tr>
      <td>.NET SDK</td>
      <td>Compilación y ejecución local de los servicios.</td>
    </tr>
    <tr>
      <td>Supabase</td>
      <td>Base de datos PostgreSQL con la información de la clínica.</td>
    </tr>
      <td rowspan="4">Software Documentation</td>
      <td>Swashbuckle (OpenAPI)</td>
      <td>Generación de la especificación OpenAPI a partir del código.</td>
    </tr>
    <tr>
      <td>Structurizr</td>
      <td>Diagramas del C4 Model escritos como código.</td>
    </tr>
    <tr>
      <td>PlantUML</td>
      <td>Diagramas de clases y de base de datos.</td>
    </tr>
    <tr>
      <td>Pandoc y Microsoft Word</td>
      <td>Conversión del informe en Markdown a Word y exportación a PDF.</td>
    </tr>
  </tbody>
</table>

### 4.1.2. Source Code Management

Git registra las modificaciones y GitHub aloja los repositorios de la organización del equipo. El repositorio de los Web Services conserva el código y las pruebas unitarias y de integración. La Tabla 4.2 identifica el repositorio de cada producto.

**Tabla 4.2**

*Repositorios de los productos de la solución*

| Producto | Repositorio | Contenido relevante |
|:---|:---|:---|
| Landing Page |  |  |
| Web Services |  |  |

El equipo aplica GitFlow (Driessen, 2010). La Tabla 4.3 define las ramas, su origen, su integración y la convención de nombres.

**Tabla 4.3**

*Ramas de GitFlow y convenciones de nombre*

<div style="font-size: 12px; line-height: 1.45;">

| Rama | Propósito | Origen | Integración | Convención de nombre |
|:---|:---|:---|:---|:---|
| main | Versiones publicadas | Inicialización | Recibe release y hotfix | `main` |
| develop | Integración del desarrollo | main | Recibe feature y correcciones | `develop` |
| feature | Una funcionalidad por rama | develop | develop | `feature/<story-id>-<short-description>` |
| release | Preparación de una versión | develop | main y develop | `release/<MAJOR.MINOR.PATCH>` |
| hotfix | Corrección de una versión publicada | main | main y develop | `hotfix/<MAJOR.MINOR.PATCH>` |

</div>

Los mensajes de commit siguen Conventional Commits con la estructura `<type>[optional scope][!]: <description>`, por ejemplo `docs(chapter-1): add problem statement` y `fix(reservations): reject unavailable lots`. Las versiones siguen Semantic Versioning con el formato `MAJOR.MINOR.PATCH`, que distingue cambios incompatibles, funcionalidades compatibles y correcciones compatibles.

### 4.1.3. Source Code Style Guide & Conventions

Para mantener la legibilidad, coherencia y facilidad de mantenimiento en los repositorios del proyecto, el equipo de ACTDev adopta guías de estilo oficiales para cada tecnología definida en la sección `4.1.1`. Como política transversal de idioma, todos los identificadores de código fuente (clases, interfaces, métodos, variables, componentes Vue, rutas REST, tablas y columnas SQL, pruebas unitarias y mensajes de commit) se redactan en **inglés**, mientras que los textos visibles para el usuario (etiquetas y mensajes de validación), la documentación del proyecto y los escenarios de aceptación Gherkin se redactan en **español**. Las convenciones de ramas GitFlow, Conventional Commits y Semantic Versioning se rigen por lo establecido en la sección `4.1.2`.

La [Tabla 4.4](#tabla-4-4) identifica la guía de estilo oficial adoptada por tecnología y diferencia las verificaciones automatizadas ya activas en el repositorio de documentación de aquellas planificadas para cuando se inicialicen los repositorios de código fuente.

<a id="tabla-4-4"></a>

**Tabla 4.4**

*Guías de estilo oficiales adoptadas por tecnología en ACTPet*

| Tecnología / Artefacto | Aplicación en ACTPet | Guía oficial de referencia | Estado de verificación automatizada |
| :--- | :--- | :--- | :--- |
| **C# / ASP.NET Core / EF Core** | Web Services RESTful y pruebas en xUnit | Microsoft C# Coding Conventions y .NET Naming Guidelines | Planificado al inicializar el repositorio de Web Services (`.editorconfig`, analizadores de .NET y `dotnet format` en CI) |
| **Vue 3 y JavaScript** | Aplicación web frontend (PrimeVue, Vite y Vitest) | Official Vue.js Style Guide y Google JavaScript Style Guide | Planificado al inicializar el repositorio Frontend (ESLint y Prettier en CI) |
| **HTML5 y CSS3** | Landing page y estilos web | Google HTML/CSS Style Guide | Planificado al inicializar el repositorio de Landing Page (formateador del editor y revisión en Pull Request) |
| **PostgreSQL / SQL** | Esquema relacional y migraciones en Supabase | PostgreSQL Lexical Structure (identificadores no entrecomillados en minúsculas) | Planificado mediante convenciones de mapeo en Entity Framework Core y revisión de migraciones |
| **Gherkin** | Escenarios de aceptación en `2.4.1` | Cucumber Gherkin Reference | Revisión manual por pares en Pull Requests |
| **Markdown** | Documentación técnica del proyecto | Configuración `.markdownlint-cli2.yaml` del repositorio | Activo en CI (`markdownlint-cli2` y `lychee` para enlaces internos) |

Con el objetivo de unificar el estilo entre todos los integrantes, la [Tabla 4.5](#tabla-4-5) especifica las convenciones concretas de nomenclatura y formato por ámbito.

<a id="tabla-4-5"></a>

**Tabla 4.5**

*Convenciones de nomenclatura y formato por capa y lenguaje*

| Ámbito | Convención de nomenclatura | Formato y sangría | Ejemplo en ACTPet |
| :--- | :--- | :--- | :--- |
| **C# — Clases, registros, propiedades, métodos e interfaces** | `PascalCase`; prefijo `I` para interfaces; sufijo `Async` en métodos asíncronos | 4 espacios; llaves estilo Allman (apertura en nueva línea) | `IPatientRepository`, `RegisterAttentionAsync()` |
| **C# — Variables locales, parámetros y campos privados** | `camelCase` en variables locales y parámetros; `_camelCase` en campos privados de instancia; evitar abreviaturas ambiguas | 4 espacios; una instrucción por línea | `petId`, `_appointmentRepository` |
| **Vue 3 — Componentes SFC y composables** | Componentes multipalabra en `PascalCase` para evitar colisiones con etiquetas HTML; composables con prefijo `use` | 2 espacios; bloques `<script setup>`, `<template>` y `<style scoped>` | `PatientHistoryCard.vue`, `useAppointments.js` |
| **JavaScript, HTML5 y CSS3** | `camelCase` en variables y funciones JS; `UPPER_SNAKE_CASE` en constantes; `kebab-case` en minúsculas para clases CSS, archivos estáticos y atributos HTML | 2 espacios; comillas dobles en atributos HTML; punto y coma consistente en JS | `appointment-card`, `MAX_SEARCH_RESULTS` |
| **API REST (ASP.NET Core y OpenAPI)** | Rutas en inglés, minúsculas, `kebab-case`, recursos en plural y versionadas; propiedades JSON en `camelCase` y verbos HTTP estándar (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) | Especificación OpenAPI generada con Swashbuckle | `GET /api/v1/medical-records/{id}` |
| **PostgreSQL (tablas, columnas y claves)** | Identificadores en inglés, minúsculas y `snake_case`; tablas en plural, columnas en singular y llaves foráneas con formato `<entidad>_id` | Sin comillas dobles en nombres para evitar sensibilidad a mayúsculas | `medical_records`, `pet_id` |
| **Pruebas automatizadas y Gherkin** | Pruebas unitarias en xUnit con patrón `Method_Condition_ExpectedResult`; pruebas en Vitest con sufijo `*.spec.js`; escenarios Gherkin en español (`Dado`, `Cuando`, `Entonces`) | Un escenario o caso independiente por comportamiento verificado | `RegisterPatient_DuplicateOwner_ReturnsConflict` |

**Reglas transversales de calidad y revisión**

- Mantener archivos, clases y funciones enfocados en una sola responsabilidad; evitar código comentado sin uso y prohibir credenciales o claves en el código fuente (uso obligatorio de variables de entorno).
- En los Web Services en C#, organizar el código por contexto delimitado y capas (`Domain`, `Application`, `Infrastructure` e `Interfaces`), alineado con el diseño táctico del Capítulo II.
- Integrar todo cambio mediante Pull Request cumpliendo los checks de CI aplicables al repositorio (formato, enlaces internos, Conventional Commits y revisión por pares según la rama destino).

**Fuentes consultadas (29 de diciembre de 2026)**

- Microsoft. (2026). *C# coding conventions*. <https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions>
- Microsoft. (2026). *Naming guidelines (.NET)*. <https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines>
- Vue.js. (2026). *Vue.js style guide*. <https://vuejs.org/style-guide/>
- Google. (2026). *Google HTML/CSS style guide*. <https://google.github.io/styleguide/htmlcssguide.html>
- Google. (2026). *Google JavaScript style guide*. <https://google.github.io/styleguide/jsguide.html>
- PostgreSQL Global Development Group. (2026). *SQL syntax: lexical structure (identifiers and key words)*. <https://www.postgresql.org/docs/current/sql-syntax-lexical.html>
- Cucumber. (2026). *Gherkin reference*. <https://cucumber.io/docs/gherkin/reference/>
- Repositorio ACTPet-Documentation. (2026). *Configuración de reglas Markdown (`.markdownlint-cli2.yaml`)*.

### 4.1.4. Software Deployment Configuration
