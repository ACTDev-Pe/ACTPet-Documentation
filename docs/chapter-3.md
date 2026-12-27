# Capítulo III: Solution UI/UX Design

## 3.1. Product design

### 3.1.1. Style Guidelines

Las guías de estilo de ACTPet establecen criterios comunes para que veterinarios y administradores reconozcan las acciones, los datos y los estados del sistema. Se aplican a los componentes de la plataforma web y de la aplicación Android contempladas en General Style Guidelines. El acceso corresponde al personal de la clínica; los propietarios y las mascotas no son usuarios de la aplicación.

Esta sección complementa la identidad visual ya definida en 3.1.1.1 y reúne las reglas de interacción para su revisión conjunta. Las medidas de componentes son especificaciones de diseño; no describen una interfaz implementada ni resultados de pruebas con usuarios.

**Base visual y uso de color**

Se conservan el logotipo, la paleta, Josefin Sans y la retícula de 8 px definidos en General Style Guidelines. Los colores cumplen un papel consistente en todos los componentes:

| Uso | Fondo | Texto | Aplicación |
| --- | --- | --- | --- |
| Acción principal | Azul `#2563EB` | Blanco `#FFFFFF` | Acción que completa el objetivo del formulario o bloque. |
| Acción secundaria destacada | Índigo `#4F46E5` | Blanco `#FFFFFF` | Alternativa secundaria cuando se requiera énfasis. |
| Información | Celeste `#0EA5E9` | Azul noche `#0F172A` | Mensajes informativos acompañados de texto. |
| Salud y bienestar | Verde `#10B981` | Azul noche `#0F172A` | Identificación de contenidos relacionados con cuidado y salud. |
| Contenido general | Blanco hielo `#F8FAFC` | Azul noche `#0F172A` | Formularios, tarjetas y texto de lectura. |

El verde no sustituye a las etiquetas de estado ni identifica por sí solo una operación exitosa. Los errores y confirmaciones deben incluir texto e icono cuando corresponda. No se usa texto blanco sobre el celeste o el verde de la paleta para contenido normal.

**Tipografía, espaciado y dimensiones**

| Elemento | Regla de diseño |
| --- | --- |
| Títulos principales y de módulo | Josefin Sans de 40 px y 32 px, respectivamente, conforme a la guía general. |
| Texto de lectura y campos | Josefin Sans de 16 px en web y 14 px en Android; el tamaño debe responder al escalado de texto del dispositivo. |
| Altura de línea | Propuesta de 1,5 veces el tamaño para párrafos y mensajes de ayuda. |
| Separación corta | 8 px entre etiqueta y campo, o entre icono y texto. |
| Separación entre campos | 16 px entre grupos relacionados. |
| Separación entre bloques | 24 o 32 px según la jerarquía del contenido. |
| Controles en web | Altura base de 48 px para botones y campos; no reducir el área de interacción para acomodar iconos. |
| Controles Android | Área táctil mínima propuesta de 48 por 48 dp; los píxeles de la maqueta deben convertirse a unidades del dispositivo. |
| Foco de teclado | Indicador visible de 2 px, separado 2 px del control, con contraste sobre su superficie. |
| Bordes de controles | Radio de 8 px y borde visible sobre el fondo cuando el componente lo necesite. |

Las alturas son valores mínimos de referencia; el contenido ampliado puede aumentar el tamaño del componente. La retícula organiza el espaciado sin forzar textos a una altura fija ni recortarlos.

**Componentes e interacción**

| Componente | Comportamiento y contenido |
| --- | --- |
| Botón principal | Un objetivo dominante por bloque. Etiqueta con verbo y objeto: Guardar cita o Guardar evaluación. |
| Acción secundaria | Presentar alternativas como Volver a agenda o Ver historial, sin competir visualmente con la acción principal. |
| Enlace | Texto descriptivo, identificable y operable con teclado; evitar etiquetas aisladas como Haz clic aquí. |
| Campo de formulario | Etiqueta persistente, indicación explícita de obligatoriedad y ayuda cuando se necesite. El placeholder es un ejemplo, no la etiqueta. |
| Selector de fecha u horario | Mostrar el valor completo y el formato esperado; ofrecer una alternativa de entrada por teclado. |
| Tabla o lista | Encabezados claros, identificación suficiente del paciente y acciones disponibles sin depender de hover. |
| Etiqueta de estado | Texto legible e indicador visual. Diferenciar Programada, Llegada registrada y Atención finalizada. |
| Mensaje de error | Ubicarlo junto al campo y, si hay varios errores, ofrecer un resumen con acceso a cada campo. Conservar los datos válidos. |
| Confirmación | Presentarla solo tras guardar correctamente; indicar qué registro se actualizó. |
| Diálogo de confirmación | Nombrar la acción y el registro afectado; ofrecer una salida clara. Ejemplo: cancelar una cita mostrando paciente, fecha y hora. |

Los estados predeterminados, de foco, carga y deshabilitado deben poder distinguirse. Deshabilitar un control exige que su motivo sea comprensible; no debe ser la única forma de explicar un error. No se muestran acciones de edición o eliminación clínica que el producto todavía no haya autorizado.

**Lenguaje e identificación**

La interfaz usa español con tono serio, formal, respetuoso y directo, en coherencia con la guía general. Utiliza Citas, Pacientes, Historial clínico, Evaluación y Vacunas aplicadas de forma consistente. Paciente identifica a la mascota; Propietario identifica a la persona responsable de ella y se distingue del Administrador de la clínica.

En formularios y confirmaciones se muestra la identidad del paciente. Si dos mascotas comparten nombre, la interfaz añade información suficiente para distinguirlas, de acuerdo con el perfil autorizado. Los nombres internos de clases, contextos y errores de infraestructura no aparecen en los mensajes del producto.

Las fechas y horas siguen la configuración de la clínica y hacen visible su zona horaria cuando exista ambigüedad. Programar una cita no equivale a registrar una atención; una vacuna pendiente no se presenta como aplicada.

**Carga, errores y recuperación**

| Situación | Tratamiento |
| --- | --- |
| Carga de información | Indicar progreso y conservar el contexto de la pantalla. |
| Sin datos | Explicar qué falta y ofrecer la siguiente acción permitida, como Registrar paciente. |
| Sin resultados | Conservar la búsqueda y ofrecer limpiar filtros; distinguirlo de una lista sin registros. |
| Guardado en curso | Indicar que la operación continúa y prevenir dobles envíos de la misma acción. |
| Fallo de guardado | Mantener el contenido válido y mostrar una acción de recuperación. No anunciar éxito ni prometer guardado offline. |
| Conflicto de edición | Informar que existe una versión más reciente y permitir revisarla antes de reenviar cambios. |
| Sin permiso | Explicar la restricción sin revelar información de otra clínica o perfil. |
| Sesión vencida | Solicitar autenticación y advertir que debe verificarse el estado del guardado pendiente. |
| Salida con cambios pendientes | Advertir antes de abandonar el formulario y distinguir continuar editando de descartar. |

**Accesibilidad y adaptación**

* Todas las acciones deben poder operarse con teclado, siguiendo un orden de foco coherente. Los diálogos devuelven el foco al control que los abrió al cerrarse.
* Los campos tienen etiquetas asociadas; los mensajes de carga, error y confirmación deben ser perceptibles también mediante tecnologías de asistencia.
* La información no depende únicamente del color. Los iconos que ejecutan acciones tienen un nombre accesible; las imágenes informativas incluyen una alternativa textual.
* El criterio interno de contraste es al menos 4,5:1 para texto normal y 3:1 para texto grande. El foco y los límites de los controles también deben distinguirse de la superficie adyacente.
* Al ampliar el texto, el contenido conserva su significado y las acciones siguen disponibles. No se ocultan datos esenciales detrás de texto recortado sin una forma de consultar el valor completo.
* En pantallas estrechas, los formularios pasan a una columna. Las tablas pueden adaptarse a tarjetas conservando identificación, estado y acciones permitidas.
* Los controles táctiles conservan su área de interacción y separación; las funciones no dependen de mantener el puntero encima de un elemento.

**Revisión de las guías**

| Comprobación | Estado de este entregable |
| --- | --- |
| Coherencia con marca, paleta, tipografía y retícula existentes | La sección utiliza los valores de 3.1.1.1 y no modifica sus figuras. |
| Contraste de los cinco pares de color especificados | Comprobado mediante el cálculo de luminancia relativa; los resultados se detallan a continuación. |
| Formato Markdown y enlaces internos | Verificados en las revisiones del PR correspondiente. |
| Navegación por teclado, escalado de texto y adaptación visual | Criterios definidos para comprobar en las pantallas cuando existan; no se presentan como pruebas ejecutadas. |
| Revisión conjunta de Style Guidelines | Pendiente de revisión del equipo; el issue debe permanecer abierto en Ready. |

| Combinación de texto y fondo | Contraste calculado |
| --- | --- |
| Blanco sobre azul principal | 5,17:1 |
| Blanco sobre índigo | 6,29:1 |
| Azul noche sobre celeste | 6,44:1 |
| Azul noche sobre verde | 7,04:1 |
| Azul noche sobre blanco hielo | 17,06:1 |

El cálculo de estos pares no acredita accesibilidad de una pantalla completa. Antes de aprobar los diseños de detalle se revisarán los componentes y estados concretos con ambos perfiles del personal.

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

#### 3.1.2.2. Labelling Systems

#### 3.1.2.3. SEO Tags and Meta Tags

#### 3.1.2.4. Searching Systems

#### 3.1.2.5. Navigation Systems

### 3.1.3. Landing Page UI Design

#### 3.1.3.1. Landing Page Wireframe

#### 3.1.3.2. Landing Page Mock-up

### 3.1.4. Application Page UI/UX Design

#### 3.1.4.1. Application Page Wireframes

#### 3.1.4.2. Application Page Wireflow Diagrams

#### 3.1.4.3. Application Page Mock-ups

#### 3.1.4.4. Application Page User Flow Diagrams

#### 3.1.4.5. Application Page Prototyping
