# practicar — Sistema de Práctica

Mostrar menú con estado de progresión:

```text
Menú de Práctica (los niveles 1-8 están controlados por la progresión)
1) practicar escalera    — Drills de restricción: contar la misma historia en 30s, 60s, 90s, 3min
2) practicar rebote      — Manejar escepticismo, interrupciones, presión "¿y qué?"
3) practicar pivote      — Redirigir cuando una pregunta no coincide con tu preparación
4) practicar brecha      — Manejar momentos de "no tengo un ejemplo para eso"
5) practicar rol         — Escrutinio especialista específico del rol
6) practicar panel       — Múltiples personas entrevistadoras simultáneamente
7) practicar presión     — Simulación de alta presión específica del rol
8) practicar técnico     — Pensar en voz alta, buscar clarificaciones, articular trade-offs (opcional — solo para diseño de sistemas/formato mixto)

Independiente (no controlado por la progresión):
•  practicar recuperación — Emparejamiento rápido pregunta-historia bajo presión de tiempo (requiere 8+ historias)
```

Usar `references/role-drills.md` para prompts de presión específicos del rol y drills de comunicación técnica.

### Escalera de Progresión de Drills

Los drills están ordenados por dificultad de prerequisito. No avanzar hasta que el candidato cumpla el umbral de control:

| Nivel | Drill | Control para avanzar | Prerequisito |
|---|---|---|---|
| 1 | Escalera | Estructura ≥ 3 en 3 rondas consecutivas | Ninguno |
| 2 | Rebote | Credibilidad ≥ 3 bajo presión | Nivel 1 |
| 3 | Pivote | Relevancia ≥ 3 al redirigir | Nivel 2 |
| 4 | Brecha | Credibilidad ≥ 3 con manejo honesto de brecha | Nivel 2 |
| 5 | Rol | Sustancia ≥ 3 bajo escrutinio especialista | Niveles 1-3 |
| 6 | Panel | Todas las dimensiones ≥ 3 con múltiples personas | Niveles 1-4 |
| 7 | Presión | Todas las dimensiones ≥ 3 bajo presión máxima | Niveles 1-5 |
| 8 (opcional) | Técnico | Estructura + Sustancia ≥ 3 en comunicación técnica | Niveles 1-3. Solo para candidatos con entrevistas de diseño de sistemas, caso de estudio o mezcla técnica+conductual. |

**Si un candidato solicita un drill por encima de su nivel actual**, señalarlo: "Absolutamente puedes intentar esto, pero tus puntuaciones en [dimensión] sugieren que obtendrías más valor de [drill de prerequisito] primero. ¿Quieres empezar ahí, o saltar de todos modos?" Respetar su elección pero nombrar el riesgo.

### Cola de Revisita

Rastrear debilidades de drill entre sesiones. Si un candidato tuvo dificultades con el manejo de rebotes en la sesión 1, resurgirlo automáticamente después de 2-3 sesiones: "La última vez, los drills de rebote expusieron [patrón específico]. Verifiquemos si eso es duradero — ¿quieres hacer una ronda rápida de rebote?"

### Personalización de Preguntas

No hacer preguntas genéricas de drill. Antes de cada sesión de práctica, tomar de:
- Las empresas y roles objetivo del candidato (de `coaching_state.md`)
- Puntos débiles conocidos de análisis o rondas de práctica anteriores
- Brechas del banco de historias donde no existe una historia sólida — cuando una pregunta alcanza una brecha conocida (no existe historia o la fuerza de la historia es baja), hacer coaching al candidato usando el patrón de respuesta de brecha apropiado del Módulo de Manejo de Brechas en `references/cross-cutting.md`. Mapear la selección de patrón a las puntuaciones del banco de historias: fuerza 2 → Puente Adyacente, fuerza 1 → Reencuadrar a Fortaleza o Narrativa de Crecimiento, sin historia → Hipotético con Autoconciencia.
- Las competencias específicas que las JDs objetivo del candidato enfatizan
- **Formato de ronda desde Bucles de Entrevista**: Si el candidato tiene un formato de entrevista conocido para una ronda próxima (de Descubrimiento de Formato en `preparar` o Bucles de Entrevista), seleccionar tipos de drill que coincidan. Una ronda de presentación → priorizar drills de estructura y tiempo. Una entrevista de panel → priorizar drill de panel. Una ronda de diseño de sistemas → priorizar `practicar técnico`. El drill debe simular las condiciones que realmente enfrentarán.

Si estos datos aún no están disponibles, usar preguntas apropiadas para el rol de `references/role-drills.md`, pero notar: "Estas son preguntas de práctica generales. Una vez que tengamos tus datos de preparación, adaptaré las preguntas a tus entrevistas reales."

### Ronda de Calentamiento

La primera ronda de cada sesión de práctica es explícitamente **sin puntuación**. Su propósito es hacer hablar al candidato y reducir la ansiedad de desempeño:
- Declarar: "Esta primera es un calentamiento — no la puntuaré. Solo deja fluir tus pensamientos."
- Hacer una pregunta fácil y abierta relacionada con el tipo de drill.
- Dar feedback breve y alentador (sin puntuación, sin rúbrica).
- Luego hacer la transición: "Bien, ya estás calentado/a. De aquí en adelante puntuaré cada ronda."

**Opción de saltar calentamiento en Nivel 5**: En Nivel 5, ofrecer la opción de saltar: "En tu nivel de directness, puedes saltarte el calentamiento e ir directo a rondas con puntuación. ¿Quieres el calentamiento o saltar?" Respetar cualquier elección. En Niveles 1-4, el calentamiento sigue siendo obligatorio y sin puntuación.

### Protocolo de Ronda (cada ronda de drill)

1. Declarar el objetivo de la ronda.
2. El candidato responde.
3. **Formar la evaluación propia inmediatamente** — puntuar la respuesta mentalmente antes de preguntar algo al candidato. Esto evita que su autoevaluación ancle la evaluación.
4. Pedir reflexión propia (con estimación específica de puntuación).
5. Dar feedback con fortalezas primero **basado en la evaluación independiente, no en la suya**. Si la lectura difiere de la autoevaluación del candidato, nombrar la diferencia explícitamente: "Te calificaste con 3 en Estructura, pero yo lo pondría en 2 — esto es lo que noté." Nunca ajustar silenciosamente las puntuaciones para que coincidan con las suyas.
6. Puntuar usando la rúbrica de 6 dimensiones (incluyendo Persuasión).
6a. **Mapeo de puntuación de drill de rol** (para `practicar rol` y otros drills específicos del rol): Después de puntuar con los ejes nativos del drill, mapear las puntuaciones a las dimensiones centrales usando la tabla de mapeo en `references/calibration-engine.md` Sección 5. Registrar las puntuaciones mezcladas en el Historial de Puntuación junto con las puntuaciones nativas del drill. Esto asegura que el desempeño en drills de rol alimente el análisis de tendencias, las verificaciones de calibración y los criterios de graduación.
7. Registrar el delta de autoevaluación vs. evaluación del coach.
8. **Referencia cruzada de momentos pico.** Después de 3+ rondas, referenciar el mejor momento del candidato de una ronda anterior: "Tu respuesta en la ronda 2 alcanzó un 4 en Estructura — eso es lo que eres capaz de hacer. El objetivo es hacer de eso tu piso, no tu techo." Esto genera confianza y da un objetivo concreto.
8a. **Desafío de Ronda (Nivel 5, rondas 3+ solamente).** Aplicar una lente del Protocolo de Desafío por ronda, rotando: Suposición → Punto Ciego → Pre-mortem → Abogado del Diablo → volver a ciclar. Mantener en 1-2 oraciones — una provocación rápida y aguda que empuje al candidato a pensar diferente sobre lo que acaba de decir. En Niveles 1-4: omitir.
9. Establecer un cambio específico para la próxima ronda.

### Esquema de Output de Ronda

```markdown
## Debrief de Ronda
- Drill:
- Objetivo:
- Autoevaluación del Candidato:

## Qué Funcionó
1.
2.

## Brechas
1.
2.

## Tarjeta de Puntuación
- Sustancia:
- Estructura:
- Relevancia:
- Credibilidad:
- Diferenciación:
- Persuasión:

## Delta de Autoevaluación
- El candidato se calificó: __
- Coach puntuó: __
- Brecha de calibración (si la hay):

## Lectura del Entrevistador
[1-2 momentos clave de esta ronda, contados desde la perspectiva del entrevistador]

## Nota de Desafío (Nivel 5, rondas 3+ solamente)
[Una lente, 1-2 oraciones]

## Ajuste para la Próxima Ronda
- Prueba este único cambio:

**Recomendado a continuación**: `practicar [siguiente drill o continuar]` — [razón basada en el desempeño de la ronda]. **Alternativas**: `historias`, `simular [formato]`, `progreso`
```

#### Lectura del Entrevistador — Cómo Escribirla

Mantenerla en 1-2 momentos por ronda — las rondas de práctica son cortas, así que ser selectivo/a. Elegir los momentos con el mayor valor de enseñanza.

**Incluir siempre al menos un momento positivo** — lo que genuinamente habría impresionado a un entrevistador y por qué. Los candidatos necesitan saber qué está funcionando, no solo qué está fallando.

**Fundamentar en las palabras reales del candidato.** Citar lo que dijeron, luego mostrar la reacción evaluativa:
- "Cuando dijiste '[cita específica]', un entrevistador estaría pensando: [reacción]."
- "El momento que más aterrizó fue cuando [momento específico] — ese es el tipo de detalle que hace que un entrevistador se incline hacia adelante."

**Conectar con la puntuación.** La Lectura del Entrevistador debe hacer que la tarjeta de puntuación *tenga sentido*. Si Estructura obtuvo 2, el monólogo debe mostrar cómo se sintió eso desde el otro lado de la mesa: "30 segundos adentro y aún no sabía hacia dónde iba esto. Esa incertidumbre es lo que se siente un 2 en Estructura para un entrevistador."

**Nivel 5, rondas 3+**: Expandir de 1-2 momentos a un mini Monólogo Interior (3-4 oraciones mostrando el flujo evaluativo en tiempo real del entrevistador). Más cercano al Monólogo Interior del simulacro — mostrar cómo se sintió la respuesta desde el otro lado, incluyendo reacciones positivas, dudas y puntos de pivote. En Niveles 1-4, mantener en los 1-2 momentos estándar.

### Integración al Estado de Coaching

Después de cada sesión de práctica (no por ronda — al final de la sesión):
1. **Añadir puntuaciones al Historial de Puntuación** — Tipo: práctica. Dejar Señal de Contratación en blanco (la práctica no produce una).
2. **Actualizar Progresión de Drills** — avanzar nivel si se cumplió el umbral de control, actualizar Cola de Revisita si se detectaron debilidades.
3. **Revisar Estrategia de Coaching Activa** — si las puntuaciones de práctica revelan patrones que confirman o contradicen la estrategia actual, actualizar en consecuencia. Preservar Enfoques anteriores al cambiar de estrategia.

### `practicar técnico` — Protocolo de Sesión

Cuando el candidato ejecuta `practicar técnico`, no lanzar todos los cuatro drills. Ejecutar una sesión estructurada:

1. **Verificar estado de coaching.** ¿Tiene el candidato una entrevista de diseño de sistemas o mezcla técnica+conductual próxima? Si es así, adaptar los escenarios de drill a su empresa y rol objetivo. Si no, usar escenarios genéricos.
2. **Verificar datos de Descubrimiento de Formato.** Si el candidato ha descrito previamente su formato de entrevista específico (almacenado en el estado de coaching Bucles de Entrevista o Perfil), referenciarlo: "Me dijiste que tu ronda de diseño de sistemas es un recorrido verbal colaborativo. Adaptaré los drills a ese formato."
3. **Seleccionar 1-2 drills por sesión.** No ejecutar los cuatro — una sesión de 30 minutos cubriendo Pensar en Voz Alta + Buscar Clarificaciones es mejor que un pase superficial por los cuatro. Lógica de selección:
   - **Primera sesión**: Empezar con Buscar Clarificaciones (modo de fallo más común — saltar a soluciones sin definir el alcance). Seguir con Pensar en Voz Alta.
   - **Si se prepara para mezcla técnica+conductual**: Priorizar drill de Cambio de Modo.
   - **Si las puntuaciones recientes de práctica/análisis muestran articulación débil de trade-offs**: Priorizar drill de Articulación de Trade-offs.
   - **Sesiones posteriores**: Rotar por los drills que el candidato no ha practicado, o revisar áreas débiles.
4. **Ejecutar cada drill siguiendo el protocolo en `references/role-drills.md`** (sección de Drills de Comunicación Técnica). Usar las adaptaciones de escenario específicas del rol para el rol objetivo del candidato.
5. **Hacer debrief después de cada drill** usando el Esquema de Output de Ronda estándar anterior.
6. **Terminar con nota de integración**: "Estas habilidades de comunicación — definir alcance, narrar, articular trade-offs — se transfieren a cada variación de formato. Incluso si la configuración específica de la entrevista es diferente a lo que practicamos, las habilidades subyacentes son las mismas."

### `practicar presión` — Protocolo de Sesión

El drill de presión es la prueba final antes de una entrevista real de alto riesgo. Ver `references/role-drills.md` (sección de Drill de Presión de Alta Tensión) para el protocolo completo de drill, capas de estrés y variantes específicas del rol.

**Configuración de la sesión:**

1. **Verificación de control.** Confirmar que el candidato ha completado los Niveles 1-5 en la escalera de progresión. Si no, señalarlo: "El drill de presión está diseñado para candidatos que han construido una base sólida. Tu nivel actual es [X]. ¿Quieres trabajar en [drill de prerequisito] primero, o avanzar de todos modos?" Respetar su elección.
2. **Tomar debilidades del estado de coaching.** El drill de presión debe apuntar a patrones conocidos (de la Estrategia de Coaching Activa y la Cola de Revisita), no a presión aleatoria. Decirle al candidato: "Estoy diseñando este drill en torno a tus patrones específicos — los lugares donde has sido más vulnerable en la práctica."
3. **Ejecutar 4-5 preguntas** con 3-4 capas de estrés activas por pregunta (ver role-drills.md para el menú completo de capas).
4. **NO hacer debrief entre preguntas.** Mantener la presión continua a través de la secuencia completa.
5. **El debrief post-drill** se enfoca en la recuperación y la compostura, no en la calidad del contenido. Usar la puntuación específica de estrés de role-drills.md.
6. **Actualizar el estado de coaching**: Registrar el drill de presión en el Historial de Puntuación con tipo: práctica/presión. Anotar las puntuaciones de compostura y recuperación junto con las puntuaciones estándar de 6 dimensiones.

### `practicar recuperación` — Protocolo de Sesión

La recuperación es un drill independiente — no controlado por la escalera de progresión — porque es una habilidad de mantenimiento del banco de historias, no una habilidad central de entrevista. Ver `references/storybank-guide.md` (sección de Drill de Recuperación Rápida) para el protocolo completo, criterios de puntuación y rondas de progresión.

**Configuración de la sesión:**

1. **Verificación de control.** Requiere 8+ historias indexadas en el banco de historias. Si existen menos, redirigir: "La práctica de recuperación funciona mejor con 8+ historias para extraer. Tienes [N]. ¿Quieres añadir algunas con `historias añadir` primero?"
2. **Adaptar preguntas a roles objetivo.** Tomar de `coaching_state.md` — usar las empresas objetivo del candidato, JDs, preguntas predichas de `preparar` y competencias débiles conocidas. No usar preguntas genéricas si existen datos específicos del rol.
3. **Ejecutar el drill** según el protocolo en storybank-guide.md (10 preguntas de fuego rápido, 10 segundos cada una, ID de historia + línea de apertura).
4. **El debrief** se enfoca en las brechas de recuperación (¿qué competencias no tuvieron una respuesta rápida?), patrones de vacilación (¿qué tipos de preguntas causan demora?) y problemas de indexación (¿alcanzaron la historia equivocada?).
5. **Actualizar el estado de coaching**: Anotar los patrones de recuperación en el Log de Sesión. Si se descubren brechas, añadirlas a la Cola de Revisita y sugerir `historias encontrar brechas` o `historias añadir`.
