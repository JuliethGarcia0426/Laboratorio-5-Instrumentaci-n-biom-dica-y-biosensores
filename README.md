# 🏥 Laboratorio 5 — Reconocimiento de la Máquina de Anestesia WATO EX-20
**Universidad Militar Nueva Granada**  
Ingeniería Biomédica · Instrumentación Biomédica y Biosensores · Semestre VII

---

## 📋 Tabla de Contenidos

- [Introducción](#introducción)
- [Objetivos](#objetivos)
- [Parte A — Preguntas de revisión bibliográfica](#parte-a--preguntas-de-revisión-bibliográfica)
- [Parte B — Preguntas sobre la práctica](#parte-b--preguntas-sobre-la-práctica)
- [Análisis de Resultados](#análisis-de-resultados)
- [Conclusiones](#conclusiones)
- [Preguntas para la Discusión](#preguntas-para-la-discusión)
- [Pregunta adicional — Bomba de infusión](#pregunta-adicional--bomba-de-infusión)
- [Bibliografía](#bibliografía)

---

## Introducción

Las máquinas de anestesia mantienen las funciones vitales del paciente en un estado equilibrado y estable de inconsciencia controlada. Sus principales funciones son proporcionar oxígeno y ventilación al paciente, así como mezclar diferentes gases anestésicos en las dosis adecuadas. El mayor riesgo clínico asociado a estos equipos es la administración de una dosis incorrecta: demasiado anestésico puede causar daño cerebral o paro cardíaco, mientras que muy poco permite que el paciente despierte durante la cirugía.

La llegada de las estaciones de anestesia modernas ha reducido considerablemente la probabilidad de errores en ventilación, anestesia y suministro de oxígeno. Las fallas que ocurren actualmente suelen estar relacionadas con el usuario. A pesar de su apariencia compleja, estas máquinas son esencialmente un conjunto de tuberías y sistemas de bombeo que suministran una mezcla de gases de forma cuidadosamente controlada.

Esta práctica permite al estudiante de Ingeniería Biomédica familiarizarse con la **máquina de anestesia WATO EX-20** de Mindray, desmitificando su complejidad y comprendiendo la importancia de cada uno de sus subsistemas.

---

## Objetivos

**General:** Familiarizar al estudiante con los componentes, funcionamiento y labores de mantenimiento de una máquina de anestesia.

**Específicos:**
- Identificar las partes principales de una máquina de anestesia WATO EX-20.
- Comprender el funcionamiento y modos de operación de la máquina de anestesia.
- Reconocer la relevancia de las labores de mantenimiento aplicadas a la máquina.

---

## Parte A — Preguntas de Revisión Bibliográfica

### A.1 ¿Cuántos y cuáles son los tipos de anestesia que comúnmente se aplican durante una cirugía?

Durante una cirugía se aplican principalmente **cuatro tipos** de anestesia:

**1. Anestesia General**  
Produce inconsciencia total en el paciente. Se administra por vía inhalada (gases anestésicos como sevoflurano o isoflurano) o intravenosa (propofol, ketamina). El paciente no siente dolor ni tiene conciencia durante el procedimiento. Requiere control continuo de la ventilación, frecuencia cardiaca, presión arterial y saturación de oxígeno. Es el tipo de anestesia que administra directamente la máquina de anestesia WATO EX-20.

**2. Anestesia Regional**  
Bloquea la sensibilidad de una región del cuerpo sin afectar la conciencia. El anestésico se inyecta cerca de nervios o plexos nerviosos específicos (ej., bloqueo de plexo braquial para cirugía de brazo). El paciente permanece despierto o levemente sedado.

**3. Anestesia Neuroaxial (Epidural y Espinal)**  
Es un subtipo de anestesia regional:
- **Espinal (raquídea):** El anestésico local se inyecta directamente en el líquido cefalorraquídeo. Actúa rápidamente y produce anestesia en la mitad inferior del cuerpo.
- **Epidural:** El anestésico se inyecta en el espacio epidural (fuera de la duramadre). El inicio es más lento y se puede mantener mediante catéter. Usada ampliamente en partos y cirugías abdominales.

**4. Anestesia Local**  
Bloquea la sensibilidad en un área pequeña y delimitada del cuerpo. Se infiltra directamente en el tejido a operar (lidocaína, bupivacaína). No afecta la conciencia ni los reflejos del paciente. Se usa para procedimientos menores como suturas, biopsias o extracciones dentales.

---

### A.2 ¿Con cuáles gases trabaja una máquina de anestesia y qué función cumple cada uno? ¿Cuáles se incorporan mediante sistema de alta presión?

La WATO EX-20 trabaja con **tres gases principales**:

| Gas | Símbolo | Función | Sistema de suministro |
|---|---|---|---|
| Oxígeno | O₂ | Gas portador esencial. Mantiene la oxigenación del paciente y es el vehículo que transporta el agente anestésico inhalado hacia el paciente. Cuenta con un sistema de flujo rápido (*flush*) para administración inmediata. | Tubería central hospitalaria **y** botella de alta presión |
| Óxido nitroso | N₂O | Agente anestésico y analgésico. Potencia el efecto de los agentes inhalados, lo que permite reducir las dosis necesarias de otros anestésicos. | Tubería central hospitalaria **y** botella de alta presión |
| Aire medicinal | Air | Diluyente del oxígeno. Permite ajustar la fracción inspirada de O₂ (FiO₂) cuando no se desea utilizar óxido nitroso. | Tubería central hospitalaria **y** botella de alta presión |

> **Gases que se incorporan mediante sistema de alta presión:** Los tres gases (O₂, N₂O y aire medicinal) pueden suministrarse tanto desde la red de tuberías hospitalarias como desde **botellas de alta presión** (cilindros). Las botellas actúan como respaldo cuando falla el suministro por tubería.

Adicionalmente, los **agentes anestésicos inhalados** (halotano, enflurano, isoflurano, sevoflurano o desflurano) se administran en forma de vapor a través del **vaporizador**, que los agrega al flujo de gas fresco en concentraciones controladas. Solo puede activarse un agente a la vez (sistema de interbloqueo).

---

### A.3 ¿Qué es el sistema de respiración y cuál es su función? ¿Qué partes podrían esterilizarse por autoclave?

**Definición y función:**  
El sistema de respiración es el circuito cerrado que conecta la máquina de anestesia con las vías aéreas del paciente. Su función es conducir la mezcla de gas fresco (O₂ + agente anestésico) hacia el paciente durante la inspiración, y recoger el gas espirado durante la espiración. El CO₂ exhalado es absorbido por el recipiente de absorbente de CO₂, permitiendo la recirculación del gas sin riesgo de hipercapnia. El sistema incluye válvulas unidireccionales inspiratoria y espiratoria, el fuelle, la bolsa de respiración manual, la válvula APL y el recipiente absorbente.

**Partes esterilizables por autoclave:**  
De acuerdo con la simbología del manual de operación de la WATO EX-20, las piezas marcadas con el símbolo correspondiente **sí pueden desinfectarse en autoclave**. En general, los componentes del sistema de respiración fabricados en materiales resistentes al calor (como las válvulas unidireccionales y la tubería de silicona reutilizable) son candidatos a esterilización por autoclave. Las piezas marcadas con el símbolo de **"No se puede desinfectar en autoclave"** deben limpiarse con métodos alternativos (desinfección química). Siempre se debe consultar la etiqueta de cada componente antes de esterilizarlo.

---

### A.4 ¿Cuántos y cuáles son los submenús del ventilador? ¿En qué consiste cada uno? ¿En cuál se puede activar la pausa inspiratoria?

La WATO EX-20 cuenta con **dos modos principales de ventilación mecánica** accesibles desde el menú `[Modo Vent >>]`:

**1. Modo VCV — Ventilación por Control de Volumen**  
Es el modo estándar. El ventilador suministra gas a flujo constante hasta alcanzar el volumen corriente (VC) preestablecido. La presión de vías aéreas resultante varía según la distensibilidad pulmonar y la resistencia de las vías del paciente.  
Parámetros ajustables:
- `[VC]` — Volumen corriente
- `[Frec]` — Frecuencia respiratoria
- `[I:E]` — Relación inspiración/espiración
- `[TIP:TI]` — Porcentaje de tiempo de pausa (estabilidad) inspiratoria respecto al tiempo inspiratorio
- `[Plimit]` — Límite de presión de vías aéreas
- `[PEEP]` — Presión positiva al final de la espiración

**2. Modo P — Ventilación por Control de Presión**  
El sistema suministra gas a presión constante (Pinsp) y el volumen corriente resultante varía en función de la distensibilidad y resistencia del paciente.  
Parámetros ajustables:
- `[Pinsp]` — Nivel de presión inspiratoria
- `[Frec]` — Frecuencia respiratoria
- `[I:E]` — Relación inspiración/espiración
- `[TIP:TI]` — Pausa inspiratoria *(habilitada en este modo)*
- `[Plimit]` — Límite de presión
- `[PEEP]` — Presión positiva al final de la espiración

> ⚠️ **La pausa inspiratoria (`TIP:TI`) puede activarse en el Modo P (control de presión).** En el modo VCV también está disponible como parámetro ajustable. En el modo P, la tecla de acceso rápido `[TIP:TI]` está habilitada, mientras que en VCV se encuentra disponible dentro de los parámetros configurables.

---

## Parte B — Preguntas sobre la Práctica

### B.1 Identificación y función de partes clave de la WATO EX-20

**a) Vaporizador**  
Se ubica en la parte frontal lateral del equipo, sobre el bloque de caudalímetros. Su función es convertir el agente anestésico líquido (halotano, enflurano, isoflurano, sevoflurano o desflurano) en vapor y mezclarlo con el flujo de gas fresco en una concentración controlada. El equipo puede soportar hasta dos vaporizadores simultáneamente, pero el sistema de interbloqueo garantiza que solo uno pueda estar activo a la vez. La concentración se ajusta girando el control del vaporizador.

**b) Válvula APL (Airway Pressure Limit — Límite de Presión de Vías Respiratorias)**  
Se encuentra en el panel frontal del sistema de respiración. Ajusta el límite máximo de presión del sistema de respiración durante la **ventilación manual**. Al girarla en sentido horario se aumenta el límite de presión; por encima de 30 cmH₂O se perciben clics de resistencia. Es fundamental para proteger los pulmones del paciente de barotrauma durante la ventilación con bolsa.

**c) Recipiente absorbente de CO₂**  
Ubicado en la parte inferior del sistema de respiración, es una unidad hermética desechable. Contiene un material absorbente (cal sodada o cal bariada) que capta el CO₂ exhalado por el paciente, permitiendo la reutilización del gas espirado en un circuito cerrado. Esto reduce el consumo de gases y agentes anestésicos. Su estado se monitorea mediante el cambio de color del absorbente: cuando cambia visiblemente de color, debe reemplazarse.

**d) Fuelle**  
Se encuentra en el interior del alojamiento del ventilador, en la parte posterior/lateral del equipo. Es el componente mecánico que el ventilador comprime para generar el flujo de gas hacia el paciente durante la inspiración mecánica. Su movimiento de expansión y compresión simula la acción del diafragma. El fuelle es visible a través de la cubierta transparente y su movimiento permite verificar visualmente que el ventilador está funcionando.

---

### B.2 Si el ventilador muestra "batería en uso" y el paciente está conectado, ¿qué acción debe ejecutarse?

Cuando aparece el mensaje **"batería en uso"**, significa que la máquina ha perdido el suministro de corriente alterna (CA) y está operando con las baterías internas. La capacidad de las baterías es limitada.

**Acción inmediata:** Conectar el equipo de anestesia a la fuente de alimentación de CA lo antes posible. El sistema cambiará automáticamente de la alimentación por baterías a la fuente de CA sin interrumpir el funcionamiento del equipo.

Si la capacidad de la batería desciende a un nivel crítico, el equipo activa una alarma de nivel alto y muestra el mensaje `[Voltaje de batería bajo]` en el área de alarmas técnicas. En ese caso, la reconexión a CA es urgente para garantizar la seguridad del paciente.

---

### B.3 ¿Con qué frecuencia debería reemplazarse el recipiente absorbente de CO₂?

El manual de la WATO EX-20 **no establece una frecuencia fija en horas o días**. En cambio, indica que el reemplazo debe hacerse con base en los siguientes criterios:

- **Cambio de color:** El indicador principal es el color del absorbente. Debe examinarse antes de cada uso, durante la cirugía y al finalizar cada caso. Si se detecta un cambio de color evidente, el absorbente debe reemplazarse de inmediato.
- **Secado:** Si el absorbente se seca completamente (por dejar los gases activos sin usar el sistema), puede liberar monóxido de carbono (CO) al exponerse a agentes anestésicos. En este caso también debe reemplazarse por seguridad.
- **Nota:** El absorbente puede recuperar parte de su color original cuando no está en uso, por lo que el color no es un indicador completamente confiable tras un período de reposo. Siempre consulte la etiqueta del fabricante del absorbente para interpretar correctamente los cambios de color.

---

### B.4 ¿Cuál es el procedimiento para verificar si hay fuga en el cilindro de alta presión?

El procedimiento para la **prueba de fugas del cilindro de O₂** (aplicable análogamente a N₂O y aire) es:

1. Poner el interruptor del sistema en la posición correspondiente y detener el suministro por tubería.
2. Apagar el caudalímetro de O₂ (flujo mínimo).
3. Abrir la válvula de la botella de O₂.
4. Registrar la presión actual de la botella.
5. Cerrar la válvula de la botella de O₂.
6. Esperar **un minuto** y registrar nuevamente la presión de la botella.

**Interpretación:**
- Si la presión disminuye **más de 5.000 kPa (725 psi)** → hay una fuga. Instale una nueva junta y repita el procedimiento.
- Para el cilindro de N₂O: una disminución de **más de 700 kPa (100 psi)** en un minuto indica fuga.
- Si la fuga persiste tras cambiar la junta, **no utilice el sistema de suministro por botellas**.

---

### B.5 ¿Influye el contar o no con el sensor de O₂ al hacer la prueba sobre el sistema de control de flujo?

**Sí, influye.** El manual de la WATO EX-20 describe dos procedimientos distintos para la prueba del sistema de control de flujo:

- **Sin sensor de O₂ (sección 6.6.1):** Se verifica la relación O₂/N₂O incrementando y disminuyendo los flujos en pasos predefinidos, comprobando que el sistema de conexión O₂-N₂O mantenga las proporciones correctas según la tabla de flujos. La verificación es puramente mecánica/visual mediante los caudalímetros.

- **Con sensor de O₂ (sección 6.6.2):** El procedimiento es el mismo, pero el sensor de O₂ debe estar **correctamente calibrado** antes de iniciar la prueba. Además, el manual advierte explícitamente que durante los pasos de ajuste de N₂O y O₂, el sensor debe mantenerse instalado y el sistema de conexión en su lugar. El sensor actúa como verificador adicional de la concentración real de oxígeno suministrada, añadiendo una capa de seguridad que detecta mezclas hipóxicas que el caudalímetro solo podría no evidenciar.

---

### B.6 ¿Para qué se requiere el sistema de presión negativa?

El sistema de **presión negativa** en una máquina de anestesia corresponde al **Sistema de Evacuación de Gases Anestésicos (AGSS — Anesthesia Gas Scavenging System)**. Su función es recolectar y eliminar los **gases residuales o de desecho** que salen del sistema de respiración (gases exhalados, exceso de flujo de gas fresco) para evitar su dispersión en el ambiente del quirófano.

La razón de su necesidad es proteger al personal de salud de la **exposición crónica a agentes anestésicos** (halogenados y N₂O), que puede causar efectos adversos como cefaleas, náuseas, hepatotoxicidad, nefrotoxicidad y riesgo reproductivo a largo plazo. El sistema AGSS usa una ligera presión negativa (succión) para captar estos gases y conducirlos hacia el exterior o un sistema de filtros.

El correcto funcionamiento del AGSS se verifica comprobando que el flotador del sistema supere la marca "MIN" cuando el sistema de eliminación de gases está encendido.

---

## Análisis de Resultados

### Análisis 1 — Fallas posibles en los subsistemas de la WATO EX-20

Los subsistemas de la máquina de anestesia pueden presentar diversas fallas:

**Sistema de suministro de gases (alta presión):**
- Fugas en conexiones de cilindros o tuberías (detectadas mediante caída de presión).
- Fallo del sistema de conexión O₂-N₂O que no mantiene la proporción mínima de O₂, generando mezclas hipóxicas.
- Alarmas de presión baja de gas (`[Presión baja gas imp]`) por agotamiento de cilindros o fallo en la red hospitalaria.

**Sistema de control de flujo (caudalímetros):**
- Lecturas incorrectas por burbujas o suciedad en los tubos de los caudalímetros.
- Válvulas de aguja atascadas o desgastadas que impiden el ajuste preciso del flujo.

**Vaporizador:**
- Derrame de agente anestésico por llenado incorrecto o inclinación del equipo.
- Contaminación cruzada entre agentes si no se usa el sistema de llenado selectivo correcto.
- Activación simultánea accidental de dos vaporizadores (el interbloqueo previene esto).

**Sistema de respiración:**
- Fugas en el circuito (juntas deterioradas, conexiones mal ensambladas), que afectan la entrega del volumen corriente.
- Agotamiento o secado del absorbente de CO₂, con riesgo de rehalación de CO₂ o liberación de CO.
- Obstrucción de válvulas unidireccionales.

**Ventilador:**
- Fallo de la compensación del volumen corriente (el equipo puede seguir ventilando, pero sin compensar fugas y distensibilidad del circuito).
- Alarmas de batería baja durante corte eléctrico.
- Fallo del fuelle por desgaste o acumulación de humedad.

**Sistema eléctrico:**
- Fallo de la fuente de CA con baterías descargadas.
- Problemas de comunicación del módulo de CO₂ externo.

---

### Análisis 2 — Subsistemas ordenados por número de fallas (mayor a menor)

Basado en la extensión de las secciones de alarmas y mantenimiento del manual de operación:

| Orden | Subsistema | Justificación |
|---|---|---|
| 1° | Sistema de respiración | Mayor número de alarmas, pruebas de verificación y procedimientos de limpieza descritos en el manual |
| 2° | Ventilador | Múltiples modos, parámetros de alarma y pruebas específicas (fuelle, fugas mecánicas) |
| 3° | Sistema de suministro de gases | Pruebas de fuga individuales por cada gas y alertas de presión |
| 4° | Módulo de CO₂ y sensor de O₂ | Calibraciones periódicas requeridas y códigos de error específicos |
| 5° | Vaporizador | Fallas principalmente por uso incorrecto del operador (llenado, inclinación) |
| 6° | Sistema eléctrico / baterías | Alarmas claras y acción correctiva simple (reconectar a CA) |
| 7° | AGSS | Fallas menores; principalmente obstrucción del filtro o flotador pegado |

---

## Conclusiones

Las máquinas de anestesia como la WATO EX-20 son equipos de alta criticidad clínica cuya operación segura depende tanto del correcto funcionamiento de sus subsistemas como del conocimiento del operador. Las fallas más comunes no suelen originarse en defectos del equipo en sí, sino en errores del usuario: ensamblaje incorrecto del sistema de respiración, falta de reemplazo oportuno del absorbente de CO₂, calibración inadecuada del sensor de O₂ o descuido en la verificación de fugas antes de cada procedimiento.

El mantenimiento preventivo y la realización sistemática de las pruebas de verificación pre-uso (check-list de pre-anestesia) son las medidas más efectivas para prevenir fallas intraoperatorias. Comprender el propósito de cada subsistema —desde el vaporizador hasta el sistema AGSS— es fundamental para que el ingeniero biomédico pueda apoyar eficazmente al equipo clínico en garantizar la seguridad del paciente.

---

## Preguntas para la Discusión

### Pregunta 1: ¿Qué tipos de anestésicos son los más usados en cirugía?

En la práctica quirúrgica actual, los anestésicos más utilizados se dividen en dos categorías:

**Agentes inhalados (vaporizados por la máquina de anestesia):**
- **Sevoflurano:** Es el agente inhalado más utilizado en la actualidad a nivel mundial por su rápida inducción y recuperación, olor agradable y bajo nivel de irritación de las vías aéreas. Es especialmente preferido en pediatría.
- **Isoflurano:** Ampliamente usado por su estabilidad cardiovascular y bajo costo. Sigue siendo de referencia en muchos centros hospitalarios.
- **Desflurano:** Ofrece la recuperación más rápida de todos los halogenados, pero requiere vaporizadores calefactados especiales.

**Agentes intravenosos (no administrados por la máquina de anestesia, pero usados en combinación):**
- **Propofol:** El agente intravenoso más usado globalmente para inducción y mantenimiento de anestesia total intravenosa (TIVA). Produce recuperación rápida y clara.
- **Ketamina:** Anestésico disociativo con propiedades analgésicas. Útil en situaciones de emergencia y en pacientes con inestabilidad hemodinámica.
- **Fentanilo y remifentanilo:** Opioides de uso frecuente como componentes analgésicos del esquema anestésico.

---

### Pregunta 2: ¿Qué diferencias plantea el modelo EX-35 con respecto al EX-20?

| Característica | WATO EX-20 | WATO EX-35 |
|---|---|---|
| **Pantalla** | 7.4" TFT LCD color (teclas físicas + mando) | 10.4" pantalla táctil con menú plano y acceso rápido |
| **Interfaz de usuario** | Teclas físicas y mando rotativo | Pantalla táctil + mando; menú tabular intuitivo |
| **Modos de ventilación** | VCV y Modo P (Control de presión) | VCV, PCV, SIMV-VC/PC, PSV y modos opcionales avanzados |
| **Volumen corriente mínimo** | 20 mL (adultos) | 20 mL (incluye rango pediátrico optimizado sin cambiar circuito) |
| **Módulo de gases anestésicos (AG)** | Opcional/externo | Integrado Plug-and-play con auto-identificación de 5 agentes y N₂O |
| **Sistema de alarmas** | Alarmas estándar | Smart Alarm con información detallada en tiempo real |
| **Auto-switch de gas ventilador** | No disponible | Función exclusiva que garantiza ventilación continua sin interrupción ante cambio de gas impulsor |
| **Bypass de CO₂** | No | Válvula de bypass que permite cambio del canister de CO₂ durante la cirugía |
| **Tendencias de datos** | Limitado | Revisión de 24 horas de tendencias y eventos de alarma |
| **Compatibilidad** | Uso independiente | Compatible con monitores de paciente Mindray con kit de montaje |

En resumen, el EX-35 representa una evolución significativa en ergonomía, capacidades de monitoreo, versatilidad de modos ventilatorios y seguridad operacional respecto al EX-20.

---

## Pregunta Adicional — ¿Qué tipo de bomba de infusión utiliza la WATO EX-20?

La **WATO EX-20 no incorpora una bomba de infusión** como componente integrado. Se trata de una máquina de anestesia inhalatoria, cuya función es suministrar gases anestésicos vaporizados, no fármacos por vía intravenosa.

En el contexto de una cirugía que utiliza la WATO EX-20, las bombas de infusión son equipos **independientes y complementarios** al equipo de anestesia. Las más usadas en anestesiología son:

- **Bombas de jeringa (syringe pump):** Tipo volumétrico de alta precisión, usadas para infusión continua de anestésicos intravenosos (propofol, remifentanilo), vasopresores y otros fármacos críticos a tasas de flujo muy bajas.
- **Bombas peristálticas volumétricas:** Usadas para infusión de fluidos en mayor volumen.

Para esquemas de **Anestesia Total Intravenosa (TIVA)**, se emplean bombas de jeringa conectadas a través de un acceso venoso, controladas por el anestesiólogo de forma independiente a la WATO EX-20. El manual de operador de la máquina no especifica ni requiere ningún modelo particular de bomba de infusión.

---

## Bibliografía

[1] Mindray Bio-Medical Electronics Co., Ltd. *WATO EX-20 Anesthesia Machine — Manual del Operador*. Shenzhen, China: Mindray, 2009.

[2] M. P. Dosch, "The Anesthesia Machine," en *Nurse Anesthesia Secrets*, M. Karlet, Ed., 1ª ed. Philadelphia: Elsevier Health Sciences, 2005.

[3] M. A. Sherwin y J. B. Eisenkraft, "Anesthesia hazards: What is the role of the anesthesia machine?", *International Anesthesiology Clinics*, vol. 58, no. 1, pp. 27–31, 2020. https://doi.org/10.1097/AIA.0000000000000264

[4] R. M. Dondelinger, "Anesthesia machines," *Biomedical Instrumentation & Technology*, vol. 38, no. 6, pp. 445–449, 2004.

[5] I. S. Fischler, C. E. Kaschub, D. E. Lizdas y S. Lampotang, "Understanding of anesthesia machine function is enhanced with a transparent reality simulation," *Simulation in Healthcare*, vol. 3, no. 1, pp. 26–32, 2008. https://doi.org/10.1097/SIH.0b013e31816366d3

[6] Mindray Bio-Medical Electronics Co., Ltd. *WATO EX-35 Anesthesia Workstation — Product Information*. Shenzhen, China: Mindray, 2017.

---

> **Universidad Militar Nueva Granada** · Facultad de Ingeniería · Programa de Ingeniería Biomédica  
> Asignatura: Instrumentación Biomédica y Biosensores · Semestre VII  
> Práctica elaborada con base en el Manual del Operador WATO EX-20 (Mindray, 2009)
