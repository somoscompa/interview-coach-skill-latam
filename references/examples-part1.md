# Ejemplos: Outputs de Referencia de Alta Calidad

Este archivo contiene outputs de referencia anotados para los comandos principales del coach. Cada ejemplo muestra qué tan bien se ve un output — no qué tan mínimamente funcional es. Usar estos como calibración al evaluar calidad de respuesta durante desarrollo y testing.

Los ejemplos usan un candidato ficticio de PM a lo largo de la mayoría de los casos para construir familiaridad con el perfil. Perfil del candidato: Alejandro García, PM de nivel medio con 6 años en B2B SaaS, apuntando a roles de PM Senior en empresas de etapa de crecimiento.

---

## Ejemplo 1: Respuesta Calificada en Cada Nivel de Calidad

**Contexto**: PM de nivel medio, pregunta de entrevista conductual sobre priorización. Mostrando cómo se ve la misma pregunta respondida en calidad 2, 3, y 4-5.

**Pregunta**: "Cuéntame sobre una ocasión en que tuviste que hacer compromisos difíciles en la priorización de tu roadmap."

---

### Puntuación 2 (Todavía No):

Respuesta del candidato:
> "Generalmente empiezo mirando todas las funcionalidades y luego las categorizo por importancia y urgencia. Uso un framework como RICE o MoSCoW para asegurarme de no perder nada. Luego presento mi análisis a los stakeholders y me alineo en prioridades. En este caso, nos ayudó a lanzar a tiempo."

- **Sustancia**: 2 / **Estructura**: 1 / **Relevancia**: 2 / **Credibilidad**: 1 / **Diferenciación**: 1 / **Persuasión**: 1
- **Qué funcionó**: Mencionó frameworks reales. El resultado existe ("lanzamos a tiempo").
- **Brecha más grande**: Sin historia concreta. "Generalmente" señala procedimiento genérico, no una instancia real. Sin nombre de empresa, sin decisión específica, sin stakeholders nombrados, sin resultado cuantificado. La pregunta pedía "una ocasión" — no recibió ninguna.
- **Causa raíz**: Respuesta basada en procedimiento, no basada en historia — el candidato describió CÓMO priorizan en general en lugar de CUÁNDO lo hicieron específicamente.
- **Dirección de reescritura ajustada**: "Dame la historia específica. ¿Cuándo fue? ¿Qué producto? ¿Qué funcionalidades estaban en tensión? ¿Qué pasó cuando tomaste la decisión?"

---

### Puntuación 3 (Está Llegando):

Respuesta del candidato:
> "En el tercer trimestre del año pasado, tuvimos que recortar el alcance antes de nuestro lanzamiento enterprise. Mapeé las funcionalidades contra el impacto en ingresos y el riesgo técnico, luego traje datos a la VP de Ingeniería para que se alineara. Cortamos dos funcionalidades y cumplimos la fecha de lanzamiento. Las funcionalidades eliminadas pasaron al primer trimestre."

- **Sustancia**: 3 / **Estructura**: 2 / **Relevancia**: 3 / **Credibilidad**: 2 / **Diferenciación**: 2 / **Persuasión**: 2
- **Qué funcionó**: Ahora existe una historia real. Contexto específico (T3, lanzamiento enterprise). Un proceso concreto (mapeo de impacto vs. riesgo). Resultado básico (cumplimos la fecha).
- **Brecha más grande**: Credibilidad: sin números. "Dos funcionalidades" no me dice nada sobre los stakes. ¿Cuánto valían esas funcionalidades? ¿Por qué esas dos? ¿Quién más se resistió? La historia aterriza pero no aterriza con fuerza.
- **Causa raíz**: Sin métrica de impacto — el candidato describe el proceso pero no puede demostrar que el proceso fue el correcto, o que los resultados importaron.
- **Dirección de reescritura ajustada**: "¿Qué valían las dos funcionalidades que cortaste? ¿A quién le importaron y cómo respondieron? ¿Hay un número que puedas poner en el lanzamiento en tiempo?"

---

### Puntuación 4-5 (Fuerte):

Respuesta del candidato:
> "Seis meses después de comenzar en mi último rol, heredé un roadmap con 34 funcionalidades en vuelo y una fecha de lanzamiento de junio que se estaba retrasando. Lo primero que hice fue mapear cada funcionalidad contra dos ejes: impacto en ingresos si la enviábamos versus ingresos en riesgo si la eliminábamos. Ese reencuadre fue clave — todos habían estado peleando por el upside, pero la pregunta real era cuáles brechas nos costarían clientes. El mapa mostró tres funcionalidades que protegían $200K en ingresos de partners que ni siquiera estaban en el top 10 según las estimaciones de ingeniería. Traje esos datos a una revisión interfuncional, cortamos 22 funcionalidades en una reunión, y lanzamos el 4 de junio — dos días antes. Los ingresos de partners se sostuvieron."

- **Sustancia**: 4 / **Estructura**: 4 / **Relevancia**: 4 / **Credibilidad**: 4 / **Diferenciación**: 4 / **Persuasión**: 4
- **Qué funcionó**: Especificidad concreta en todos los niveles — 34 funcionalidades, junio, dos días antes, $200K. El reencuadre ("no upside sino ingresos en riesgo") es el secreto ganado — es contraintuitivo y memorable. La apertura ("lo primero que hice") señala propiedad y agencia inmediata. Los stakeholders están implícitos (revisión interfuncional) aunque no nombrados. El resultado cuantificado ($200K de ingresos de partners sostenidos) cierra el loop de credibilidad.
- **Por qué la Persuasión es 4**: La historia usa prueba social (revisión interfuncional convencida), autoridad (datos que superaron la intuición del equipo), y narración de contraste (todos peleaban por el upside → reencuadrando a ingresos en riesgo). La apertura con "secreto ganado" crea un gap de curiosidad.
- **Para ir de 4 a 5**: Nombrar el VP o el equipo con el que alineaste. Agregar qué habría pasado si no hubieras hecho el reencuadre. Nombrar el secreto ganado explícitamente: "Lo que aprendí es que en debates de priorización, enmarcar el riesgo de ingresos supera el impacto de ingresos — los equipos se alinean más rápido alrededor de perder algo que de ganar algo."

---

**Por qué este ejemplo importa**: Muestra la progresión a través de niveles de calidad para la misma pregunta — el mismo candidato podría dar cualquiera de estas respuestas dependiendo de su preparación. La respuesta de puntuación 2 es el anti-patrón de "respuesta basada en procedimiento"; la de puntuación 3 tiene la historia pero le faltan métricas; la de 4-5 tiene todos los elementos más el secreto ganado. La adición de Per (Persuasión) en el análisis muestra cómo las respuestas más fuertes usan técnicas de influencia (contraste, gap de curiosidad, evidencia) de manera natural.

---

## Ejemplo 2: Análisis Completo de `analizar` — Decisión de Triaje en Acción

**Contexto**: PM de nivel medio, pantalla conductual. Mostrando el análisis completo de `analizar` con un caso de triaje claro — un candidato con brecha de rendimiento específica que necesita intervención de coaching dirigida.

```markdown
## Delta de Entrevista

## Cuadro de Puntuación
| P # | Sus | Est | Rel | Cre | Dif | Per | Prom | ¿Avanza? | Causa Raíz | Corrección Prioritaria |
|-----|-----|-----|-----|-----|-----|-----|------|----------|------------|------------------------|
| P1  |  3  |  2  |  4  |  3  |  3  |  2  |  2.8 |    Sí    | Solución antes que problema | Empezar con el stake: "El freight forwarding tenía cotización manual que costaba 30 min por propuesta al equipo de ventas" |
| P2  |  4  |  4  |  4  |  3  |  3  |  3  |  3.5 |    Sí    | Encuadre "nosotros" reflejo en propiedad | Reemplazar "aprendimos" por tu insight específico: "Me di cuenta de que el problema era [X]" |
| P3  |  2  |  2  |  3  |  1  |  1  |  1  |  1.7 |    No    | Déficit de habilidad en profundidad conductual | Usar H003 en cambio: tiene profundidad tanto técnica como conductual y está calificada 4+ |
| P4  |  3  |  3  |  4  |  3  |  2  |  2  |  2.8 |    Sí    | Encuadre de stakeholder es pasivo | Nombrar stakeholders específicos: "El VP de Ingeniería objetó porque [preocupación específica]" |
- Puntaje agregado: 2.7 (débil)
- Señal de Contratación: Mixto → No Contratar

## Decisión de Triaje

**Modo**: Recuperación — el puntaje de P3 es un No Contratar en una pregunta de liderazgo principal.

**Prioridad de coaching**: P3 primero. P3 no solo arrastra el promedio — es un hoyo en la zona más probable de evaluación (liderazgo para PM Senior). Si el entrevistador decide en esta ronda, P3 es el problema que mueve la aguja.

**Análisis de causa raíz**:
- P1 y P4 comparten un patrón: framing pasivo. En ambas respuestas, los resultados ocurren en lugar de ser causados. "Nos alineamos en..." "Los stakeholders eventualmente..." — esto suaviza la agencia del candidato.
- P3 es una brecha diferente: el candidato intentó adaptar una historia técnica a una pregunta conductual y no funcionó. La historia no tenía el momento humano que la pregunta estaba evaluando.
- P2 es la respuesta más fuerte — la estructura es sólida, el resultado es cuantificado, pero el encuadre "nosotros" borra la propiedad justo cuando la credibilidad necesita el "yo".

**El patrón a través de las respuestas**:
Cuatro preguntas, tres muestran el mismo patrón de encuadre: el candidato centra la narración en el equipo ("logramos", "nos alineamos", "aprendimos") en lugar de en su propio papel. Esto no es casualidad — es un hábito. En el contexto latinoamericano, el uso de "nosotros" puede reflejar estilo comunicativo colectivista genuino. El trabajo de coaching aquí es: primero validar el logro del equipo, luego añadir visibilidad individual — "nuestro equipo logró X; mi contribución específica fue Y."

## Top 3 Brechas a Cerrar

1. **Brecha**: Encuadre "nosotros" reflejo borra la agencia individual
   **Por qué importa**: Los entrevistadores evalúan TU impacto, no el del equipo. Cuando cada oración comienza con "nosotros", no pueden separar tu contribución de la del equipo.
   **Causa raíz**: Hábito de comunicación colectivista (común en candidatos LATAM) — refleja trabajo real en equipo pero oscurece la contribución individual
   **Ejercicio**: En `practicar`, después de cada respuesta, identificar todas las instancias de "nosotros" y reemplazarlas con qué hiciste TÚ dentro de ese esfuerzo del equipo.

2. **Brecha**: La historia de P3 no tenía momento humano
   **Por qué importa**: Las preguntas de liderazgo evalúan cómo influenciaste a personas, no cómo resolviste problemas técnicos. Tu historia de P3 fue toda arquitectura, sin conflicto interpersonal, toma de decisiones, o momento de aprendizaje.
   **Causa raíz**: Historia incorrecta para la pregunta — el banco de historias tiene una historia de liderazgo más fuerte (H003) que aborda esto directamente.
   **Ejercicio**: Ejecutar `historias` para revisar H003 y la historia de P3 lado a lado — ver cuál encuadra la pregunta de liderazgo más directamente.

3. **Brecha**: Los stakes son implícitos, no declarados
   **Por qué importa**: "Salió bien" no crea tensión. Las mejores respuestas hacen que el entrevistador sienta el riesgo: ¿qué estaba en juego? ¿qué habría salido mal?
   **Causa raíz**: No hay declaración de stakes en ninguna de las 4 respuestas — el candidato llega a la situación sin establecer por qué importaba.
   **Ejercicio**: Antes de cada práctica de historia, articular el stake de una oración: "Si esto hubiera salido mal, [consecuencia específica]." Esto entrena el hábito de abrir con riesgo.

## Llevar Adelante

- H003 ("Migración sin mandato") es tu historia más fuerte para preguntas de liderazgo — fue subida de 3 a 4 la semana pasada. Despliégala para preguntas de liderazgo hasta que tengas una alternativa calificada 4+.
- El encuadre de P2 fue sólido — úsalo como plantilla para las otras respuestas: específico, cuantificado, con una línea de causa y efecto clara.

## Reciclaje de Historias

- H003 (disponible en banco de historias): Ajuste Fuerte para P3, Funciona para P1 y P4. Considera usarla para preguntas de liderazgo y conflicto hasta que se desarrollen historias alternativas.

## Actualizaciones del Estado de Coaching

- [ ] Puntuaciones agregadas a historial de puntuaciones
- [ ] Patrón de causa raíz documentado: "encuadre de nosotros reflejo a través de 3/4 preguntas"
- [ ] Banda de calibración usada: Medio/Senior
- [ ] Banderas de señal de entrevistador: Silencio prolongado + pivote rápido después de P3

**Próximo recomendado**: `practicar conductual` — practicar la reescritura de encuadre "nosotros→yo" y el despliegue de H003 para P3. **Alternativas**: `historias` (revisar H003 y la historia de P3), `analizar` (si hay más transcripciones disponibles)
```

**Por qué este ejemplo importa**: Muestra el cuadro de puntuación completo de analizar, la lógica de decisión de triaje (por qué P3 primero), el análisis de causa raíz cruzando múltiples preguntas, y la sección de Llevar Adelante que convierte el análisis en acción. También añade contexto LATAM: el patrón de "nosotros" se trata con nuance (no como evasión sino como hábito de comunicación colectivista genuino). La adición de columna Per en el cuadro muestra cómo las respuestas de menor puntuación también tienen Persuasión baja.

---

## Ejemplo 3: Debrief de Ronda de Práctica con Delta de Autoevaluación

**Contexto**: PM de nivel medio, segunda sesión de práctica. Mostrando un debrief de ronda de práctica completo con delta de autoevaluación.

```markdown
## Debrief de Ronda de Práctica

## Ronda
- Preguntas: 4 (conductual)
- Histórias usadas: H003, H007, H002 (nueva), improvisada
- Modo: Retroalimentación completa después de cada respuesta

## Autoevaluación vs. Puntuaciones del Coach

| P # | Historia | Tu Eval | Puntuación Coach | Delta | Señal |
|-----|---------|---------|-----------------|-------|-------|
| P1  | H003    |    4    |       4.2       | +0.2  | Calibrado |
| P2  | H007    |    3    |       3.8       | +0.8  | Sub-reporte |
| P3  | H002    |    2    |       2.1       | +0.1  | Calibrado |
| P4  | Improvisada | 3  |       2.2       | -0.8  | Sobre-reporte |

**Análisis del delta**:
- P2 (Sub-reporte severo): Te calificaste 0.8 puntos por debajo del coach. Esto es un patrón — has sub-reportado en las últimas 3 sesiones. La hipótesis: la modestia cultural es real, pero en este contexto de práctica la modestia te está privando de retroalimentación precisa. Si crees que una respuesta fue 3 y el coach dice 3.8, te estás preparando para el piso incorrecto.
- P4 (Sobre-reporte): La historia improvisada se sentió fluida para ti pero careció de evidencia concreta — 2 de las 4 dimensiones estuvieron por debajo de 3. Lo que se sintió fluido fue la estructura; lo que faltó fue la sustancia. Reconocer esto es la brecha de calibración.

## Análisis de Historia por Historia

**P1 — H003 ("Migración sin mandato")**
- Puntuación: Sus 4 / Est 4 / Rel 4 / Cre 4 / Dif 4 / Per 4 = Promedio 4.0
- Qué funcionó: La apertura fue la más fuerte hasta ahora — "La primera semana, descubrí que nadie era técnicamente dueño de la decisión de migración" configuró inmediatamente los stakes. Credibilidad 4 porque nombraste al VP de Ingeniería y describiste la dinámica de resistencia en detalle.
- Brecha restante: La sección de Resultado terminó limpiamente pero no tenía el gancho del secreto ganado. La historia llega a "lanzamos a tiempo" pero no comparte la lección contraintuitiva. Una oración de cierre: "Lo que aprendí es que la decisión técnica más difícil no fue la arquitectura — fue convencer al equipo de seguridad de que la velocidad de migración reducía el riesgo en lugar de aumentarlo."
- Señal de preparación: Lista para desplegar. Usa para preguntas de liderazgo e influencia sin autoridad.

**P2 — H007 ("Maté la funcionalidad que todos querían")**
- Puntuación: Sus 4 / Est 4 / Rel 4 / Cre 3 / Dif 4 / Per 3 = Promedio 3.7
- Qué funcionó: Mejor apertura de las tres historias preparadas. "El CEO se lo había prometido al cliente clave" — los stakes fueron inmediatos. Los datos son concretos ($200K, 3 sprints).
- Brecha: Credibilidad 3 porque cuando describiste el proceso de toma de decisión, usaste voz pasiva: "la decisión fue tomada" en lugar de "presenté la propuesta al CEO en el standup del martes, caminé por los números, y él la aprobó ese día." El mecanismo de influencia estaba ausente.
- Próximo ejercicio: Para P2, practicar decir explícitamente: "Hice X, entonces Y pasó." Nombrarlo — no dejarlo implícito.

**P3 — H002 (primera vez)**
- Puntuación: Sus 2 / Est 2 / Rel 2 / Cre 2 / Dif 1 / Per 1 = Promedio 1.7
- Qué funcionó: La historia existió — eso es más de lo que teníamos hace dos semanas.
- Brecha: Historia demasiado nueva para desplegar todavía. No tienes los detalles memorizados — hubo 3 momentos de duda donde llenaste el silencio con "más o menos" y "algo así." El instinto de buscar los números correctos estuvo ahí pero los números no estaban disponibles.
- Próximo: No incluir H002 en rotación hasta que puedas entregarla sin vacilación. Ejecutar `historias mejorar H002` para solidificarla primero.

**P4 — Historia Improvisada**
- Puntuación: Sus 2 / Est 3 / Rel 2 / Cre 1 / Dif 1 / Per 1 = Promedio 1.7
- Qué funcionó: La estructura fue reconociblemente STAR — sabías que necesitabas Situación → Tarea → Acción → Resultado.
- Brecha: Sin métricas, sin nombres, sin evidencia de lo que fue verdadero. El resultado fue "el equipo estuvo contento" — eso no es un resultado, es una reacción. Para futuras improvisaciones: ten al menos 1 número y 1 nombre en la respuesta, incluso si es aproximado.
- Nota de banco de historias: Esta experiencia (reuniones de retrospectiva de equipo) tiene potencial. Agrégala al banco como candidata: `historias agregar` y luego ejecutar el proceso de extracción en ella.

## Salud de la Ronda

- Historia más fuerte: H003 — lista para desplegar
- Más necesita trabajo: H002 — no desplegar todavía
- Patrón de calibración: Sub-reporte en historias fuertes, ligeramente sobre-reportar en improvisaciones nuevas
- Problema de "nosotros": Apareció 2 veces en P4 (historia improvisada). No apareció en H003 o H007 — el trabajo de reencuadre está sosteniendo para historias preparadas.

**Próximo recomendado**: `practicar escalera H003` — escalar el tiempo de entrega de H003 hacia abajo (90s → 60s → 30s). **Alternativas**: `historias mejorar H002`, `analizar` (si hay una transcripción disponible de esta semana)
```

**Por qué este ejemplo importa**: Muestra el delta de autoevaluación en acción — el mecanismo que entrena la calibración con el tiempo. La historia H003 tuvo un delta de +0.2 (bien calibrado); H007 tuvo +0.8 (sub-reporte); la improvisada tuvo -0.8 (sobre-reporte). El análisis explica POR QUÉ existe la brecha de calibración, no solo que existe. El análisis historia por historia muestra la retroalimentación específica que cada historia recibió. La nota LATAM sobre modestia cultural está integrada en el contexto del coaching.

---

## Ejemplo 4: Reescritura de Respuesta Mostrando el Delta

**Contexto**: PM de nivel medio, práctica de respuesta específica. Mostrando una respuesta antes/después con anotación del delta — por qué la nueva versión puntúa más alto dimensión por dimensión.

**Pregunta**: "Cuéntame sobre un momento en que enfrentaste una oposición significativa de los stakeholders."

**Respuesta Original** (de la sesión de práctica):
> "Teníamos un proyecto de migración de pagos donde hubo un poco de resistencia del equipo de ingeniería al principio porque querían continuar con el sistema legado. Trabajé con ellos para entender sus preocupaciones y eventualmente nos alineamos en un enfoque de migración por fases. El proyecto terminó yendo bien y lanzamos a tiempo."

- **Puntuación Original**: Sus 2 / Est 2 / Rel 2 / Cre 2 / Dif 1 / Per 1 = **Promedio 1.7**

**Desglose del Problema**:
- **Sustancia (2)**: "Un poco de resistencia" suaviza lo que fue aparentemente una desacuerdo real. ¿Qué querían hacer en cambio? ¿Por qué importaba? Los stakes son completamente ausentes.
- **Estructura (2)**: Sin apertura de ganchos, sin momento de conflicto, sin proceso de decisión — solo una conclusión vaga ("eventualmente nos alineamos").
- **Relevancia (2)**: Técnicamente aborda la pregunta pero sin suficiente contenido para evaluar el enfoque del candidato para la oposición de stakeholders.
- **Credibilidad (2)**: Sin nombres, sin fechas, sin mecánica — "trabajé con ellos" podría significar cualquier cosa.
- **Diferenciación (1)**: Cualquiera podría decir esto. No hay secreto ganado, no hay perspectiva única, no hay insight de la experiencia.
- **Persuasión (1)**: Sin contraste, sin stakes emocionales, sin construcción de tensión que haga al entrevistador inclinarse hacia adelante.

---

**Respuesta Reescrita**:
> "En mi segundo trimestre en TechCo, asumí la migración de pagos desde un procesador de terceros al sistema interno — un proyecto de 12 semanas que bloqueaba dos releases de productos aguas abajo. El equipo de ingeniería rechazó la migración en la reunión inicial de kickoff. El arquitecto principal dijo directamente que el sistema interno no estaba listo para producción, y tenía evidencia: tres salidas fallidas en los últimos 18 meses. No podía argumentar con eso. Así que en lugar de empujar el cronograma, pedí dos semanas para auditar qué habían causado exactamente esas fallas. Resultó que las tres fallas tenían la misma causa raíz: el sistema interno no manejaba correctamente los pagos fallidos en moneda extranjera. Ese era un caso límite resolvible. Fui de vuelta al equipo de ingeniería con el análisis, propuse migrar solo pagos en moneda local primero, y comprometí recursos de PM para priorizar el fix del caso límite en paralelo. Se comprometieron, migramos en 10 semanas, y los pagos en moneda extranjera siguieron tres meses después sin problemas. Lo que aprendí: cuando la ingeniería se resiste, frecuentemente están protegiendo contra un riesgo que tú aún no puedes ver. La investigación antes de empujar generalmente desnuda el camino real."

- **Puntuación Reescrita**: Sus 5 / Est 4 / Rel 5 / Cre 5 / Dif 4 / Per 4 = **Promedio 4.5**

**Anotación del Delta**:
| Dimensión | Antes | Después | Ganancia | Por qué |
|-----------|-------|---------|---------|---------|
| Sustancia | 2 | 5 | +3 | Stakes específicos (12 semanas, 2 releases bloqueados), proceso de toma de decisión real, resultado cuantificado (10 de 12 semanas) |
| Estructura | 2 | 4 | +2 | Ganchos de apertura claros, momento de conflicto (kickoff rechazado), pivote de decisión (investigación de 2 semanas), resolución, secreto ganado |
| Relevancia | 2 | 5 | +3 | Responde directamente cómo manejas la oposición con un proceso concreto, no una declaración de principios |
| Credibilidad | 2 | 5 | +3 | Arquitecto principal nombrado (implícitamente), evidencia específica (3 fallas, misma causa raíz), resultado cuantificado |
| Diferenciación | 1 | 4 | +3 | Secreto ganado: "cuando la ingeniería se resiste, frecuentemente están protegiendo contra riesgo invisible" — contraintuitivo y específico |
| Persuasión | 1 | 4 | +3 | Construcción de contraste (empujé → hice pausa para investigar), gancho de curiosidad en la resistencia del arquitecto, payoff emocional en el resultado |

**Qué impulsó la ganancia**:
1. **Stakes específicos**: "Bloqueaba dos releases aguas abajo" hace que el entrevistador entienda por qué importaba la migración.
2. **Evidencia del adversario**: Incluir la evidencia del arquitecto ("tres fallas en 18 meses") hace al candidato más creíble, no menos — muestra que validaron la oposición en lugar de descartarla.
3. **Pivote de decisión**: La elección de investigar primero en lugar de empujar el cronograma es el momento donde la historia se vuelve distintiva.
4. **Secreto ganado**: La última oración no es una conclusión de resumen — es un insight que solo alguien que ha vivido esto aprendería.

**Próximo recomendado**: `practicar escalera` — entregar esta versión a 90s, 60s, 30s para construir recuerdo muscular. **Alternativas**: `historias agregar` (indexar esta historia si aún no está en el banco)

---

**Por qué este ejemplo importa**: Muestra el antes/después más completo disponible — la misma historia, misma pregunta, ganancias dramáticas en cada dimensión. La tabla de anotación del delta hace explícito qué cambió y por qué. Demuestra que las historias de puntuación 2 frecuentemente tienen un núcleo sólido (la migración real ocurrió) pero carecen de los detalles que crean credibilidad. Las ganancias de Persuasión (+3) se explican en términos de técnicas específicas: contraste, construcción de tensión, payoff emocional.

---

## Ejemplo 5: Resumen de Inicio Mostrando el Historial de Entrevistas que Da Forma al Plan de Coaching

**Contexto**: PM de nivel medio, sesión de inicio de búsqueda de empleo. Historial de entrevistas con retroalimentación. Mostrando cómo el historial de entrevistas da forma al plan de coaching de inicio.

```markdown
## Resumen de Inicio: Alejandro García

## Instantánea del Perfil
- Rol actual: PM en TechCo (3 años)
- Años de experiencia: 6
- Historial de búsqueda: 4 rondas de entrevistas en los últimos 8 meses, 1 oferta (rechazada — muy baja), 3 rechazos post-ronda final
- Objetivo: PM Senior en empresa de etapa de crecimiento, B2B SaaS
- Línea de tiempo: Activo, preferiblemente finalizado en 3 meses

## Lo que Dice el Historial de Entrevistas

**Tus 3 rechazos post-ronda final son el dato más importante de tu búsqueda.** No porque muestren que algo está fundamentalmente mal — llegaste a la final cuatro veces — sino porque muestran que algo específico está fallando en el momento más crítico.

**Señales del historial de retroalimentación**:
- Empresa A: "Fuerte en ejecución, menos claro en pensamiento estratégico." Esta es la señal de que las historias de implementación están dominando tu cartera — los entrevistadores de PM Senior evalúan el pensamiento de dirección, no solo la entrega.
- Empresa B: Sin retroalimentación específica, solo "fuimos con alguien que era una mejor opción." Generalmente esto significa que el candidato elegido tenía una narración más diferenciada.
- Empresa C: "Sólido en la mayoría de áreas, queremos más profundidad en la gestión de stakeholders inter-funcional." Esta es más accionable — este candidato tiene brechas en el área de liderazgo específica.
- 1 oferta rechazada: El hecho de que obtuviste una oferta confirma que puedes cruzar el umbral. El problema es cruzarlo en los roles que quieres.

**Hipótesis de coaching**:
Los tres rechazos de rondas finales sugieren un patrón: llegas al umbral de Contratar pero no estás llegando consistentemente a Contratar Fuerte. En roles de PM Senior, la barra de "diferenciación" es más alta — los entrevistadores están buscando perspectiva, no solo competencia. Tu banco de historias y historial de práctica confirmarán o refutarán esto.

## Plan de Coaching

**Sesión 1 (esta semana)**: Construcción de banco de historias — indexar experiencias existentes, identificar brechas de competencia, extraer secretos ganados de las 3 historias más fuertes

**Semanas 2-3**: Preparación activa — usar `preparar [empresa]` para las próximas 2-3 aplicaciones; practicar despliegue de banco de historias en `practicar conductual`

**Semanas 4-6**: Calibración de ronda final — basada en retroalimentación de primeras rondas, refinar al coaching de brecha; ejecutar `simular conductual` para simular rondas de panel de empleador de bar raiser

**En curso**: Después de cada entrevista, ejecutar `analizar` en la transcripción (si está disponible) o `reflexionar` para captura estructurada

**Señal de alerta a observar**: Si las 3 primeras rondas de análisis muestran puntajes de Diferenciación consistentemente < 3, la hipótesis de "diferenciación" se confirma — cambiar el coaching hacia estrategia de secretos ganados y POVs con picos.

## Banco de Historias — Instantánea Inicial

- Historias identificadas hasta ahora: 5 (de la sesión de exploración de inicio)
- Historias con fortaleza 4+: 2 (H003, H007)
- Historias con secreto ganado extraído: 1 (H007)
- Brechas de competencia: Gestión de stakeholders inter-funcional (sin historia calificada 4+), pensamiento estratégico (sin historia que muestre dirección vs. ejecución)
- Brechas de dominio: Sin historia de fracaso; sin historia donde el candidato estuvo fundamentalmente equivocado

**Próximas sesiones**: Ejecutar `historias` para construir historias hacia brechas de competencia. Priorizar: una historia de fracaso/aprendizaje, una historia que muestre pensamiento estratégico (no ejecución).

**Próximo recomendado**: `historias` — construir banco de historias y abordar brechas de competencia. **Alternativas**: `decodificar [JD]` si tienes un JD objetivo en mente ahora mismo, `investigar [empresa]` para empresas específicas en tu radar
```

**Por qué este ejemplo importa**: Demuestra cómo el historial de entrevistas da forma al plan de coaching desde el inicio — no solo colectar datos de fondo sino usarlos para formar hipótesis sobre lo que está fallando. El análisis de "tres rechazos de ronda final" convierte un patrón frustrante en datos de coaching accionables. El plan de coaching muestra una progresión de semanas, no solo los próximos pasos.

---

## Ejemplo 6: Extracto del Brief de Preparación con Coaching Específico por Formato

**Contexto**: Ingeniero Senior, ronda 2 de entrevista de diseño de sistemas en TechCo. Mostrando los elementos de coaching específico por formato del brief de preparación.

```markdown
## Brief de Preparación: TechCo — Ronda 2 (Diseño de Sistemas)

## Formato de la Ronda
- Tipo: Diseño de sistemas / Estudio de caso (confirmado con reclutador)
- Duración: 60 minutos
- Entrevistadores: 2 (Arquitecto Senior + Gerente de Ingeniería)
- Formato: Sesión verbal colaborativa — tu trabajo es diseñar, la IA del entrevistador es sondear y guiar
- Señales del JD: Énfasis en "sistemas escalables", "experiencia con APIs de alto tráfico", "trade-offs claros de diseño"

## Coaching de Alcance — Checklist Completa

El problema más común en entrevistas de diseño de sistemas no es la arquitectura — es el alcance incompleto. Los entrevistadores calificados pueden ver más allá de una arquitectura imperfecta si el candidato demuestra proceso sólido. No pueden ver más allá de una mala definición de alcance porque cada decisión de diseño subsecuente está construida sobre el cimiento equivocado.

**Checklist de las 5 dimensiones de alcance** (hacer esta secuencia antes de cualquier diseño):

1. **Escala** — ¿Cuántos usuarios? ¿Cuántas solicitudes/segundo? ¿Cuánto crecimiento?
   - Pregunta a usar: "¿Cuál es la escala de usuarios esperada para esto? ¿Estamos diseñando para 10K usuarios o 10M?"

2. **Consistencia** — ¿Cuáles son los requisitos de consistencia de datos? ¿Está bien la consistencia eventual?
   - Pregunta a usar: "Si un usuario escribe datos y otro los lee un segundo después, ¿necesitan ver la escritura inmediatamente?"

3. **Disponibilidad** — ¿Cuáles son los requisitos de uptime? ¿El sistema puede tolerar tiempo de inactividad?
   - Pregunta a usar: "¿Cuáles son los requisitos de uptime? ¿Estamos diseñando para cuatro 9s o algo más permisivo?"

4. **Latencia** — ¿Cuáles son los objetivos de latencia de extremo a extremo?
   - Pregunta a usar: "¿Cuál es la latencia aceptable para la experiencia principal del usuario?"

5. **Costo/Restricciones** — ¿Hay restricciones de presupuesto o tecnología?
   - Pregunta a usar: "¿Hay restricciones de infraestructura que deba conocer, o estamos diseñando de manera agnóstica a la plataforma?"

**Señal de advertencia**: Si encuentras que estás diseñando durante más de 5 minutos sin haber hecho estas preguntas, para. El entrevistador notará la omisión más de lo que notará la interrupción.

## Coaching de Articulación de Trade-offs

Para cada decisión de diseño mayor, la estructura objetivo es:
1. **Nombra el trade-off**: "La principal tensión aquí es entre consistencia y disponibilidad."
2. **Presenta el caso para la alternativa**: "Podría usar una base de datos SQL con consistencia fuerte, lo que garantizaría que cada lectura vea la escritura más reciente."
3. **Explica tu preferencia**: "Pero en este caso, dado que los requisitos de consistencia son eventualmente consistentes, prefiero [elección] porque [razón específica]."

**Anti-patrón a evitar**: Nombrar dos opciones y luego solo explorar la que prefieres. El entrevistador sabe que tienes una preferencia — lo que están evaluando es si puedes hacer el caso más fuerte para la alternativa antes de explicar por qué la rechazas.

## Gestión del Tiempo

60 minutos de diseño de sistemas tienen una distribución objetivo:
- F1: Alcance — 8-10 min (si te llevan más de 10, algo salió mal)
- F2: Propuesta de alto nivel — 5-8 min
- F3: Buceo profundo en componentes — 25-30 min
- F4: Adaptación / pivots — 10-12 min
- F5: Resumen y siguientes pasos — 5 min

**Tu historial de práctica muestra**: Tiendes a gastar demasiado tiempo en F3 (profundización). Esto comprime F4 y F5, que son donde los entrevistadores evalúan la adaptabilidad y la síntesis. Configura un recordatorio mental a los 35 minutos: "¿He comenzado F4?"

**Próximo recomendado**: `simular diseño de sistemas` para practicar la checklist de alcance antes del martes. **Alternativas**: `investigar [TechCo]`, `practicar escalera` para preguntas conductuales del panel de Ronda 3
```

**Por qué este ejemplo importa**: Muestra el coaching específico de formato integrado en el brief de preparación — no solo "qué hacer" sino "aquí está el patrón exacto basado en tu historial de práctica." La checklist de alcance es accionable (5 preguntas específicas en secuencia). El análisis de distribución de tiempo conecta datos de práctica histórica ("tiendes a gastar demasiado tiempo en F3") a orientación específica ("configura un recordatorio mental a los 35 minutos"). Los labels de fases usan F# (Fase) para contexto de diseño de sistemas.


---

## Ejemplo 7: Extracto de Debrief de Simulación con Análisis de Arco Holístico

**Contexto**: PM de nivel medio, debrief post-simulación. Mostrando el análisis de arco holístico que captura la narrativa de la entrevista completa, no solo pregunta por pregunta.

```markdown
## Debrief de Simulación

## Puntuaciones de Preguntas (Resumen)
| P # | Sus | Est | Rel | Cre | Dif | Per | Prom |
|-----|-----|-----|-----|-----|-----|-----|------|
| P1  |  4  |  4  |  4  |  4  |  3  |  3  |  3.7 |
| P2  |  3  |  3  |  3  |  2  |  2  |  2  |  2.5 |
| P3  |  4  |  4  |  4  |  4  |  4  |  4  |  4.0 |
| P4  |  3  |  3  |  4  |  3  |  3  |  2  |  3.0 |
- Promedio: 3.3
- Señal de Contratación Proyectada: Contratar (borde superior, no Contratar Fuerte)

## Análisis de Arco Holístico

**El problema no está en ninguna pregunta individual** — están todos en rango razonable. El problema está en el arco.

**Observación 1: La caída de P2 vino después de que el entrevistador interrumpió**
A mitad de P2, dije "¿puedes darme un ejemplo más específico?" — y tu respuesta cayó. El 2.5 de P2 no es una falla de preparación de historia — usaste H003, que normalmente puntúa 4+. Es una falla de manejo de interrupciones. Cuando fui escéptico, pausaste, luego retomaste la historia desde el principio en lugar de abordar la pregunta de seguimiento directamente.

Eso es una señal de advertencia. En una entrevista real de ronda final, el entrevistador "bar raiser" frecuentemente interrumpirá deliberadamente para ver si puedes pensar en tiempo real. Tienes una buena historia en H003 — practica siendo interrumpido en ella.

**Observación 2: P3 fue tu mejor respuesta y también la que construyó el impulso más recuperador**
Después de la caída de P2, P3 fue inmediatamente fuerte. Eso es resiliencia — volviste rápido. La mayoría de candidatos llevan el shaker de P2 a P3. Tú no lo hiciste. Eso es notable.

**Observación 3: P4 comenzó fuerte pero terminó por abajo**
La apertura de P4 fue Sustancia 4, pero la sección de Resultado era vaga. Sabes cómo abrir historias ahora — el problema es el cierre. Las 3 mejores historias de tu banco tienen aperturas 4+ pero resultados de 3 o menos. El patrón: fuerte en el problema, débil en la resolución.

**Análisis de narrativa general**: A través de las 4 preguntas, mostraste 3 dominios distintos (liderazgo técnico en P1 y P3, priorización en P2, stakeholders en P4). Eso es amplitud — un entrevistador viendo estas 4 historias obtiene una imagen de rango. Lo que no obtienen es profundidad en ninguna área en particular. El único "momento memorable" de la sesión fue el secreto ganado de P3. Para una ronda final, quieres al menos 2 momentos memorables, no 1.

## Top Prioridades Para la Próxima Sesión

1. **Práctica de manejo de interrupciones** — Configurar ejercicio específico: entregar H003, ser interrumpido con desafío escéptico, practicar responder al desafío directamente (no reiniciar la historia)
2. **Fortalecimiento de cierre de historias** — Para H003 y H007, agregar una oración de cierre explícita que cuantifique el resultado y nombre el secreto ganado
3. **Conciencia de narrativa**: Antes de cada entrevista, identificar los 2 "momentos que el entrevistador recordará" — y hacer que esos 2 momentos sean intencionales en lugar de emergentes

**Próximo recomendado**: `practicar manejo de interrupciones` usando H003. **Alternativas**: `historias mejorar H007` (fortalecer el cierre), `analizar` si tienes una transcripción de esta semana
```

**Por qué este ejemplo importa**: El análisis de arco holístico va más allá de la pregunta por pregunta para encontrar patrones narrativos de toda la ronda. La "caída de P2 después de interrupción" es un diagnóstico que no apareció en la puntuación — las puntuaciones de P2 son bajas, pero el PORQUÉ requiere leer el contexto conversacional. La "Observación 3: comenzó fuerte pero terminó por abajo" es un patrón de toda la cartera que solo emerge mirando las cuatro preguntas juntas.

---

## Ejemplo 8: Revisión de Progreso Mostrando Narración de Tendencia

**Contexto**: PM de nivel medio, quinta semana de coaching. Mostrando cómo se ve una revisión de progreso cuando hay datos de tendencia ricos — no solo instantánea estática.

```markdown
## Revisión de Progreso

## Tendencia de Puntuación (Semanas 1-5)

| Semana | Sus | Est | Rel | Cre | Dif | Per | Prom | Señal |
|--------|-----|-----|-----|-----|-----|-----|------|-------|
| 1      | 2.3 | 1.8 | 2.5 | 1.9 | 1.4 | 1.2 | 1.9  | No Contratar |
| 2      | 2.8 | 2.5 | 3.0 | 2.4 | 1.8 | 1.5 | 2.3  | No Contratar |
| 3      | 3.2 | 3.1 | 3.4 | 2.9 | 2.3 | 2.0 | 2.8  | Mixto |
| 4      | 3.5 | 3.4 | 3.7 | 3.3 | 2.6 | 2.4 | 3.2  | Mixto → Contratar |
| 5      | 3.8 | 3.6 | 3.9 | 3.7 | 3.1 | 2.8 | 3.5  | Contratar |

## Narración de Tendencia

**La historia de datos**:
Cinco semanas, movimiento consistente de No Contratar a Contratar. El promedio subió +1.6 puntos (+84%). Eso es movimiento real — la mayoría de candidatos ven +0.4 a +0.6 en el mismo período.

**Qué está funcionando**:
- **Sustancia** (+1.5): El trabajo de construcción del banco de historias está visible. Las historias son ahora concretas y específicas; la semana 1 era la brecha más grande, ahora es la dimensión más fuerte.
- **Estructura** (+1.8): El ganchos de apertura están trabajando. La pregunta de revisión de la semana 3 ("¿Cuál es tu oración de apertura?") se volvió un reflejo.
- **Credibilidad** (+1.8): Nombrando actores específicos, fechas, métricas. El "nosotros" sigue apareciendo pero ya no domina.
- **Persuasión** (+1.6): Las respuestas ahora usan contraste y construcción de tensión, especialmente en H003 y H007. Las otras historias todavía están débiles en Per.

**Qué sigue siendo la brecha**:
- **Diferenciación** (+1.7, pero la más baja a 3.1): Diferenciación está subiendo pero sigue siendo la dimensión más débil. El secreto ganado de H003 es fuerte — H007 tiene un secreto ganado incompleto, y las otras historias no tienen ninguno. La cobertura de secretos ganados es ~40% (2 de 5 historias activas). Objetivo: 80% antes de rondas finales.
- **Persuasión** (2.8, segunda más baja): Per está subiendo pero las técnicas de influencia solo aparecen consistentemente en las 2 historias más fuertes. Las historias más débiles todavía se entregan de manera más informativa que persuasiva.

**Verificación de Graduación** (¿estás listo para rondas finales?):

| Criterio de Graduación | Estado | Evidencia |
|------------------------|--------|-----------|
| Puntaje promedio ≥ 3.5 en 2 sesiones consecutivas | ✅ Superado | Semanas 4 y 5 ambas ≥ 3.2; semana 5 = 3.5 |
| Diferenciación ≥ 3.0 | ✅ Superado | 3.1 en semana 5 |
| Sin hueco de No Contratar en preguntas P1-P3 | ✅ Superado | Puntuaciones más bajas son 3.0+ en las últimas 2 semanas |
| Al menos 3 historias con fortaleza 4+ | ✅ Superado | H003 (4.2), H007 (4.0), H008 (4.1) |
| Historia de fracaso indexada | ⚠️ Parcial | H005 existe pero está calificada 3 — necesita fortalecimiento |
| Cobertura de secreto ganado ≥ 80% | ❌ Brecha | Solo 40% — 2 de 5 historias tienen secretos ganados extraídos |

**Evaluación**: Casi listo para rondas finales — 4 de 6 criterios superados. Dos brechas restantes: historia de fracaso (H005 necesita fortalecimiento) y cobertura de secreto ganado (necesita 3 más). Si se resuelven en la próxima semana, listo para rondas finales.

## Plan de Esta Semana

1. `historias mejorar H005` — subir de 3 a 4+ (la historia de fracaso es la brecha de criterio de graduación)
2. Extraer secretos ganados de H002, H004, H008 — llevar cobertura de 40% a 80%+
3. `simular conductual` — primera ronda de simulación de ronda final antes de las aplicaciones de la próxima semana

**Próximo recomendado**: `historias mejorar H005`. **Alternativas**: `historias` (extraer secretos ganados faltantes), `simular conductual` (si H005 puede esperar)
```

**Por qué este ejemplo importa**: Demuestra la narración de tendencia — no solo "aquí están tus puntuaciones de esta semana" sino "aquí está lo que el arco de 5 semanas dice sobre lo que está funcionando y qué sigue siendo la brecha." La tabla de verificación de graduación es concreta: 4 de 6 criterios pasados, 2 brechas específicas restantes. El candidato puede ver exactamente qué les impide estar "listos para rondas finales." La columna Per se incluye en las tendencias de puntuación para rastrear el progreso de Persuasión.

---

## Ejemplo 9: Debrief Mostrando Triaje Emocional y Captura

**Contexto**: PM de nivel medio, entrevista técnica en empresa de gran tecnología. Candidato dice que fue "difícil." Mostrando la secuencia de triaje emocional y captura antes del análisis.

```markdown
## Debrief de Entrevista

**Apertura**: Escuchando que fue difícil — eso importa y quiero asegurarme de que capturamos todo. Antes de cualquier análisis, ¿puedes darme un recorrido de lo que recuerdas? No tiene que ser perfecto — lo que está más fresco es lo más valioso ahora mismo.

[Candidato da el recorrido — transcripción capturada]

**Triaje Emocional**: Antes de entrar en el análisis, ¿cómo te sientes sobre ello? Necesito saber si estás en modo "dame retroalimentación ahora" o en modo "primero necesito procesar."

[Candidato: "Estoy bien para retroalimentación — solo quiero saber qué salió mal"]

**Bien, entrando en modo análisis.**

---

## Delta de Entrevista

## Formato de la Entrevista
- Formato detectado: Técnico (diseño de sistemas + conductual mezclado)
- No hay transcripción disponible — debrief directivo basado en relato del candidato
- Confianza del análisis: MEDIA (sin transcripción)

## Lo que Ocurrió

**P1** (Diseño de sistemas): Diseñar un sistema de rate-limiting para una API pública
- Lo que dijiste: Saltaste directamente a la solución — ventana deslizante con Redis. El entrevistador preguntó "¿por qué no un cubo de token?" y no podías articular el trade-off.
- Análisis de brecha: Saltaste el alcance (¿cuáles son los requisitos de latencia? ¿qué exactitud se necesita?) y te comprometiste con una solución antes de tener la información para defenderla. Cuando el entrevistador sondeó, no tenías una base para comparar.
- Causa raíz: Alcance incompleto → comprometimiento de solución → posición indefendible en trade-offs.

**P2** (Conductual, liderazgo): "Cuéntame sobre un momento en que impulsaste un cambio técnico importante."
- Lo que dijiste: Usaste H004 (migración multi-región). Las puntuaciones en práctica para H004 son 3.8 — normalmente una historia sólida.
- Señal del entrevistador: Preguntas de seguimiento sobre el proceso de decisión específico ("¿Cómo convenciste a los otros arquitectos?")
- Lo que pasó: Respondiste a los seguimientos con "el equipo alineó" y "nos pusimos de acuerdo" — sin el mecanismo específico de cómo impulsaste la alineación.
- Análisis de brecha: El encuadre "nosotros" bajo presión de seguimiento. H004 tiene el momento de influencia en el texto de historia escrito pero no en el recuerdo muscular de entrega — bajo seguimiento, retrocediste a la generalización en lugar de la especificidad.
- Causa raíz: H004 está indexada como historia de "liderazgo técnico" pero el mecanismo de influencia no está suficientemente ensayado para entrega bajo presión.

## Decisión de Triaje

Modo: Recuperación + Captura (sin transcripción, así que el análisis es directivo)

Prioridad de coaching:
- P1: Alcance incompleto — es una brecha de proceso, no de conocimiento. La solución de ventana deslizante no estaba equivocada — la debilidad era no poder articular por qué sobre la alternativa.
- P2: H004 bajo presión de seguimiento — bien en respuesta preparada, se desintegra cuando los entrevistadores sondean el mecanismo. Brecha de ensayo, no brecha de historia.

## Actualizaciones del Estado de Coaching

- [ ] Estado emocional del debrief: Procesando ("difícil") pero listo para retroalimentación
- [ ] Sin transcripción → análisis directivo arriba es lo que tenemos

**Próximo recomendado**: `practicar técnico` — practicar específicamente la Búsqueda de Clarificación, ya que saltarse el alcance fue el mayor problema. **Alternativas**: `motivar` (si la Ronda 3 está programada), `progreso`
```

**Por qué este ejemplo importa**: Muestra la decisión de triaje emocional en acción — el candidato dijo "difícil," así que el coach priorizó la captura sobre el coaching. La conexión de patrón entre las puntuaciones de práctica (P2 de Búsqueda de Clarificación en 2-3) y el comportamiento real en entrevista (saltó la clarificación en P1) demuestra por qué los datos de práctica importan. La nota de coaching es directa pero constructiva. También muestra cómo un debrief de entrevista técnica difiere de uno conductual — el uso de historias es escaso, y las observaciones se enfocan en el proceso (clarificación, narración de razonamiento) en lugar del contenido.

