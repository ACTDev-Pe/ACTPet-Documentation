# Capítulo III: Solution UI/UX Design

## 3.1. Product design

### 3.1.1. Style Guidelines

Las guías de estilo de ACTPet definen la identidad visual, la paleta de colores, la tipografía y el espaciado utilizados en la plataforma web y la aplicación móvil.

#### 3.1.1.1. General Style Guidelines

La [Figura 3.1](#figura-3-1) identifica el isotipo y logotipo corporativo de ACTPet. La [Figura 3.2](#figura-3-2) identifica las dimensiones del tono de comunicación y lenguaje aplicado en las plataformas. ACTPet es un proyecto de código abierto, gratuito y de libre uso.

<a id="figura-3-1"></a>

**Figura 3.1**

*Branding oficial de ACTPet*

<img src="../assets/chapter-3/branding.png" alt="Branding de ACTPet" width="200">

* **Branding:** La identidad visual combina una huella de mascota con el nombre ACTPet. Los colores del logotipo corresponden a la paleta corporativa.

<a id="figura-3-2"></a>

**Figura 3.2**

*Tono de comunicación y lenguaje aplicado*

<img src="../assets/chapter-3/language-type.png" alt="Tono de Lenguaje" width="300">

* **Language (Serio, Formal, Respetuoso y Directo):** El lenguaje es serio y formal, trata al usuario con respeto y comunica la información de forma directa, sin ambigüedades ni modismos.

##### Paleta de Colores (Colors)

La [Figura 3.3](#figura-3-3) identifica la paleta de colores corporativa. La [Tabla 3.1](#tabla-3-1) permite comparar los códigos hexadecimales, roles y la justificación de uso en la interfaz.

<a id="figura-3-3"></a>

**Figura 3.3**

*Paleta de colores oficial de ACTPet*

![Paleta de Colores](../assets/chapter-3/colors.png)

<a id="tabla-3-1"></a>

**Tabla 3.1**

*Especificación de la Paleta de Colores de ACTPet*

| Nombre / Tono | Código Hex | Rol en el Sistema | Justificación y Aplicación |
| :--- | :--- | :--- | :--- |
| **Azul Noche (Slate 900)** | `#0F172A` | Color de Estructura y Texto | Aporta contraste y firmeza. Se utiliza en barras de navegación, encabezados y textos principales. |
| **Índigo (Indigo 600)** | `#4F46E5` | Color Secundario / Acento | Se aplica en botones secundarios y elementos destacados, con texto blanco. |
| **Azul Principal (Blue 600)** | `#2563EB` | Color Primario | Color institucional principal. Transmite confianza y seguridad. Se utiliza en botones de acción principal, con texto blanco. |
| **Celeste (Sky 500)** | `#0EA5E9` | Estado Informativo | Se utiliza en avisos informativos, con texto `#0F172A`. |
| **Verde Esmeralda (Emerald 500)** | `#10B981` | Salud y Bienestar | Identifica contenidos relacionados con la salud y el cuidado de la mascota, con texto `#0F172A`. |
| **Blanco Hielo (Slate 50)** | `#F8FAFC` | Color de Fondo / Superficie | Fondo suave para tarjetas, formularios y módulos web. |

Los estados de confirmación y error utilizan los colores estándar de la plataforma.

##### Tipografía (Typography)

La [Figura 3.4](#figura-3-4) identifica la especificación tipográfica adoptada para la Plataforma Web y la Aplicación Móvil (Android).

<a id="figura-3-4"></a>

**Figura 3.4**

*Reglas tipográficas para Web y Android*

<img src="../assets/chapter-3/typography.png" alt="Especificación Tipográfica" width="400">

* **Plataforma Web (Josefin Sans):** Se utiliza la fuente **Josefin Sans** para la jerarquía completa de la versión Web.
  * **Heading One:** Josefin Sans - 40 px. Títulos de secciones principales.
  * **Heading Two:** Josefin Sans - 32 px. Títulos de módulos.
  * **Body Regular / Bold:** Josefin Sans - 16 px. Párrafos, tablas y descripciones.
* **Aplicación Móvil Android (Josefin Sans):** Se utiliza la fuente **Josefin Sans** tanto en encabezados como en cuerpos de texto.
  * **Heading One:** Josefin Sans - 40 px.
  * **Heading Two:** Josefin Sans - 32 px.
  * **Body Regular / Bold:** Josefin Sans - 14 px. Formularios, tarjetas y listas.

##### Espaciado y Retícula (Spacing)

La [Figura 3.5](#figura-3-5) identifica la unidad base de espaciado implementada en los componentes del sistema.

<a id="figura-3-5"></a>

**Figura 3.5**

*Unidad base de espaciado (8 px)*

<img src="../assets/chapter-3/spacing.png" alt="Unidad de Espaciado" width="200">

* **Grid System (8 px):** Todo el diseño de componentes, *paddings*, márgenes y áreas táctiles se calcula en múltiplos de **8 px** (8px, 16px, 24px, 32px, 48px). Esto favorece que los botones y demás elementos interactivos de la aplicación móvil tengan un tamaño cómodo para tocar.

### 3.1.2. Information Architecture

#### 3.1.2.1. Organization Systems

La organización del contenido en ACTPet separa la información pública (Landing Page) del sistema de gestión, de acceso exclusivo para el personal de la clínica: veterinarios, administradores y personal de recepción.

**Landing Page**

* **Organización Jerárquica (Visual Hierarchy):** La información se presenta en este orden: Propuesta de valor -> Funcionalidades -> Acceso al sistema.

**Aplicación Web**

* **Categorización según audiencia:** Cada rol accede a lo que necesita para su trabajo. El veterinario a las historias clínicas y vacunas; el administrador a la agenda, el inventario y la actividad de la clínica; y recepción a las citas, el registro de pacientes y la lista de contactos.
* **Organización por Tópicos:** La información se agrupa en módulos: Agenda, Pacientes y Dueños, Historias Clínicas, Vacunas, Recordatorios e Inventario.
* **Organización Secuencial:** El registro de una atención sigue estos pasos: Registro del dueño y la mascota -> Cita -> Llegada a recepción -> Atención -> Actualización de la historia clínica.
* **Organización Matricial:** La agenda cruza días y horarios para ubicar las citas y los espacios libres.
* **Categorización Cronológica:** El historial clinico, las vacunas y los recordatorios se ordenan por fecha.
* **Categorización por estado:** El panel de recepción agrupa a los pacientes en "En espera", "En atención" y "Atendido".

#### 3.1.2.2. Labelling Systems

Las etiquetas se han estandarizado para mantener un lenguaje ubicuo (Ubiquitous Language) del dominio veterinario, buscando simplicidad y evitando ambigüedades para los veterinarios, administradores y el personal de recepción.

**Landing Page**

* **Inicio:** Presentación de ACTPet y su propuesta de valor.
* **Funcionalidades:** Descripción de las herramientas del sistema.
* **Iniciar Sesión:** Acceso para el personal de la clínica.

**Aplicación Web**

* **Agenda:** Vista de las citas programadas por día y horario.
* **Nueva Cita:** Acción para programar una cita.
* **Recepción:** Panel que registra la llegada de cada paciente y muestra su estado.
* **Pacientes:** Registro de las mascotas y sus dueños.
* **Historia Clínica:** Antecedentes, atenciones y tratamientos del paciente.
* **Vacunas:** Dosis aplicadas y próximas fechas.
* **Recordatorios:** Avisos sobre citas y vacunas próximas.
* **Lista de Contactos:** Dueños que se deben contactar para confirmar o reprogramar citas.
* **Inventario:** Control de vacunas, medicamentos e insumos.

#### 3.1.2.3. SEO Tags and Meta Tags

**Landing Page**

* **Title:** ACTPet: Software de Gestión para Clínicas Veterinarias.
* **Description:** Software open source y gratuito para clínicas veterinarias. Organiza citas, historias clínicas, vacunas e inventario en español.
* **Keywords:** software veterinario, gestión de clínicas veterinarias, historia clínica veterinaria, agenda veterinaria, open source, ACTPet.
* **Author:** ACTDev

**Aplicación Web**

* **Title:** ACTPet: Panel de Gestión Veterinaria.
* **Description:** Gestiona la agenda, los pacientes, las historias clínicas y el inventario de tu clínica veterinaria.
* **Keywords:** ACTPet, panel veterinario, agenda de citas, historia clínica.
* **Author:** ACTDev

#### 3.1.2.4. Searching Systems

El sistema de búsqueda de ACTPet permite al personal de la clínica ubicar la ficha de un paciente y consultar la información de cada módulo. Los resultados corresponden únicamente a la clínica del usuario y respetan los permisos de su rol.

**Aplicación Web**

* **Búsqueda de pacientes:** El módulo Pacientes dispone de un campo de búsqueda que acepta el nombre completo o parcial de la mascota o del dueño.
* **Presentación de resultados:** Cada coincidencia muestra el nombre de la mascota y el de su dueño, lo que permite distinguir pacientes con el mismo nombre. Al seleccionarla, se abre la ficha del paciente.
* **Búsqueda sin resultados:** El sistema muestra el mensaje "No se encontraron pacientes con ese nombre" y, al personal autorizado, la opción de registrar uno nuevo.
* **Prevención de duplicados:** Al registrar un paciente con el mismo nombre y dueño que otro existente, el sistema advierte la coincidencia y muestra la ficha registrada.

La [Tabla 3.2](#tabla-3-2) resume los criterios de consulta y filtrado por módulo.

<a id="tabla-3-2"></a>

**Tabla 3.2**

*Criterios de búsqueda y filtrado por módulo*

| Módulo | Criterio o filtro | Resultado y orden | Historia |
| :--- | :--- | :--- | :--- |
| **Pacientes** | Nombre de la mascota o del dueño | Mascota y dueño | US06 |
| **Agenda** | Fecha y veterinario | Citas ordenadas por hora | US10 |
| **Historia Clínica** | Paciente seleccionado | Atenciones, de la más reciente a la más antigua | US12 |
| **Vacunas** | Paciente; dosis aplicadas, próximas o vencidas | Dosis y fechas | US15 |
| **Recepción** | Estado: En espera, En atención o Atendido | Pacientes en espera por orden de llegada | US19, US20 |
| **Lista de Contactos** | Motivo: cita o vacuna | Dueño, contacto y motivo | US21 |
| **Inventario** | Nombre del producto; stock mínimo o vencimiento próximo | Producto y cantidad disponible | US17, US18 |

#### 3.1.2.5. Navigation Systems

El sistema de navegación de ACTPet permite al usuario saber dónde está, adónde puede ir y cómo volver. La landing page y la aplicación web lo resuelven de forma distinta: la primera se recorre en una sola página y la segunda se organiza en módulos según el rol.

**Landing Page**

La [Tabla 3.3](#tabla-3-3) presenta los elementos de navegación de la landing page.

<a id="tabla-3-3"></a>

**Tabla 3.3**

*Sistemas de navegación de la landing page*

| Elemento | Cómo funciona | Historia o criterio |
| :--- | :--- | :--- |
| **Barra superior fija** | Muestra el logotipo, los enlaces Inicio y Funcionalidades, y el botón Iniciar Sesión. Permanece visible durante el recorrido. | US23, US24 |
| **Sección activa** | Resalta el enlace de la sección que el visitante está leyendo. | Criterio del equipo |
| **Llamada a la acción** | El botón Comenzar lleva al registro de la clínica. | US24 (escenario 1) |
| **Menú plegado** | En pantallas pequeñas, los enlaces se agrupan en un botón de menú. | US23 (escenario 2) |
| **Pie de página** | Repite los enlaces a las secciones e incluye el acceso al repositorio público y a su guía de instalación. | US24 (escenario 2) |

**Aplicación Web**

La [Tabla 3.4](#tabla-3-4) presenta los tipos de navegación de la aplicación web.

<a id="tabla-3-4"></a>

**Tabla 3.4**

*Sistemas de navegación de la aplicación web*

| Tipo de navegación | Cómo se resuelve | Historia |
| :--- | :--- | :--- |
| **Global** | Menú lateral con los módulos permitidos para el rol. El módulo actual se resalta y, en pantallas pequeñas, el menú se pliega detrás de un botón. | US02, US03 |
| **Local** | Pestañas dentro de la ficha del paciente: Datos, Historia Clínica y Vacunas. Cada usuario ve solo las que su rol permite. | US07, US12, US15 |
| **Contextual** | Enlaces a la siguiente acción: de una cita a la ficha del paciente, de un recordatorio a los datos del dueño y de un aviso de inventario al producto. | US10, US16, US18 |
| **Por pasos** | El registro del dueño y su mascota avanza en orden y puede cancelarse sin guardar. Si hay un posible duplicado, ofrece abrir la ficha existente. | US04, US05 |
| **Complementaria** | Búsqueda en el módulo Pacientes, botón Nueva Cita en la Agenda y menú de usuario para cerrar sesión. | US06, US08 |

La [Tabla 3.5](#tabla-3-5) muestra los módulos del menú lateral y la pantalla inicial de cada rol.

<a id="tabla-3-5"></a>

**Tabla 3.5**

*Navegación global según el rol*

| Rol | Pantalla inicial | Módulos del menú |
| :--- | :--- | :--- |
| **Veterinario** | Agenda | Agenda, Recepción y Pacientes |
| **Administrador** | Resumen del Día | Resumen del Día, Agenda, Pacientes, Inventario y Personal |
| **Recepcionista** | Recepción | Recepción, Agenda, Pacientes, Recordatorios y Lista de Contactos |

Cuando una persona tiene más de un rol, el menú reúne los módulos de todos ellos, lo que evita cambiar de cuenta en las clínicas más pequeñas.

Dos decisiones orientan esta propuesta. La primera es que Historia Clínica y Vacunas no aparecen en el menú lateral, porque siempre se consultan sobre un paciente: se llega a ellas desde su ficha. La segunda es que no se utilizan migas de pan (*breadcrumbs*), ya que la aplicación tiene como máximo tres niveles (módulo, ficha y pestaña). El menú resaltado indica la ubicación y un enlace de regreso en cada ficha permite volver al módulo.

### 3.1.3. Landing Page UI Design

La Landing Page presenta ACTPet a los visitantes interesados en digitalizar la gestión de su clínica veterinaria. Su diseño responde a dos historias de usuario del epic EP08:

* **US23. Conocer la propuesta:** El visitante encuentra el problema que resuelve ACTPet, sus funciones por rol y su modalidad de servicio SaaS por planes, desde un teléfono o una computadora.
* **US24. Acceder a ACTPet:** El visitante revisa los planes y llega al registro o inicio de sesión.

Los diseños se encuentran disponibles en Figma: [ACTPet - Landing Page Wireframes](https://www.figma.com/design/D7M72DYhxBj5JzBg81ubHc/).

#### 3.1.3.1. Landing Page Wireframe

Los wireframes definen la distribución y la jerarquía del contenido en baja fidelidad. Se utilizan tonos grises y recuadros en lugar de imágenes e íconos, por lo que los colores y la tipografía de la sección 3.1.1 se aplican en el mock-up. Los números ubicados al margen de las figuras corresponden a las secciones descritas en este apartado.

La [Figura 3.6](#figura-3-6) presenta la versión de escritorio, con un ancho de 1440 px. La [Figura 3.7](#figura-3-7) presenta la versión móvil, con un ancho de 390 px.

<a id="figura-3-6"></a>

**Figura 3.6**

*Wireframe de la Landing Page para escritorio*

<img src="../assets/chapter-3/landing-wireframe-desktopc.png" alt="Wireframe de la Landing Page de ACTPet para escritorio" width="700">

<a id="figura-3-7"></a>

**Figura 3.7**

*Wireframe de la Landing Page para móvil*

<img src="../assets/chapter-3/landing-wireframe-mobile.png" alt="Wireframe de la Landing Page de ACTPet para móvil, con el menú abierto" width="700">

##### Descripción y Sustento

1. **Encabezado:** Contiene el logotipo, los enlaces Inicio, Funcionalidades y Planes, y el botón Iniciar Sesión. Emplea las etiquetas definidas en la sección 3.1.2.2, de modo que el personal que ya usa ACTPet accede sin recorrer la página.
2. **Inicio:** Presenta la propuesta de valor, un texto breve y una captura de la agenda. El botón Comenzar dirige a la sección Acceso al sistema, y Ver Planes, a la sección Planes (US24). El texto presenta a ACTPet como un servicio en línea desde este primer bloque.
3. **El problema:** Expone tres dificultades documentadas en la sección 1.2.1: historias clínicas perdidas o duplicadas, citas en cuadernillos y vacunas sin seguimiento. Permite que el visitante reconozca su situación antes de conocer la solución (US23).
4. **Cómo funciona:** Resume el uso del sistema en tres pasos: registrar al paciente, programar la cita, y atender y actualizar la historia. Simplifica la organización secuencial de la sección 3.1.2.1.
5. **Funcionalidades:** Describe en seis tarjetas los módulos Agenda, Pacientes, Historia Clínica, Vacunas, Recordatorios e Inventario. Las tarjetas comparten el mismo formato para facilitar su comparación.
6. **Funciones por rol:** Muestra tres tareas principales del veterinario, del administrador y del recepcionista. Cumple el criterio de la US23 que solicita presentar las funciones por rol.
7. **Planes:** Presenta la oferta comercial de ACTPet como servicio SaaS de pago. Cada tarjeta reserva espacio para el nombre del plan, su precio y lo que incluye, y su botón Comenzar dirige a la sección Acceso al sistema. El contenido entre corchetes está por definir.
8. **Acceso al sistema:** Ofrece dos acciones: Registrar Clínica, para una clínica nueva, e Iniciar Sesión, para el personal con cuenta. Precisa que el acceso es exclusivo para el personal de la clínica.
9. **Pie de página:** Identifica a ACTDev como desarrollador y repite los enlaces Inicio, Funcionalidades y Planes.

**Adaptación a móvil**

* **Contenido:** Se conservan las nueve secciones y sus textos en una sola columna, para que el visitante pueda leer todo el contenido desde un teléfono (US23).
* **Menú:** Los enlaces y el botón Iniciar Sesión se agrupan en un botón de menú. La Figura 3.7 muestra también el menú abierto.
* **Botones:** Ocupan el ancho disponible y miden 48 px de alto, valor incluido en la retícula de 8 px de la sección 3.1.1.1.

#### 3.1.3.2. Landing Page Mock-up

### 3.1.4. Application Page UI/UX Design

#### 3.1.4.1. Application Page Wireframes

#### 3.1.4.2. Application Page Wireflow Diagrams

#### 3.1.4.3. Application Page Mock-ups

#### 3.1.4.4. Application Page User Flow Diagrams

#### 3.1.4.5. Application Page Prototyping
