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

**Organización visual y referencia previa**

La separación visual entre actores, eventos, problemas, preguntas y oportunidades toma como referencia el [Big Picture EventStorming de Vetalis, sección 2.4](https://github.com/1ASI0729-2610-10177-Animatik-Vetalis/Vetalis-Report/blob/feature/chapter02/docs/chapter-02.md#24-big-picture-eventstorming), proyecto anterior aportado por un integrante. Se adapta su organización al alcance documentado de ACTPet; Vetalis no se utiliza como evidencia de entrevistas, validación o requisitos del proyecto actual. Sus funciones de pagos, facturación, hospitalización, IoT y acceso de dueños quedan fuera de esta propuesta.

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
