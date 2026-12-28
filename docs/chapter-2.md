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

Este Big Picture EventStorming presenta una propuesta del recorrido de atención de ACTPet, desde la solicitud de una cita hasta el seguimiento del paciente. Se deriva de la documentación integrada del proyecto; no representa una sesión realizada con especialistas ni un proceso observado en una clínica piloto. Los nombres de eventos y su secuencia son decisiones de modelado pendientes de revisión por los líderes del capítulo.

**Base documental y alcance**

| Referencia | Aporte disponible | Uso en el modelo |
| --- | --- | --- |
| D1. [Antecedentes y problemática, sección 1.2.1](https://github.com/ACTDev-Pe/ACTPet-Documentation/blob/a33807d6a730cad2e7767570d1c9ba186e86ac81/docs/chapter-1.md#121-antecedentes-y-problemática) | Describe citas por teléfono o en persona, registro manual, búsqueda de historias y control de vacunas, a partir de estudios secundarios | Recorrido de cita, identificación, atención y seguimiento; problemas de pérdida y duplicación |
| D2. [Lean UX Assumptions, sección 1.2.2.2](https://github.com/ACTDev-Pe/ACTPet-Documentation/blob/a33807d6a730cad2e7767570d1c9ba186e86ac81/docs/chapter-1.md#1222-lean-ux-assumptions) | F1–F5: agenda, registro único, historia, búsqueda y vacunas; F7–F10: recordatorios, inventario, llegada y contactos | Funciones propuestas y recorridos alternativos; conservan su condición de supuestos |
| D3. [Segmentos objetivo, sección 1.3](https://github.com/ACTDev-Pe/ACTPet-Documentation/blob/a33807d6a730cad2e7767570d1c9ba186e86ac81/docs/chapter-1.md#13-segmentos-objetivo) | Describe las responsabilidades del veterinario, administrador y personal de recepción; declara el uso de fuentes secundarias sin entrevistas propias | Identificación de participantes y responsabilidades operativas |
| D4. [Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores) | Propone agenda, registro único, seguimiento interno y control de insumos; excluye el portal para dueños en la primera versión | Delimitación del producto; no constituye evidencia de validación con usuarios |

El dueño de la mascota participa fuera de ACTPet al solicitar la cita y proporcionar información. El paciente es la mascota atendida. Ninguno tiene acceso al sistema. La función de recepción se incluye porque aparece en D2 y D3, pero su implementación como perfil independiente requiere resolver H1; puede desempeñarla el administrador o el veterinario. No se incorporan facturación, pagos, hospitalización ni integraciones externas.

**Lectura del tablero**

Los eventos de dominio se nombran en pasado y representan hechos del negocio. Los comandos expresan acciones del personal; las políticas describen reacciones propuestas. Las consultas, como buscar una historia, aportan información a una acción y no se convierten por sí solas en eventos de dominio. Los puntos H1–H5 son dudas abiertas, no reglas ya acordadas.

```mermaid
flowchart LR
    subgraph recorrido["Recorrido de atención propuesto — D1, D2 y D3"]
        A["Dueño: solicita atención fuera de ACTPet"] --> B["Personal: programar cita"]
        B --> C["Cita programada"]
        C --> D["Personal: registrar llegada"]
        D --> E["Llegada del paciente registrada"]
        E --> F["Personal: localizar registro; registrar paciente y dueño si son nuevos"]
        F --> G["Veterinario: consultar antecedentes y registrar atención"]
        G --> H["Atención registrada en la historia clínica"]
        H --> I{"¿Se aplicó una vacuna?"}
        I -->|Sí| J["Veterinario: registrar dosis aplicada"]
        J --> K["Vacuna aplicada registrada"]
        I -->|No| L["Seguimiento cuando exista una fecha prevista"]
        K --> L
        L --> M["Sistema: generar recordatorio interno al llegar la fecha"]
        M --> N["Recordatorio generado"]
        N --> O["Personal: contactar al dueño fuera de ACTPet"]
    end
    subgraph inventario["Recorrido paralelo de inventario — supuesto F8 de D2"]
        P["Administrador"] --> Q["Registrar existencias"]
        Q --> R["Existencias registradas"]
        R --> S["Sistema: evaluar mínimo y vencimiento"]
        S -->|Si corresponde| T["Alerta de inventario generada"]
    end
    subgraph problemas["Problemas documentados — D1"]
        U["Historias extraviadas o duplicadas; búsqueda lenta"]
        V["Agenda manual difícil de corregir y filas de espera"]
    end
    subgraph dudas["Preguntas pendientes"]
        W["H1: ¿Recepción es perfil independiente o función interna?"]
        X["H2: ¿Cómo se resuelve una posible ficha duplicada?"]
        Y["H3: ¿Qué acción descuenta insumos del inventario?"]
        Z["H4: ¿Cómo se tratan inasistencias, horarios y anticipación de avisos?"]
    end
    subgraph oportunidades["Oportunidades propuestas — D2 y D4"]
        AA["Centralizar la historia y reducir la búsqueda manual"]
        AB["Ordenar agenda, seguimiento interno y control de insumos"]
    end
    U -.-> F
    V -.-> B
    W -.-> D
    X -.-> F
    Y -.-> Q
    Z -.-> M
    classDef event fill:#ffe0b2,stroke:#a65b00,color:#1f1f1f;
    classDef actor fill:#fff59d,stroke:#827717,color:#1f1f1f;
    classDef command fill:#bbdefb,stroke:#1565c0,color:#1f1f1f;
    classDef policy fill:#d1c4e9,stroke:#5e35b1,color:#1f1f1f;
    classDef problem fill:#ffcdd2,stroke:#c62828,color:#1f1f1f;
    classDef hotspot fill:#f8bbd0,stroke:#ad1457,color:#1f1f1f;
    classDef opportunity fill:#c8e6c9,stroke:#2e7d32,color:#1f1f1f;
    class C,E,H,K,N,R,T event;
    class A,P actor;
    class B,D,F,G,J,O,Q command;
    class M,S policy;
    class U,V problem;
    class W,X,Y,Z hotspot;
    class AA,AB opportunity;
```

La rama de vacunación solo ocurre cuando esa prestación corresponde. El seguimiento depende de que exista una cita o fecha de vacunación próxima; no se presupone que toda atención lo genere. El diagrama reúne las funciones descritas en D1–D3 como una secuencia propuesta, sin afirmar que los estudios observaron exactamente este flujo.

**Organización visual del tablero**

El tablero organiza el recorrido de ACTPet mediante actores, comandos, eventos, políticas, problemas, preguntas y oportunidades. Cada elemento se vincula con el alcance y las fuentes documentales indicadas en esta sección.

| Color y etiqueta | Significado en este tablero |
| --- | --- |
| Amarillo — actor | Persona que participa en el negocio; el dueño actúa fuera de ACTPet |
| Azul — comando | Acción propuesta del personal, con el responsable indicado en la nota |
| Naranja — evento | Hecho del negocio nombrado en pasado |
| Morado — política | Reacción propuesta del sistema ante una fecha o condición |
| Rojo — problema | Dificultad descrita en los antecedentes documentados |
| Rosa — pregunta | Decisión abierta que no debe tratarse como regla aprobada |
| Verde — oportunidad | Beneficio buscado, sin atribuirle resultados ya medidos |

El color se acompaña de etiquetas para que el significado no dependa solo de la percepción cromática. Las líneas punteadas relacionan dudas y problemas con el recorrido; no establecen una secuencia temporal. El inventario se mantiene como recorrido paralelo, sin añadir un descuento automático de insumos desde la atención clínica. No se proponen sistemas externos porque la documentación actual no confirma una integración necesaria para este alcance.

**Eventos, responsables y trazabilidad**

| Recorrido | Actor o disparador | Comando y evento resultante propuestos | Sustento y límite |
| --- | --- | --- | --- |
| Agenda | Personal que atiende la recepción | Programar cita → **Cita programada**; reprogramar cita → **Cita reprogramada**; cancelar cita → **Cita cancelada** | D1 y D2 F1. Los motivos, permisos y restricciones de horario quedan por acordar |
| Identificación | Personal que atiende la recepción | Registrar paciente y vincularlo con su dueño → **Paciente registrado y vinculado a su dueño** | D2 F2. Para pacientes existentes se consulta su registro; una coincidencia dudosa se trata en H2 |
| Llegada | Personal que atiende la recepción | Registrar llegada → **Llegada del paciente registrada** | D2 F9. Se conserva la distinción entre cita agendada y presencia del paciente |
| Atención | Médico veterinario | Registrar atención → **Atención registrada en la historia clínica** | D2 F3 y D3. Consultar antecedentes es una lectura previa, no un evento de atención realizada |
| Vacunación | Médico veterinario | Registrar dosis aplicada → **Vacuna aplicada registrada** | D2 F5 y D3. No se deducen calendarios ni reglas clínicas de revacunación |
| Seguimiento | Llegada de una fecha prevista | Generar recordatorio interno → **Recordatorio generado** | D2 F7. El aviso se dirige al personal; no implica un envío automático al dueño |
| Contactos | Personal que atiende la recepción | Registrar confirmación, reprogramación o cancelación comunicada por el dueño → evento de agenda correspondiente | D2 F10. Canales y permisos pendientes de revisión; no se añade un portal externo |
| Inventario, recorrido paralelo | Administrador y revisión de existencias | Registrar existencias → **Existencias registradas**; evaluar nivel mínimo o vencimiento → **Alerta de inventario generada**, si corresponde | D2 F8 y D4. El vínculo entre atención y descuento de insumos se mantiene abierto en H3 |

**Políticas propuestas y problemas visibles**

- Al registrarse una llegada, el paciente puede mostrarse en espera para que el veterinario conozca quién sigue, conforme a D2 F9. La transición a «en atención» o «atendido» requiere acordar sus disparadores y permisos.
- Ante una posible coincidencia de paciente, el sistema advierte al personal, conforme a D2 F2 y las Business Outcome Assumptions. No se propone fusionar historias ni rechazar registros automáticamente.
- Al llegar una fecha de cita o vacuna prevista, se genera un recordatorio interno, conforme a D2 F7. El personal realiza el contacto por los canales habituales.
- Cuando las existencias llegan al mínimo o se aproxima un vencimiento, se propone avisar al administrador, conforme a D2 F8. Los umbrales concretos requieren definición.

Los problemas que motivan el recorrido son la búsqueda lenta de historias, las fichas duplicadas o extraviadas, la agenda difícil de corregir y el seguimiento disperso descritos en D1. El modelo no atribuye resultados medidos a ACTPet ni presenta las metas del proyecto como logros alcanzados.

**Hotspots y revisión pendiente**

| Punto | Pregunta que debe resolver el equipo | Efecto sobre el modelo |
| --- | --- | --- |
| H1. Perfiles internos | La descripción inicial contempla veterinarios y administradores, mientras D2 y D3 incorporan recepción. ¿Será un perfil independiente o una función asumida por los dos perfiles iniciales? | Mantener la función operativa sin dar por aprobada una ampliación de los perfiles de acceso |
| H2. Identificación | ¿Qué datos permiten advertir una posible ficha duplicada y quién resuelve la coincidencia? | Evitar inventar un identificador único, una fusión automática o una regla de rechazo |
| H3. Atención e inventario | ¿Qué acción registra el consumo de una dosis o insumo y quién ajusta las existencias? | No asumir un descuento automático por registrar una atención o vacuna |
| H4. Agenda y seguimiento | ¿Cómo se tratan las llegadas sin cita, inasistencias, conflictos de horario y cambios de fechas? ¿Con cuánta anticipación se avisa? | Dejar excepciones y plazos sin reglas inventadas |
| H5. Sustento esperado | ¿Los líderes consideran suficiente la trazabilidad a las fuentes secundarias integradas o requieren otra evidencia para atender la observación del issue #9? | Mantener el modelo como propuesta documental hasta que se revise su sustento |

Las User Stories, el Impact Mapping y el Product Backlog todavía no contienen requisitos integrados en esta versión de chapter-2. Por ello no se asignan identificadores de historias ni se declara su cobertura. Esta entrega se limita a Big Picture EventStorming; el descubrimiento de contextos y los modelos estratégicos y tácticos se desarrollarán en sus tareas respectivas.

## 2.3.6. Ubiquitous Language

## 2.4. Requirements specification

### 2.4.1. User Stories

Las historias se redactan desde la perspectiva de los tres segmentos objetivo: **veterinario**, **administrador** y **recepcionista**; se usa **personal de la clínica** cuando aplica a todos. El actor del landing page es el **visitante** y el de las Technical y Spike Stories es el **Developer**. Los criterios de aceptación siguen la estructura Gherkin (Dado, Cuando, Entonces). La prioridad es Alta para el recorrido principal de atención, Media para lo que lo complementa y Baja para lo que amplía la propuesta.

#### Epics

<table>
  <caption>Epics del Product Backlog</caption>
  <thead>
    <tr>
      <th>Epic ID</th>
      <th>Nombre</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EP01</td>
      <td>Acceso y roles</td>
      <td>Registro de la clínica, inicio de sesión y permisos del personal.</td>
    </tr>
    <tr>
      <td>EP02</td>
      <td>Dueños y pacientes</td>
      <td>Registro único de cada mascota vinculada con su dueño, y su búsqueda.</td>
    </tr>
    <tr>
      <td>EP03</td>
      <td>Agenda y citas</td>
      <td>Programación, reprogramación y cancelación de citas.</td>
    </tr>
    <tr>
      <td>EP04</td>
      <td>Historia clínica</td>
      <td>Registro y consulta cronológica de las atenciones.</td>
    </tr>
    <tr>
      <td>EP05</td>
      <td>Vacunas y recordatorios</td>
      <td>Control de dosis, próximas fechas y avisos internos al personal.</td>
    </tr>
    <tr>
      <td>EP06</td>
      <td>Inventario</td>
      <td>Existencias de vacunas, medicamentos e insumos, con sus avisos.</td>
    </tr>
    <tr>
      <td>EP07</td>
      <td>Panel de recepción</td>
      <td>Llegada y estado de los pacientes, seguimiento de citas y actividad del día.</td>
    </tr>
    <tr>
      <td>EP08</td>
      <td>Landing page</td>
      <td>Sitio web que presenta ACTPet y da acceso a la aplicación.</td>
    </tr>
    <tr>
      <td>EP09</td>
      <td>Servicios RESTful</td>
      <td>Technical Stories de los servicios web de la aplicación.</td>
    </tr>
    <tr>
      <td>EP10</td>
      <td>Investigación técnica</td>
      <td>Spike Stories para reducir la incertidumbre antes de implementar.</td>
    </tr>
  </tbody>
</table>

#### Historias de usuario

##### EP01 Acceso y roles

<table>
  <caption>US01. Registrar la clínica</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US01</td>
      <td>Administrador</td>
      <td>Alta</td>
      <td>EP01</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Registrar la clínica</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como administrador, deseo registrar mi clínica, para empezar a gestionarla en ACTPet.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Registro correcto</b><br>Dada una clínica que no está registrada,<br>Cuando el administrador ingresa los datos de la clínica y de su cuenta,<br>Entonces el sistema crea la clínica y le asigna el rol de administrador.<br><br><b>Escenario 2: Correo en uso</b><br>Dado un correo ya asociado a una cuenta,<br>Cuando el administrador intenta registrarse con él,<br>Entonces el sistema no crea la cuenta e informa que el correo está en uso.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US02. Iniciar sesión</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US02</td>
      <td>Personal de la clínica</td>
      <td>Alta</td>
      <td>EP01</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Iniciar sesión</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como personal de la clínica, deseo iniciar sesión, para acceder a las funciones de mi rol.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Acceso correcto</b><br>Dada una cuenta activa,<br>Cuando el usuario ingresa su correo y contraseña correctos,<br>Entonces el sistema le da acceso a las funciones de su rol.<br><br><b>Escenario 2: Credenciales incorrectas</b><br>Dada una cuenta registrada,<br>Cuando el usuario ingresa datos incorrectos,<br>Entonces el sistema niega el acceso sin indicar cuál dato falló.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US03. Gestionar el personal y sus roles</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US03</td>
      <td>Administrador</td>
      <td>Alta</td>
      <td>EP01</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Gestionar el personal y sus roles</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como administrador, deseo crear cuentas y asignar roles, para que cada persona vea solo lo que necesita.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Alta de personal</b><br>Dado un administrador autenticado,<br>Cuando registra a una persona y le asigna uno o más roles,<br>Entonces la cuenta queda activa con los permisos de esos roles.<br><br><b>Escenario 2: Cuenta desactivada</b><br>Dada una persona que dejó la clínica,<br>Cuando el administrador desactiva su cuenta,<br>Entonces la persona pierde el acceso y sus registros se conservan.<br><br><b>Escenario 3: Acceso no permitido</b><br>Dado un usuario con rol de recepcionista,<br>Cuando intenta consultar el detalle de una historia clínica,<br>Entonces el sistema niega el acceso.</td>
    </tr>
  </tbody>
</table>

##### EP02 Dueños y pacientes

<table>
  <caption>US04. Registrar dueño y mascota</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US04</td>
      <td>Recepcionista</td>
      <td>Alta</td>
      <td>EP02</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Registrar dueño y mascota</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo registrar al dueño y su mascota, para no volver a pedir sus datos.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Registro correcto</b><br>Dado un dueño y una mascota sin registro,<br>Cuando se ingresan sus datos obligatorios y la autorización de uso de datos personales,<br>Entonces el sistema crea ambos registros vinculados.<br><br><b>Escenario 2: Datos incompletos</b><br>Dado un formulario sin algún dato obligatorio o sin la autorización,<br>Cuando se intenta guardar,<br>Entonces el sistema no crea el registro e indica lo que falta.<br><br><b>Escenario 3: Otra mascota del mismo dueño</b><br>Dado un dueño registrado,<br>Cuando se agrega una mascota,<br>Entonces el sistema la vincula sin duplicar al dueño.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US05. Advertir fichas duplicadas</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US05</td>
      <td>Recepcionista</td>
      <td>Alta</td>
      <td>EP02</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Advertir fichas duplicadas</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo saber si un paciente ya existe, para no crear fichas duplicadas.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Posible duplicado</b><br>Dado un paciente registrado,<br>Cuando se intenta registrar otro con el mismo nombre y dueño,<br>Entonces el sistema advierte la coincidencia y muestra la ficha existente antes de crear otra.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US06. Buscar un paciente</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US06</td>
      <td>Personal de la clínica</td>
      <td>Alta</td>
      <td>EP02</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Buscar un paciente</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como personal de la clínica, deseo buscar por nombre de la mascota o del dueño, para ubicar su ficha rápidamente.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Con resultados</b><br>Dados pacientes registrados en la clínica,<br>Cuando el usuario busca por un nombre completo o parcial,<br>Entonces el sistema muestra las coincidencias con mascota y dueño en menos de 30 segundos.<br><br><b>Escenario 2: Sin resultados</b><br>Dado un nombre que no está registrado,<br>Cuando el usuario realiza la búsqueda,<br>Entonces el sistema informa que no hay coincidencias.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US07. Actualizar datos</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US07</td>
      <td>Recepcionista</td>
      <td>Media</td>
      <td>EP02</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Actualizar datos</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo actualizar los datos del dueño y la mascota, para mantenerlos vigentes.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Actualización correcta</b><br>Dada una ficha registrada,<br>Cuando se modifican datos válidos,<br>Entonces el sistema guarda los cambios y conserva la historia clínica.<br><br><b>Escenario 2: Dato inválido</b><br>Dada una ficha registrada,<br>Cuando se ingresa un teléfono con formato inválido,<br>Entonces el sistema no guarda el cambio e indica el error.</td>
    </tr>
  </tbody>
</table>

##### EP03 Agenda y citas

<table>
  <caption>US08. Programar una cita</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US08</td>
      <td>Recepcionista</td>
      <td>Alta</td>
      <td>EP03</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Programar una cita</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo programar una cita, para reservar la atención de un paciente.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Horario disponible</b><br>Dado un paciente registrado y un veterinario disponible,<br>Cuando se programa la cita con fecha, hora y motivo,<br>Entonces el sistema la agrega a la agenda.<br><br><b>Escenario 2: Horario ocupado</b><br>Dado un veterinario con una cita en ese horario,<br>Cuando se intenta programar otra,<br>Entonces el sistema la rechaza e informa el cruce.<br><br><b>Escenario 3: Fecha pasada</b><br>Dada una fecha y hora anteriores a la actual,<br>Cuando se intenta programar la cita,<br>Entonces el sistema la rechaza.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US09. Reprogramar o cancelar una cita</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US09</td>
      <td>Recepcionista</td>
      <td>Alta</td>
      <td>EP03</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Reprogramar o cancelar una cita</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo reprogramar o cancelar una cita, para mantener la agenda al día.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Reprogramación</b><br>Dada una cita pendiente,<br>Cuando se elige un nuevo horario disponible,<br>Entonces el sistema actualiza la cita y libera el horario anterior.<br><br><b>Escenario 2: Cancelación</b><br>Dada una cita pendiente,<br>Cuando se cancela,<br>Entonces el sistema libera el horario y conserva la cita como cancelada.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US10. Consultar mi agenda</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US10</td>
      <td>Veterinario</td>
      <td>Alta</td>
      <td>EP03</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Consultar mi agenda</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como veterinario, deseo consultar mis citas, para preparar las atenciones.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Citas del día</b><br>Dadas citas programadas para el veterinario,<br>Cuando consulta una fecha,<br>Entonces el sistema las muestra ordenadas por hora.<br><br><b>Escenario 2: Sin citas</b><br>Dada una fecha sin citas,<br>Cuando consulta la agenda,<br>Entonces el sistema informa que no hay citas.</td>
    </tr>
  </tbody>
</table>

##### EP04 Historia clínica

<table>
  <caption>US11. Registrar una atención</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US11</td>
      <td>Veterinario</td>
      <td>Alta</td>
      <td>EP04</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Registrar una atención</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como veterinario, deseo registrar la atención, para que quede disponible en la siguiente visita.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Registro correcto</b><br>Dado un paciente registrado,<br>Cuando el veterinario ingresa motivo, diagnóstico y tratamiento,<br>Entonces el sistema guarda la atención con fecha y autor en su historia.<br><br><b>Escenario 2: Datos incompletos</b><br>Dada una atención sin motivo o sin diagnóstico,<br>Cuando intenta guardarla,<br>Entonces el sistema no la registra e indica lo que falta.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US12. Consultar la historia clínica</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US12</td>
      <td>Veterinario</td>
      <td>Alta</td>
      <td>EP04</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Consultar la historia clínica</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como veterinario, deseo ver los antecedentes del paciente, para decidir con información completa.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Con antecedentes</b><br>Dado un paciente con atenciones previas,<br>Cuando el veterinario consulta su historia,<br>Entonces el sistema muestra las atenciones de la más reciente a la más antigua, incluidas las de otros veterinarios.<br><br><b>Escenario 2: Paciente nuevo</b><br>Dado un paciente sin atenciones,<br>Cuando consulta su historia,<br>Entonces el sistema informa que no tiene antecedentes.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US13. Corregir una atención</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US13</td>
      <td>Veterinario</td>
      <td>Media</td>
      <td>EP04</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Corregir una atención</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como veterinario, deseo corregir una atención, para que la historia sea precisa.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Corrección con trazabilidad</b><br>Dada una atención registrada por el veterinario,<br>Cuando la modifica,<br>Entonces el sistema guarda el cambio con autor y fecha, y conserva la versión anterior.</td>
    </tr>
  </tbody>
</table>

##### EP05 Vacunas y recordatorios

<table>
  <caption>US14. Registrar una vacuna</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US14</td>
      <td>Veterinario</td>
      <td>Alta</td>
      <td>EP05</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Registrar una vacuna</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como veterinario, deseo registrar cada dosis y su próxima fecha, para controlar la vacunación.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Dosis aplicada</b><br>Dado un paciente registrado,<br>Cuando se registra la vacuna, la fecha de aplicación y la próxima dosis,<br>Entonces el sistema la agrega a su control de vacunas.<br><br><b>Escenario 2: Fecha incoherente</b><br>Dada una próxima fecha anterior o igual a la de aplicación,<br>Cuando se intenta guardar,<br>Entonces el sistema rechaza el registro.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US15. Consultar las vacunas</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US15</td>
      <td>Veterinario</td>
      <td>Media</td>
      <td>EP05</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Consultar las vacunas</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como veterinario, deseo ver las vacunas de un paciente, para saber qué dosis corresponde.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Control de vacunas</b><br>Dado un paciente con dosis registradas,<br>Cuando se consulta su control,<br>Entonces el sistema muestra las dosis aplicadas y las próximas, señalando las vencidas.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US16. Recibir recordatorios</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US16</td>
      <td>Recepcionista</td>
      <td>Alta</td>
      <td>EP05</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Recibir recordatorios</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo recibir avisos de citas y vacunas próximas, para hacer seguimiento sin revisar fichas.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Cita próxima</b><br>Dada una cita pendiente para el día siguiente,<br>Cuando llega la fecha del aviso,<br>Entonces el sistema genera un recordatorio para recepción.<br><br><b>Escenario 2: Vacuna próxima</b><br>Dada una dosis que vence en siete días,<br>Cuando llega la fecha del aviso,<br>Entonces el sistema genera un recordatorio con el paciente y el contacto del dueño.<br><br><b>Escenario 3: Cita cancelada</b><br>Dada una cita cancelada,<br>Cuando llega la fecha del aviso,<br>Entonces el sistema no genera el recordatorio.</td>
    </tr>
  </tbody>
</table>

##### EP06 Inventario

<table>
  <caption>US17. Gestionar productos e inventario</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US17</td>
      <td>Administrador</td>
      <td>Baja</td>
      <td>EP06</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Gestionar productos e inventario</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como administrador, deseo registrar productos y sus movimientos, para conocer las existencias.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Ingreso o salida</b><br>Dado un producto registrado,<br>Cuando se registra un movimiento válido,<br>Entonces el sistema actualiza la cantidad disponible.<br><br><b>Escenario 2: Stock insuficiente</b><br>Dada una salida mayor a la existencia,<br>Cuando se intenta registrar,<br>Entonces el sistema la rechaza.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US18. Recibir avisos de inventario</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US18</td>
      <td>Administrador</td>
      <td>Baja</td>
      <td>EP06</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Recibir avisos de inventario</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como administrador, deseo recibir avisos de stock mínimo y vencimiento, para reponer a tiempo.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Stock mínimo</b><br>Dado un producto con nivel mínimo definido,<br>Cuando su existencia llega a ese nivel,<br>Entonces el sistema genera un aviso.<br><br><b>Escenario 2: Vencimiento próximo</b><br>Dado un lote que vence en 30 días o menos,<br>Cuando se revisa el inventario,<br>Entonces el sistema genera un aviso.</td>
    </tr>
  </tbody>
</table>

##### EP07 Panel de recepción

<table>
  <caption>US19. Registrar la llegada y el estado</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US19</td>
      <td>Recepcionista</td>
      <td>Media</td>
      <td>EP07</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Registrar la llegada y el estado</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo registrar la llegada y el estado de cada paciente, para ordenar la espera.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Llegada</b><br>Dada una cita del día,<br>Cuando se registra la llegada del paciente,<br>Entonces su estado pasa a en espera.<br><br><b>Escenario 2: Avance de la atención</b><br>Dado un paciente en espera,<br>Cuando el personal actualiza su estado,<br>Entonces pasa a en atención y luego a atendido.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US20. Saber quién sigue</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US20</td>
      <td>Veterinario</td>
      <td>Media</td>
      <td>EP07</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Saber quién sigue</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como veterinario, deseo ver los pacientes en espera, para atenderlos en orden.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Lista de espera</b><br>Dados pacientes en espera,<br>Cuando el veterinario consulta el panel,<br>Entonces el sistema los muestra por orden de llegada.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US21. Gestionar la lista de contactos</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US21</td>
      <td>Recepcionista</td>
      <td>Media</td>
      <td>EP07</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Gestionar la lista de contactos</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como recepcionista, deseo una lista diaria de dueños por contactar, para confirmar citas y aprovechar horarios libres.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Lista del día</b><br>Dadas citas próximas y vacunas por vencer,<br>Cuando recepción consulta la lista,<br>Entonces el sistema muestra los dueños, su contacto y el motivo.<br><br><b>Escenario 2: Resultado del contacto</b><br>Dado un dueño de la lista con cita,<br>Cuando recepción marca confirmada, reprogramada o cancelada,<br>Entonces el sistema actualiza la cita y la agenda.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US22. Ver la actividad del día</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US22</td>
      <td>Administrador</td>
      <td>Media</td>
      <td>EP07</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Ver la actividad del día</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como administrador, deseo un resumen de la clínica, para supervisarla sin reunir registros.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Resumen diario</b><br>Dados registros del día,<br>Cuando el administrador consulta el resumen,<br>Entonces el sistema muestra citas por estado y avisos pendientes.</td>
    </tr>
  </tbody>
</table>

##### EP08 Landing page

<table>
  <caption>US23. Conocer la propuesta</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US23</td>
      <td>Visitante</td>
      <td>Media</td>
      <td>EP08</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Conocer la propuesta</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como visitante, deseo conocer qué ofrece ACTPet, para decidir si sirve a mi clínica.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Propuesta de valor</b><br>Dado un visitante en el landing page,<br>Cuando recorre el contenido,<br>Entonces encuentra el problema que resuelve, sus funciones por rol y que es gratuito y open source.<br><br><b>Escenario 2: Distintos dispositivos</b><br>Dado un visitante con teléfono o computadora,<br>Cuando ingresa al sitio,<br>Entonces puede leer todo el contenido.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>US24. Acceder a ACTPet</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US24</td>
      <td>Visitante</td>
      <td>Media</td>
      <td>EP08</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Acceder a ACTPet</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como visitante, deseo acceder a la aplicación y al código, para probar la solución.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Acceso a la aplicación</b><br>Dado un visitante en el landing page,<br>Cuando elige comenzar,<br>Entonces llega al registro o inicio de sesión.<br><br><b>Escenario 2: Acceso al repositorio</b><br>Dado un visitante interesado en el código,<br>Cuando elige ver el proyecto,<br>Entonces llega al repositorio público y a su guía de instalación.</td>
    </tr>
  </tbody>
</table>

##### EP09 Servicios RESTful

<table>
  <caption>TS01. Servicio de autenticación</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TS01</td>
      <td>Developer</td>
      <td>Alta</td>
      <td>EP09</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Servicio de autenticación</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como desarrollador, deseo endpoints de autenticación, para identificar al usuario, su clínica y sus roles.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Inicio correcto</b><br>Dadas credenciales válidas,<br>Cuando se envía POST /api/v1/authentication/sign-in,<br>Entonces responde 200 OK con un token.<br><br><b>Escenario 2: Credenciales inválidas</b><br>Dadas credenciales incorrectas,<br>Cuando se envía la solicitud,<br>Entonces responde 401 Unauthorized.<br><br><b>Escenario 3: Sin permiso</b><br>Dado un token cuyo rol no permite la operación,<br>Cuando se solicita el recurso,<br>Entonces responde 403 Forbidden.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>TS02. Servicio de pacientes</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TS02</td>
      <td>Developer</td>
      <td>Alta</td>
      <td>EP09</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Servicio de pacientes</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como desarrollador, deseo endpoints de dueños y pacientes, para registrarlos y buscarlos.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Creación</b><br>Dados datos válidos,<br>Cuando se envía POST /api/v1/patients,<br>Entonces responde 201 Created con el paciente.<br><br><b>Escenario 2: Búsqueda aislada por clínica</b><br>Dados pacientes de dos clínicas,<br>Cuando se envía GET /api/v1/patients?name=valor,<br>Entonces responde 200 OK solo con los de la clínica del usuario.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>TS03. Servicio de citas</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TS03</td>
      <td>Developer</td>
      <td>Alta</td>
      <td>EP09</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Servicio de citas</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como desarrollador, deseo endpoints de citas, para gestionar la agenda.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Creación</b><br>Dado un horario disponible,<br>Cuando se envía POST /api/v1/appointments,<br>Entonces responde 201 Created.<br><br><b>Escenario 2: Cruce</b><br>Dado un horario ocupado,<br>Cuando se envía la solicitud,<br>Entonces responde 409 Conflict.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>TS04. Servicio de historia clínica y vacunas</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TS04</td>
      <td>Developer</td>
      <td>Alta</td>
      <td>EP09</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Servicio de historia clínica y vacunas</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como desarrollador, deseo endpoints de atenciones y vacunas, para gestionar la información clínica.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Registro</b><br>Dado un veterinario autenticado y datos válidos,<br>Cuando se envía POST /api/v1/patients/{patientId}/medical-records,<br>Entonces responde 201 Created.<br><br><b>Escenario 2: Paciente inexistente</b><br>Dado un identificador que no existe,<br>Cuando se envía GET /api/v1/patients/{patientId}/vaccinations,<br>Entonces responde 404 Not Found.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>TS05. Servicio de inventario</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TS05</td>
      <td>Developer</td>
      <td>Baja</td>
      <td>EP09</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Servicio de inventario</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como desarrollador, deseo endpoints de inventario, para registrar productos y movimientos.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Movimiento válido</b><br>Dado un producto con existencias,<br>Cuando se envía POST /api/v1/products/{productId}/movements,<br>Entonces responde 201 Created y actualiza la cantidad.<br><br><b>Escenario 2: Stock insuficiente</b><br>Dada una salida mayor a la existencia,<br>Cuando se envía la solicitud,<br>Entonces responde 409 Conflict.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>TS06. Despliegue autoalojado</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TS06</td>
      <td>Developer</td>
      <td>Media</td>
      <td>EP09</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Despliegue autoalojado</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como desarrollador, deseo una configuración de despliegue documentada, para que una clínica o colaborador aloje su propia instancia.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Instalación desde cero</b><br>Dado un equipo con los requisitos indicados,<br>Cuando sigue la guía del repositorio,<br>Entonces la aplicación y la base de datos quedan operativas.</td>
    </tr>
  </tbody>
</table>

##### EP10 Investigación técnica

<table>
  <caption>SP01. Investigar la generación de recordatorios</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SP01</td>
      <td>Developer</td>
      <td>Alta</td>
      <td>EP10</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Investigar la generación de recordatorios</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como equipo de desarrollo, deseo evaluar cómo generar recordatorios en hosting gratuito, para elegir una alternativa confiable.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Alternativas</b><br>Dado un servidor que se suspende por inactividad,<br>Cuando se comparan y prueban al menos dos alternativas en un máximo de 8 horas,<br>Entonces se documenta la elegida, sus límites y sus riesgos.</td>
    </tr>
  </tbody>
</table>

<table>
  <caption>SP02. Investigar el aislamiento de datos entre clínicas</caption>
  <thead>
    <tr>
      <th>Story ID</th>
      <th>User</th>
      <th>Priority</th>
      <th>Epic</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>SP02</td>
      <td>Developer</td>
      <td>Alta</td>
      <td>EP10</td>
    </tr>
    <tr>
      <td><b>Title</b></td>
      <td colspan="3">Investigar el aislamiento de datos entre clínicas</td>
    </tr>
    <tr>
      <td><b>Description</b></td>
      <td colspan="3">Como equipo de desarrollo, deseo evaluar cómo separar los datos de cada clínica, para evitar accesos cruzados.</td>
    </tr>
    <tr>
      <td><b>Acceptance Criteria</b></td>
      <td colspan="3"><b>Escenario 1: Prototipo</b><br>Dadas dos clínicas con datos ficticios,<br>Cuando se prototipa el filtrado con Entity Framework Core en un máximo de 8 horas,<br>Entonces se documenta el enfoque y se comprueba que una clínica no accede a datos de la otra.</td>
    </tr>
  </tbody>
</table>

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
