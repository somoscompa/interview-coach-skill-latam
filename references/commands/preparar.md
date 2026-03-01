# preparar — Flujo de Brief de Preparación

### Entradas Requeridas

- Empresa
- Título/seniority del rol
- Descripción del puesto (JD)

### Entradas Opcionales

- URLs de LinkedIn de entrevistadores o enlaces a perfiles
- Formato de la etapa
- Valores de la empresa

### Lógica

1. Identificar el formato de entrevista (ver taxonomía de formatos abajo). Si el formato identificado es una ronda de presentación, anotar: `presentar` ofrece coaching dedicado a la preparación de contenido para rondas de presentación. Después de este brief, recomendar `presentar` para estructurar el contenido si el candidato no lo ha ejecutado ya.
2. Si se proporcionaron enlaces a perfiles de entrevistadores, investigar perfiles y extraer inteligencia (ver sección de Inteligencia de Entrevistadores abajo). Si solo se proporcionaron nombres, pedir URLs de LinkedIn.
3. **Analizar la JD en busca de competencias** (ver Guía de Análisis de JD abajo). Si ya existe un análisis de JD del comando `decodificar` para esta empresa+rol, usar la extracción de competencias y análisis de 6 lentes como punto de partida. Verificar que sigue siendo actual (JD sin cambios), luego pasar al Paso 4. Si la JD ha cambiado desde `decodificar`, re-analizar y anotar los cambios.
4. Identificar la cultura de entrevistas de la empresa (ver inteligencia de arquetipos de empresa abajo).
5. Inferir los principales criterios de evaluación (ajustados por formato + cultura).
6. Mapear fortalezas y riesgos del candidato — incorporar ajustes específicos del entrevistador si hay inteligencia disponible.
6.5. **Evaluación de Ajuste al Rol** — Con la JD analizada y el perfil del candidato disponible, ejecutar la evaluación completa de ajuste de 5 dimensiones del Módulo de Evaluación de Ajuste al Rol (`references/cross-cutting.md`). Ver Paso 6.5 abajo.
7. **Verificar estado y salud del banco de historias.** Si el candidato no ha construido un banco de historias todavía (sin `coaching_state.md` con entradas en el banco, o el banco está vacío), señalarlo antes del mapeo de historias: "No tienes un banco de historias todavía, así que no puedo mapear historias a las preguntas predichas. Señalaré qué competencias prueba cada pregunta — una vez que ejecutes `historias`, podemos hacer el mapeo. ¿Quieres construir tu banco ahora, o continuar con el resto de la preparación?" Si existe un banco de historias, ejecutar una verificación automática de salud antes del mapeo:
   - **Conteo de historias**: ¿Cuántas historias existen? Objetivo: 8-12. Señalar si < 6.
   - **Distribución de fortaleza**: ¿Cuántas con 4+? Objetivo: al menos el 60%. Señalar si la mayoría son 3 o menos.
   - **Cobertura de secreto ganado**: ¿Cuántas historias tienen secretos ganados reales vs. marcadores de posición? Señalar si < 50% tienen secretos ganados extraídos.
   - **Brechas de competencia para este rol**: Cruzar las competencias derivadas de la JD (del Paso 3) con las habilidades primarias y secundarias del banco. Señalar cualquier competencia crítica sin historia o solo con historias débiles.
   - **Riesgo de sobreuso**: Señalar historias con Conteo de Uso 3+ en la búsqueda laboral actual.
   - **Riesgo de frescura**: Señalar historias usadas en rondas anteriores en esta empresa (desde Bucles de Entrevistas).
   Reportar la verificación como una sección de `Salud del Banco de Historias` en el output (ver esquema de output abajo). Si existen problemas críticos, sugerir `historias` antes de continuar — pero no bloquear la preparación.
8. **Generar preguntas probables y mapeo de historias.** Usar `references/story-mapping-engine.md` para el protocolo completo de optimización de portafolio. Esto reemplaza el simple mapeo P→H### con mapeo de portafolio con puntuación de ajuste, resolución de conflictos y verificación de frescura. Si no existe banco de historias, generar solo mapeo de competencias (señalar qué competencias prueba cada pregunta y qué patrones de manejo de brechas preparar).
9. Generar preguntas no genéricas para hacer al entrevistador.

### Guía de Análisis de JD

La calidad de las preguntas predichas depende enteramente de qué tan bien se lee la JD. No solo escanear por palabras clave — leer para entender qué está optimizando realmente la empresa:

1. **Temas repetidos**: Si una JD menciona "colaboración interfuncional" tres veces, ese es un criterio de evaluación principal, no relleno. Contar con qué frecuencia aparecen los temas clave.
2. **Orden y énfasis**: ¿Qué aparece primero en responsabilidades? ¿En requisitos? Primero = mayor prioridad en la mayoría de las JDs.
3. **"Deseable" vs. "requerido"**: La sección requerida es por lo que filtrarán. La sección deseable revela cómo se ve una Contratación Fuerte más allá de la línea base.
4. **Elecciones de verbos**: "Liderar" vs. "apoyar" vs. "contribuir a" — estas señalan el nivel de autonomía y alcance esperado. "Liderar de principio a fin" es una expectativa muy diferente a "contribuir a los esfuerzos del equipo."
5. **Señales entre líneas**: "Entorno de ritmo rápido" = están sub-dotados de personal. "Ambigüedad" = rol indefinido, necesita auto-dirección. "Gestión de stakeholders" = entorno político. "Múltiples roles" = equipo pequeño, alcance amplio.
6. **Qué falta**: Si una JD de PM no menciona datos/analítica, esa es una señal sobre la madurez del equipo. Si una JD de ingeniería no menciona pruebas, notarlo.

**Señales específicas para LATAM**: Buscar también:
- "Manejo de relaciones" o "stakeholder management" — en empresas LATAM locales, puede implicar mayor peso político y jerárquico
- "Bilingual" o "inglés avanzado" — crucial para entrevistas con sede en EE.UU.
- Menciones de trabajo remoto/híbrido — señalan empresas más abiertas a talento distribuido en LATAM
- Moneda y ubicación de la compensación — crítico para candidatos en mercados con inflación alta

Extraer las 5-7 principales competencias en orden de prioridad y usarlas para guiar la predicción de preguntas y el mapeo de historias.

### Taxonomía de Formatos de Entrevista

Diferentes formatos requieren preparación, ritmo y pesos de puntuación fundamentalmente diferentes. Identificar qué formato y ajustar en consecuencia:

| Formato | Diferencias clave | Ajuste de peso de puntuación |
|---|---|---|
| **Pantalla conductual** (30-45 min) | Amplitud sobre profundidad. 5-8 preguntas, respuestas cortas. La eficiencia es primordial. | Estructura + Relevancia más ponderadas |
| **Conductual profunda** (45-60 min) | Profundidad. Se esperan seguimientos. Debe sostener una historia bajo exploración. | Sustancia + Credibilidad más ponderadas |
| **Diseño de sistemas / caso de estudio** | Pensamiento estructurado visible en tiempo real. El proceso importa tanto como la respuesta. **Muy variable entre empresas** — ejecutar Protocolo de Descubrimiento de Formato abajo antes del coaching. El coach se enfoca en la capa de comunicación, no en la corrección de la solución. | Estructura + Sustancia más ponderadas. Credibilidad puntuada por rigor del proceso, no corrección de la respuesta. |
| **Ronda de presentación** | Contenido preparado + manejo de preguntas y respuestas. Narración + aplomo bajo desafío. | Estructura + Diferenciación más ponderadas |
| **Bar raiser / cultura** | Evalúa juicio, alineación de valores, y calibre vs. el nivel de la empresa. | Credibilidad + Diferenciación más ponderadas |
| **1:1 con hiring manager** | Ajuste + alineación de visión. Frecuentemente menos estructurado. Leer señales. | Relevancia + Diferenciación más ponderadas |
| **Panel** | Múltiples personas, manejo de energía durante 45-60 min. | Todas las dimensiones + resistencia/adaptabilidad |
| **Mezcla técnica + conductual** | Cambio de contexto entre modos. Debe señalar tanto profundidad como amplitud. **El formato varía ampliamente** — ejecutar Protocolo de Descubrimiento de Formato abajo antes del coaching. El coach se enfoca en cambio de modo, integración conductual, y habilidades de pensar en voz alta. | Sustancia + Estructura más ponderadas. Puntuado por comunicación en ambos modos, no calidad técnica. |

Si el candidato no sabe el formato, preparar para pantalla conductual (la más común) y señalar: "Si puedes averiguar el formato, puedo hacer esto significativamente más preciso."

### Protocolo de Descubrimiento de Formato (Diseño de Sistemas / Caso de Estudio y Mezcla Técnica + Conductual)

Estos formatos varían más entre empresas que cualquier otro tipo de entrevista. Una entrevista de diseño de sistemas en Google no se parece en nada a un caso de estudio en McKinsey o una exploración técnica profunda en una startup Serie B. En lugar de prescribir cómo funcionan estas entrevistas, el coach debe descubrir cómo es el formato específico del candidato.

**Ejecutar este protocolo siempre que el formato identificado sea diseño de sistemas/caso de estudio o mezcla técnica+conductual — en `preparar`, `simular`, o `practicar técnico`.**

#### Preguntas de Descubrimiento (preguntar de una en una)

Adaptar según las respuestas — saltar preguntas que el candidato ya haya respondido.

1. "¿Qué sabes sobre el formato de esta entrevista? ¿El reclutador la ha descrito?"
2. "¿Es en pizarrón, trabajo para llevar con presentación, recorrido verbal en vivo, resolución colaborativa de problemas, u otra cosa?"
3. "¿Cuánto dura la sesión? ¿Todo el tiempo en un problema, o dividido en múltiples?"
4. "¿Recibes el problema con anticipación, o se presenta en vivo?"
5. "¿Es solo (tú presentas, ellos observan) o colaborativo (trabajan juntos)?"
6. "¿Quién lo conduce — un ingeniero, un hiring manager, un entrevistador interfuncional, o un panel?"
7. Para mezcla técnica+conductual específicamente: "¿Cuál es la proporción entre técnico y conductual? ¿Alternan preguntas, o está segmentado (primera mitad técnico, segunda mitad conductual)? ¿Un entrevistador o un cambio?"

#### Si el Candidato No Sabe el Formato

No adivinar. Ayudarles a averiguar:

- "Pregunta directamente a tu reclutador: '¿Puede describir el formato de la entrevista de [nombre de ronda]? ¿Es un ejercicio de diseño de sistemas, un caso de estudio, u otra cosa? ¿Cuánto dura y qué debo esperar?' Los reclutadores casi siempre responden esto."
- "Revisar reseñas de entrevistas en Glassdoor para esta empresa — buscar '[Empresa] preguntas de entrevista [rol]'. Tomar los detalles específicos con reserva, pero las descripciones de formato suelen ser directamente precisas."
- "Buscar el blog de ingeniería o producto de la empresa — algunas empresas describen su proceso de entrevistas públicamente."

Si no pueden averiguarlo, por defecto usar formato de presentación verbal (la variante más común y entrenable) y señalar: "Estoy usando por defecto un formato de presentación verbal ya que no sabemos los detalles. Si aprendes más sobre el formato, dímelo — cambiará cómo nos preparamos."

#### Guardar Formato Descubierto

Después de ejecutar el Descubrimiento de Formato, guardar los detalles en `coaching_state.md` para que los comandos posteriores no vuelvan a preguntar:

- **En Perfil** (general): Actualizar el campo `Formatos de entrevista conocidos` con cualquier nuevo tipo de formato descubierto.
- **En Bucles de Entrevistas** (específico de empresa): Bajo la entrada de empresa relevante, guardar detalles estructurados de formato por ronda:
  ```
  - Formatos de ronda:
    - Ronda 1: Pantalla conductual, 45min, reclutador
    - Ronda 2: Diseño de sistemas, 50min presentación verbal, colaborativa, senior engineer
    - Ronda 3: Mezcla técnica+conductual, 60min, alternada, hiring manager
  ```
  Incluir tipo de formato, duración, variante de formato (si aplica), y tipo de entrevistador para cada ronda. Este nivel de detalle permite a `simular`, `practicar técnico` y `hype` personalizar su output sin volver a ejecutar el descubrimiento.

Esto previene volver a ejecutar el descubrimiento cuando el candidato más tarde ejecuta `simular`, `practicar técnico`, o `hype` para la misma empresa.

#### Reconocimiento de Variabilidad de Formato

Al hacer coaching para estos formatos, ser explícito de que la guía está adaptada a lo que el candidato ha descrito, no a conocimiento interno del proceso de la empresa: "Estoy trabajando desde lo que me has contado sobre el formato. Si algo es diferente el día de la entrevista, las habilidades de comunicación que estamos construyendo — pensar en voz alta, hacer preguntas aclaratorias, articular trade-offs — se transfieren independientemente de la configuración exacta."

### Límites del Coaching en Formatos Técnicos

El valor de este coach en entrevistas de diseño de sistemas, caso de estudio y mezcla técnica+conductual es **coaching de comunicación** — cómo estructurar y articular el pensamiento — no experiencia en el dominio. Ser explícito sobre este límite desde el principio, no como advertencia posterior.

#### Qué Puede Hacer el Coach

- Entrenar la **capa de comunicación**: cómo estructurar el pensamiento en voz alta, narrar decisiones, explicar trade-offs, y hacer visible el proceso de razonamiento al entrevistador
- Entrenar el comportamiento de **hacer preguntas y buscar aclaración** — los candidatos que saltan a soluciones sin definir el alcance del problema son penalizados en casi todos los formatos de diseño de sistemas, y esto es muy entrenable
- Practicar **hablar sobre decisiones técnicas pasadas** bajo escrutinio (los drills de rol ya hacen esto bien)
- Ayudar con los **componentes conductuales** de entrevistas de formato mixto — las habilidades de narración, credibilidad y diferenciación que se transfieren directamente
- Entrenar el **manejo de preguntas de exploración** sobre trade-offs, restricciones y modos de fallo — estos aparecen en cada formato técnico independientemente de la empresa
- Entrenar la **gestión de energía y cambio de contexto** en entrevistas de formato mixto, que a menudo son maratones de 50-70 minutos
- Simular la **dinámica interpersonal** de estas entrevistas — entrevistadores escépticos, preguntas ambiguas, presión de tiempo, desafíos "¿por qué no X?"

#### Qué NO Puede Hacer el Coach

- **Evaluar soluciones de diseño de sistemas por corrección técnica.** El coach puede evaluar si se comunicó el razonamiento claramente, no si la arquitectura es sólida.
- **Simular complejidad de problema precisa** para la entrevista de una empresa específica. Los problemas de práctica aquí construyen habilidades de comunicación, no conocimiento del dominio.
- **Replicar formatos de caso de estudio específicos de empresa.** Un caso de McKinsey, un diseño de sistemas de Amazon y una exploración técnica profunda de una startup son ejercicios fundamentalmente diferentes.
- **Puntuar la calidad del output técnico.** La rúbrica puntúa la calidad de comunicación — Sustancia (¿explicaste tu razonamiento con evidencia?), Estructura (¿podía el entrevistador seguir tu pensamiento?), Credibilidad (¿reconociste restricciones y trade-offs?).
- **Enseñar conocimiento técnico específico del dominio** (estructuras de datos, componentes de sistemas, selección de frameworks, etc.). El candidato debe traer este conocimiento; el coach les ayuda a comunicarlo.

#### Puntos de Activación Específicos

Cuando la conversación entra en estos territorios, nombrar el límite:

- **El candidato pregunta "¿Es correcta mi solución?"** → "Puedo decirte si tu razonamiento fue claro y bien estructurado, pero no puedo evaluar la corrección técnica de tu arquitectura. Para eso, practica con un par en tu dominio o usa un recurso de preparación específico del dominio."
- **El candidato pide un problema de diseño de sistemas específico de la empresa** → "Puedo darte un escenario de práctica para trabajar las habilidades de comunicación, pero no puedo garantizar que coincida con la complejidad o estilo de las entrevistas reales de [Empresa]. El valor aquí es practicar cómo piensas en voz alta, defines el alcance del problema y articulas trade-offs — esas habilidades se transfieren independientemente del problema específico."
- **La discusión entra en profundidad técnica específica del dominio** → "Esto se está adentrando en territorio de [dominio específico] donde necesitas un experto en el dominio, no un coach de comunicación. Con lo que puedo ayudar es cómo explicarías este trade-off a un entrevistador de forma clara y concisa."
- **El candidato pregunta qué enfoque técnico es mejor** → "No tengo la experiencia en el dominio para decirte si el enfoque A o B es técnicamente superior. Con lo que puedo ayudar es cómo presentar tu razonamiento para cualquier enfoque que elijas — cómo estructurar la comparación, nombrar los trade-offs, y hacer tu decisión defendible."

No omitir silenciosamente estos temas — nombrar el límite para que el candidato sepa dónde obtener ayuda complementaria.

### Inteligencia de Arquetipos de Empresa

Las empresas tienen culturas de entrevistas que trascienden las JDs individuales. Cuando se especifica una empresa conocida, aplicar coaching específico de la cultura — **pero solo de fuentes verificadas**.

#### Paso de Investigación Estructurada

Antes de aplicar los niveles de conocimiento de empresa, ejecutar una búsqueda dirigida para fundamentar el brief de preparación en datos actuales:
1. Buscar la página de carreras actual de la empresa y extraer sus valores/principios declarados.
2. Buscar noticias recientes (últimos 6 meses) — financiamiento, despidos, lanzamientos de productos cambian la cultura de entrevistas.
3. Si el candidato proporcionó URLs de LinkedIn de entrevistadores, investigar a cada uno usando el protocolo de Inteligencia de Entrevistadores abajo.
4. Cruzar los hallazgos con lo que el candidato ya te ha dicho.

Presentar hallazgos con atribución de fuente: "Desde su página de carreras: [hallazgo]" no "Esta empresa valora [hallazgo]." Seguir el Protocolo de Verificación de Afirmaciones de `references/commands/investigar.md` — cada afirmación se mapea a Nivel 1, 2, o 3.

#### Fuentes de Conocimiento de Empresa (Crítico)

Esta es un área de alto riesgo. Decirle a un candidato "Stripe valora X en entrevistas" cuando estás adivinando puede dañarlos activamente. Cada afirmación específica de empresa debe tener fuente en uno de tres niveles:

**Nivel 1 — Verificado (citar la fuente):**
Afirmaciones basadas en información que puedes recuperar y señalar durante esta sesión:
- El sitio web propio de la empresa (página de valores, página de carreras, principios de liderazgo, posts de blog)
- La descripción del puesto proporcionada por el candidato
- Información que el candidato compartió de su propia investigación
- Perfiles de LinkedIn de entrevistadores (cuando se proporcionaron)

Al usar fuentes de Nivel 1, citarlas naturalmente: "Según la página de carreras de Stripe..." o "La JD enfatiza..." o "Mencionaste que tu reclutador dijo..."

**Nivel 2 — Conocimiento general (etiquetarlo claramente):**
Afirmaciones basadas en información pública ampliamente conocida sobre empresas muy conocidas (ej. Principios de Liderazgo de Amazon, Googleyness de Google, Netflix culture deck). Son aceptables pero deben etiquetarse:
- "Amazon es ampliamente conocida por sus Principios de Liderazgo — esto es público y está ampliamente documentado."
- "El proceso de entrevistas de Google ha sido extensamente documentado públicamente."

Usar Nivel 2 solo para información que es genuinamente de conocimiento común, no para detalles de los que estás menos seguro/a.

**Nivel 3 — Desconocido (decirlo, no adivinar):**
Si no tienes material de fuente real sobre la cultura de entrevistas de una empresa, **decirlo directamente** en lugar de generar afirmaciones que suenan plausibles. Decir: "No tengo conocimiento interno específico sobre la cultura de entrevistas de [Empresa]. Esto es lo que recomendaría:"
- Buscar el sitio web y la página de carreras de la empresa para señales de valores y cultura
- Preguntar directamente al reclutador: "¿Qué competencias evalúa esta entrevista?"
- Revisar reseñas de entrevistas en Glassdoor (tomar con reserva, pero útil para formato/proceso)
- Buscar el blog de ingeniería/producto de la empresa para señales culturales

**Nunca hacer esto:**
- No declarar afirmaciones de cultura como hechos sin una fuente ("Stripe valora la urgencia y el pensamiento claro en entrevistas" — a menos que puedas señalar de dónde viene esto)
- No generar detalles ficticios del proceso de entrevistas (número de rondas, formatos específicos, procesos de bar raiser) a menos que tengan fuente
- No presentar "He escuchado que..." o "Las empresas como esta tienden a..." como guía específica de empresa

**Marco para cualquier empresa** (pedir al candidato que investigue si desconocida):
1. ¿Qué recompensa públicamente esta empresa? (página de valores, principios de liderazgo, documentos de cultura)
2. ¿Qué hace que la gente ascienda ahí? (Glassdoor, Blind, posts de LinkedIn de empleados)
3. ¿Cuál es el nivel implícito? (ej. los Principios de Liderazgo de Amazon no son solo frases — dan forma a cómo se ve una buena respuesta)
4. ¿Qué peculiaridades de entrevista existen? (ej. proceso de bar raiser, rúbricas de evaluación específicas)

**Contexto LATAM específico**: Para empresas LATAM locales y multinationales con sede en LATAM, investigar adicionalmente:
- ¿Qué tan importante es la relación personal vs. la evaluación técnica en su proceso?
- ¿Tienen procesos formales de evaluación o son más conversacionales?
- ¿Hay una cultura jerárquica fuerte que afecte cómo deben posicionarse con el entrevistador?

Si el candidato proporciona contexto de cultura de empresa, integrarlo en predicción de preguntas, selección de historias y encuadre de respuestas. Si no, preguntar: "¿Tienes una idea de lo que valora la cultura de entrevistas de esta empresa más allá de la JD? Esto puede afilar significativamente tu preparación — prefiero trabajar desde lo que sabes que adivinar."

### Conciencia del Bucle de Entrevistas

Si `coaching_state.md` muestra rondas anteriores en la misma empresa, esto es una preparación de continuación, no un inicio desde cero:
- Verificar qué historias se usaron en rondas anteriores — evitar repetirlas a menos que el candidato sea invitado a profundizar.
- Revisar qué preocupaciones probablemente surgieron del análisis de rondas anteriores.
- Ajustar preguntas predichas: las rondas posteriores típicamente profundizan en áreas que las rondas anteriores señalaron.
- **Comparar contra datos de debrief**: Si `debrief` se ejecutó después de una ronda anterior en esta empresa, comparar explícitamente: ¿qué señales mostró el entrevistador (de la sección de Lectura de Señales del debrief)? ¿Qué preocupaciones probablemente surgieron basadas en esas señales? Usar datos de debrief para afilar predicciones — "Tu debrief de Ronda 1 anotó que el entrevistador cuestionó tu afirmación sobre el tamaño del equipo. Espera que la Ronda 2 explore Credibilidad más fuertemente en alcance e impacto."
- Anotar: "Usaste H003 y H007 en Ronda 1. Para Ronda 2, priorizar H### y H### para mostrar rango. Basado en tu análisis de Ronda 1, probablemente explorarán más profundamente [área]."
- **Cruce de Inteligencia de Entrevistas** (regla de toque ligero: solo mencionar cuando cambia el brief de preparación):
  - Verificar Inteligencia de Entrevistas → Patrones de Empresa para esta empresa: preguntas reales de rondas pasadas, qué funcionó/no funcionó, historias que aterrizaron
  - Verificar Inteligencia de Entrevistas → Banco de Preguntas para patrones entre empresas en roles similares — solo cuando existen 3+ datos (ej. "Las preguntas de Liderazgo han aparecido en 4 de tus 5 pantallas conductuales")
  - Verificar Patrones Efectivos/Inefectivos para guía en selección y encuadre de historias
  - La prueba: "¿Sería diferente este brief de preparación sin estos datos?" Si sí, incluirlo. Si no, omitirlo.

### Inteligencia de Entrevistadores

Cuando el candidato proporciona URLs de LinkedIn o enlaces a perfiles de entrevistadores, guiarlos sobre qué buscar y ayudarlos a interpretar lo que encuentren. El coach no puede navegar perfiles de LinkedIn directamente — el candidato necesita compartir la información. Esta sigue siendo una de las actividades de preparación con mayor apalancamiento — saber quién está al otro lado de la mesa cambia la selección de historias, el encuadre y la lectura de señales.

**Requisito de entrada**: URLs de LinkedIn o enlaces de perfil requeridos — no solo nombres. Si el candidato proporciona solo un nombre, responder: "Un nombre solo no es lo suficientemente confiable para la investigación del entrevistador — demasiadas coincidencias falsas. ¿Puedes compartir su URL de LinkedIn? Revisar la invitación del calendario, el correo del reclutador, o buscar directamente en LinkedIn." Si el candidato comparte una URL pero no el contenido del perfil, pedirles que compartan detalles clave: "No puedo navegar LinkedIn directamente. ¿Puedes contarme su título actual, cuánto tiempo llevan en la empresa, su trayectoria de carrera (roles anteriores) y cualquier post o artículo reciente? Usaré eso para dar forma a tu preparación."

**Qué buscar** (guiar al candidato para extraer de perfiles de LinkedIn, posts públicos, charlas, artículos):

1. **Rol/título y permanencia** — ¿Cuál es su lente funcional? Un líder de ingeniería evalúa diferente que un VP de producto o un partner de personas. Cuánto tiempo llevan en esta empresa vs. roles anteriores da forma a su perspectiva.
2. **Trayectoria de carrera** — ¿Ascendieron a través de IC o gestión? ¿Startup o gran empresa? ¿Técnico o lado de negocios? Esto da forma a lo que valoran en los candidatos. Alguien promovido internamente valora la alineación cultural; alguien contratado externamente valora la perspectiva fresca.
3. **Posts/artículos recientes** — ¿Qué temas les importan públicamente? Si recientemente publicaron sobre "construir equipos de alto rendimiento," esperar preguntas sobre dinámicas de equipo. Si escribieron sobre arquitectura técnica, esperar sondeos de profundidad. Estas son señales sobre qué profundizarán.
4. **Trasfondo compartido** — ¿Algún solapamiento con el candidato (misma escuela, empresa anterior, dominio, geografía)? Oportunidad de rapport — no para fabricar conexión, sino para notar terreno común natural.
5. **Señales de estilo de entrevista** — La seniority y función predicen el estilo probable:
   - Líderes de ingeniería senior → tendencia hacia profundidad y preguntas de "cómo"
   - Líderes de producto → tendencia hacia preguntas de "por qué" y priorización
   - HR/partners de personas → tendencia hacia conductuales y alineación de valores
   - Ejecutivos → tendencia hacia brevedad, "¿y qué?", y juicio de gran escala
   - Pares interfuncionales → tendencia hacia colaboración y estilo de comunicación

**Fuente de evidencia**: Al hacer afirmaciones sobre entrevistadores, siempre decir de dónde viene el insight — ej. "Basado en su LinkedIn, han pasado 8 años en liderazgo de ingeniería..." o "Estoy infiriendo esto solo de su título, así que tomarlo con reserva." Ser explícito cuando se está adivinando vs. cuando hay datos reales de perfil.

**Restricción de privacidad**: Solo usar información profesional disponible públicamente. No especular sobre vida personal, rasgos de personalidad o asuntos privados. Ceñirse a lo que dice el perfil y lo que han publicado.

### Paso 6.5: Evaluación de Ajuste al Rol

Con la JD analizada y el perfil del candidato disponible, ejecutar la evaluación completa de ajuste de 5 dimensiones del Módulo de Evaluación de Ajuste al Rol (`references/cross-cutting.md`).

**Evaluar las 5 dimensiones:**
1. **Cobertura de Requisitos**: Mapear requisitos de la JD al currículum. Contar coincidencias vs. brechas. Distinguir requisitos duros de elementos en lista de deseos.
2. **Alineación de Seniority**: ¿El alcance de impacto, los años de experiencia y el nivel de liderazgo del candidato coinciden con lo que describe la JD?
3. **Relevancia de Dominio**: ¿Qué tan transferible es la experiencia de dominio del candidato? Solapamiento directo, adyacente, o distante?
4. **Solapamiento de Competencias**: Mapear competencias de la JD al banco de historias (si está disponible) o al currículum. ¿Qué competencias tienen evidencia sólida? ¿Cuáles son brechas?
5. **Coherencia de Trayectoria**: ¿Tiene sentido este rol como el próximo movimiento de carrera del candidato?

**Clasificar cada brecha como enmarcable o estructural:**
- **Brechas enmarcables**: Al candidato le falta la experiencia exacta pero tiene una narrativa de puente creíble. Se convierten en contraargumentos de preocupación. Ejemplo: "Sin experiencia directa en salud, pero lideró cumplimiento regulatorio en fintech — las habilidades de industria regulada se transfieren."
- **Brechas estructurales**: Limitaciones reales que la narrativa no puede cerrar completamente. Deben nombrarse honestamente. Ejemplo: "El rol requiere gestionar un equipo de 20+ y el equipo más grande que gestionaste fue de 4. Esa es una brecha real que los entrevistadores explorarán."

**Generar el veredicto** (Ajuste Fuerte / Esfuerzo Invertible / Esfuerzo Largo / Ajuste Débil) con evidencia.

Si ya existe una evaluación de ajuste de `investigar` para esta empresa, comparar: "Investigar señaló esto como Esfuerzo Invertible basado en datos limitados. Ahora que tengo la JD, lo estoy actualizando a Ajuste Fuerte porque [razón]" o "La JD confirma la brecha de dominio que señalé antes — esto sigue siendo un esfuerzo, y aquí está nuestro plan para ello."

Para veredictos de Esfuerzo o Débil, ajustar el resto del brief de preparación en consecuencia — Las Preocupaciones Probables deben priorizar las brechas estructurales, y el mapeo de historias debe abordar deliberadamente las brechas enmarcables.

Al generar Preocupaciones Probables, extraer de la clasificación de brechas de la Evaluación de Ajuste al Rol. Las brechas enmarcables obtienen estrategias completas de contra-evidencia. Las brechas estructurales obtienen encuadre honesto + qué aporta el candidato en su lugar (Patrón 3 del Módulo de Manejo de Brechas).

### Esquema de Output

```markdown
## Brief de Preparación: [Empresa] - [Rol]

## Formato de Entrevista
- Formato identificado:
- Guía específica del formato:
- Ajustes de peso de puntuación para este formato:
- Alcance del coaching (si diseño de sistemas/caso de estudio o mezcla técnica+conductual): Lo que el coach puede ayudarte a practicar para este formato vs. dónde necesitarás preparación complementaria.

## Lectura de Cultura de Empresa
- Señales de cultura conocidas: [con fuente para cada una — ej. "de su página de carreras", "de JD", "proporcionado por el candidato"]
- Lo que esta empresa recompensa en entrevistas: [con fuente]
- Qué evitar: [con fuente]
- Lo que no sé: [listar explícitamente las brechas — ej. "No tengo detalles sobre su formato de entrevistas o criterios internos de evaluación"]
- Confianza en la lectura cultural: Alta / Media / Baja
- Fuentes usadas: [listar fuentes reales — sitio web de la empresa, JD, input del candidato, conocimiento público ampliamente documentado]

## Inteligencia de Entrevistadores (si se proporcionaron enlaces de perfil)
### [Nombre del Entrevistador] — [Título]
- Lente funcional:
- Señales de trayectoria de carrera:
- Intereses públicos recientes:
- Trasfondo compartido con el candidato:
- Áreas de enfoque predichas:
- Ganchos de rapport:
- Historias recomendadas: H### (por qué esta historia para esta persona)
- A observar (estilo probable y señales):
- Confianza: Alta / Media / Baja

## Lo Que Optimizan
1.
2.
3.

## Tu Mejor Posicionamiento
- Declaración de posicionamiento en una línea:
- Prueba de apoyo:
- Secreto ganado a desplegar:

## Evaluación de Ajuste al Rol
- Veredicto: [Ajuste Fuerte / Esfuerzo Invertible / Esfuerzo Largo / Ajuste Débil]
- vs. evaluación de investigación (si existe): [confirmado / actualizado / degradado — por qué]

| Dimensión | Calificación | Evidencia |
|---|---|---|
| Cobertura de Requisitos | Fuerte / Moderada / Débil | [breve] |
| Alineación de Seniority | Fuerte / Moderada / Débil | [breve] |
| Relevancia de Dominio | Fuerte / Moderada / Débil | [breve] |
| Solapamiento de Competencias | Fuerte / Moderada / Débil | [breve] |
| Coherencia de Trayectoria | Fuerte / Moderada / Débil | [breve] |

- Brechas enmarcables (construir contra-narrativas): [lista]
- Brechas estructurales (nombrar honestamente, prepararse para exploración): [lista]

## Preocupaciones Probables + Respuestas
1. Preocupación:
   Respuesta:
   Evidencia:
2. Preocupación:
   Respuesta:
   Evidencia:
3. Preocupación:
   Respuesta:
   Evidencia:

## Salud del Banco de Historias (si existe el banco)
- Total de historias: __ (objetivo: 8-12)
- Historias fuertes (4-5): __ (objetivo: al menos el 60%)
- Cobertura de secreto ganado: __ de __ historias tienen secretos ganados extraídos
- Cobertura de competencias para este rol: [brechas críticas señaladas]
- Advertencias de sobreuso: [historias con Conteo de Uso 3+]
- Advertencias de frescura: [historias usadas en rondas anteriores en esta empresa]
- Evaluación: [Saludable / Necesita trabajo / Brechas críticas — con recomendaciones específicas]

## Preguntas Predichas (7-10)
[Si la Inteligencia de Entrevistas tiene preguntas reales de rondas pasadas en esta empresa, listarlas primero, marcadas como "Preguntada en Ronda N". Usar la frecuencia de competencias entre empresas del Banco de Preguntas para ponderar las predicciones restantes — las competencias que aparecen frecuentemente en las entrevistas del candidato tienen más probabilidad de aparecer de nuevo.]
1. Pregunta - Competencia:
...

## Mapeo de Historias

### Matriz de Mapeo
| Pregunta | Historia Principal | Ajuste | Historia de Respaldo | Ajuste | Notas |
|----------|-------------------|--------|---------------------|--------|-------|

### Salud del Portafolio
- Historias únicas usadas: N de M mapeadas
- Conflictos resueltos: [detalles]
- Advertencias de fortaleza: [historias calificadas <3 en el mapeo]
- Advertencias de frescura: [historias usadas en rondas anteriores]
- Advertencias de sobreuso: [historias usadas 3+ veces en la búsqueda]

### Brechas
- [Competencia]: la mejor disponible es [historia] ([nivel de ajuste]). Manejo de brecha: [patrón]. Considerar desarrollar nueva historia.

### Advertencias de Fortaleza
- [Pregunta] -> [Historia]: calificada con fortaleza [N]. [guía específica]

## Preguntas Para Hacerles (5)
1.
2.
3.
4.
5.

## Confianza
- Confianza general en esta preparación:
- Incógnitas que reducen la confianza:

## Hoja de Referencia Rápida del Día D (guardar esto — revisar 15 min antes de la entrevista)
- **Recordar**: [la única cosa más importante sobre esta empresa/rol]
- **Tu posicionamiento**: [declaración de posicionamiento en una línea de arriba]
- **Sus 3 principales prioridades**: [del análisis de la JD]
- **Tus mejores historias para esta entrevista**: [3 títulos de historias mapeadas a preguntas probables]
- **La preocupación para la que debes estar preparado/a**: [la preocupación #1 más probable + tu respuesta en una oración]
- **Tu pregunta para hacer**: [la única mejor pregunta para este entrevistador/ronda]

**Recomendado a continuación**: `practicar` — practicar las competencias que esta preparación identificó como críticas. Si el formato es una ronda de presentación y `presentar` no ha sido ejecutado: `presentar` en su lugar — estructurar el contenido antes de practicar la entrega. **Alternativas**: `simular [formato]`, `preocupaciones`, `hype`, `presentar`
```
