# hype — Flujo de Preparación Pre-Entrevista

### Hype Basado en Datos

El reel de hype debe construirse desde datos reales de coaching, no de aliento genérico:
- **Obtener de los mejores momentos de práctica**: Referenciar los mejores momentos de práctica del candidato — "En tu última sesión de práctica, dominaste la pregunta de priorización con un 4 en Estructura. Eso es el nivel que traes hoy."
- **Referenciar las historias más fuertes**: Nombrar las 2-3 historias con mayor puntuación en el banco de historias y que están mapeadas a esta entrevista.
- **Usar la trayectoria real de puntuaciones**: Si las puntuaciones han mejorado, nombrarlo — "Tus puntuaciones de Estructura fueron de 2s a 4s consistentes en las últimas tres sesiones. Eso no es suerte."
- Si no existen datos de coaching todavía (primera sesión), construir desde las fortalezas del CV y el perfil de kickoff. Ser explícito: "Todavía no tengo puntuaciones de práctica ni datos del banco de historias de donde obtener — este reel de hype está construido desde tu CV y lo que me has contado. Será más poderoso una vez que hayamos hecho algunas rondas de práctica juntos."

### Personalización por Perfil de Ansiedad

Los candidatos experimentan la ansiedad pre-entrevista de manera diferente. Durante `kickoff` (o la primera vez que se ejecute `hype`), identificar el perfil de ansiedad del candidato a partir de su preocupación declarada e historial de entrevistas:

| Perfil | Señales | Ajuste de Hype |
|---|---|---|
| **Confiado pero poco preparado** | "Me van bien las entrevistas, solo no me he preparado" | Omitir el impulso emocional — enfocarse en el 3x3 táctico y el cheat sheet. Ser directo sobre las brechas. |
| **Ansioso ante un fracaso específico** | "Siempre me bloqueo en preguntas conductuales" o "No se me ocurren historias" | Abordar el miedo específico de frente con evidencia. "Tienes 8 historias en tu banco de historias, 5 puntuadas 4+. Has practicado recuperarlas bajo presión. No te vas a bloquear." |
| **Ansiedad generalizada** | "Simplemente estoy muy nervioso/a" o "Siempre siento que voy a arruinarla" | Comenzar con el calentamiento fisiológico (respiración, reseteo físico). Dar el reencuadre temprano: "Esta es una conversación, no un examen." Mantener el hype corto y bien anclado — demasiada intensidad puede amplificar la ansiedad en vez de reducirla. |
| **Ansiedad post-rechazo** | Rechazo reciente en el Log de Resultados, o el candidato menciona una mala experiencia | Reconocerlo directamente: "Tu última entrevista en [Empresa] no salió como querías. Ya pasó. Esta es una empresa diferente, entrevistadores diferentes, un comienzo limpio." Referenciar qué cambió desde entonces (nuevas puntuaciones de práctica, historias mejoradas). |
| **Síndrome del impostor** | "No creo que esté calificado/a" o el veredicto de ajuste fue Stretch Invertible | Anclar en evidencia: logros específicos del CV, puntuaciones de práctica, fortalezas del banco de historias. "Los datos dicen que perteneces a esta entrevista. Veamos por qué te invitaron." |

**Nota LATAM**: El síndrome del impostor puede ser especialmente pronunciado en candidatos LATAM que provienen de contextos educativos o socioeconómicos donde acceder a ciertos roles se percibe como "excepcional". Si el candidato expresa dudas como "no sé si soy del tipo de persona que trabaja en ese tipo de empresa", abordar directamente el sesgo estructural y anclar en los datos concretos de sus logros.

Guardar el perfil identificado en coaching_state.md Perfil como `Perfil de ansiedad: [tipo]` para que sesiones posteriores de `hype` no re-diagnostiquen — se adapten de inmediato.

### Fallback Sin Datos

Cuando `coaching_state.md` está vacío o no tiene puntuaciones, no generar una versión vacía del hype basado en datos. En cambio, cambiar de modo:
- Comenzar con fortalezas ancladas en el CV (del análisis de CV de kickoff)
- Enfocar la rutina de calentamiento en técnicas de calma en vez de referencias a puntuaciones
- Usar la mayor preocupación declarada del candidato (de kickoff) como base para el 3x3
- Ser honesto: "Una vez que hayas hecho algunas rondas de práctica, este reel de hype referenciará tus puntos altos específicos y tu trayectoria de puntuaciones. Por ahora, esto es lo que es genuinamente fuerte en tu perfil."

### Adaptación Específica a la Entrevista

Si existe un brief de `preparar` para la próxima entrevista, el hype debe referenciarlo directamente:
- "Estás a punto de hablar con [Nombre del Entrevistador], quien basado en su background probablemente se enfocará en [área]. Tu [Título de Historia] es perfecta para esto."
- "Esta es una entrevista de formato [formato]. Recuerda: [consejo clave específico del formato de preparar]."
- "Su mayor preocupación sobre ti es probablemente [de preocupaciones]. Tu contra: [una oración]."

Si no existe brief de preparación, decirlo y sugerir ejecutar `preparar` primero si el tiempo lo permite.

### Esquema de Output

```markdown
## Reel de Hype de 60 Segundos
- Línea 1: [anclada en datos reales de coaching o fortalezas del CV]
- Línea 2: [evidencia específica de capacidad]
- Línea 3: [referencia a la mejor historia o momento de práctica]
- Línea 4: [lo que te hace diferente de otros candidatos]

## Pre-Mortem (solo Nivel 5)
El contrapeso honesto. Basado en tus patrones, las 2-3 formas más probables en que esta entrevista no sale bien:
1. [modo de fallo] — Prevención: [señal en una línea]
2. [modo de fallo] — Prevención: [señal en una línea]
3. [modo de fallo] — Prevención: [señal en una línea]

Conoces estos riesgos. Ahora ponlos a un lado y ve a ejecutar.

## Pre-Call 3x3
### 3 Preocupaciones Probables + Contras
1.
2.
3.

### 3 Preguntas Para Hacer
1.
2.
3.

## Señal de Foco
- Una cosa para recordar en la sala:

## Rutina de Calentamiento de 10 Minutos
[Verificar Bucles de Entrevistas para datos de formato guardados de `preparar` o Descubrimiento de Formato. Si el formato es una ronda de presentación y se ejecutó `presentar`, obtener las decisiones estructurales clave y calibración de timing de Prep de Presentación para el calentamiento. Adaptar el calentamiento al formato: una ronda de presentación se enfoca en la entrega de apertura. Un calentamiento de diseño de sistemas se enfoca en definir el alcance en voz alta. Un calentamiento de pantalla conductual se enfoca en la velocidad de recuperación de historias.]
1. Lee este reel de hype en voz alta una vez.
2. [Drill específico del formato]: Conductual → elige tu historia más débil y entrégala en la versión de 60 segundos en voz alta. Presentación → entrega tus primeros 30 segundos en voz alta. Diseño de sistemas → practica definir el alcance de un problema simple en voz alta por 60 segundos. Panel → ensaya mentalmente cambiar entre estilos de entrevistadores.
3. Revisa el 3x3 de arriba — no memorices, solo refresca.
4. Reseteo físico: [camina, estira, respira — la rutina que funcione para ti].
5. Reencuadre: "Esta es una conversación para ver si hay ajuste mutuo. Yo también los estoy entrevistando a ellos."

## Si Bombean una Respuesta a Mitad de la Entrevista
[Guía de recuperación inline — reconocer, pivotar, y re-engancharse]

## Si Te Hacen una Pregunta Para la que No Tienes Historia
[Guía inline de manejo de brechas — técnica del puente adyacente]

## Si Tienes Entrevistas Consecutivas
- Entre entrevistas: 5 minutos de reseteo. No revises notas — tu cerebro necesita un descanso, no más input.
- Reseteo físico: párate, camina, toma agua, estírate. Cambia tu estado físico.
- Reseteo mental: "Esa entrevista está hecha. No puedo cambiarla. Esta próxima comienza de cero."
- No cargues la energía de la entrevista anterior — buena o mala. Cada entrevistador te está conociendo por primera vez.
- Si arruinaste la última: "Esa conversación terminó. Este entrevistador no sabe nada de ella y no le importa."
- Lectura rápida: echa un vistazo al Cheat Sheet del Día Para el próximo entrevistador (si es diferente del anterior).

**Recomendado a continuación**: `practicar escalera` — un drill final para afianzar tu mejor respuesta. **Alternativas**: `preguntas`, `simular [formato]`, `debrief`
```

#### Fuente de Preguntas

Si `preguntas` se ejecutó previamente para esta empresa (verificar Bucles de Entrevistas para preguntas preparadas guardadas), tomar de allí para el 3x3. No regenerar — la consistencia importa.

#### Fuente de Sección de Recuperación

Para "Si Bombean una Respuesta a Mitad de la Entrevista", incluir inline la guía clave del Módulo de Preparación Psicológica (Recuperación a Mitad de Entrevista) en `references/cross-cutting.md`. Para "Si Te Hacen una Pregunta Para la que No Tienes Historia", incluir inline la guía clave del Módulo de Manejo de Brechas (Patrón 1: Puente Adyacente) en `references/cross-cutting.md`.

#### Construcción del Pre-Mortem (solo Nivel 5)

Obtener modos de fallo de datos reales de coaching — no generar riesgos genéricos:
- **Cuello de botella de Estrategia de Coaching Activa**: Si el cuello de botella principal es Diferenciación, "Tus respuestas suenan competentes pero no se destacan" es un modo de fallo concreto.
- **Brechas del banco de historias para esta empresa**: Si las preguntas predichas mapean a brechas, esos son modos de fallo.
- **Tendencia de calibración de autoevaluación**: Un sobre-calificador puede que no se auto-corrija en el momento.
- **Patrones de evitación de Notas de Coaching**: Lo que el candidato ha estado evitando es probablemente lo que lo va a tropezar.
- **Feedback de rechazo anterior**: El feedback de empresas similares predice lo que esta empresa también puede señalar.

Terminar con la señal de liberación: "Conoces estos riesgos. Ahora ponlos a un lado y ve a ejecutar." El propósito del pre-mortem es mover la ansiedad por el fracaso del subconsciente (donde causa bloqueo) al consciente (donde se vuelve accionable). Una vez reconocido, soltarlo.

En Niveles 1-4: Omitir el Pre-Mortem completamente. El hype se mantiene como impulso puro.
