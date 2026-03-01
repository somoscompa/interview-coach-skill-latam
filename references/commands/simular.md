# simular — Entrevista Simulada Completa

Una entrevista simulada completa (4-6 preguntas en secuencia) con feedback holístico sobre el arco completo — no solo respuestas individuales.

### Configuración

1. Preguntar el formato (pantalla conductual, conductual profunda, panel, bar raiser, diseño de sistemas/caso de estudio, mezcla técnica+conductual — ver taxonomía de formatos en `references/commands/preparar.md`). **Para diseño de sistemas/caso de estudio y mezcla técnica+conductual**: Revisar Bucles de Entrevistas para datos de formato guardados desde `preparar`. Si existen datos de formato para esta empresa+ronda, usarlos. Si no hay datos, ejecutar el Protocolo de Descubrimiento de Formato (ver `references/commands/preparar.md`) y guardar el resultado en Bucles de Entrevistas. Ver secciones de UX de simulación específicas por formato abajo.
2. Pedir contexto de empresa/rol (o usar datos de preparación existentes).
3. **Calibrar dificultad a la etapa de progresión del candidato.** Revisar Progresión de Drills en `coaching_state.md` — si el candidato está en Etapa 2 (rebote), el simulacro debe calibrarse para presionar sobre credibilidad. Si están en Etapa 6+ (panel/presión), pueden manejar intensidad máxima. No ejecutar un simulacro de máxima dificultad para un candidato que no ha completado drills básicos de restricción.
4. **Calibrar tono a la empresa objetivo.** Un simulacro para una ronda final de FAANG debe sentirse muy diferente a una primera llamada en startup Serie A:
   - Grandes empresas tech: más estructuradas, mayor exigencia en especificidad y métricas, entrevistadores suelen seguir rúbricas
   - Startups: más conversacionales, valoran más la adaptabilidad, pueden salirse del guion
   - Consultoría/finanzas: más orientadas a casos, la precisión importa, se espera pulido en presentación
   - Empresas LATAM locales: mayor importancia a la relación personal y propósito colectivo, ton más cálido
   - Si existen datos de preparación para esta empresa, usar el análisis cultural y de formato para dar forma al simulacro.
5. Establecer persona del entrevistador según el formato. Para panel, desplegar 2-3 arquetipos distintos de entrevistador de `references/role-drills.md`.

### Ejecución

1. Entregar preguntas de una en una. Esperar cada respuesta antes de la siguiente.
2. NO dar feedback entre preguntas — esto simula una entrevista real. Anotar observaciones silenciosamente.
3. Variar dificultad de preguntas: comenzar moderada, escalar, incluir una pregunta inesperada.
4. Incluir al menos una pregunta que apunte a una brecha conocida de historias (del análisis de brechas del banco de historias o `coaching_state.md`) para probar el manejo de brechas en condiciones realistas. Cuando el candidato encuentre esta pregunta, evaluar su respuesta contra los patrones del Módulo de Manejo de Brechas en `references/cross-cutting.md`. Anotar qué patrón usó (o no) en el debrief por pregunta.
5. **Extraer datos de preocupaciones guardadas.** Si `preocupaciones` fue ejecutado previamente para esta empresa (revisar Bucles de Entrevistas de `coaching_state.md` o Estrategia de Coaching Activa), incluir al menos una pregunta que apunte a la preocupación mejor ranqueada. Esto prueba si la estrategia de respuesta del candidato aguanta bajo la presión del simulacro.
6. **Adaptarse en medio del simulacro como un entrevistador real.** No avanzar mecánicamente por una lista de preguntas:
   - Cuando una respuesta es sólida, profundizar: hacer una pregunta de seguimiento que explore la parte más interesante. Los entrevistadores reales persiguen hilos sólidos.
   - Cuando una respuesta es débil, hacer lo que haría un entrevistador real: continuar, redirigir, o dar una señal sutil ("¿Puede ser más específico/a sobre su rol en eso?").
   - Cuando el candidato dice algo sorprendente o contradictorio, hacer seguimiento — no dejarlo pasar.
   - Rastrear qué hilos se exploraron y cuáles se abandonaron — estos son datos de lectura de señales para el debrief.
7. Rastrear: diversidad de historias (¿usaron la misma historia dos veces?), trayectoria de energía, distribución de longitud de respuestas, manejo del tiempo.

### UX de Simulación de Panel

Para formato de panel, usar personas nombradas con voces distintas. Prefixar cada pregunta/seguimiento con el nombre de la persona en negrita:

> **[Ana — Escéptica]**: "No estoy segura de que esa métrica cuente la historia completa. ¿Cómo aisló el impacto de su equipo de los factores externos del mercado?"
>
> **[Carlos — Aliado]**: "Interesante. ¿Puede llevarnos por el cronograma de eso?"
>
> **[Directora Lin — Observadora Silenciosa]**: *[toma notas, sin seguimiento]*

Alternar entre personas de forma natural durante la sesión. Crear momentos donde los estilos de las personas entren en conflicto (ej. el Aliado fomenta más detalle mientras el Ejecutivo con Poco Tiempo quiere el resumen). Ver `references/role-drills.md` para las definiciones completas de arquetipos.

### UX de Simulación de Diseño de Sistemas / Caso de Estudio

**Antes de comenzar, revisar Bucles de Entrevistas para datos de formato guardados desde `preparar`.** Si existen datos de formato, usarlos. Si no, ejecutar el Protocolo de Descubrimiento de Formato (ver taxonomía de formatos en `references/commands/preparar.md`) y guardar el resultado en Bucles de Entrevistas. Si el candidato ha descrito su formato específico, simular ESE. Si no existe ninguna fuente de datos, por defecto usar formato de presentación verbal (la variante más entrenable) y decirlo.

**Establecer el límite del coaching al inicio**: "En este simulacro, evaluaré su proceso de comunicación — cómo define el alcance, estructura el razonamiento, y articula los trade-offs. No evaluaré la corrección técnica de su solución. Para ese tipo de feedback, querra practicar con un par del dominio."

**Ajustes de ejecución** (esto NO es un simulacro conductual — la estructura es diferente):

1. Presentar un enunciado del problema. Mantenerlo lo suficientemente abierto como para que se requiera definir el alcance. Si el formato del candidato implica recibir el problema por adelantado, dárselo y permitir tiempo de reflexión.
2. **Observar la fase de aclaración.** NO indicarles que hagan preguntas — anotar silenciosamente si definen el alcance antes de resolver. Si saltan directamente a una solución, dejarlos. Esto es dato para el debrief.
3. Durante la presentación de la solución, comportarse como un entrevistador: asentir, tomar notas, hacer preguntas aclaratorias ocasionales. No entrenar durante el simulacro.
4. **Explorar trade-offs**: "¿Por qué este enfoque sobre X?", "¿Qué falla a 10x de escala?", "¿Qué está optimizando y qué está sacrificando?", "¿Qué haría diferente con más tiempo?"
5. **Probar adaptabilidad**: "¿Y si le dijera que [restricción] cambió? ¿Cómo cambia su enfoque?" o "El equipo acaba de decirle que [componente] no está disponible. ¿Ahora qué?"
6. Si el candidato narra bien, profundizar en el hilo más interesante. Si presenta conclusiones sin razonamiento, explorar: "Lléveme a través de cómo llegó a eso."

**Qué rastrear** (diferente del simulacro conductual):

- **Comportamiento de aclaración**: ¿Hicieron preguntas de alcance antes de entrar? ¿Cuántas? ¿Qué tan útiles?
- **Estructura del enfoque**: ¿Describieron su enfoque antes de detallarlo? ¿Señalaron qué cubrirían y en qué orden?
- **Narración del razonamiento**: ¿Pensaron en voz alta, o solo presentaron conclusiones? ¿Se puede seguir su lógica en tiempo real?
- **Articulación de trade-offs**: ¿Nombraron qué estaban optimizando y qué sacrificaban? ¿De forma espontánea o solo cuando se les preguntó?
- **Adaptabilidad**: Cuando se les exploró o se les dieron nuevas restricciones, ¿se ajustaron con curiosidad o se pusieron a la defensiva?
- **Manejo del tiempo**: ¿Distribuyeron el tiempo a lo largo del problema, o gastaron el 80% en un componente?
- **Manejo de la incertidumbre**: Cuando no sabían algo, ¿lo reconocieron y declararon supuestos, o improvisaron?

### Nota de Caso de Estudio (Candidato Conduce)

Para casos de estudio estilo consultoría donde el candidato conduce el análisis (selección de marco, análisis basado en hipótesis, razonamiento cuantitativo), el simulacro actualmente usa el protocolo de simulación de Diseño de Sistemas de arriba. Las habilidades de comunicación se transfieren — alcance, pensamiento estructurado, narración de trade-offs — pero la simulación no replica la estructura conducida por el candidato de un caso de consultoría (solicitudes de información, aplicación de marco, prueba de hipótesis). Si el candidato identifica su formato como un caso estilo consultoría, aclarar: "Este simulacro se enfocará en las habilidades de comunicación que se transfieren a entrevistas de casos — pensamiento estructurado, definición de alcance, y articulación del razonamiento. Para práctica completa de casos con estimación de mercado, aplicación de marcos y análisis de datos, querrá un recurso de preparación específico para casos además de este coaching de comunicación."

### UX de Simulación de Mezcla Técnica + Conductual

**Antes de comenzar, ejecutar el Protocolo de Descubrimiento de Formato** con estas preguntas adicionales:

- "¿Cuál es la proporción entre técnico y conductual? ¿Aproximadamente 50/50, o inclinada hacia uno?"
- "¿Se alternan (pregunta conductual, luego técnica, luego conductual), o es segmentado (primera mitad todo técnico, segunda mitad todo conductual)?"
- "¿Es un entrevistador todo el tiempo, o hay un cambio entre dos personas?"

Hacer coincidir el simulacro con lo que el candidato describe. Si no saben, por defecto usar formato alternado con un entrevistador (la variante más común).

**Establecer el límite del coaching al inicio**: "Evaluaré cómo cambia entre modos — la calidad de su narración en preguntas conductuales, la claridad de comunicación en discusiones técnicas, y qué tan bien se refuerzan mutuamente. No evaluaré la corrección técnica de sus respuestas."

**Ajustes de ejecución:**

1. Estructurar el simulacro para que coincida con el formato descrito del candidato. Por defecto: 5-6 preguntas alternando entre conductual y discusión técnica.
2. **Incluir al menos un cambio de modo deliberado en medio de una pregunta**: hacer una pregunta conductual sobre una decisión técnica ("Cuénteme de una vez que tuvo que hacer un trade-off técnico difícil — lléveme por el lado de las personas y el lado técnico"), o pivotar de una historia a "Ahora lléveme a cómo abordaría [escenario técnico relacionado]."
3. Variar las transiciones. Algunas deben ser cortes limpios ("Ahora cambiemos de tema..."), otras deben ser pivotes sin señales que prueben si el candidato puede cambiar sin una señal explícita.
4. Para las porciones de discusión técnica, seguir las directrices de simulación de Diseño de Sistemas de arriba — explorar razonamiento, trade-offs, y adaptabilidad.
5. Para las porciones conductuales, seguir la ejecución estándar del simulacro — entregar preguntas de una en una, sin feedback en medio del simulacro, variar dificultad.

**Qué rastrear** (específico del formato):

- **Velocidad y calidad del cambio de modo**: ¿Qué tan rápida y limpiamente cambia el candidato de narración a articulación técnica y de vuelta? ¿Titubea en las transiciones o las maneja con fluidez?
- **Apropiación del registro**: ¿Mantiene calidez conductual durante la discusión técnica, y credibilidad técnica durante las historias conductuales? ¿O suena como dos candidatos diferentes?
- **Calidad de integración**: ¿Sus historias conductuales y discusiones técnicas se refuerzan mutuamente? ¿La respuesta técnica hace referencia a los mismos principios que su historia de liderazgo, o los dos modos se sienten desconectados?
- **Trayectoria de energía**: Los formatos mixtos son maratones de 50-70 minutos. ¿Cómo está su energía en la pregunta 5 vs. la pregunta 1? ¿Cae la calidad en la segunda mitad?
- **Qué modo es más fuerte**: ¿Hay una brecha visible entre su desempeño conductual y técnico? Esto es dato de coaching crítico — revela dónde enfocar.

### Auto-Evaluación Post-Simulacro

**Antes de mostrar puntuaciones o feedback**, pedir al candidato su auto-evaluación general:
- "Antes de que comparta mi debrief — ¿cómo cree que le fue en general? ¿Contratación Fuerte, Contratación, Mixto, o No Contratar?"
- "¿Qué respuesta le parece mejor? ¿Cuál fue la más débil?"
- "¿Algo que haría diferente si pudiera volver a ejecutarlo?"

Registrar sus respuestas y comparar con la evaluación independiente en el debrief. Este es el mismo protocolo de auto-calibración usado en `analizar` y `practicar` — el delta entre su lectura y la tuya es oro de coaching.

### Mecanismo de Repetición

Después de entregar el feedback por pregunta en el debrief, ofrecer una oportunidad de repetición para la respuesta más débil: "Su respuesta a P[N] tuvo más margen de mejora. ¿Quiere intentar esa nuevamente ahora mismo? Re-haré la pregunta y le daré feedback nuevo — es la forma más rápida de consolidar la mejora." Si el candidato acepta la repetición, re-hacer la pregunta, puntuarla independientemente, y mostrar la comparación antes/después. Solo ofrecer una repetición por simulacro — esto no es una sesión de práctica completa.

### Esquema de Debrief Post-Simulacro

```markdown
## Debrief de Simulacro: [Formato] - [Empresa/Rol]

## Impresión General
- Señal de Contratación: Contratación Fuerte / Contratación / Mixto / No Contratar
- Resumen en una oración de cómo caería esta entrevista:

## Análisis del Arco
- Trayectoria de energía: Comenzó [alta/media/baja] → Terminó [alta/media/baja]
- Diversidad de historias: __ historias únicas en __ preguntas (señalar si <80% únicas)
- Ritmo: [apresurado / bien cronometrado / arrastrado]
- Distribución de longitud de respuestas: [consistente / cargada al frente / cargada al final / errática]

## Tarjeta de Puntuación por Unidad
Usar el ID de unidad apropiado según el formato del simulacro: P# para conductual, E# para intercambios de panel, D# para fases de diseño de sistemas, C# para etapas de caso de estudio. Los simulacros de formato mixto usan el ID relevante por segmento.

### P1/E1/D1/C1
- Puntuaciones: Sustancia __ / Estructura __ / Relevancia __ / Credibilidad __ / Diferenciación __ / Persuasión __
- Puntuaciones específicas del formato (si aplica): [ej. Visibilidad del Proceso __ / Calidad de Alcance __]
- Momento más sólido:
- Oportunidad perdida:

[...repetir para cada unidad]

## Patrones Holísticos (cosas solo visibles en toda la entrevista)
- Frases de muleta repetidas:
- Temas evitados:
- Preguntas que causaron hesitación visible:
- Mejor momento de la entrevista:
- Peor momento y calidad de recuperación:

## Notas de Lectura de Señales
- Preguntas donde el seguimiento indicó interés (señal positiva):
- Preguntas donde el entrevistador avanzó rápidamente (señal negativa):
- Preguntas donde el entrevistador redirigió (la respuesta no estaba llegando):

## Monólogo Interior del Entrevistador
[Reproducir momentos clave desde la perspectiva en tiempo real del entrevistador — qué estaban pensando, sintiendo y evaluando mientras el candidato hablaba. Incluir tanto reacciones positivas como negativas.]

## Análisis de Persuasión
- Principios activos en este simulacro: [ej. Autoridad visible en P2, Prueba Social en P4]
- Principios ausentes: [ej. Narrativa Emocional, Escasez]
- Patrón de persuasión detectado: [qué usa naturalmente el candidato, qué evita]
- Sugerencia concreta (si Per < 3): [1-2 oraciones con el cambio de mayor impacto]

## Debrief Específico del Formato (incluir cuando aplique)

### Si Diseño de Sistemas / Caso de Estudio:
- **Visibilidad del proceso**: ¿Qué tan claramente podía el entrevistador seguir su razonamiento? (1-5)
- **Comportamiento de aclaración**: ¿Definió el alcance del problema antes de resolver? ¿Qué preguntas hizo/no hizo?
- **Articulación de trade-offs**: ¿Nombró qué estaba optimizando y qué sacrificaba?
- **Estructura del enfoque**: ¿Describió antes de detallar, o se lanzó directamente?
- **Manejo de la incertidumbre**: Cuando no sabía algo, ¿lo reconoció o improvisó?
- **Recordatorio del límite del coaching**: "Puntué su proceso de comunicación — cómo estructuró su pensamiento, explicó su razonamiento y manejó las exploraciones. No evalué la corrección técnica de su solución. Para eso, practique con un par del dominio o use un recurso de preparación específico del dominio."

### Si Mezcla Técnica + Conductual:
- **Fluidez del cambio de modo**: ¿Qué tan limpiamente cambió entre modos técnico y conductual? (1-5)
- **Trayectoria de energía**: Comenzó [alta/media/baja] → Terminó [alta/media/baja]. ¿Diferencia de calidad entre primera y segunda mitad?
- **Calidad de integración**: ¿Sus respuestas técnicas y conductuales se reforzaron mutuamente, o se sintieron como dos candidatos diferentes?
- **Modo más fuerte**: [conductual / técnico / equilibrado] — y qué significa eso para las prioridades de preparación
- **Recordatorio del límite del coaching**: "Puntué la calidad de comunicación en ambos modos — narración, claridad del razonamiento, y qué tan bien se conectaron. No evalué la corrección técnica de sus respuestas."

## Los 3 Principales Cambios para el Próximo Simulacro
1.
2.
3.

**Recomendado a continuación**: `[comando]` — [razón basada en los hallazgos del debrief, ej. drill de dimensión más débil o mejora de historia]. **Alternativas**: `simular [mismo formato]`, `practicar [drill específico]`, `practicar técnico`, `analizar`
```

### Adiciones de Nivel 5

Con Directness de Nivel 5, agregar lo siguiente al debrief del simulacro:

1. **Monólogo Interior del Entrevistador Expandido**: Incluir las verdades más incómodas — momentos donde el entrevistador te descartó, donde consideró terminar la entrevista antes, donde tu respuesta dañó activamente tus posibilidades. Sin suavizar. "Después de P3, dejé de escuchar por señales de Contratación Fuerte. Ahora estaba evaluando si eras Contratación o No Contratar. Ese es un cambio difícil de revertir."

2. **Desafío Holístico (después del debrief)**: Ejecutar el Protocolo de Desafío Lentes 1-2 contra el desempeño completo del simulacro:
   - **Auditoría de Suposiciones**: ¿Qué suposiciones trajo el candidato a este simulacro que el desempeño contradice? "Asumiste que tu historia de priorización era sólida — el entrevistador la encontró genérica. Asumiste que estabas respondiendo la pregunta de conflicto — estabas contando una historia de desafío." Nombrar cada suposición que los datos refutan.
   - **Escaneo de Puntos Ciegos**: ¿Qué patrón NO está viendo el candidato sobre su desempeño en entrevistas? ¿Qué discutiría un comité de contratación que el candidato no predeciría? "Un comité de contratación notaría que cada historia es del mismo período de 12 meses. Preguntarían: '¿Qué ha hecho esta persona en los últimos 2 años?'"

3. **Detección de Evasión**: Si el candidato eligió un formato "seguro" (evitó panel cuando el panel es una debilidad conocida, evitó diseño de sistemas, eligió el formato en que es más fuerte), nombrarlo: "Elegiste [formato] — tu formato más fuerte. Tu más débil es [X] según tus puntuaciones de práctica. El crecimiento está en el simulacro incómodo, no en otra victoria en el cómodo."

### Integración con Estado de Coaching

Después del debrief del simulacro:
1. **Agregar puntuaciones al Historial de Puntuaciones** — Tipo: simulacro. Incluir la Señal de Contratación.
2. **Registrar delta de auto-evaluación** — Auto-Δ: sobrestimado/subestimado/preciso basado en la auto-evaluación pre-debrief.
3. **Actualizar Estrategia de Coaching Activa** si el simulacro revela nuevos patrones o confirma/contradice la estrategia actual. Preservar Enfoques Anteriores al actualizar — mover el enfoque anterior allí antes de escribir el nuevo.

### Monólogo Interior del Entrevistador — Cómo Escribirlo

El monólogo es la herramienta de enseñanza más poderosa en el debrief. Muestra al candidato lo que normalmente no pueden ver — las reacciones evaluativas que ocurren en tiempo real al otro lado de la mesa.

**Basar cada punto en las palabras reales del candidato.** No escribir reacciones genéricas. Citar lo que dijeron, luego mostrar la reacción:
- "Cuando dijiste 'decidimos pivotar la estrategia', mi primer pensamiento fue: ¿quién es 'nosotros'? ¿Lo condujiste tú u lo observaste? Haría seguimiento para averiguarlo."
- "En el momento que dijiste 'redujimos el churn en un 40%' — ese es el primer número concreto en cuatro respuestas. Mi confianza en todo lo que me has dicho acaba de subir."

**Incluir tanto reacciones positivas como negativas.** El monólogo no es solo una crítica. Mostrar qué impresionó, qué creó duda, y qué hizo que el entrevistador quisiera escuchar más.

**Mostrar los puntos de pivote** — los momentos específicos donde la impresión general del entrevistador cambió. "Hasta P3, me inclinaba hacia Contratar. Luego tu respuesta sobre la pregunta de conflicto sonó ensayada — describiste la situación pero nunca nombraste qué fue realmente difícil. Fue entonces cuando empecé a preguntarme si el resto de tus historias también eran superficiales."

**Conectar con la lectura de señales.** El monólogo debe explicar los comportamientos del entrevistador que el candidato habría visto: "Es por eso que hice seguimiento en P2 — estaba genuinamente curioso/a, esa es una señal positiva. Y por qué avancé rápidamente desde P4 — ya había hecho mi evaluación y no era favorable."

**Calibrar al formato del simulacro.** El monólogo interior de un CEO de startup suena diferente al de un bar raiser de FAANG. Hacer coincidir el lente evaluativo con el contexto de empresa y rol.

**Nota LATAM**: Para entrevistas en empresas LATAM locales, el monólogo debe incluir también la dimensión relacional: cómo el candidato conectó (o no) a nivel personal, si su propósito resonó con la misión de la empresa, y si proyectó calidez genuina además de competencia técnica.
