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
