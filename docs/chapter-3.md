# Capítulo III: Solution UI/UX Design

## 3.1. Product design

### 3.1.1. Style Guidelines

Las guías de estilo de ACTPet buscan que veterinarios y administradores reconozcan las acciones y estados del sistema de forma consistente. La identidad visual, los colores, la tipografía y la retícula definidos en General Style Guidelines son la base común para la landing page, la plataforma web y las pantallas Android contempladas en esa sección.

Las siguientes reglas de componentes e interacción son una propuesta para revisar junto con los diseños de detalle. No representan una evaluación de accesibilidad ni pruebas realizadas con usuarios.

**Consistencia de componentes**

| Componente | Regla propuesta | Ejemplo en ACTPet |
| --- | --- | --- |
| Botón principal | Una acción dominante por bloque de trabajo, con verbo y objeto. Usar el azul principal y texto blanco definidos en la paleta. | Guardar cita; Guardar evaluación. |
| Acción secundaria | Reservar el tratamiento secundario para alternativas que no completen el objetivo principal. | Volver a agenda; Ver historial. |
| Acción destructiva o irreversible | Distinguirla con texto explícito y pedir confirmación cuando cambie un registro de forma irreversible. No mostrar eliminación clínica mientras su política no esté definida. | Cancelar cita, mostrando paciente y fecha afectados. |
| Campo de formulario | Etiqueta persistente, ejemplo o ayuda cuando proceda, y error junto al campo. El placeholder no sustituye a la etiqueta. | Motivo de consulta; Fecha de cita. |
| Tabla o lista | Encabezados claros, identificadores suficientes y acción accesible sin depender de hover. | Mascota, propietario, veterinario y horario en la agenda. |
| Estado | Texto e indicador visual; no comunicarlo solo con color. | Programada; Llegada registrada; Atención finalizada. |
| Notificación | Confirmar únicamente operaciones guardadas; explicar una acción de recuperación ante error. | Cita guardada; No se guardó la cita. Revisa el horario. |

**Lenguaje de la interfaz**

El contenido usa español, tono respetuoso y frases directas. La navegación identifica a las mascotas como pacientes y distingue a su propietario del administrador de la clínica. Se usan términos consistentes: Citas, Pacientes, Historial clínico, Evaluación y Vacunas aplicadas. Las siglas técnicas y los nombres internos de contextos no se muestran al usuario final.

Las fechas, horas y formatos numéricos se presentan según la configuración de la clínica, conservando la zona horaria de la cita. Una vacuna pendiente y una aplicada deben aparecer con textos distintos; una cita programada no se presenta como atención realizada.

**Accesibilidad y adaptación propuestas**

* Toda función debe poder operarse con teclado y mostrar un foco visible.
* Los campos deben tener etiquetas asociadas y los errores deben explicar cómo corregirlos sin borrar el contenido válido.
* Los estados, gráficos y mensajes deben ser comprensibles sin distinguir colores; los recursos gráficos necesitan una alternativa textual cuando transmiten información.
* Se propone verificar contraste mínimo de 4,5:1 para texto normal y 3:1 para texto grande antes de aprobar cada combinación de color. Esta meta no acredita cumplimiento global.
* Los controles táctiles deben tener un área de interacción cómoda, propuesta inicialmente en 44 por 44 píxeles CSS o su equivalente en el diseño móvil, con separación entre acciones cercanas.
* La retícula de 8 px se conserva al adaptar pantallas. En anchos reducidos, los formularios pasan a una columna y las tablas ofrecen una lista de tarjetas con los mismos datos esenciales.
* Aumentar el tamaño del texto no debe ocultar acciones ni obligar a interpretar contenido recortado. La validación incluirá zoom y textos largos.

**Estados de experiencia**

| Estado | Tratamiento propuesto |
| --- | --- |
| Carga | Mostrar progreso y mantener el contexto; bloquear solo la operación en curso para evitar dobles envíos. |
| Sin datos | Explicar qué falta y ofrecer la acción permitida, como Registrar paciente o Programar cita. |
| Sin resultados | Mantener los filtros y permitir limpiarlos; no confundirlo con ausencia total de pacientes. |
| Error de guardado | Conservar el formulario y permitir reintento cuando sea seguro. |
| Conflicto de edición | Informar que existe una versión más reciente y pedir recargar y revisar antes de reenviar. |
| Sin permiso | Explicar la restricción sin mostrar datos clínicos fuera del perfil autorizado. |
| Sesión vencida | Solicitar acceso nuevamente y explicar el estado del trabajo pendiente, sin afirmar que quedó guardado. |

Estas reglas orientan las subsecciones de landing page y aplicación. La aprobación visual requiere revisar las pantallas concretas y las interacciones con ambos perfiles.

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

La landing page presenta ACTPet como un SaaS de gestión veterinaria desarrollado por ACTDev. Su público son veterinarios y administradores de clínicas; no ofrece reserva de citas ni consulta de historias clínicas a propietarios de mascotas.

Esta sección establece una propuesta de contenido y objetivos para la página pública. Los wireframes y mock-ups se desarrollarán en sus subsecciones, aplicando la identidad existente y validando esta estructura con el equipo.

**Objetivo y acciones**

El objetivo es que una clínica comprenda qué problema aborda ACTPet y qué actividades centraliza. La acción principal propuesta es Solicitar demostración; la secundaria es Acceso del personal. El equipo debe definir el destino de la solicitud antes de publicar la página. No se muestran precios, pruebas gratuitas ni condiciones comerciales mientras no se acuerden.

**Estructura de contenido propuesta**

| Bloque | Contenido | Acción o resultado esperado |
| --- | --- | --- |
| Cabecera | Marca ACTPet, enlaces a Funcionalidades, Cómo funciona y Contacto; Acceso del personal. | Reconocer el producto y orientarse en la página. |
| Presentación | Título: Gestión veterinaria en un solo lugar. Texto: Organiza las citas, la información de tus pacientes, sus historias clínicas y las vacunas aplicadas. | Solicitar demostración o continuar hacia las funcionalidades. |
| Funcionalidades | Cuatro bloques: Agenda de citas; Pacientes y propietarios; Historia clínica; Vacunas aplicadas. | Entender el alcance inicial sin prometer funciones aún no definidas. |
| Cómo funciona | Identificar al paciente; organizar la cita; registrar la atención y consultar sus antecedentes. | Comprender el recorrido de trabajo del personal. |
| Para quién es | Veterinarios y administradores de clínicas veterinarias. Aclaración de acceso exclusivo para el personal. | Distinguir el público profesional de los propietarios de mascotas. |
| Demostración y contacto | Explicación de qué ocurrirá al solicitar una demostración y el canal que apruebe ACTDev. | Iniciar un contacto real mediante un mecanismo definido. |
| Pie | ACTDev como startup, ACTPet como producto y enlaces legales cuando existan. | Identificar al responsable y encontrar información de contacto. |

```mermaid
flowchart TD
    A[Entrada a la landing page] --> B[Presentación de ACTPet]
    B --> C[Funcionalidades y recorrido]
    C --> D[Solicitar demostración]
    D --> E[Canal de contacto pendiente de definir]
    A --> F[Acceso del personal]
    F --> G[Autenticación de veterinario o administrador]
```

**Adaptación y tratamiento del contenido**

En escritorio, la cabecera presenta los enlaces principales y la acción de acceso. En pantallas pequeñas, la navegación puede contraerse en un menú identificado, con apertura por teclado y control de foco. Los bloques funcionales pasan a una columna y conservan la misma jerarquía de información.

Las capturas de producto deberán usar datos ficticios y describir lo que muestran. No se incorporan testimonios, métricas de ahorro ni logotipos de clínicas sin evidencia y autorización. La página diferencia funciones disponibles de propuestas; no anuncia cobros, inventario ni recordatorios automáticos como funciones confirmadas.

**Criterios de revisión de la landing page**

* Identificar ACTDev y ACTPet sin confundir la startup con el producto.
* Reconocer los dos perfiles de usuarios y el alcance de las cuatro funciones iniciales.
* Diferenciar Solicitar demostración de Acceso del personal; ambos deben tener destinos funcionales antes de publicar.
* Mantener navegación operable con teclado, textos legibles y controles identificados en escritorio y móvil.
* No incluir datos reales de pacientes o propietarios en material público.
* Revisar coherencia entre esta propuesta, el wireframe y el mock-up antes de cerrar la sección completa.

#### 3.1.3.1. Landing Page Wireframe

#### 3.1.3.2. Landing Page Mock-up

### 3.1.4. Application Page UI/UX Design

La aplicación de ACTPet apoya el trabajo de veterinarios y administradores de clínicas. Esta propuesta organiza las pantallas y sus comportamientos alrededor de citas, identificación de pacientes, atención clínica y vacunas aplicadas. Los propietarios de mascotas no acceden a la aplicación.

El diseño debe contrastarse con las historias de usuario cuando se completen y con los flujos de dominio del capítulo II. Los permisos concretos, la atención sin cita y las correcciones de registros clínicos siguen pendientes de validación; la interfaz no debe habilitarlos por defecto.

**Perfiles y tareas**

| Área | Administrador: propuesta inicial | Veterinario: propuesta inicial |
| --- | --- | --- |
| Agenda | Programar, reprogramar y cancelar citas; registrar llegada. | Consultar citas asignadas y abrir una atención válida. |
| Pacientes y propietarios | Registrar y actualizar datos de identificación y contacto. | Consultar identificación necesaria para atender al paciente. |
| Historial clínico | Sin acceso al contenido clínico hasta aprobar la matriz de permisos. | Consultar antecedentes de pacientes de su clínica. |
| Atención | Consultar solo el avance operativo necesario desde agenda. | Registrar evaluación y finalizar la atención. |
| Vacunas aplicadas | Sin edición clínica en esta propuesta. | Consultar y registrar aplicaciones dentro de una atención abierta. |

El servidor verifica permisos y clínica en cada operación. Ocultar una opción en la pantalla no sustituye esa comprobación. Si se acuerda ampliar permisos del administrador, deberán actualizarse de forma coherente el contrato de interfaz y el diseño visual.

**Inventario de pantallas**

| Pantalla | Información prioritaria | Acción principal y resultado |
| --- | --- | --- |
| Acceso | Identidad del producto, campos de autenticación y mensajes claros. | Ingresar y llegar al área permitida del personal. |
| Agenda | Día seleccionado, horario, mascota, propietario para identificación administrativa, veterinario y estado. | Programar cita o ejecutar la siguiente acción permitida de una cita existente. |
| Formulario de cita | Paciente existente, motivo, fecha, horario y veterinario. | Guardar tras validar disponibilidad; mostrar confirmación solo después de guardar. |
| Pacientes | Búsqueda, datos de identificación de mascota y propietario, y filtros útiles. | Abrir ficha o registrar paciente sin duplicar registros existentes. |
| Ficha del paciente | Identificación, propietario y referencias a citas e historial según permisos. | Continuar a la tarea elegida sin perder la identidad del paciente. |
| Historial clínico | Atenciones por fecha, profesional y estado; paginación o carga progresiva. | Abrir una atención previa para lectura. |
| Atención abierta | Paciente visible, antecedentes accesibles, evaluación y actuaciones registradas. | Guardar evaluación; finalizar solo cuando se cumplan las condiciones. |
| Registro de vacuna aplicada | Paciente y atención de origen, vacuna e instante de aplicación. | Guardar una aplicación realizada y mostrarla en el historial. |
| Atención finalizada | Contenido confirmado, profesional y fecha de cierre. | Consultar el registro en modo lectura. |

El término paciente se acompaña de datos de identificación de la mascota. Cuando dos mascotas tienen el mismo nombre, se muestran datos adicionales del propietario o identificador antes de realizar cualquier acción.

**Recorridos de trabajo**

El administrador busca al paciente antes de registrar una cita. Si no existe, registra al propietario y a la mascota según el flujo de identificación y regresa a la cita. Al seleccionar un horario, el sistema confirma disponibilidad en el guardado; un conflicto mantiene los datos y ofrece elegir otro horario. Cancelar una cita presenta una confirmación con la identidad del paciente y la fecha afectada.

El veterinario selecciona una cita cuya llegada se registró, verifica la identidad y consulta antecedentes. Inicia la atención, guarda la evaluación y, cuando corresponde, registra una vacuna realmente aplicada. El cierre muestra un resumen y requiere una acción explícita. Después, el registro queda disponible para lectura; una cita programada o una dosis futura no aparecen como atención o aplicación realizada.

**Interacción y recuperación**

| Situación | Comportamiento esperado |
| --- | --- |
| Primera visita | Mostrar búsqueda previa y diferenciar registrar propietario de registrar mascota. |
| Agenda vacía | Explicar que no hay citas para la fecha seleccionada y ofrecer programar si el perfil lo permite. |
| Sin coincidencias | Conservar la búsqueda y permitir limpiar filtros antes de crear otro paciente. |
| Guardado en curso | Evitar doble envío y mantener visible el estado; no confirmar antes de la respuesta. |
| Conexión interrumpida | Conservar el formulario mientras sea posible; no prometer guardado offline ni persistencia del borrador sin implementación. |
| Edición concurrente | Avisar de una versión más reciente y permitir revisar antes de reenviar; no sobrescribirla silenciosamente. |
| Atención finalizada | Presentar el contenido como lectura y no ofrecer edición ordinaria ni eliminación. |
| Sesión vencida | Solicitar autenticación e informar que el guardado pendiente debe verificarse. |
| Cambio de paciente | Mantener nombre e identificadores visibles y advertir si hay cambios sin guardar. |

**Distribución y adaptación**

La navegación de escritorio mantiene visibles Agenda y Pacientes; las vistas clínicas aparecen según el perfil. En móvil, las citas se presentan como tarjetas ordenadas por horario y los formularios usan una columna, conservando identificación del paciente y acciones esenciales. La cabecera muestra la clínica activa y el usuario; el cambio entre clínicas solo existirá si se aprueba esa capacidad y su autorización.

Se aplican los componentes y estados definidos en Style Guidelines. Las pantallas separan reserva de cita, llegada y avance clínico, evitando un único estado ambiguo. La adaptación Android conserva los mismos términos y permisos que la plataforma web.

**Validación de diseño propuesta**

| Tarea para una futura sesión de prueba | Evidencia a recoger |
| --- | --- |
| Programar una cita de un paciente existente | Si el administrador encuentra al paciente, identifica disponibilidad y reconoce la confirmación. |
| Encontrar antecedentes de una mascota que regresa | Tiempo de búsqueda y errores de identificación; contrastar con la meta inicial de 30 segundos del capítulo I. |
| Registrar una atención y una vacuna aplicada | Si el veterinario distingue guardar evaluación, registrar vacuna y finalizar. |
| Resolver un horario ocupado o un conflicto de edición | Si comprende el mensaje y puede continuar sin perder información válida. |
| Operar pantallas con teclado y tamaño de texto ampliado | Problemas de foco, etiquetas, orden y controles ocultos. |

Estas actividades son un plan de validación, no pruebas ya ejecutadas. Las subsecciones de wireframes, wireflows, mock-ups, user flows y prototipo deben aportar sus artefactos y resultados antes de declarar completa toda la sección 3.1.4.

#### 3.1.4.1. Application Page Wireframes

#### 3.1.4.2. Application Page Wireflow Diagrams

#### 3.1.4.3. Application Page Mock-ups

#### 3.1.4.4. Application Page User Flow Diagrams

#### 3.1.4.5. Application Page Prototyping
