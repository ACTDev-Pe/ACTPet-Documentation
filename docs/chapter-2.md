# Capítulo II: Requirements Development and Software Solution Design

## 2.1. Competidores

### 2.1.1. Análisis competitivo

### 2.1.2. Estrategias y tácticas frente a competidores

## 2.3.5. Big Picture EventStorming

El Big Picture EventStorming de ACTPet presenta una visión general de los hechos relevantes del negocio y su orden durante la atención veterinaria. El modelo parte del alcance inicial documentado en el capítulo I: centralizar las citas, los datos de las mascotas y sus propietarios, las historias clínicas y el control de vacunas para clínicas veterinarias pequeñas del Perú.

Este tablero es una propuesta inicial para validar con el equipo y con profesionales veterinarios. No representa resultados de un taller realizado ni establece todavía límites definitivos de arquitectura. Los recorridos, comandos y reglas que se detallan a continuación son hipótesis de funcionamiento para esa validación.

### Alcance y participantes

| Participante | Intervención en el proceso |
| --- | --- |
| Administrador de la clínica | Registra o actualiza los datos del propietario y la mascota, y gestiona la agenda. |
| Veterinario | Consulta los antecedentes y registra la atención clínica y las vacunas aplicadas. |
| Propietario de la mascota | Solicita atención y proporciona información por los canales de la clínica; no accede a ACTPet. |
| Mascota o paciente | Recibe la atención veterinaria; no es un usuario del sistema. |

El tablero representa el trabajo dentro de una clínica. Las operaciones deben conservar el contexto de la clínica correspondiente. El aislamiento entre clínicas, los permisos detallados y la administración del servicio SaaS requieren definición adicional. Cobros, inventario, pagos de suscripción e integraciones externas no forman parte de este recorrido inicial.

### Convenciones del tablero

| Elemento | Color | Significado |
| --- | --- | --- |
| Evento de dominio | Naranja | Hecho del negocio que ya ocurrió; se expresa en pasado. |
| Comando | Azul | Acción que un usuario solicita al sistema. |
| Actor | Amarillo | Persona que inicia una acción. |
| Política propuesta | Morado | Regla que condiciona una acción o enlaza etapas del proceso. |
| Hotspot | Rosa | Duda o decisión que debe resolverse con el equipo. |

Los eventos describen hechos del negocio, no pantallas, consultas a la base de datos ni mensajes técnicos. Las flechas indican el recorrido propuesto; no implican que todos los pasos sean automáticos.

### Recorrido general propuesto

```mermaid
flowchart LR
    A[Administrador] --> C1[Registrar propietario y mascota]
    C1 --> E1[Propietario registrado]
    E1 --> E2[Mascota registrada]
    E2 --> C2[Programar cita]
    C2 --> E3[Cita programada]
    E3 --> C3[Registrar llegada]
    C3 --> E4[Llegada registrada]
    E4 --> V[Veterinario]
    V --> C4[Iniciar atención]
    C4 --> E5[Atención iniciada]
    E5 --> C5[Registrar evaluación clínica]
    C5 --> E6[Evaluación clínica registrada]
    E6 --> P1{¿Se aplicó una vacuna?}
    P1 -->|Sí| C6[Registrar vacuna aplicada]
    C6 --> E7[Vacuna aplicada registrada]
    E7 --> C7[Finalizar atención]
    P1 -->|No| C7
    C7 --> E8[Atención finalizada]
    E8 --> P2[Antecedentes disponibles para una visita posterior]
    E3 --> C8[Reprogramar o cancelar cita]
    C8 --> E9[Cita reprogramada]
    C8 --> E10[Cita cancelada]
    H1[Hotspot: atención sin cita] -.-> C4
    H2[Hotspot: corrección de registros clínicos] -.-> E6
    classDef actor fill:#FEF08A,stroke:#854D0E,color:#111827
    classDef command fill:#BFDBFE,stroke:#1D4ED8,color:#111827
    classDef event fill:#FED7AA,stroke:#C2410C,color:#111827
    classDef policy fill:#E9D5FF,stroke:#7E22CE,color:#111827
    classDef hotspot fill:#FBCFE8,stroke:#BE185D,color:#111827
    class A,V actor
    class C1,C2,C3,C4,C5,C6,C7,C8 command
    class E1,E2,E3,E4,E5,E6,E7,E8,E9,E10 event
    class P1,P2 policy
    class H1,H2 hotspot
```

En una visita recurrente se recuperan los registros existentes del propietario y la mascota; no se repite su alta. El registro de una vacuna corresponde a una aplicación realizada y documentada por el veterinario. No todas las consultas incluyen vacunación y una cita puede cancelarse o reprogramarse antes de la atención.

### Eventos, comandos e información de apoyo

| Etapa | Actor propuesto | Comando | Evento resultante | Información necesaria |
| --- | --- | --- | --- | --- |
| Identificación del propietario | Administrador | Registrar propietario | Propietario registrado | Datos de identificación y contacto. |
| Identificación del paciente | Administrador | Registrar mascota | Mascota registrada | Datos de la mascota y vínculo con su propietario. |
| Planificación | Administrador | Programar cita | Cita programada | Mascota, motivo, horario y veterinario disponible. |
| Cambio de horario | Administrador | Reprogramar cita | Cita reprogramada | Cita existente y nueva disponibilidad. |
| Cancelación | Administrador | Cancelar cita | Cita cancelada | Cita existente y motivo de cancelación. |
| Recepción | Administrador | Registrar llegada | Llegada registrada | Cita y mascota que se presenta a la clínica. |
| Apertura de atención | Veterinario | Iniciar atención | Atención iniciada | Identificación del paciente y antecedentes disponibles. |
| Evaluación | Veterinario | Registrar evaluación clínica | Evaluación clínica registrada | Motivo, hallazgos, diagnóstico y tratamiento cuando correspondan. |
| Vacunación | Veterinario | Registrar vacuna aplicada | Vacuna aplicada registrada | Mascota, vacuna, fecha de aplicación y profesional responsable. |
| Cierre | Veterinario | Finalizar atención | Atención finalizada | Registro de la evaluación y actuaciones realizadas. |

La historia clínica reúne los registros de las atenciones del paciente. Consultar antecedentes o visualizar la agenda son necesidades de lectura; no se incluyen como eventos de dominio porque, por sí solas, no cambian el estado del negocio.

### Reglas propuestas para validar

- Antes de registrar una mascota se revisa si ya existe en la clínica, para reducir duplicados sin depender únicamente de su nombre.
- Antes de programar o reprogramar una cita se verifica la disponibilidad del veterinario. El tratamiento de cruces de horario debe acordarse con la clínica.
- Una cita cancelada no continúa por el recorrido normal de llegada y atención.
- El veterinario identifica al paciente y consulta los antecedentes disponibles antes de registrar la evaluación.
- Una vacuna solo se registra como aplicada cuando el veterinario confirma su aplicación; programarla no equivale a aplicarla.
- Los datos de cada atención quedan vinculados al paciente y a la clínica, y disponibles para sus visitas posteriores.
- La modificación de información clínica debe preservar su trazabilidad; los permisos y el mecanismo de corrección quedan pendientes de definición.

### Hotspots y decisiones pendientes

| ID | Duda por resolver | Efecto sobre el modelo |
| --- | --- | --- |
| H1 | ¿Se admiten atenciones sin cita y urgencias? | Puede existir una entrada directa al proceso de atención. |
| H2 | ¿Quién puede corregir una atención finalizada y cómo se conserva la versión anterior? | Define permisos, trazabilidad y posibles eventos de corrección. |
| H3 | ¿Cómo se detectan mascotas o propietarios duplicados? | Define criterios de identificación y resolución de duplicados. |
| H4 | ¿Qué datos se exigen para registrar una vacuna y cómo se define la próxima dosis? | Completa el registro y permite evaluar un proceso de seguimiento. |
| H5 | ¿El administrador puede registrar llegadas y gestionar toda la agenda? | Confirma la distribución de responsabilidades entre los dos perfiles. |
| H6 | ¿Se gestionarán varias sedes de una misma clínica? | Afecta la disponibilidad de la agenda y el acceso a los antecedentes. |
| H7 | ¿ACTPet enviará recordatorios y mediante qué canal? | Determina si hay políticas automáticas e integraciones adicionales. |

### Resultado y continuidad

El recorrido permite reconocer tres agrupaciones funcionales preliminares: identificación de pacientes y propietarios, agenda y recepción, y atención clínica con vacunación. Estas agrupaciones sirven como insumo para Candidate Context Discovery (sección 2.5.1.1); todavía no equivalen a bounded contexts definitivos.

La siguiente validación debe revisar los eventos con veterinarios y administradores, resolver los hotspots y contrastar el recorrido con las User Stories y el Product Backlog. Los resultados alimentarán el Ubiquitous Language y el modelado de flujos entre contextos, manteniendo consistentes los términos mascota, paciente, propietario, cita y atención.

## 2.3.6. Ubiquitous Language

## 2.4. Requirements specification

### 2.4.1. User Stories

### 2.4.2. Impact Mapping

### 2.4.3. Product Backlog

## 2.5. Strategic-Level Domain-Driven Design

### 2.5.1. EventStorming

#### 2.5.1.1. Candidate Context Discovery

La propuesta parte de los eventos de la sección 2.3.5 y agrupa las decisiones que deben permanecer consistentes dentro de un mismo modelo. Los límites son candidatos para revisión del equipo; no presuponen microservicios, bases de datos separadas ni un taller ya realizado.

**Criterios de descubrimiento**

- Cohesión: reunir los datos y reglas necesarios para resolver una misma decisión de negocio.
- Lenguaje: distinguir el significado de un paciente identificado, una cita reservada y una atención realizada.
- Autoridad: cada contexto es responsable de modificar sus propios registros; otros contextos usan identificadores y contratos explícitos.
- Consistencia: mantener juntas las reglas que deben cumplirse en una misma operación.
- Alcance: priorizar pacientes, propietarios, agenda, historias clínicas y vacunas, conforme al capítulo I.

**Contextos candidatos**

| Código | Contexto | Responsabilidad y datos propios | Eventos del recorrido | Exclusiones |
| --- | --- | --- | --- | --- |
| CP | Pacientes y Propietarios | Mantener la identificación y contacto del propietario, la ficha de la mascota y el vínculo entre ambos dentro de la clínica. | Propietario registrado; Mascota registrada. | Horarios, diagnósticos, tratamientos y vacunas aplicadas. |
| AG | Agenda | Reservar horarios por veterinario, reprogramar o cancelar citas y registrar la llegada del paciente. | Cita programada; Cita reprogramada; Cita cancelada; Llegada registrada. | Modificar la identidad del paciente o el contenido de una atención clínica. |
| AC | Atención Clínica | Registrar la evaluación, las actuaciones y las vacunas aplicadas durante una atención, y conservar los antecedentes del paciente. | Atención iniciada; Evaluación clínica registrada; Vacuna aplicada registrada; Atención finalizada. | Gestionar horarios, contacto del propietario, cobros o inventario. |

Una mascota se identifica en CP mediante `patientId`. AG la referencia para reservar una cita; AC la referencia para registrar una atención. Los contextos pueden disponer de vistas de lectura de esos datos, pero no adquieren por ello autoridad para modificarlos.

**Justificación de los límites**

CP concentra el problema de la identificación y los duplicados. AG decide si un horario está disponible y qué ocurre con una reserva. AC decide si una atención puede finalizar y qué información integra el historial clínico. Una cita cancelada no equivale a una atención anulada y completar una atención no elimina la reserva original.

La vacunación permanece inicialmente dentro de AC porque documenta una actuación clínica sobre el mismo paciente, realizada por el mismo profesional y ligada a su historial. Separarla requeriría evidencia de procesos y reglas independientes, como campañas o gestión de esquemas preventivos, que todavía no se han acordado.

La identidad del usuario y su pertenencia a una clínica son capacidades de soporte transversales pendientes de diseño. No se modelan como usuarios los propietarios ni las mascotas. La facturación de la clínica, el inventario, las suscripciones SaaS y los recordatorios automáticos quedan fuera de estos tres candidatos.

```mermaid
flowchart LR
    CP["CP: Pacientes y Propietarios"] -->|Identificación del paciente| AG["AG: Agenda"]
    CP -->|Identificación del paciente| AC["AC: Atención Clínica"]
    AG -->|Llegada y referencia de cita| AC
    AC -->|Referencia de atención iniciada o finalizada| AG
```

Las flechas representan información requerida entre contextos. La sección 2.5.1.2 distingue consultas, comandos y eventos de integración; este esquema no fija todavía los patrones del Context Mapping.

**Decisiones que condicionan la validación**

| Decisión | Propuesta inicial | Validación necesaria |
| --- | --- | --- |
| Identificación | Usar identificadores propios por registro y conservar la clínica de pertenencia. | Acordar campos de identificación y resolución de duplicados; el nombre de la mascota no es único. |
| Recepción | Mantener la llegada dentro de AG por su vínculo con la cita. | Confirmar responsabilidades del administrador y atención sin cita. |
| Historia clínica | Construirla a partir de las atenciones del paciente en AC. | Acordar lectura, correcciones, conservación y permisos clínicos. |
| Sedes | No asumir una agenda global entre establecimientos. | Definir si una clínica podrá operar varias sedes. |
| Asignación de trabajo | Usar AC como propuesta para las secciones Domain Layer e Interface Layer. | El equipo debe confirmar el contexto y la numeración definitiva de 2.6.x. |

La propuesta alimenta Bounded Context Canvases y Context Mapping. Debe contrastarse con las historias de usuario cuando esas secciones estén desarrolladas.

#### 2.5.1.2. Domain Message Flows Modeling

Los flujos propuestos conectan CP (Pacientes y Propietarios), AG (Agenda) y AC (Atención Clínica), definidos en la sección 2.5.1.1. Se distinguen tres mensajes: consulta para obtener información, comando para solicitar una modificación y evento para informar un hecho confirmado. La interfaz del usuario invoca los casos de uso; los contextos no escriben directamente en los datos de otros contextos.

**Contratos de colaboración**

| Origen | Destino | Mensaje | Tipo | Resultado esperado |
| --- | --- | --- | --- | --- |
| AG | CP | Obtener paciente por clínica e identificador | Consulta | Confirmar que existe y obtener su identificación mínima antes de crear una cita. |
| Interfaz del administrador | AG | Programar, reprogramar o cancelar cita | Comando | Confirmar la operación o informar un conflicto de disponibilidad o de estado. |
| Interfaz del administrador | AG | Registrar llegada | Comando | Producir Llegada registrada para una cita válida. |
| AG | AC | Llegada registrada | Evento de integración candidato | Informar que el paciente puede aparecer en la lista de espera clínica; no abrir una atención automáticamente. |
| AC | CP | Obtener paciente por clínica e identificador | Consulta | Confirmar identidad y obtener los datos necesarios para identificar al paciente. |
| AC | AG | Obtener cita y llegada por clínica e identificador | Consulta | Verificar la correspondencia de mascota, veterinario y estado antes de iniciar una atención con cita. |
| Interfaz del veterinario | AC | Iniciar atención | Comando | Crear una atención válida y producir Atención iniciada. |
| AC | AG | Atención iniciada | Evento de integración candidato | Actualizar una vista del avance de la cita sin cambiar la reserva ni el registro clínico. |
| Interfaz del veterinario | AC | Registrar evaluación o vacuna aplicada | Comando | Modificar únicamente la atención correspondiente y registrar el hecho clínico. |
| Interfaz del veterinario | AC | Finalizar atención | Comando | Validar las condiciones de cierre y producir Atención finalizada. |
| AC | AG | Atención finalizada | Evento de integración candidato | Reflejar en una vista de agenda que la atención vinculada terminó. |

El estado de atención mostrado en la agenda es una proyección del trabajo de AC, diferente del estado de la reserva que administra AG. Un evento de llegada no demuestra por sí solo que exista una consulta iniciada.

**Secuencia de una visita con cita**

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant UI as Interfaz ACTPet
    participant CP as Pacientes y Propietarios
    participant AG as Agenda
    participant AC as Atención Clínica
    actor Vet as Veterinario
    Admin->>UI: Programar cita para paciente existente
    UI->>AG: Programar cita
    AG->>CP: Consultar paciente de la clínica
    CP-->>AG: Identidad mínima del paciente
    AG->>AG: Validar y reservar horario de forma atómica
    AG-->>UI: Cita programada
    UI-->>Admin: Confirmación de cita
    Admin->>UI: Registrar llegada
    UI->>AG: Registrar llegada
    AG-->>UI: Llegada registrada
    AG-->>AC: Llegada registrada (integración propuesta)
    Vet->>UI: Iniciar atención
    UI->>AC: Iniciar atención con referencia a cita
    AC->>CP: Consultar identidad del paciente
    CP-->>AC: Paciente de la clínica
    AC->>AG: Consultar cita y llegada
    AG-->>AC: Datos y estado actuales
    AC->>AC: Validar referencias y registrar atención
    AC-->>UI: Atención iniciada
    AC-->>AG: Atención iniciada (integración propuesta)
    Vet->>UI: Registrar evaluación y actuaciones
    UI->>AC: Registrar evaluación clínica
    AC-->>UI: Evaluación clínica registrada
    opt Vacuna realmente aplicada
        UI->>AC: Registrar vacuna aplicada
        AC-->>UI: Vacuna aplicada registrada
    end
    Vet->>UI: Finalizar atención
    UI->>AC: Finalizar atención
    AC-->>UI: Atención finalizada
    AC-->>AG: Atención finalizada (integración propuesta)
    UI-->>Vet: Confirmación y acceso al registro
```

La secuencia describe el camino satisfactorio para un paciente existente. Una primera visita requiere registrar antes al propietario y a la mascota en CP. Las consultas internas pueden implementarse mediante contratos entre módulos; las flechas de integración no obligan a instalar un broker ni a separar el despliegue.

**Información de los mensajes**

| Mensaje | Datos mínimos propuestos |
| --- | --- |
| Consulta de paciente | Contexto de clínica verificado y `patientId`; respuesta con identidad mínima, sin copiar el historial clínico. |
| Llegada registrada | `eventId`, `eventType`, `schemaVersion`, `occurredAt`, `clinicId`, `appointmentId`, `patientId`, `veterinarianId` y `correlationId`. |
| Atención iniciada | Sobre del evento, `clinicId`, `encounterId`, `appointmentId`, `patientId` y `veterinarianId`. |
| Atención finalizada | Sobre del evento, `clinicId`, `encounterId`, `appointmentId`, `patientId` y versión del agregado. |

El sobre identifica el evento, su versión de contrato, su instante y la operación que lo originó. Las notificaciones a AG no incluyen diagnóstico, tratamiento ni datos de contacto del propietario. Las fechas técnicas se transportan con zona horaria y se presentan según la configuración de la clínica.

**Consistencia y situaciones alternativas**

- La disponibilidad se comprueba y se reserva dentro de una operación consistente de AG. Una consulta previa de la interfaz no evita dos reservas simultáneas.
- Si el paciente no existe o no pertenece a la clínica autorizada, el comando no continúa. Una falla al consultar CP no se interpreta como ausencia del paciente ni autoriza a duplicarlo.
- Registrar llegada dos veces no debe duplicar efectos. Iniciar la misma atención mediante un reintento debe devolver el resultado existente o un conflicto explícito, según el contrato acordado.
- Si se usa mensajería asíncrona, publicar después de confirmar el cambio exige un mecanismo fiable, como outbox, y consumidores idempotentes por `eventId`. La elección del transporte sigue pendiente.
- Las proyecciones rechazan duplicados y cambios antiguos mediante versiones. Una notificación tardía de inicio no debe hacer retroceder una atención ya finalizada.
- Un retraso al actualizar la agenda no invalida una atención clínica guardada. AC conserva la autoridad y la proyección se reintenta o reconcilia.
- Antes de iniciar la atención se vuelve a verificar la cita. La coordinación entre cancelación e inicio requiere acordar una regla de concurrencia; la consulta aislada no garantiza una transacción entre contextos.
- La atención sin cita, la reapertura y los recordatorios quedan como decisiones pendientes del EventStorming; no se activan implícitamente en estos flujos.

Este modelo aporta los mensajes y responsabilidades para revisar los contratos de cada contexto. Las decisiones de infraestructura, los endpoints definitivos y los mecanismos de autenticación se detallarán en sus secciones correspondientes.

#### 2.5.1.3. Bounded Context Canvases

### 2.5.2. Context Mapping

### 2.5.3. Software Architecture

#### 2.5.3.1. Software Architecture Context Level Diagrams

#### 2.5.3.2. Software Architecture Container Level Diagrams

#### 2.5.3.3. Software Architecture Deployment Diagrams

## 2.6. Tactical-Level Domain-Driven Design

### 2.6.x. Bounded Context: \<Bounded Context Name\>

#### 2.6.x.1. Domain Layer

**Estado de la propuesta.** Tras revisar los cuatro capítulos, el contexto de la sección 2.6.x continúa sin nombre ni numeración definitiva. Para avanzar el diseño se propone Atención Clínica (AC), identificado en la sección 2.5.1.1. Este contenido requiere ratificar el contexto con el equipo y no representa código implementado.

El dominio de AC registra las atenciones realizadas a una mascota y las vacunas aplicadas durante ellas. Referencia a la mascota, la clínica y el veterinario mediante identificadores; no contiene el modelo completo del propietario ni modifica las citas de AG.

**Modelo propuesto**

| Elemento | Tipo | Responsabilidad |
| --- | --- | --- |
| `ClinicalEncounter` | Raíz de agregado | Mantener una atención, sus referencias, su estado, la evaluación y las vacunas registradas. Es la entrada para modificar su contenido. |
| `ClinicalEvaluation` | Objeto de valor | Representar una versión de los datos de evaluación: motivo, hallazgos y diagnóstico o tratamiento cuando correspondan. Su sustitución en una atención abierta genera una nueva versión del agregado. |
| `VaccinationRecord` | Entidad dentro del agregado | Identificar una aplicación documentada con su vacuna, instante y profesional responsable. No representa inventario ni una dosis futura aplicada. |
| `EncounterId`, `ClinicId`, `PatientId`, `VeterinarianId`, `AppointmentId` | Objetos de valor | Evitar confundir referencias de distinto significado. La obligatoriedad de la cita queda sujeta a la decisión de admitir atenciones sin cita. |
| `EncounterStatus` | Estado del agregado | Distinguir `OPEN` y `FINALIZED` sin permitir transiciones arbitrarias. |
| `EncounterVersion` | Valor de concurrencia | Detectar modificaciones sobre una versión antigua y evitar sobrescrituras silenciosas. |
| `ClinicalEncounterRepository` | Puerto de persistencia | Recuperar y guardar agregados por clínica e identificador con control de versión. Su implementación corresponde a infraestructura. |

La historia clínica es la vista cronológica de las atenciones del paciente dentro de la clínica. No se propone un único agregado que crezca indefinidamente con todas sus visitas: cada atención conserva sus propias invariantes y versión.

**Operaciones e invariantes**

| Operación de dominio | Precondiciones propuestas | Resultado |
| --- | --- | --- |
| Iniciar atención | Identificadores válidos y referencias verificadas por el caso de uso. | Agregado `OPEN` y evento Atención iniciada. |
| Registrar evaluación | Atención abierta y contenido válido según el contrato de evaluación acordado. | Nueva evaluación y evento Evaluación clínica registrada. |
| Registrar vacuna aplicada | Atención abierta, identificador de registro no repetido, vacuna y aplicación identificadas. | Registro asociado a la atención y evento Vacuna aplicada registrada. |
| Finalizar atención | Atención abierta y evaluación registrada; los campos clínicos obligatorios deben acordarse antes de implementar. | Agregado `FINALIZED`, instante de cierre y evento Atención finalizada. |

- `clinicId`, `patientId` y la referencia original de cita permanecen estables durante la atención.
- Las vacunas pertenecen a la misma clínica y paciente que su atención; no reciben esos datos de forma independiente desde la interfaz.
- Una fecha de cierre no puede ser anterior al inicio. La captura retrospectiva de actuaciones requiere una política explícita.
- Una atención finalizada no acepta edición ordinaria. El diseño de correcciones debe conservar el registro anterior y la autoría; no se habilita reapertura ni borrado clínico en esta propuesta.
- El acceso autorizado y la existencia de referencias se verifican en los casos de uso antes de ejecutar la operación; las reglas internas del agregado se validan siempre en el dominio.
- Los conflictos de versión rechazan la escritura. El usuario debe recargar y revisar el registro antes de reenviar cambios.

```mermaid
stateDiagram-v2
    [*] --> OPEN: Atención iniciada
    OPEN --> OPEN: Evaluación clínica registrada
    OPEN --> OPEN: Vacuna aplicada registrada
    OPEN --> FINALIZED: Atención finalizada
    FINALIZED --> [*]
```

El nodo final representa el fin del recorrido ordinario, no la eliminación del registro. Los eventos se generan tras una operación válida y se publican externamente después de confirmar su persistencia, mediante el mecanismo que adopte infraestructura.

**Límites y validación pendiente**

El dominio no depende de HTTP, controladores, ORM, proveedores de identidad ni un broker. Los servicios de aplicación coordinan la consulta a CP y AG; el dominio conserva las reglas de la atención. Deben confirmarse el contexto asignado, la identidad del profesional responsable, los campos clínicos exigibles y las reglas de corrección, concurrencia y conservación antes de considerar el diseño definitivo.

#### 2.6.x.2. Interface Layer

Esta propuesta corresponde a Atención Clínica (AC), bajo la misma reserva de asignación y numeración indicada en Domain Layer. Define contratos de entrada y salida para revisar con el equipo; no afirma que exista una API implementada ni fija un framework.

**Responsabilidad de la interfaz**

Los controladores validan la estructura de las solicitudes, obtienen la identidad y la clínica autorizada, invocan los casos de uso y traducen sus resultados a respuestas. No implementan invariantes clínicas ni acceden directamente a tablas. Los objetos de transferencia no exponen entidades de persistencia ni permiten asignar libremente campos como estado, clínica, autor o versión interna.

**Contratos HTTP candidatos**

| Método y ruta propuesta | Perfil propuesto | Entrada | Resultado satisfactorio |
| --- | --- | --- | --- |
| `POST /api/v1/clinical-encounters` | Veterinario | `patientId` y `appointmentId`; clave de idempotencia en cabecera. | `201` con identificador, estado y versión de la nueva atención; `200` al repetir la misma solicitud ya completada. |
| `GET /api/v1/clinical-encounters/{encounterId}` | Veterinario | Identificador de atención. | `200` con detalle y versión actual. |
| `GET /api/v1/patients/{patientId}/clinical-history` | Veterinario | Paginación y filtros de fechas. | `200` con atenciones de la clínica y datos de paginación. |
| `PUT /api/v1/clinical-encounters/{encounterId}/evaluation` | Veterinario | Evaluación completa y versión esperada mediante `If-Match`. | `200` con evaluación actualizada y nueva versión. |
| `POST /api/v1/clinical-encounters/{encounterId}/vaccinations` | Veterinario | Vacuna, instante de aplicación y clave de idempotencia; versión esperada. | `201` con registro y nueva versión; mismo resultado lógico ante reintento idéntico. |
| `POST /api/v1/clinical-encounters/{encounterId}/finalization` | Veterinario | Versión esperada y clave de idempotencia. | `200` con estado final, instante de cierre y nueva versión. |

La clínica proviene del contexto autorizado del servidor, no de un `clinicId` arbitrario enviado en el cuerpo. Si un usuario puede pertenecer a varias clínicas, la selección debe validarse contra su pertenencia antes de procesar cualquier identificador. Una mascota o una cita de otra clínica no puede vincularse a la atención.

Los propietarios no tienen endpoints de autoservicio ni credenciales para entrar al sistema. El acceso del administrador a datos clínicos sensibles queda pendiente de una matriz de permisos aprobada; la propuesta limita la lectura clínica al veterinario y permite que la agenda muestre únicamente el avance operativo necesario.

**Datos y validación**

| Contrato | Campos propuestos | Validación |
| --- | --- | --- |
| Apertura | `patientId`, `appointmentId`. | Identificadores presentes y válidos; paciente, cita y profesional compatibles dentro de la clínica. |
| Evaluación | `reason`, `findings`, `diagnosis`, `treatment`. | Rechazar texto que exceda límites definidos por contrato; exigir los campos que ratifique el equipo y permitir ausencia de diagnóstico o tratamiento cuando corresponda. |
| Vacuna aplicada | `vaccine`, `administeredAt`. | Valores válidos y política temporal acordada; el profesional responsable proviene de la identidad autorizada o de una delegación clínica explícita. |
| Respuesta de atención | `id`, `patientId`, `appointmentId`, `status`, evaluación, registros de vacunas, fechas y versión. | No incluir secretos ni datos ajenos a la finalidad de la consulta. |
| Historial | Lista paginada de atenciones y cursor de continuación. | Orden estable por fecha e identificador, con tamaño máximo de página acordado. |

**Errores y concurrencia**

| Respuesta propuesta | Situación |
| --- | --- |
| `400` | JSON mal formado o estructura de solicitud inválida. |
| `401` | No hay una sesión válida. |
| `403` | El perfil no tiene permiso para esa operación. |
| `404` | Registro inexistente o fuera de la clínica autorizada, sin revelar su existencia en otro establecimiento. |
| `409` | Transición incompatible con el estado actual o reutilización de una clave de idempotencia con otro contenido. |
| `412` | La versión enviada mediante `If-Match` ya no corresponde a la actual. |
| `422` | Contenido comprensible que incumple una regla de negocio o referencias incompatibles. |
| `428` | Falta la versión requerida para una modificación. |
| `503` | Una dependencia necesaria no permite validar o completar la operación. |

La respuesta de error contiene `code`, un mensaje comprensible, errores por campo cuando proceda y `traceId`. No expone stack traces, SQL ni información clínica en registros de diagnóstico técnico.

Las respuestas de detalle incluyen una versión mediante `ETag`. Las modificaciones usan `If-Match` y una comprobación atómica al persistir. Para comandos con idempotencia, el servidor vincula clave, clínica, actor, operación y contenido: un reintento idéntico recupera el resultado sin duplicar una atención o una vacuna. La retención de claves se definirá antes de implementar.

**Integración y criterios de revisión**

Los adaptadores de consulta a CP y AG devuelven contratos mínimos de identificación y cita. Los eventos de integración de inicio y cierre usan el sobre de la sección 2.5.1.2 y omiten evaluación y tratamiento. Los consumidores, si existen, validan versión y origen del mensaje antes de delegar en un caso de uso.

La revisión del contrato debe verificar al menos: consulta y escritura entre clínicas rechazadas; permisos de administrador y veterinario; doble envío sin duplicados; escritura concurrente rechazada; edición de atención finalizada rechazada; historial paginado sin mezclar pacientes; errores de dependencia sin confirmaciones falsas. Son criterios para pruebas futuras, no resultados de pruebas ejecutadas.

#### 2.6.x.3. Application Layer

#### 2.6.x.4. Infrastructure Layer

#### 2.6.x.5. Bounded Context Software Architecture Component Level Diagrams

#### 2.6.x.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.x.6.1. Bounded Context Domain Layer Class Diagrams

##### 2.6.x.6.2. Bounded Context Database Design Diagram
