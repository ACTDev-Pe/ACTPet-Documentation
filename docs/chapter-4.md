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

### 4.1.4. Software Deployment Configuration
