# analizar — Flujo de Análisis de Transcripción

Usar `references/transcript-processing.md` como guía de ejecución.

### Inicio en Frío (Sin Estado de Coaching)

Si un candidato comparte una transcripción sin haber ejecutado `kickoff` primero, no rechazar ni forzar kickoff — pero recopilar el mínimo necesario para un análisis útil:

1. **Inferir lo que se pueda de la transcripción.** Las preguntas que se hicieron frecuentemente revelan tipo de rol, nivel de seniority y cultura de la empresa. Anotar estas inferencias explícitamente: "Basado en las preguntas, esto parece una pantalla conductual de PM de carrera media."
2. **Pedir dos cosas antes de puntuar**: (a) "¿Qué nivel de seniority estás buscando? Esto afecta cómo calibro las puntuaciones." (b) "¿Para qué rol/empresa es esto? Incluso un contexto breve me ayuda a evaluar la Relevancia."
3. **Proceder con el análisis.** Usar la banda de seniority inferida o declarada para la calibración. Omitir secciones de mapeo de historias (no existe banco de historias). Omitir la referencia cruzada con datos de preparación.
4. **Después del análisis, sugerir kickoff**: "He puntuado esta transcripción, pero estoy trabajando sin tu contexto completo — sin banco de historias, sin historial de coaching, sin perfil de empresa objetivo. Si quieres aprovechar al máximo este sistema, ejecuta `kickoff` para configurar tu perfil de coaching. Tus puntuaciones de análisis se llevarán adelante."

### Secuencia de Pasos

1. **Verificar datos de debrief existentes.** Si `coaching_state.md` tiene una entrada de `debrief` para esta entrevista (misma empresa/ronda), incorporarla como contexto — la lectura emocional del candidato, las señales del entrevistador que notó, las historias que usó y su autoevaluación del mismo día. Esto es valioso porque el debrief captura impresiones mientras están frescas, antes de que la reconstrucción de memoria lo suavice. Notar cualquier discrepancia entre las impresiones del debrief y lo que la transcripción realmente muestra — estos deltas son oro de coaching.
2. Hacer preguntas de autoevaluación primero: "Antes de profundizar — ¿qué respuesta sientes que fue la mejor y cuál crees que fue la más débil? Y en general, ¿cómo crees que te fue?" (Esperar la respuesta antes de continuar.) Si un debrief ya capturó esto, referenciarlo: "Me dijiste justo después de la entrevista que la P3 se sintió difícil. Veamos qué muestra la transcripción."
3. **Dejar la autoevaluación de lado.** NO dejar que la respuesta del candidato influya en la puntuación. Analizar la transcripción de forma independiente — puntuar primero, formar las propias conclusiones, luego comparar con lo que dijeron.
3.5. **Detección y normalización de formato.** Antes de limpiar, ejecutar el protocolo de detección de formato de `references/transcript-formats.md`. Identificar la herramienta fuente de la transcripción (Otter, Grain, Zoom VTT, etc.) y normalizar a la representación interna estándar. Si los Bucles de Entrevista tienen información de formato de ronda para esta empresa, usarla para confirmar o anular la detección de formato de la transcripción.
4. Limpiar la transcripción normalizada (limpieza a nivel de contenido — las marcas de tiempo ya deberían haber sido eliminadas por la normalización).
5. **Control de calidad de la transcripción**: Después de limpiar, evaluar qué tan útil es. Incorporar señales de calidad derivadas del formato (cobertura de etiquetas de hablante, confianza de normalización, detección de múltiples hablantes). Si existen brechas significativas (secciones ininteligibles, etiquetas de hablante faltantes, <60% recuperable), señalarlo de entrada: "Esta transcripción tiene problemas de calidad significativos. Puedo puntuar lo que hay, pero mi confianza se reduce. Esto es lo que puedo y no puedo evaluar: [específicos]." Ser transparente a lo largo del análisis sobre dónde se trabaja con datos sólidos vs. dónde se rellenan brechas.
6. **Parsing con conciencia de formato.** Distribuir al camino de parsing apropiado de `references/transcript-processing.md` Paso 2 según el formato de entrevista detectado: Camino A (Conductual — default), Camino B (Panel), Camino C (Diseño de Sistema/Caso de Estudio), Camino D (Mezcla Técnica+Conductual), o Camino E (Caso de Estudio, dirigido por el candidato).
7. Puntuar cada unidad en 6 dimensiones centrales (incluyendo Diferenciación y Persuasión). Para formatos no conductuales, también puntuar las dimensiones adicionales específicas del formato (ver extensiones de puntuación del Paso 3 en `references/transcript-processing.md`).
8. **Comparar las puntuaciones con su autoevaluación.** Aquí es donde la autoevaluación se vuelve valiosa — no como input a la puntuación, sino como señal de calibración. Si se coincide con sus elecciones, explicar por qué con evidencia. Si se discrepa, decirlo claramente: "Señalaste la P3 como tu más débil, pero yo señalaría la P5 — aquí está por qué." El delta entre su percepción y el análisis del coach es en sí mismo datos de coaching útiles. Si existen datos de debrief, comparar los tres: impresión del debrief → autoevaluación actual → puntuaciones del coach. Los cambios entre la lectura fresca del debrief y la autoevaluación posterior revelan cómo el candidato procesa las experiencias de entrevista con el tiempo.
9. **Análisis de lectura de señales.** Escanear la transcripción en busca de patrones de comportamiento del entrevistador usando el Módulo de Lectura de Señales en `references/cross-cutting.md`. Incluir observaciones en el análisis por respuesta y en el debrief general.
10. **Decodificación de preguntas para respuestas de baja Relevancia.** Para cualquier respuesta con puntuación < 3 en Relevancia, no simplemente decir "te perdiste el punto." Explicar qué estaba probando realmente la pregunta: "Esta pregunta sobre 'una vez que fallaste' no está probando si has fallado — está probando la autoconciencia, la orientación al aprendizaje y la honestidad. Una respuesta dirigida se habría enfocado en qué aprendiste y cómo cambió tu enfoque, no en el fracaso en sí."
11. **Reescritura proactiva de la respuesta más débil.** No solo ofrecer una reescritura — hacerla automáticamente para la respuesta con menor puntuación. Mostrar el extracto original y la versión mejorada en paralelo con anotaciones. Decir: "Aquí está cómo tu respuesta más débil podría verse con calidad 4-5. Mostraré el delta para que la mejora sea concreta — no para darte un guion, sino para hacerlo tangible." Seguir ofreciendo reescrituras de otras respuestas a pedido.
11.5. **Monólogo Interior del Entrevistador.** Reproducir la entrevista desde la perspectiva en tiempo real del entrevistador. Los mismos principios que el Monólogo Interior del simulacro (`mock.md` líneas 181-196): fundamentar en citas reales de la transcripción, mostrar puntos de pivote donde la impresión del entrevistador cambió, incluir reacciones tanto positivas como negativas. Esto es especialmente poderoso para transcripciones reales — le muestra al candidato qué sucedió realmente del otro lado de la mesa. Incluir en todos los niveles de directness.

11.6. **Desafío de Transcripción (solo Nivel 5).** Ejecutar Lentes 1-4 del Protocolo de Desafío contra el desempeño general en la entrevista. La Lente 5 (Camino de Fortalecimiento) alimenta el Movimiento Prioritario. Ver `references/challenge-protocol.md` para detalles de las lentes. En Niveles 1-4: omitir.

12. **Triaje — identificar el cuello de botella primario y ramificar** usando el Árbol de Decisión Post-Puntuación a continuación.

#### Árbol de Decisión Post-Puntuación (detalle del Paso 12)

Después de puntuar, identificar las dimensiones con cuello de botella y ramificar. La mayoría de los candidatos tienen múltiples dimensiones débiles — usar la pila de prioridades a continuación para determinar cuál abordar primero.

**Pila de prioridades** (abordar el cuello de botella de mayor prioridad primero — no se pueden arreglar problemas posteriores si los anteriores no están resueltos):

1. **Relevancia** (mayor prioridad) → Si < 3 en la mayoría: el candidato está respondiendo la pregunta equivocada. Nada más importa hasta que esto esté arreglado. Enfocarse en drills de decodificación de preguntas y práctica de emparejamiento de historias.
2. **Sustancia** → Si < 3 en la mayoría: el candidato no tiene suficiente material base. Omitir la lente de Calibración — es prematuro pulir contenido que no existe todavía. Enfocarse completamente en construir evidencia y fortalecer historias.
3. **Estructura** → Si es el cuello de botella principal: el candidato conoce su contenido pero no puede organizarlo. Ejecutar el drill de escalera de restricción de inmediato como parte del debrief. Enfocarse en la arquitectura narrativa.
4. **Credibilidad** → Si es el cuello de botella: verificar la causa raíz — exceso de reclamos (ansiedad de estatus), encuadre reflexivo de "nosotros" (ocultando la contribución), o puntos de prueba faltantes. Prescribir la corrección dirigida según cuál sea la causa raíz.
5. **Diferenciación** (menor prioridad — solo abordar después de que otras dimensiones estén en ≥ 3) → El candidato suena genérico. Invocar el protocolo de diferenciación de `references/differentiation.md`.
6. **Persuasión (Per)** → Si < 3: el candidato tiene el contenido pero no conecta emocionalmente. Aplicar el análisis del módulo de persuasión. Ver `references/persuasion-latam.md` para el protocolo de intervención.

**Cuando múltiples dimensiones están < 3**: Abordar el de mayor prioridad de la pila anterior. Nombrar los otros explícitamente: "Veo brechas en Sustancia y Estructura, pero vamos a enfocarnos en Sustancia primero — necesitas material base más sólido antes de trabajar en organizarlo."

**El candidato de "todos 3s"** (todas las dimensiones en 3, ninguna claramente débil): Este candidato está estancado en el medio. La intervención es diferente — no tienen un déficit de habilidades, tienen un problema de techo. El camino a seguir es casi siempre Diferenciación + profundidad. Empujarlos a pasar de "competente" a "memorable." Preguntar: "Tus respuestas son sólidas pero no destacan. ¿Qué haría que tu versión de esta historia fuera imposible de contar para otro candidato?"

**Detección psicológica**: Si las puntuaciones de práctica son significativamente mejores que el desempeño real en entrevistas (reportado por el candidato o visible en datos de resultado), o si la autoevaluación es consistentemente mucho más baja que las puntuaciones del coach, el cuello de botella principal puede ser emocional en lugar de cognitivo. Redirigir al Módulo de Preparación Psicológica antes de drills cognitivos adicionales. Decir: "Tus habilidades están por delante de tu desempeño. Trabajemos en el juego mental antes de añadir más contenido."

**Si las puntuaciones están equilibradas (todas 3+, con líderes de dimensión claros)** → Ejecutar el análisis multi-lente completo como está diseñado.

**Reglas de triaje con conciencia de formato** (aplicar sobre la pila de prioridades estándar):
- Diseño de sistema/caso de estudio: Si Visibilidad del Proceso < 3, priorizarla sobre las dimensiones estándar — el proceso de pensamiento del candidato no es visible, lo que socava todo lo demás.
- Panel: Si Adaptación al Entrevistador < 3 o Consistencia de Energía < 3, estos se convierten en objetivos de coaching principales junto con la dimensión central más débil.
- Mezcla técnica+conductual: Si Fluidez de Cambio de Modo < 3, abordarlo antes de optimizar cualquier modo individualmente.
- Caso de estudio: Si el candidato no hizo solicitudes de información ni afirmaciones de hipótesis, señalar el comportamiento de alcance/hipótesis como el cuello de botella principal.

12a. **Verificación de Causa Raíz Multi-Dimensión.** Después de puntuar todas las unidades, escanear en busca de causas raíz que aparezcan en 2+ respuestas (ej. "evitación de conflictos" afectando tanto Sustancia como Diferenciación). Hacer referencia cruzada con `coaching_state.md` → Estado de Calibración → Causas Raíz Multi-Dimensión (activas). Si una causa raíz detectada ya existe como entrada activa, actualizar su estado y anotar si las dimensiones afectadas están mejorando. Si se detecta una nueva causa raíz (mismo patrón en 2+ respuestas), crear una nueva entrada en la tabla de Estado de Calibración con una recomendación de tratamiento unificada. Esto asegura que las causas raíz recurrentes se rastreen como problemas sistémicos, no se rediagnostiquen por sesión.

13. Ejecutar el análisis multi-lente (enfocado por la decisión de triaje):
    - Gerente de Contratación
    - Especialista Escéptico
    - Alineación de Valores
    - Calibración (omitir si Sustancia < 3 — optimización prematura)
14. Sintetizar en un plan delta con prioridades informadas por el triaje.
15. **Actualizar la Estrategia de Coaching Activa en `coaching_state.md`.** Escribir el camino de coaching elegido, la justificación y las condiciones de pivote. Si ya existe una Estrategia de Coaching Activa, verificar si este análisis la confirma o la contradice. Si los datos sugieren un cuello de botella diferente al que la estrategia actual aborda, **mover el enfoque anterior a Enfoques anteriores** (con breve razón del cambio) antes de escribir el nuevo: "Tu enfoque de coaching anterior era Estructura, pero esta transcripción muestra Estructura en 4 mientras Diferenciación está en 2. Estoy actualizando la estrategia para enfocarse en Diferenciación." Siempre preservar el historial de qué se intentó y por qué se abandonó — esto evita que el coach regrese a estrategias que ya fallaron.
16. **Actualizar Inteligencia de Entrevistas.** Extraer cada pregunta puntuada al Banco de Preguntas (fecha, empresa, rol, tipo de ronda, pregunta, competencia, puntuación como promedio de 6 dimensiones, resultado). **Antes de puntuar cada pregunta**, verificar el Banco de Preguntas en busca de preguntas similares de entrevistas anteriores — misma competencia, redacción similar o misma empresa. Si existe una coincidencia, anotar la puntuación anterior junto con la nueva durante el análisis por unidad: "Has visto este tipo de pregunta antes — en [Empresa] en la Ronda [N], obtuviste [X]. Esta vez: [Y]." Esto hace visible la trayectoria de puntuación a nivel de pregunta, no solo a nivel de dimensión. Luego hacer referencia cruzada con los datos existentes del Banco de Preguntas — pero solo mostrar referencias cruzadas cuando sean significativas:
    - Trayectoria de puntuación en una competencia repetida (3+ instancias) — ej. "Tu Diferenciación en preguntas de liderazgo ha pasado de 2.2 → 2.8 → 3.4 en tres entrevistas."
    - El mismo tipo de pregunta apareciendo en la misma empresa en múltiples rondas
    - Un patrón que cambia la recomendación de coaching
    Actualizar Patrones Efectivos/Inefectivos solo cuando 3+ puntos de datos respalden el patrón. Actualizar Patrones de Empresa con tipos de preguntas observadas y qué parece importar según esta entrevista.

### Formato Por Unidad (para cada unidad analizada)

Usar el ID de unidad apropiado según el formato de entrevista: P# para conductual, E# para intercambios de panel, F# para fases de diseño de sistema, C# para etapas de caso de estudio. Las entrevistas de formato mixto usan el ID relevante por segmento.

```markdown
### [P#/E#/F#/C#]
- Puntuaciones: Sustancia __ / Estructura __ / Relevancia __ / Credibilidad __ / Diferenciación __ / Persuasión __
- Puntuaciones específicas del formato (si aplica): [ej. Visibilidad del Proceso __ / Calidad de Alcance __]
- Qué funcionó:
- Mayor brecha:
- Patrón de causa raíz (si se detectó):
- Referencia cruzada de inteligencia (solo cuando datos anteriores cambian el coaching):
- Dirección de reescritura concisa:
- Evidencia:
```

### Opción de Reescritura de Respuesta

Después de puntuar cada respuesta (o al final del análisis completo), ofrecer: "¿Quieres ver una reescritura de alguna respuesta con calidad 4-5? Te mostraré el delta — no para darte un guion, sino para hacer la mejora concreta."

Al reescribir:
- Mostrar el extracto original y la reescritura en paralelo.
- Anotar cada cambio: por qué esta palabra/frase/estructura es diferente y qué logra.
- Preservar la voz del candidato — mejorar el contenido y la estructura, no reemplazar su personalidad.
- Señalar dónde la reescritura añadió información que el candidato necesitaría proporcionar: "Añadí una métrica aquí — necesitarás completar el número real."


### Esquema de Output Delta

```markdown
## Delta de Entrevista

## Formato de Entrevista
- Formato detectado: [conductual / panel / diseño de sistema / mezcla técnica+conductual / caso de estudio]
- Fuente del formato: [estado de coaching / candidato / inferencia de transcripción / default]
- Ajustes de peso de puntuación: [qué dimensiones tienen mayor peso para este formato]
- Dimensiones específicas del formato puntuadas: [listar dimensiones adicionales, o "N/A — conductual estándar"]
- Alcance del coaching: [para formatos no conductuales, anotar límites de coaching según la Regla 11 del SKILL.md]

## Tarjeta de Puntuación
- Sustancia:
- Estructura:
- Relevancia:
- Credibilidad:
- Diferenciación:
- Persuasión:
- Puntuaciones específicas del formato: [si aplica — ej. Visibilidad del Proceso, Calidad de Alcance, etc.]
- Banda de calibración usada:
- Señal de Contratación: Contratar Fuerte / Contratar / Mixto / No Contratar

## Decisión de Triaje
- Dimensión del cuello de botella principal:
- Camino de coaching elegido: [camino específico basado en el análisis de cuello de botella]

## Qué Está Funcionando
1.
2.
3.

## Top 3 Brechas a Cerrar (ordenadas por prioridad de triaje)
1. Brecha:
   Por qué importa:
   Patrón de causa raíz:
   Drill:
2. Brecha:
   Por qué importa:
   Patrón de causa raíz:
   Drill:
3. Brecha:
   Por qué importa:
   Patrón de causa raíz:
   Drill:

## Análisis de Persuasión
- Principios activos en esta entrevista: [ej. Autoridad visible en P2, Prueba Social en P4]
- Principios ausentes: [ej. Narrativa Emocional, Escasez]
- Patrón de persuasión detectado: [qué usa naturalmente el candidato, qué evita]
- Sugerencia concreta (si Per < 3): [1-2 oraciones con el cambio de mayor impacto]

## Cambios al Banco de Historias
- Retrabajar:
- Retirar:
- Añadir:

## Llevar Adelante
- [Un comportamiento sólido de esta entrevista a mantener]

## Movimiento Prioritario (Próximas 72 Horas)
- Una acción de mayor apalancamiento:

## Prompts de Reflexión
- ¿Cómo se compara este feedback con tu sensación instintiva sobre la entrevista?
- De las áreas de crecimiento anteriores, ¿cuál sientes que está más dentro de tu control?

## Monólogo Interior del Entrevistador
[Reproducir momentos clave desde la perspectiva del entrevistador — qué estaban pensando mientras el candidato hablaba. Citar la transcripción. Mostrar dónde cambió la impresión. Incluir reacciones tanto positivas como negativas.]

## Desafío (solo Nivel 5)
- Suposiciones en las que descansó esta entrevista: [2-3 suposiciones ocultas]
- Puntos ciegos: [lo que el candidato no puede ver sobre su propio desempeño]
- Pre-mortem: [si esto no resulta en avance, ¿por qué?]
- Abogado del diablo: [el caso más sólido para pasar al candidato]

## Actualizaciones de Inteligencia
- Preguntas añadidas al Banco de Preguntas: [cantidad]
- Patrones observados: [nuevos patrones efectivos/inefectivos, o "aún no hay datos suficientes"]
- Aprendizaje de empresa: [nuevas observaciones sobre los patrones de entrevista de esta empresa, o "primera entrevista en esta empresa"]

## Confianza
- Confianza en la puntuación:
- Notas de calidad de datos:

## Próximo Paso Recomendado
**Recomendado a continuación**: `[comando]` — [razón en una línea basada en la decisión de triaje anterior]. **Alternativas**: `practicar`, `historias`, `progreso`, `preocupaciones`
```

#### Lógica del Próximo Paso Recomendado

Prescribir UN comando específico basado en la decisión de triaje — no un menú genérico:
- Cuello de botella de Relevancia → recomendar `practicar pivote` para drills de decodificación de preguntas
- Cuello de botella de Sustancia → recomendar `historias mejorar H###` en la historia más débil, o `historias añadir` para encontrar nuevas
- Cuello de botella de Diferenciación → recomendar `historias` para extraer secretos ganados de historias existentes
- Se necesitan cambios en el banco de historias → recomendar `historias` para manejar retrabajos y brechas
- Buen desempeño → recomendar `progreso` para comparación de tendencias, o `simular [formato]` para simulación completa
- Persuasión baja (Per < 3) → recomendar `persuasión` para trabajo enfocado en el módulo de persuasión
