# Capítulo I: Presentación

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

ACTDev es una startup orientada al desarrollo de soluciones tecnológicas para la gestión veterinaria. Su propósito es apoyar a las clínicas veterinarias en la organización de sus actividades y facilitar el trabajo de los profesionales y administradores responsables de su funcionamiento.

Su producto, ACTPet, es una solución de software como servicio (SaaS) enfocada en la gestión de clínicas veterinarias. La propuesta busca ofrecer un entorno digital que apoye las labores de gestión de estos establecimientos y contribuya a una administración organizada de sus operaciones.

ACTPet está dirigido a dos perfiles de usuarios: los veterinarios y los administradores de las clínicas veterinarias. El acceso al sistema se limita al personal de la clínica; no contempla un portal de acceso para pacientes ni para los propietarios de las mascotas.

**Misión**

Desarrollar soluciones tecnológicas que faciliten la gestión veterinaria y apoyen el trabajo de los veterinarios y administradores de las clínicas.

**Visión**

Convertirse en una startup de referencia en el desarrollo de soluciones digitales para la gestión veterinaria, mediante productos que respondan a las necesidades de los profesionales del sector.

**Propuesta de valor**

Ofrecer, a través de ACTPet, una solución SaaS especializada en gestión veterinaria, centrada en las necesidades del personal de las clínicas y en la organización de su trabajo cotidiano.

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

La gestión veterinaria comprende las tareas que sostienen la atención de un animal más allá del acto médico: programar citas, identificar al paciente y a su dueño, registrar la historia clínica y dar seguimiento a los tratamientos. El software que integra estas tareas se conoce en la literatura como PIMS (*Practice Information Management System*). Una revisión sobre informática veterinaria recoge una encuesta limitada de 2014 en la que el 80 % de los participantes ya usaba un PIMS, pero advierte que las historias de la mayoría de perros y gatos se guardan como texto libre, que los datos quedan aislados entre instituciones y consultorios privados, y que los formatos inconsistentes dificultan integrarlos (Lustgarten et al., 2020).

En el Perú, la demanda de estos servicios es amplia y crece. Según el INEI, el 64,0 % de los hogares tenía al menos una mascota en 2025: el 52,2 % tenía perros y el 33,0 %, gatos. Los hogares que gastaron en servicios veterinarios pasaron del 19,5 % en 2024 al 25,5 % en 2025, el mayor aumento entre los tipos de gasto analizados. En conjunto, los hogares destinaron a estos servicios S/ 33,2 millones al mes, un 10,7 % más que el año anterior (INEI, 2026b).

Simultáneamente, la comunicación digital ya es habitual en la población: en el cuarto trimestre de 2025, el 91,2 % de los usuarios de internet de 6 y más años lo empleó para comunicarse por correo, mensajería instantánea o redes sociales (INEI, 2026a). Lo que no siempre se digitalizó fue la administración de la veterinaria. Cinco tesis realizadas en clínicas de Lima, Carabayllo, Chimbote, Sullana y Abancay entre 2017 y 2024 encontraron citas o historias clínicas registradas a mano (Gordillo Silva y Talavera Pacheco, 2023; Herrera Vásquez, 2017; Reyes Solís, 2024; Ramos More y Torres Juárez, 2024; Farfán Saavedra y Aliaga Coronado, 2024). Cada estudio analiza un solo establecimiento, por lo que sus cifras no representan a todo el sector, pero describen el mismo problema en ciudades distintas.

Al analizar esta situación mediante la técnica de las 5 W's y 2 H's se identifican los siguientes elementos:

**Who (Quiénes):** El médico veterinario, cuya productividad disminuye cuando la historia clínica se extravía o tarda en encontrarse, y el dueño de la mascota, que percibe desinterés por la salud de su animal y pierde confianza en la clínica (Herrera Vásquez, 2017). También el personal de recepción, que programa las citas por teléfono o en persona (Ramos More y Torres Juárez, 2024). De forma indirecta, el problema alcanza al propietario del negocio, pues la falta de uso de la historia clínica se asocia con pérdida de tiempo y de clientes (Farfán Saavedra y Aliaga Coronado, 2024).

**What (Qué):** La problemática radica en la falta de un registro único, completo y disponible de la atención veterinaria. En la clínica María Auxiliadora, de Lima, las historias se archivaban en folios y gavetas desordenadas, con historias duplicadas, datos perdidos y letra ilegible. Además, la clínica no tenía un control conjunto de los pacientes de sus dos locales (Gordillo Silva y Talavera Pacheco, 2023). En Orejitas Vet, de Chimbote, también se duplicaban historias y se perdía el control de las vacunas, que se anotaban en cartillas (Reyes Solís, 2024).

**When (Cuándo):** Al programar una cita, cuando se forman filas de espera en la recepción (Ramos More y Torres Juárez, 2024), y al atender a un paciente que regresa, cuando se debe buscar su historia o volver a ingresar sus datos y los de su dueño (Reyes Solís, 2024). Se repite con los cuidados periódicos: el 75,8 % de los hogares con perros de tres meses o más los vacuna cada año contra la rabia (INEI, 2026b), y cada dosis requiere un registro que pueda consultarse después.

**Where (Dónde):** En clínicas veterinarias del Perú, con casos documentados en Lima, Carabayllo, Chimbote, Sullana y Abancay. Operativamente, el problema reside en la recepción, donde las citas se anotan en un cuadernillo (Ramos More y Torres Juárez, 2024), y en el archivo físico, donde se guardan y buscan las historias clínicas (Gordillo Silva y Talavera Pacheco, 2023).

**Why (Por qué):** Porque las clínicas mantienen registros manuales y las herramientas disponibles presentan barreras. Un informe de mercado señala que los costos de licencia, equipos, implementación y capacitación pueden limitar la adopción de este software, sobre todo en establecimientos pequeños (Stratistics Market Research Consulting, 2026). El código abierto no siempre elimina esa barrera: OpenVPMS se descarga gratis, pero su uso en una veterinaria exige una suscripción anual (OpenVPMS, s. f.). OpenVPM sí se publica con licencia libre AGPLv3, pero su documentación está en inglés y advierte que el formato regional no implica una interfaz traducida (evangauer, s. f.).

**How (Cómo):** El dueño llama o acude a la clínica y el personal anota la cita en un cuadernillo, que puede perderse y es difícil de corregir (Ramos More y Torres Juárez, 2024). Los datos del paciente se toman a mano, se archivan en folios y se guardan en gavetas (Gordillo Silva y Talavera Pacheco, 2023). En la siguiente visita, el personal busca la historia. Si no la encuentra, ingresa otra vez la información, lo que genera duplicados (Reyes Solís, 2024), o la atención se retrasa y aumenta el riesgo de confusiones y decisiones equivocadas (Herrera Vásquez, 2017).

**How Much (Cuánto):** El problema se dimensiona con tres magnitudes:

- **La demanda.** El 25,5 % de los hogares peruanos gastó en servicios veterinarios en 2025, por un total de S/ 33,2 millones al mes (INEI, 2026b). La cifra mide el gasto en estos servicios, no cuántas clínicas trabajan con registros manuales.
- **El mercado del software veterinario.** El mercado mundial de software de gestión para veterinarias se estima en USD 0,9 mil millones en 2026 y se proyecta en USD 1,9 mil millones hacia 2034, con una tasa de crecimiento anual compuesta de 10,1 % (Stratistics Market Research Consulting, 2026). Es la estimación de un solo proveedor y no mide el mercado peruano.
- **El costo operativo del registro manual.** Los estudios midieron estos indicadores antes y después de implementar un sistema web:

| Clínica | Indicador | Con registro manual | Con sistema web |
| --- | --- | --- | --- |
| María Auxiliadora, Lima (Gordillo Silva y Talavera Pacheco, 2023) | Parte del tiempo de atención dedicada a buscar la historia clínica | 36,17 % | 11,00 % |
| María Auxiliadora, Lima (Gordillo Silva y Talavera Pacheco, 2023) | Tasa de pérdida de información de historias clínicas | 46,01 % | 11,33 % |
| Mascotas Club, Carabayllo (Herrera Vásquez, 2017) | Eficacia en la búsqueda de historias clínicas | 60,85 % | 99,28 % |
| Bamby Vet, Sullana (Ramos More y Torres Juárez, 2024) | Tiempo promedio de registro de una cita | Valor de referencia | 83,14 % menos |

De este análisis se desprende que el problema no es la falta de demanda ni la ausencia de software veterinario, sino la falta de un registro centralizado que una veterinaria peruana pueda adoptar y sostener con sus propios recursos. Dicho vacío produce tres consecuencias concretas: el tiempo de atención que se pierde buscando información, que en una clínica de Lima superó la tercera parte del total; la pérdida o duplicación de historias clínicas, que expone al veterinario a decidir con datos incompletos; y la desconfianza del dueño, que no percibe un control adecuado de la salud de su mascota. Frente a ello, ACTPet se plantea como un software open source de gestión veterinaria que cada establecimiento pueda usar y adaptar sin depender de una licencia costosa.

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

El estado actual de la gestión de clínicas veterinarias en el Perú se ha centrado principalmente en registrar citas e historias clínicas a mano, en cuadernillos, folios y cartillas, como muestran los casos documentados en Lima, Carabayllo, Chimbote, Sullana y Abancay.

Lo que los productos y servicios existentes no logran resolver es la necesidad de un registro único, completo y disponible que una clínica pequeña pueda adoptar y sostener con sus propios recursos, debido a los costos de licencia, implementación y capacitación, y a que algunas alternativas abiertas exigen una suscripción o tienen su documentación en inglés.

Nuestro producto, ACTPet, abordará esta brecha mediante una solución SaaS en español que centralice las citas, los datos del paciente y de su dueño, las historias clínicas y el control de vacunas.

Nuestro enfoque inicial serán los veterinarios y administradores de clínicas veterinarias pequeñas del Perú que aún trabajan con registros manuales.

Sabremos que hemos tenido éxito cuando veamos que al menos el 80 % de las atenciones se registra en ACTPet y no en papel, los veterinarios encuentran la historia de un paciente que regresa en menos de 30 segundos y los administradores consultan la agenda en ACTPet cada día laborable.

#### 1.2.2.2. Lean UX Assumptions

A partir del análisis del dominio del problema se enuncian las creencias que sostienen la propuesta, agrupadas en los cinco tipos de assumptions del Lean UX Process. Cada una es una afirmación que el equipo da por cierta sin haberla comprobado todavía y que, por tanto, debe validarse a lo largo del proyecto.

**Business Assumptions**

1. Existe un número suficiente de clínicas veterinarias pequeñas en el Perú que todavía registran citas e historias clínicas a mano y que estarían dispuestas a cambiar de método.
2. Además de las plataformas comerciales presentes en el mercado peruano (como muvets, VetPraxis, OkVet o QVET), una parte de las clínicas veterinarias pequeñas continúa utilizando cuadernillos, folios físicos, cartillas de vacunas y hojas de cálculo como sustitutos cotidianos.
3. El administrador y el veterinario deciden juntos si la clínica adopta la herramienta, de modo que ACTPet debe demostrar su valor tanto en la gestión como en la consulta.
4. Ofrecer ACTPet como software de código abierto, gratuito y en español elimina las barreras de licencia e idioma que limitan la adopción de otras alternativas.
5. Los servicios de hosting gratuitos bastan para publicar y operar ACTPet durante el proyecto, y sus límites de uso y almacenamiento no impiden el trabajo de una clínica pequeña.
6. Al ser un proyecto de código abierto, una clínica o un colaborador puede alojar su propia instancia si necesita más capacidad que la del hosting gratuito.
7. Limitar el acceso al personal de la clínica, sin un portal para los dueños de las mascotas, simplifica el producto sin restarle valor en su primera versión.
8. El equipo cuenta con las capacidades técnicas y el tiempo necesarios para construir y sostener la aplicación y la landing page dentro del ciclo académico.

**Business Outcome Assumptions**

El proyecto no contará con clínicas piloto, por lo que estas metas se comprobarán en pruebas del producto con datos ficticios. Los valores de referencia provienen de los estudios citados en la sección [1.2.1](#121-antecedentes-y-problemática). Las metas de uso real del Problem Statement, como registrar el 80 % de las atenciones en ACTPet, solo podrán medirse cuando una clínica adopte la herramienta.

1. El recorrido completo de una atención, desde la cita hasta la siguiente visita, puede realizarse en ACTPet sin recurrir a un registro en papel.
2. La historia de un paciente que regresa se encuentra en menos de 30 segundos. Como referencia, en una clínica de Lima la búsqueda manual consumía el 36,17 % del tiempo de atención (Gordillo Silva y Talavera Pacheco, 2023).
3. El 100 % de las historias registradas en las pruebas puede localizarse con el buscador. Como referencia, la eficacia de la búsqueda manual en una clínica de Carabayllo era de 60,85 % (Herrera Vásquez, 2017).
4. El sistema advierte cuando se intenta registrar por segunda vez al mismo paciente, cuando hoy la ficha que no se encuentra obliga a ingresar de nuevo sus datos (Reyes Solís, 2024).
5. Toda cita o vacuna próxima de las pruebas genera su recordatorio para el personal en la fecha prevista.
6. Todo producto que llega a su nivel mínimo en el inventario genera un aviso antes de agotarse.

**User Assumptions**

1. Los usuarios que interactúan con el sistema son tres: el médico veterinario, el administrador de la clínica y el personal de recepción, descritos en la sección [1.3. Segmentos objetivo](#13-segmentos-objetivo).
2. El administrador y el veterinario comparten la decisión de adoptar la herramienta; el personal de recepción no la elige, pero la usa durante toda la jornada.
3. En las clínicas más pequeñas, una misma persona cumple dos o tres de estos papeles y necesita pasar de la agenda a la historia clínica sin cambiar de herramienta.
4. Los tres usan el teléfono y la mensajería con soltura, pero no todos han trabajado antes con un software de gestión veterinaria.
5. Los tres abandonarían una herramienta que les tome más tiempo que escribir en papel mientras atienden.
6. Los dueños de las mascotas seguirán comunicándose con la clínica por los canales que ya usan, sin necesidad de entrar a ACTPet.

**User Outcome and Benefit Assumptions**

1. El veterinario quiere conocer los antecedentes, tratamientos y vacunas del paciente antes de decidir, sin depender de una ficha extraviada o ilegible.
2. El veterinario quiere dedicar a la atención el tiempo que hoy pierde buscando o volviendo a escribir información.
3. El veterinario quiere que lo que registra quede disponible para la siguiente visita, aunque la atienda otro colega.
4. El administrador quiere tener una visión conjunta de la actividad de la clínica, sin reunir datos de varios cuadernillos.
5. El administrador quiere saber qué vacunas, medicamentos e insumos quedan, y cuáles están por agotarse o vencer, antes de que falten en una atención.
6. El personal de recepción quiere programar, reprogramar y cancelar citas sin tachar un cuadernillo ni hacer esperar a quien está en el mostrador.
7. El personal de recepción quiere saber a qué dueños debe contactar por una cita o una vacuna próxima, sin revisar las fichas una por una.
8. Los tres quieren transmitir al dueño que la clínica lleva un control ordenado de la salud de su mascota.

**Feature Assumptions**

- **F1.** Una agenda digital que permita programar, reprogramar y cancelar citas sustituye el cuadernillo de la recepción y evita que se pierda el registro.
- **F2.** Un registro único que vincule a cada mascota con su dueño evita volver a ingresar los datos y crear fichas duplicadas.
- **F3.** Una historia clínica digital, ordenada por fecha y con campos definidos, permite al veterinario conocer los antecedentes sin descifrar anotaciones a mano.
- **F4.** Un buscador por nombre de la mascota o de su dueño permite encontrar la historia de un paciente que regresa en menos de 30 segundos.
- **F5.** Un control de vacunas que muestre las dosis aplicadas y las próximas fechas sustituye la cartilla como única fuente de información de la clínica.
- **F6.** Un acceso diferenciado para veterinarios, administradores y personal de recepción muestra a cada uno lo que necesita para su trabajo y protege la información clínica.
- **F7.** Un sistema de recordatorios que avise al personal sobre citas y vacunas próximas evita que el seguimiento dependa de la memoria o de revisar fichas.
- **F8.** Un inventario de vacunas, medicamentos e insumos, con avisos de nivel mínimo y de vencimiento, ayuda al administrador a reponerlos a tiempo.
- **F9.** Un panel de recepción que registre la llegada de cada paciente y muestre su estado (en espera, en atención o atendido) ordena la espera y avisa al veterinario quién sigue.
- **F10.** Una lista diaria de contactos, donde recepción marque qué citas se confirmaron, reprogramaron o cancelaron, permite aprovechar los horarios que quedan libres.

#### 1.2.2.3. Lean UX Hypothesis Statements

A partir del Lean UX Process se formula un hypothesis statement por cada feature assumption enunciada en la sección [1.2.2.2](#1222-lean-ux-assumptions). Cada hipótesis sigue la plantilla de Gothelf (2024) y vincula un resultado de negocio, las personas que lo hacen posible, el beneficio que obtienen y la funcionalidad que lo habilita.

Como el proyecto no contará con clínicas piloto, los resultados se comprobarán en pruebas del producto con datos ficticios. El sustento de cada hipótesis resume la evidencia que la respalda, pero no la da por demostrada: los estudios peruanos citados analizan casos locales y sus cifras no representan a todo el sector.

**Hypothesis Statement 01 (a partir de F1)**

- **Creemos que lograremos** que el recorrido de una cita, desde que se programa hasta que se atiende, se complete en ACTPet sin recurrir a un cuadernillo.
- **Si** el personal de recepción
- **Alcanza** programar, reprogramar y cancelar citas sin tachar anotaciones ni hacer esperar a quien está en el mostrador
- **Con** la agenda digital de citas.

*Sustento:* En la clínica Bamby Vet, de Sullana, las citas se anotaban en un cuadernillo que podía perderse y era difícil de corregir. Con una aplicación web, el tiempo promedio de registro de una cita se redujo en 83,14 % (Ramos More y Torres Juárez, 2024).

**Hypothesis Statement 02 (a partir de F2)**

- **Creemos que lograremos** que el sistema advierta todo intento de registrar por segunda vez a un mismo paciente durante las pruebas.
- **Si** el personal de recepción y los veterinarios
- **Alcanzan** reconocer a un paciente que regresa sin volver a pedir ni escribir sus datos y los de su dueño
- **Con** el registro único que vincula a cada mascota con su dueño.

*Sustento:* En Orejitas Vet, de Chimbote, la historia que no se encontraba obligaba a ingresar otra vez la información y generaba duplicados (Reyes Solís, 2024).

**Hypothesis Statement 03 (a partir de F3)**

- **Creemos que lograremos** que toda atención registrada en las pruebas quede completa y pueda consultarse en la visita siguiente, sin recurrir a una ficha en papel.
- **Si** los médicos veterinarios
- **Alcanzan** conocer los antecedentes y tratamientos del paciente antes de decidir, aunque lo haya atendido otro colega
- **Con** la historia clínica digital, ordenada por fecha y con campos definidos.

*Sustento:* En la clínica María Auxiliadora, de Lima, la tasa de pérdida de información de las historias clínicas pasó de 46,01 % a 11,33 % con un sistema web (Gordillo Silva y Talavera Pacheco, 2023).

**Hypothesis Statement 04 (a partir de F4)**

- **Creemos que lograremos** que la historia de un paciente que regresa se encuentre en menos de 30 segundos y que el 100 % de las historias registradas en las pruebas pueda localizarse.
- **Si** los médicos veterinarios
- **Alcanzan** dedicar a la atención el tiempo que hoy pierden buscando fichas
- **Con** el buscador por nombre de la mascota o de su dueño.

*Sustento:* Con un sistema web, la búsqueda de la historia pasó de ocupar el 36,17 % del tiempo de atención al 11,00 % en una clínica de Lima (Gordillo Silva y Talavera Pacheco, 2023), y la eficacia de la búsqueda subió de 60,85 % a 99,28 % en otra de Carabayllo (Herrera Vásquez, 2017). El límite de 30 segundos es una meta del equipo, no un valor tomado de estos estudios.

**Hypothesis Statement 05 (a partir de F5)**

- **Creemos que lograremos** que las dosis aplicadas y la próxima fecha de vacunación de cada paciente de las pruebas puedan consultarse en ACTPet sin depender de la cartilla.
- **Si** los médicos veterinarios
- **Alcanzan** saber qué vacunas tiene el paciente y cuáles le corresponden, aunque el dueño no lleve la cartilla
- **Con** el control de vacunas con dosis aplicadas y próximas fechas.

*Sustento:* En Orejitas Vet se perdía el control de las vacunas, que se anotaban en cartillas (Reyes Solís, 2024). Es un registro de uso frecuente: el 75,8 % de los hogares con perros de tres meses o más los vacuna cada año contra la rabia (INEI, 2026b).

**Hypothesis Statement 06 (a partir de F6)**

- **Creemos que lograremos** que, en las pruebas, ningún usuario acceda a información o acciones que no corresponden a su función.
- **Si** los veterinarios, los administradores y el personal de recepción
- **Alcanzan** encontrar solo lo que necesitan para su trabajo, con la información clínica y los datos de los dueños protegidos
- **Con** el acceso diferenciado por tipo de usuario.

*Sustento:* La Ley N.° 29733 obliga al titular de un banco de datos personales a adoptar medidas técnicas, organizativas y legales para garantizar su seguridad (Congreso de la República del Perú, 2011, art. 9). Su reglamento exige que los sistemas que tratan estos datos cuenten con control de acceso (Ministerio de Justicia y Derechos Humanos, 2024, art. 46). La norma respalda la necesidad de la función; que además facilite el trabajo diario es un supuesto del equipo.

**Hypothesis Statement 07 (a partir de F7)**

- **Creemos que lograremos** que toda cita o vacuna próxima de las pruebas genere su recordatorio para el personal en la fecha prevista.
- **Si** los miembros del personal de recepción
- **Alcanzan** saber a qué dueños deben contactar sin revisar las fichas una por una ni depender de la memoria
- **Con** el sistema de recordatorios de citas y vacunas próximas.

*Sustento:* En la atención médica de personas, una revisión de siete estudios con 5841 participantes encontró que los recordatorios por mensaje de texto aumentan la asistencia frente a no enviar ninguno (RR 1,14; IC del 95 %: 1,03 a 1,26) (Gurol-Urganci et al., 2013). En veterinaria, un estudio canadiense halló que el 40 % de los clientes acudió tras recibir un aviso y que los de vacunación obtenían cerca de tres veces menos respuesta que los demás (Adams et al., 2006). El recordatorio ayuda, pero no asegura la visita.

**Hypothesis Statement 08 (a partir de F8)**

- **Creemos que lograremos** que todo producto de las pruebas que llegue a su nivel mínimo o se acerque a su vencimiento genere un aviso antes de agotarse o caducar.
- **Si** los administradores de la clínica
- **Alcanzan** reponer a tiempo las vacunas, los medicamentos y los insumos, antes de que falten en una atención
- **Con** el inventario con avisos de nivel mínimo y de vencimiento.

*Sustento:* En una encuesta a 63 comerciantes de veterinarias de Juliaca, el control de inventarios resultó de nivel medio en el 50,8 % de los casos y bajo en el 27,0 %; solo el 22,2 % alcanzó un nivel alto (Rodriguez Fernandez, 2025). El estudio no midió el efecto de los avisos automáticos, que queda por validar.

**Hypothesis Statement 09 (a partir de F9)**

- **Creemos que lograremos** que el estado de cada paciente que llega a la clínica pueda seguirse en ACTPet durante toda su visita, desde la espera hasta el fin de la atención.
- **Si** el personal de recepción y los veterinarios
- **Alcanzan** saber quién espera, quién está en consulta y quién sigue, sin interrumpirse para preguntarlo
- **Con** el panel de recepción con los estados en espera, en atención y atendido.

*Sustento:* En Bamby Vet, la programación de citas por teléfono o en persona generaba extensas filas de espera (Ramos More y Torres Juárez, 2024). No se encontraron estudios que midan el efecto de un panel de este tipo en clínicas veterinarias, por lo que su beneficio es un supuesto del equipo.

**Hypothesis Statement 10 (a partir de F10)**

- **Creemos que lograremos** que todo horario liberado por una cancelación o reprogramación en las pruebas vuelva a quedar disponible en la agenda.
- **Si** los miembros del personal de recepción
- **Alcanzan** conocer con anticipación qué citas se mantienen y ofrecer a otro paciente los horarios que quedan libres
- **Con** la lista diaria de contactos, donde se marca cada cita como confirmada, reprogramada o cancelada.

*Sustento:* La revisión citada en la hipótesis 07 encontró también que los recordatorios por mensaje de texto y por llamada logran una asistencia similar (RR 0,99; IC del 95 %: 0,95 a 1,02) (Gurol-Urganci et al., 2013), por lo que recepción puede contactar al dueño por el canal que ya usa. No mide cuántos horarios liberados vuelven a ocuparse, dato que solo se conocerá con el uso real.

#### 1.2.2.4. Lean UX Canvas

## 1.3. Segmentos objetivo

ACTPet se dirige a tres segmentos dentro de las clínicas veterinarias pequeñas del Perú que aún trabajan con registros manuales: el médico veterinario, el administrador de la clínica y el personal de recepción. Los perfiles se elaboraron con fuentes secundarias, sin entrevistas propias. Los estudios citados son en su mayoría de Lima y de muestras pequeñas, por lo que orientan cada perfil, pero no representan a todo el país. Las necesidades y actitudes descritas sin cita son supuestos del equipo.

**El médico veterinario**

Es el responsable de la atención clínica: evalúa al paciente, decide el tratamiento, aplica las vacunas y registra lo realizado. Su trabajo depende de conocer los antecedentes del animal, pero en las clínicas con registros manuales esa información puede estar extraviada, incompleta o ser ilegible. En ACTPet consulta y actualiza la historia clínica en cada atención, y de la calidad de su registro depende el valor de la herramienta para toda la clínica. Por eso comparte con el administrador la decisión de adoptarla.

Demográficamente, abarca a hombres y mujeres con título profesional que atienden animales de compañía. Una encuesta a 151 médicos veterinarios de Lima Metropolitana encontró una edad promedio de 33,0 años, en un rango de 24 a 65, y 7,1 años de ejercicio profesional en promedio. El 56,3 % eran mujeres, y el 21,8 % contaba además con la especialidad en animales de compañía (Hurtado et al., 2020). Se trata, por tanto, de un grupo mayoritariamente joven y con pocos años de ejercicio.

En lo psicográfico, se asume que valora la precisión y el bienestar del paciente por encima de las tareas administrativas. Su mayor frustración es perder tiempo de consulta buscando una ficha o reconstruyendo antecedentes. En una clínica de Carabayllo, el registro manual se asoció con extravíos, confusiones, decisiones equivocadas y demoras que reducían la productividad de los médicos (Herrera Vásquez, 2017). Le preocupa también que el dueño interprete ese desorden como falta de interés por su mascota.

A nivel tecnográfico, pertenece a una población habituada al teléfono: el 89,2 % de los usuarios de internet del país se conecta por celular, frente al 17,3 % que usa laptop y el 13,5 % que usa computadora (INEI, 2026a). Esa familiaridad no implica experiencia con software clínico. Necesita una herramienta en español que le permita encontrar una historia en segundos y registrar la atención con pocos pasos, sin interrumpir la consulta.

**El administrador de la clínica veterinaria**

Es quien mantiene la clínica en funcionamiento: supervisa la agenda, controla los insumos, coordina al personal y responde por la calidad del servicio. Puede ser el propietario, un encargado o el propio veterinario, sobre todo en los establecimientos más pequeños. Al definir cómo se organiza el trabajo, comparte con el veterinario la decisión de adoptar ACTPet.

Este segmento se describe por el negocio que dirige, pues no se encontraron estudios sobre la edad o el sexo de los administradores. Una encuesta a los propietarios o encargados de seis centros veterinarios formales de Ate, en Lima, muestra equipos reducidos, de uno a cinco trabajadores, y cinco de los seis centros con un solo médico veterinario. Todos funcionaban en locales alquilados, atendían de lunes a sábado y su jornada más frecuente era de 11,5 horas diarias (Castillo Ojeda, 2017).

En lo psicográfico, se asume que es práctico y cuidadoso con los gastos: adopta una herramienta si resuelve un problema visible y no añade costos ni trabajo. Sus principales molestias son las citas anotadas en un cuadernillo que puede perderse y es difícil de corregir (Ramos More y Torres Juárez, 2024), las fichas duplicadas y la falta de una visión conjunta de los pacientes. Le preocupa que las esperas y el desorden terminen alejando a los clientes.

A nivel tecnográfico, su punto de partida es el papel. Los seis centros encuestados en Ate guardaban sus historias clínicas en archivos físicos y solo uno usaba además un software veterinario; cinco de los seis controlaban sus ventas a mano (Castillo Ojeda, 2017). No busca un sistema corporativo complejo, sino una solución gratuita y en español, que pueda empezar a usar sin contratar personal técnico y que le permita ver en un mismo lugar la actividad del día y las existencias de vacunas, medicamentos e insumos.

**El personal de recepción**

Es el primer contacto del dueño con la clínica: responde llamadas, programa las citas, recibe a los pacientes y ubica sus registros. En la clínica Bamby Vet, de Sullana, esta labor se realizaba por teléfono o en persona y con un cuadernillo, lo que generaba extensas filas de espera (Ramos More y Torres Juárez, 2024). En ACTPet actúa como usuario final (*End User*) y es quien más tiempo pasa en la agenda. No decide la adopción, pero de su registro inicial depende que el veterinario y el administrador encuentren datos correctos.

Este segmento se describe por su función, pues no se encontraron estudios sobre la edad, el sexo o la formación de este personal en el Perú. Tampoco existe siempre como un puesto separado: en la encuesta de Ate, cinco de los seis centros contaban con un ayudante de veterinaria, pero dos funcionaban con un solo trabajador (Castillo Ojeda, 2017). En esos casos, el veterinario o el administrador asume la recepción.

En lo psicográfico, se asume que valora el orden y el buen trato, y que trabaja bajo presión cuando coinciden las llamadas con las personas que esperan. Su principal molestia es corregir citas en un cuadernillo, buscar fichas que no aparecen y volver a pedir al dueño datos que ya había entregado. Le preocupa recibir los reclamos por demoras que no puede controlar.

A nivel tecnográfico, se asume que maneja con soltura el teléfono y la mensajería, aunque su herramienta de trabajo siga siendo el papel. Necesita una pantalla clara con las citas del día, un registro rápido para pacientes nuevos y avisos sobre a quién contactar, sin acceso a información clínica que no requiere para su labor.
