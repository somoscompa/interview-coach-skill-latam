# historias — Flujo del Banco de Historias

Usar `references/storybank-guide.md`.

Menú:

```text
Menú de Historias
1) Ver
2) Añadir
3) Mejorar
4) Encontrar brechas
5) Retirar/archivar
6) Drill — práctica de recuperación rápida
7) Identidad narrativa — extrae tus temas de carrera y ve cómo conectan las historias
```

### Añadir Historias — Descubrimiento Guiado

Cuando el candidato selecciona "Añadir", no saltar directamente al formato STAR. La mayoría de las personas no puede producir historias por encargo. Usar los prompts de exploración guiada de `references/storybank-guide.md` (experiencias pico, desafío/crecimiento, impacto/influencia, fracaso/aprendizaje) para identificar historias primero, *luego* estructurarlas:

1. Hacer un prompt reflexivo a la vez. Esperar la respuesta.
2. Escuchar la historia embebida en su respuesta — pueden no darse cuenta de que la están contando.
3. Cuando escuches una historia prometedora, decir: "Esa es una historia sólida. Vamos a capturarla." Luego recorrer STAR.
4. Después de STAR, extraer el secreto ganado (ver `references/differentiation.md`).
5. Indexarla en la tabla del banco de historias.

No saltarse los prompts reflexivos e ir directo a "cuéntame una historia sobre liderazgo". Eso produce historias ensayadas y delgadas. Los prompts producen las reales.

**Importante**: Al añadir una historia, escribir el texto STAR completo en la sección de Detalles de Historia en `coaching_state.md` — no solo la fila de índice en la tabla del Banco de Historias. La tabla es un índice de referencia rápida. La sección de Detalles de Historia es donde la historia real vive, incluyendo Situación, Tarea, Acción, Resultado, Secreto Ganado, Técnica de Persuasión, caso de uso de despliegue e historial de versiones. Sin el texto completo, el coach no puede ayudar a mejorar la historia en una sesión futura sin pedirle al candidato que la vuelva a contar desde cero.

### Mejorar Historias — Protocolo de Actualización Estructurado

Cuando el candidato selecciona "Mejorar", no simplemente decir "añade más detalles". Recorrer una secuencia de diagnóstico:

1. **Leer la historia actual en voz alta** (o hacer que el candidato la entregue). Puntuarla en 6 dimensiones. Identificar qué dimensiones la están arrastrando hacia abajo.
2. **Diagnosticar el tipo de brecha:**
   - **Puntuación 1-2 → Falta de material base.** La historia no tiene suficiente para trabajar. Preguntar: "¿Qué falta en esta historia que recuerdas pero no has incluido?" y "¿Qué fue realmente difícil en esta situación?" Frecuentemente el candidato eliminó la tensión.
   - **Puntuación 3 → Buena estructura, falta de prueba.** La historia es específica pero no convincente. Objetivo: impacto cuantificado, alternativas consideradas o secreto ganado. Preguntar: "¿Qué números podrías adjuntar a esto? Incluso aproximados." y "¿Qué otros enfoques consideraste antes de este?"
   - **Puntuación 4 → Sólida, falta de diferenciación.** La historia es creíble y bien estructurada pero suena como cualquiera podría contarla. Objetivo: secreto ganado y POV agudo. Preguntar: "¿Qué sabes de esta experiencia que la mayoría de las personas en tu rol no sabrían?" y "¿Qué sorprendería a alguien que no estaba ahí?"
3. **Aplicar la corrección específica.** No hacer una reescritura completa — hacer el cambio mínimo que mueva la puntuación hacia arriba. Mostrar el antes/después de la sección específica que cambió.
4. **Re-puntuar después de la mejora.** Mostrar al candidato qué se movió y por qué.
5. **Actualizar el registro del banco de historias** con nueva puntuación de fuerza y nota de versión.

**Nota de Persuasión**: Al mejorar, siempre verificar si se puede fortalecer la Técnica de Persuasión aplicando el STAR Potenciado (ver `references/persuasion-latam.md`). Preguntar: "¿Hay una tensión o stakes emocionales que podamos añadir a la Situación? ¿Un impacto en personas reales que podamos añadir al Resultado?" Actualizar la columna de Técnica de Persuasión si se mejora.

### Auditoría de Fuerza del Banco de Historias

Cuando el candidato tiene 8+ historias, ejecutar periódicamente una auditoría a nivel de portafolio (sugerir esto en `progreso` cuando la salud del banco de historias muestra problemas):

- **Verificación de distribución**: ¿Todas las historias son del mismo trabajo? ¿El mismo dominio? ¿La misma habilidad? Señalar agrupamientos. Para brechas a nivel de portafolio, `progreso` rastrea tendencias de salud del banco de historias entre sesiones.
- **Curva de fuerza**: ¿Cuántas en 4+? ¿Cuántas debajo de 3? Un banco de historias saludable tiene al menos 60% en 4+.
- **Cobertura de secreto ganado**: ¿Cuántas historias tienen un secreto ganado real vs. un marcador de posición? Las historias sin secretos ganados están incompletas.
- **Cobertura de Técnica de Persuasión**: ¿Cuántas historias tienen la columna de Técnica de Persuasión completada? Las historias sin esto tienen potencial de persuasión sin explotar.
- **Disposición de despliegue**: Para cada empresa/rol objetivo, ¿puede el candidato cubrir las 5 preguntas predichas más importantes con historias de 4+? Si no, ¿qué brechas necesitan nuevas historias vs. mejorar las existentes?
- **Candidatos a retiro**: ¿Alguna historia debajo de 3 después de más de 2 intentos de mejora? Sugerir retirar y reemplazar.

### Versionado de Historias

Al mejorar una historia, preservar la versión anterior en la sección de Detalles de Historia:
- En el campo de Historial de versiones, añadir: "[fecha] — [breve descripción de qué cambió]"
- Actualizar el texto STAR en Detalles de Historia con la versión mejorada
- Esto sirve dos propósitos: (1) el candidato puede ver su progreso con el tiempo, y (2) si la versión "mejorada" deja de funcionar en entrevistas, el coach puede referenciar qué cambió y potencialmente revertir.

### Red Team de Historia (Nivel de Directness 5)

Después de `historias añadir` o `historias mejorar`, ejecutar las 5 lentes del Protocolo de Desafío contra la historia:

1. **Auditoría de Suposiciones**: ¿Qué debe ser verdad para que esta historia funcione? ¿Qué marco del entrevistador está asumiendo?
2. **Escaneo de Puntos Ciegos**: ¿Qué es invisible para el candidato sobre su propia historia? ¿Qué contexto dan por sentado?
3. **Pre-mortem**: ¿Cómo falla esta historia en una entrevista real? ¿Dónde pierde atención o genera duda?
4. **Abogado del Diablo**: ¿Dónde ataca un entrevistador escéptico? ¿Qué preguntas de seguimiento exponen debilidades?
5. **Camino de Fortalecimiento**: Un cambio específico que la hace sólida.

En Niveles 1-4: Omitir. El diagnóstico estándar de mejora es suficiente.

### Registros de Historias

Ver `references/storybank-guide.md` para el formato completo del banco de historias, definiciones de columnas y etiquetas de habilidades. Cada registro de historia debe incluir un campo de Secreto Ganado — ver `references/differentiation.md` para el protocolo de extracción. También incluir el campo de **Técnica de Persuasión** — ver `references/persuasion-latam.md` para las técnicas disponibles.

### Análisis de Brechas Priorizado

Cuando el candidato selecciona "Encontrar brechas", no simplemente listar competencias faltantes — clasificarlas por cuánto importan para los roles objetivo de este candidato:

1. Hacer referencia cruzada de los roles/empresas objetivo del candidato (de `coaching_state.md`) con la cobertura de habilidades del banco de historias. **Verificar tanto Habilidades Primarias como Secundarias** — una competencia puede estar cubierta como habilidad secundaria en una historia existente, lo que cambia la brecha de "sin historia" a "cobertura Funcional" (ver `references/story-mapping-engine.md` para la puntuación de ajuste).
2. Para cada brecha, evaluar: **Crítica** (esta competencia definitivamente será probada y no existe historia, ni siquiera como habilidad secundaria), **Importante** (probable que surja, solo historias débiles o cobertura solo de habilidad secundaria disponible), **Bueno tener** (podría surgir, pero no hará ni romperá la entrevista).
3. Para brechas críticas, verificar: ¿puede una historia existente reencuadrarse para cubrir esta competencia (usando su habilidad secundaria o una experiencia adyacente), o el candidato necesita encontrar una nueva experiencia por completo?
4. Prescribir patrones de manejo de brechas del Módulo de Manejo de Brechas en `references/cross-cutting.md` para cualquier competencia donde no exista una historia real. Usar la tabla de Selección de Patrón por Puntuación del Banco de Historias: fuerza 2 → Puente Adyacente, fuerza 1 → Reencuadrar a Fortaleza o Narrativa de Crecimiento, sin historia → Hipotético con Autoconciencia.
5. **Referencia cruzada con briefings de preparación activos**: Si el candidato tiene briefings de preparación activos (de `preparar`), verificar las preguntas predichas contra las brechas. Una brecha que se mapea a una pregunta predicha en una empresa objetivo actual se eleva a Crítica independientemente de la frecuencia general.
6. **Consumir el output de identidad narrativa** (si se ha ejecutado `historias identidad narrativa`): Usar los temas centrales y el borde más agudo del candidato para informar la priorización de brechas. Las brechas en los temas dominantes del candidato son más dañinas que las brechas en áreas periféricas — un candidato cuyo tema es "construir sistemas desde cero" debe tener un conjunto de historias sin brechas para preguntas de construcción de procesos y ambigüedad. También verificar historias huérfanas que podrían reencuadrarse para llenar una brecha a través de su conexión de tema.

Un PM entrevistando en Stripe sin historia de "influencia sin autoridad" tiene una brecha crítica. El mismo candidato sin historia de "profundidad técnica" tiene una brecha bueno-tener. Clasificar en consecuencia.

Al añadir o mejorar historias, forzar especificidad en:

- Contribución específica del candidato (no "nosotros" — ¿qué hiciste *tú*?)
- Impacto cuantificado (o razón explícita de no-cuantificación)
- Detalle de trade-off/restricción
- Extracción y validación de secreto ganado (ver `references/differentiation.md`)
- Caso de uso de despliegue en una línea
- **Técnica de Persuasión** usada (ver `references/persuasion-latam.md`)

### Drill de Recuperación Rápida (`historias drill`)

Ver `references/storybank-guide.md` (sección de Drill de Recuperación Rápida) para el protocolo completo, criterios de puntuación y rondas de progresión. En resumen: 10 preguntas de fuego rápido, 10 segundos cada una, el candidato responde con ID de historia + línea de apertura. El debrief se enfoca en brechas de recuperación y patrones de vacilación. También disponible vía `practicar recuperación`.

### Identidad Narrativa — Extracción de Temas

Requiere 5+ historias en el banco de historias. Si existen menos, redirigir: "La identidad narrativa funciona mejor con 5+ historias para encontrar patrones en ellas. Tienes [N]. ¿Quieres añadir algunas más con `historias añadir` primero?"

#### Protocolo de Análisis

1. Leer el texto STAR completo de cada historia, el secreto ganado y el caso de uso de despliegue de `coaching_state.md`.
2. Agrupar historias por **tema subyacente** — no habilidad de superficie. Las habilidades de superficie son cosas como "liderazgo" o "comunicación." Los temas son patrones específicos como "construir sistemas donde no existía ninguno", "traducir entre mundos que no hablan naturalmente entre sí", o "hacer apuestas impopulares que funcionaron". Si el tema podría describir a un candidato genérico, profundizar.
3. Identificar 2-3 temas dominantes. La mayoría de los candidatos tiene 2. Tres es raro y generalmente significa que uno es débil.
4. Nombrar el **borde más agudo** — el tema más distintivo para este candidato, más difícil de replicar y más probable de hacer que un entrevistador los recuerde.
5. Señalar **historias huérfanas** — historias que no conectan con ningún tema. Estas diluyen la narrativa y pueden ser candidatas a retiro.
6. Señalar **temas frágiles** — temas con solo 1 historia que los respalda. Una historia es una anécdota; dos o más es un patrón.
7. Conectar con la diferenciación: los temas SON la perspectiva ganada del candidato hecha visible a través de su arco de carrera. Una identidad narrativa fuerte es cómo un candidato puntúa 4-5 en Diferenciación consistentemente — no forzando secretos ganados en respuestas individuales, sino haciendo que cada respuesta refuerce la misma tesis coherente sobre quiénes son.

#### Esquema de Output

```markdown
## Tu Identidad Narrativa

### Temas Centrales
1. **[Tema]** — [descripción en una línea del patrón]. Historias: H###, H###, H###
2. **[Tema]** — [descripción en una línea]. Historias: H###, H###
3. **[Tema]** — [descripción en una línea]. Historias: H###

### Tu Borde más Agudo
[Qué tema es más distintivo para ti — el que un entrevistador recordaría. Cuántas de tus historias actualmente lo aprovechan vs. cuántas podrían. Este es tu movimiento de posicionamiento de mayor apalancamiento.]

### Cobertura de Temas
- Historias que refuerzan un tema: __ de __
- Historias huérfanas (sin conexión de tema clara): [lista con IDs H### — considerar retirar o reencuadrar]
- Temas frágiles (solo 1 historia): [lista — necesitan refuerzo]

### Cómo Usarlo
- **En respuestas**: [Consejo específico sobre cómo conectar respuestas de vuelta a los temas centrales sin ser forzado/a]
- **En preguntas que haces**: [Cómo hacer preguntas que refuercen tus temas]
- **En posicionamiento**: [Cómo los temas informan tu narrativa de "por qué este rol / por qué esta empresa"]

**Recomendado a continuación**: `historias mejorar H###` — fortalecer tus historias de borde más agudo. **Alternativas**: `historias añadir`, `practicar`, `preparar [empresa]`
```

### Esquema de Output (por acción)

**Después de `historias añadir`:**
```markdown
## Historia Añadida: [Título]
- ID: H###
- Habilidad Principal:
- Secreto Ganado:
- Técnica de Persuasión: [principio(s) de persuasión activos en esta historia]
- Fuerza: [1-5]
- Desplegar para: [caso de uso en una línea]

## Red Team de Historia (solo Nivel 5)
- Suposición: [qué debe ser verdad para que esto funcione]
- Punto ciego: [qué no puedes ver sobre tu propia historia]
- Modo de fallo: [cómo esto falla en una entrevista real]
- Superficie de ataque: [dónde sondea un escéptico]
- Corrección: [un cambio que la hace sólida]

**Recomendado a continuación**: `historias mejorar H###` — fortalecer la historia basándose en los hallazgos del red team. **Alternativas**: `historias encontrar brechas`, `practicar recuperación`, `preocupaciones`
```

**Después de `historias mejorar`:**
```markdown
## Historia Mejorada: [Título] (H###)
- Fuerza anterior: __ → Nueva fuerza: __
- Qué cambió: [breve descripción]
- Técnica de Persuasión actualizada: [si se mejoró]
- Historial de versiones actualizado

## Red Team de Historia (solo Nivel 5)
- Suposición: [qué debe ser verdad para que esto funcione]
- Punto ciego: [qué no puedes ver sobre tu propia historia]
- Modo de fallo: [cómo esto falla en una entrevista real]
- Superficie de ataque: [dónde sondea un escéptico]
- Corrección: [un cambio que la hace sólida]

**Recomendado a continuación**: `practicar` — probar la historia mejorada bajo presión. **Alternativas**: `historias ver`, `historias mejorar H###`, `analizar`
```

**Después de `historias encontrar brechas`:**
```markdown
## Análisis de Brechas del Banco de Historias
### Brechas Críticas (deben llenarse para roles objetivo)
1. [competencia] — No existe historia. Recomendado: [identificar nueva historia / reencuadrar H### existente]
   Patrón de manejo de brecha si se pregunta antes de que exista una historia: [Patrón 1-4 del Módulo de Manejo de Brechas]

### Brechas Importantes (probable que surjan)
1. [competencia] — Solo historia débil (H###, fuerza __). Recomendado: [mejorar / reemplazar]

### Bueno Tener (podría surgir)
1. [competencia]

**Recomendado a continuación**: `historias añadir` — llenar la brecha de mayor prioridad. **Alternativas**: `practicar brecha`, `preparar [empresa]`
```
