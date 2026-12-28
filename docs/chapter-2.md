# Capítulo II: Requirements Development and Software Solution Design

## 2.1. Competidores

### 2.1.1. Análisis competitivo

En el mercado de sistemas de gestión para clínicas veterinarias (*Practice Information Management Systems*, PIMS) con presencia en el Perú y Latinoamérica conviven tres grupos de alternativas frente a **ACTPet**: plataformas comerciales SaaS en la nube (**VetPraxis**, **OkVet** y **QVET**), soluciones de código abierto (**OpenVPM** y **OpenVPMS**) y el **registro manual en papel junto con hojas de cálculo**, que constituye el sustituto cotidiano en las clínicas veterinarias pequeñas del país. La [Tabla 2.1](#tabla-2-1) presenta el perfil general y el posicionamiento de cada alternativa.

<a id="tabla-2-1"></a>

**Tabla 2.1**

*Perfil general y posicionamiento de competidores frente a ACTPet*

| Solución | Tipo | Público objetivo | Modelo de precios y licencia | Idioma y alcance | Ventaja competitiva principal |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ACTPet (Propuesta)** | Directo (SaaS open source) | Clínicas veterinarias pequeñas del Perú (veterinario, administrador y recepción) | Gratuito, código abierto, sin cobro por usuario ni módulos esenciales bloqueados | Español; enfocado en el contexto peruano | Digitalización integral sin licencia, en español y enfocada en flujos esenciales del personal interno |
| **VetPraxis** | Directo (SaaS comercial) | Clínicas veterinarias y redes multisede en Latinoamérica | Suscripción comercial; cotización personalizada según tamaño de clínica, usuarios y módulos (sin tarifa fija pública) | Español; presencia regional (incluye Perú) | Enfoque regional latinoamericano, soporte cercano e integración con mensajería y facturación local |
| **OkVet** | Directo (SaaS comercial freemium) | Consultorios independientes, clínicas y hospitales veterinarios en Latinoamérica | Modelo freemium: plan gratuito con límites de uso y registros, más planes pagos en la nube | Español; amplia adopción en Latinoamérica | Barrera de entrada baja mediante versión gratuita inicial y módulos comerciales integrados |
| **QVET** | Directo (SaaS comercial) | Clínicas medianas, hospitales veterinarios y grupos de centros | Suscripción comercial; presupuesto a medida según edición y cantidad de sedes (sin tarifa fija pública) | Español y otros idiomas; presencia en más de 30 países | Gran madurez en gestión hospitalaria, tienda, peluquería y analítica empresarial |
| **OpenVPM** | Directo (Open source) | Clínicas y equipos con capacidad técnica para autoalojamiento | Código abierto gratuito al autoalojarse; opción gestionada en la nube bajo suscripción paga | Inglés; alcance global | Arquitectura moderna basada en API y posibilidad de despliegue propio sin licencia |
| **OpenVPMS** | Directo (Open source) | Clínicas veterinarias con soporte técnico o membresía activa | Código abierto bajo modelo de membresía o suscripción paga para soporte y versiones oficiales | Inglés; alcance global | Trayectoria consolidada como proyecto sin fines de lucro con marco de gestión extensible |
| **Registro manual y hojas de cálculo** | Sustituto indirecto | Clínicas veterinarias pequeñas que aún no adoptan un PIMS | Sin costo de licencia; costo operativo oculto por tiempo perdido, duplicados y extravío | Español; uso local inmediato | Cero curva de aprendizaje tecnológica y ausencia de desembolso inicial |

Con el fin de contrastar las capacidades relevantes para una clínica veterinaria pequeña, la [Tabla 2.2](#tabla-2-2) compara las funcionalidades clave, las fortalezas y las debilidades de cada competidor frente a la propuesta de ACTPet.

<a id="tabla-2-2"></a>

**Tabla 2.2**

*Comparación funcional, fortalezas y debilidades por competidor*

| Solución | Agenda e historia clínica digital | Control de vacunas e inventario | Enfoque para clínicas pequeñas en español | Acceso gratuito sin bloqueo de funciones esenciales | Principales fortalezas | Principales debilidades |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ACTPet (Propuesta)** | Sí (agenda digital, historia estructurada, buscador menor a 30 s y panel de recepción) | Sí (dosis, próximas fechas, alertas de stock mínimo y vencimiento) | Sí (diseño simple para 3 roles internos) | Sí (software libre y gratuito en su alcance principal) | Centralización sin costo de licencia; interfaz clara en español; detección de fichas duplicadas y recordatorios internos incluidos | Sin portal para dueños en primera versión; sin módulos hospitalarios avanzados ni facturación electrónica nativa |
| **VetPraxis** | Sí | Sí (incluye control por lotes y vencimientos) | Parcial (orientado a distintos tamaños de clínica) | No (requiere suscripción comercial) | Adaptación al mercado latinoamericano; herramientas comerciales, multisede y recordatorios por WhatsApp | Costo recurrente sujeto a cotización; funciones avanzadas elevan el plan requerido |
| **OkVet** | Sí | Sí (incluye ventas y punto de venta) | Parcial (plan básico limitado para clínicas en crecimiento) | Parcial (plan gratuito con topes de registros y automatización) | Inicio sencillo en la nube; cobertura de consulta, hospitalización y venta en caja | Límites en la versión gratuita; facturación electrónica local dependiente del país y cotización variable |
| **QVET** | Sí | Sí (stock avanzado para clínica y tienda) | No (orientado sobre todo a hospitales y cadenas) | No (licencia y planes bajo cotización) | Cobertura muy amplia (quirófano, urgencias, tienda, peluquería y reportes de negocio) | Complejidad excesiva y costo elevado para una clínica veterinaria pequeña |
| **OpenVPM** | Sí (notas clínicas y citas) | Parcial (enfocado principalmente en operación clínica base) | No (interfaz y documentación en inglés) | Parcial (gratis solo si la clínica gestiona su propio servidor) | Código abierto moderno y flexible; API abierta para integraciones | Barrera de idioma; requiere conocimientos técnicos para instalar y mantener la instancia propia |
| **OpenVPMS** | Sí | Sí | No (interfaz y documentación en inglés) | No (soporte y versiones oficiales ligadas a membresía paga) | Funcionalidad extensa y comunidad de larga trayectoria | Interfaz y mantenimiento técnicos; idioma inglés y dependencia de membresía para acompañamiento |
| **Registro manual y hojas de cálculo** | No (cuadernillos y folios físicos) | No (cartillas separadas y conteo manual) | Sí (uso habitual del personal) | Sí (sin pago de software) | No requiere conexión, instalación ni capacitación en software | Historias extraviadas, ilegibles o duplicadas; búsqueda lenta; sin alertas automáticas de vacunas ni stock |

Del contraste anterior se identifica una brecha concreta en el segmento de clínicas veterinarias pequeñas del Perú. Las plataformas SaaS comerciales de Latinoamérica (**VetPraxis**, **OkVet** y **QVET**) resuelven con solidez la gestión clínica y administrativa, pero introducen fricción de adopción mediante cotizaciones cerradas, suscripciones recurrentes, límites en sus versiones gratuitas o módulos hospitalarios y comerciales que exceden la operación diaria de un consultorio pequeño.

Por su parte, las alternativas de código abierto (**OpenVPM** y **OpenVPMS**) eliminan en teoría el costo de licencia propietaria, pero mantienen su interfaz y documentación en inglés, exigen capacidad técnica para el autoalojamiento o vinculan el soporte y las versiones oficiales a una membresía paga. Esto resulta poco viable para establecimientos de uno a cinco trabajadores donde una misma persona suele alternar entre atención clínica, recepción y administración.

En consecuencia, el competidor real más extendido sigue siendo el **registro manual** combinado con hojas de cálculo. Aunque evita un desembolso inmediato, ocasiona pérdida de información, duplicidad de fichas, demoras en la búsqueda de antecedentes y ausencia de seguimiento preventivo. ACTPet se posiciona precisamente en ese vacío: ofrecer la estructura y disponibilidad de un PIMS moderno sin los costos de licencia, la complejidad innecesaria ni la barrera del idioma.

### 2.1.2. Estrategias y tácticas frente a competidores

A partir de las brechas detectadas en el análisis competitivo, ACTDev define cinco estrategias orientadas a diferenciar a **ACTPet** frente a los SaaS comerciales, las alternativas open source en inglés y el uso de papel. Cada estrategia se traduce en tácticas concretas alineadas con el alcance del producto.

**1. Adopción sin barreras de costo ni idioma**

Frente a **VetPraxis**, **OkVet**, **QVET**, **OpenVPM** y **OpenVPMS**, ACTPet prioriza la accesibilidad económica y lingüística para que una clínica pequeña pueda digitalizarse desde el primer día.

- Publicar la solución bajo licencia de código abierto y sin cobro por usuario, evitando bloqueos artificiales en las funciones esenciales.
- Mantener la interfaz, los mensajes del sistema y la documentación completamente en español, adaptados a la terminología de clínicas veterinarias peruanas.
- Documentar un despliegue sencillo en servicios de alojamiento gratuitos o de bajo costo, además de una guía clara de autoalojamiento para establecimientos que requieran mayor capacidad.

**2. Simplicidad operativa centrada en el personal interno**

Frente a plataformas amplias como **QVET**, **OkVet** y **VetPraxis**, ACTPet evita la sobrecarga funcional para reducir el tiempo de aprendizaje y el tiempo frente a la pantalla durante la consulta.

- Diseñar vistas y permisos diferenciados exclusivamente para los tres roles reales del negocio: médico veterinario, administrador y personal de recepción.
- Postergar módulos no esenciales en la primera versión (como portal para dueños de mascotas o gestión hospitalaria compleja) para conservar una navegación directa.
- Priorizar formularios breves y un buscador por nombre de mascota o dueño que permita ubicar una historia clínica en menos de 30 segundos.

**3. Transición directa desde el papel hacia el registro único**

Frente al **registro manual y las hojas de cálculo**, ACTPet plantea una sustitución equivalente de cada soporte físico para disminuir la resistencia al cambio.

- Reemplazar el cuadernillo de citas por una agenda digital (programación, reprogramación y cancelación) integrada con un panel de recepción por estado de atención (en espera, en atención y atendido).
- Sustituir los folios en gavetas por un registro único que vincule a cada mascota con su dueño, incorporando advertencias ante posibles fichas duplicadas y una historia clínica ordenada cronológicamente.
- Reemplazar la cartilla física como única fuente de control mediante un registro de dosis aplicadas, próximas fechas de vacunación y una lista diaria de contactos para seguimiento por parte de recepción.

**4. Continuidad clínica y control preventivo de insumos incluidos desde el inicio**

Frente a las versiones gratuitas con límites de automatización y al control empírico del papel, ACTPet incluye desde su base operativa las herramientas de seguimiento que protegen la atención del paciente y la continuidad del servicio.

- Generar recordatorios internos para el personal sobre citas y vacunas próximas, sin exigir planes pagos ni revisión manual de fichas.
- Incluir un módulo de inventario de vacunas, medicamentos e insumos con alertas automáticas de stock mínimo y fechas próximas de vencimiento.
- Permitir que el administrador supervise la actividad diaria y las existencias desde una vista conjunta sin consolidar registros separados.

**5. Transparencia técnica y extensibilidad comunitaria**

Frente a los sistemas propietarios cerrados, ACTPet aprovecha su naturaleza abierta para evitar la dependencia de un único proveedor y facilitar su evolución futura.

- Mantener el código fuente y la documentación técnica públicos en GitHub con guías de arquitectura, estilo y configuración reproducibles.
- Estructurar la solución en capas y contextos delimitados usando tecnologías estándar (Vue 3 con PrimeVue, ASP.NET Core con C#, Entity Framework Core y PostgreSQL).
- Preparar la integración progresiva de extensiones futuras (como facturación electrónica local o canales externos de mensajería) sin alterar el núcleo de la gestión clínica.

La [Tabla 2.3](#tabla-2-3) sintetiza la relación entre cada estrategia, los competidores a los que responde, sus tácticas clave y la diferenciación esperada.

<a id="tabla-2-3"></a>

**Tabla 2.3**

*Resumen de estrategias, tácticas y diferenciación frente a competidores*

| Estrategia | Competidores objetivo | Tácticas clave | Diferenciación esperada |
| :--- | :--- | :--- | :--- |
| **1. Adopción sin barreras de costo ni idioma** | VetPraxis, OkVet, QVET, OpenVPM, OpenVPMS | Código abierto sin pago por usuario; interfaz y guías en español; despliegue accesible y guía de autoalojamiento | Eliminación de costos de licencia y de la barrera del idioma para clínicas pequeñas del Perú |
| **2. Simplicidad operativa para el personal interno** | QVET, OkVet, VetPraxis | Flujos acotados a 3 roles (veterinario, administrador y recepción); sin portal para dueños en v1; buscador menor a 30 s | Menor curva de aprendizaje y mayor agilidad durante la consulta que los PIMS corporativos |
| **3. Transición directa desde el papel** | Registro manual y hojas de cálculo | Agenda digital con panel de recepción; registro único dueño-mascota con alerta de duplicados; historia clínica y control de vacunas integrados | Reducción de pérdidas, duplicados y tiempos muertos sin alterar la dinámica cotidiana de la clínica |
| **4. Continuidad clínica y control de insumos** | OkVet (plan gratuito limitado), registro manual | Recordatorios internos de citas y vacunas; inventario con alertas de stock mínimo y vencimiento incluidos | Mayor orden preventivo y mejor disponibilidad de insumos sin depender de planes pagos |
| **5. Transparencia y extensibilidad técnica** | VetPraxis, OkVet, QVET | Repositorio abierto en GitHub; arquitectura modular con Vue 3, ASP.NET Core y PostgreSQL | Independencia de proveedor y capacidad de adaptación a futuras necesidades locales |

## 2.3.5. Big Picture EventStorming

## 2.3.6. Ubiquitous Language

## 2.4. Requirements specification

### 2.4.1. User Stories

### 2.4.2. Impact Mapping

### 2.4.3. Product Backlog

## 2.5. Strategic-Level Domain-Driven Design

### 2.5.1. EventStorming

#### 2.5.1.1. Candidate Context Discovery

#### 2.5.1.2. Domain Message Flows Modeling

#### 2.5.1.3. Bounded Context Canvases

### 2.5.2. Context Mapping

### 2.5.3. Software Architecture

#### 2.5.3.1. Software Architecture Context Level Diagrams

#### 2.5.3.2. Software Architecture Container Level Diagrams

#### 2.5.3.3. Software Architecture Deployment Diagrams

## 2.6. Tactical-Level Domain-Driven Design

### 2.6.x. Bounded Context: \<Bounded Context Name\>

#### 2.6.x.1. Domain Layer

#### 2.6.x.2. Interface Layer

#### 2.6.x.3. Application Layer

#### 2.6.x.4. Infrastructure Layer

#### 2.6.x.5. Bounded Context Software Architecture Component Level Diagrams

#### 2.6.x.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.x.6.1. Bounded Context Domain Layer Class Diagrams

##### 2.6.x.6.2. Bounded Context Database Design Diagram
