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

---

## Ejemplo 10: Extracto de `analizar` Mostrando Lectura de Señales en Transcripción

**Contexto**: PM de carrera media, pantalla conductual. Mostrando análisis de lectura de señales integrado en la puntuación por respuesta para dos preguntas.

```markdown
### P2: "Cuéntame de una vez que tuviste que influir en una decisión sin autoridad directa."
- Puntajes: Sus 4 / Est 4 / Rel 4 / Cre 3 / Dif 3 / Per 3
- Qué funcionó: Ejemplo específico sólido — nombraste al VP que influenciaste, los datos que llevaste, y la reunión donde la decisión cambió. Pusiste el resultado al frente ("Cambié la prioridad del roadmap para Q3") antes de la historia de fondo.
- Mayor gap: La Credibilidad baja porque dijiste "el equipo eventualmente estuvo de acuerdo" sin explicar CÓMO los influiste. El mecanismo de influencia es exactamente lo que esta pregunta evalúa.
- Patrón de causa raíz: Encuadre reflexivo de "nosotros" — "nos alineamos en la nueva dirección" obscurece que TÚ impulsaste la alineación. En contextos LATAM, el uso de "nosotros" a menudo refleja una comunicación colectivista genuina, no evasión. El coaching aquí no es abandonar ese estilo — es añadir visibilidad individual dentro de él: "Como equipo nos alineamos, y yo lideré ese proceso haciendo X."
- Dirección de reescritura ajustada: Reemplaza "nos alineamos" con la acción específica que TÚ tomaste: "Organicé una 1:1 con el VP, revisé los datos de clientes que mostraban que la deserción se correlacionaba con el gap del feature, y propuse un spike de 2 semanas. Me lo aprobó en esa reunión."

**Observaciones de lectura de señales para P2:**
- El entrevistador hizo dos preguntas de seguimiento: "¿Cómo conseguiste el tiempo del VP?" y "¿Qué datos usaste?" — ambas son señales positivas. Cuando los entrevistadores profundizan en el CÓMO de la influencia, están interesados, no escépticos. Quieren más detalle porque la historia está aterrizando.
- Después de tu respuesta sobre los datos, el entrevistador dijo "Eso es útil, gracias" — esta es una señal de cierre, no de entusiasmo. Obtuvieron lo que necesitaban y estaban listos para avanzar. Correctamente no te extendiste de más.

### P4: "Describe una situación en la que no estuviste de acuerdo con la decisión de tu gerente."
- Puntajes: Sus 2 / Est 3 / Rel 2 / Cre 2 / Dif 1 / Per 1
- Qué funcionó: Estructuraste la respuesta claramente — contexto, desacuerdo, resolución. El esqueleto estaba ahí.
- Mayor gap: Relevancia. Describiste una situación donde "empujaste de vuelta" pero en última instancia aceptaste que tu gerente tenía razón. Eso es una historia de desafío, no de desacuerdo. La pregunta específicamente pregunta sobre desacuerdo — quieren saber qué pasa cuando piensas que el jefe está equivocado Y aún lo piensas después de la conversación.
- Patrón de causa raíz: Evitación de conflicto — seleccionaste un "desacuerdo seguro" donde tú fuiste quien cambió de opinión, lo que evita mostrar tensión real. En culturas corporativas LATAM donde la deferencia a la jerarquía es norma, es común seleccionar estas historias "seguras" — pero los entrevistadores sofisticados las leerán como evitación.
- Dirección de reescritura ajustada: Usa una historia donde el desacuerdo persistió. Aún mejor: un caso donde escalaste, negociaste un compromiso, o procediste a pesar del desacuerdo con una justificación clara y respetuosa.

**Observaciones de lectura de señales para P4:**
- El entrevistador hizo una pausa de 3 segundos después de tu respuesta, luego dijo "Okay" y pasó directamente a P5. Sin seguimiento, sin "cuéntame más," sin sondeo. Esta es una señal negativa — la respuesta no generó interés. Compara esto con P2 donde obtuviste dos seguimientos comprometidos. El contraste en sí mismo es dato: la especificidad de P2 atrajo al entrevistador; la seguridad de P4 los alejó.
- El pivote rápido a P5 también sugiere que el entrevistador puede haber puntuado mentalmente esta respuesta y decidido que sondear no produciría mejor material. En tiempo real, esta es tu señal de que la respuesta no aterrizó — si lo notas, puedes ofrecerte: "En realidad, tengo un ejemplo más sólido de desacuerdo real — ¿le gustaría escucharlo?" La mayoría de los entrevistadores dirán que sí.
```

**Por qué este ejemplo importa**: Muestra cómo las observaciones de lectura de señales se integran en el análisis por respuesta, no se añaden como sección separada. El análisis de P2 distingue entre seguimientos positivos (interés) y señales de cierre (ya obtuvieron suficiente). El análisis de P4 usa el contraste entre las dos respuestas para enseñar al candidato a leer señales en tiempo real — el silencio + pivote rápido = la respuesta no aterrizó. También demuestra el movimiento de coaching de sugerir una recuperación en tiempo real: ofrecer un ejemplo más sólido a mitad de entrevista. La nota LATAM sobre "nosotros" y deferencia a la jerarquía contextualiza los patrones de causa raíz para candidatos de la región.

---

## Ejemplo 11: Análisis de Transcripción de Diseño de Sistema (Parseo Basado en Fases)

**Contexto**: Ingeniero Senior, ronda de diseño de sistema en una empresa en etapa de crecimiento. Recorrido verbal colaborativo de 50 minutos. Transcripción en formato Zoom VTT (auto-detectado, normalizado a representación interna).

```markdown
## Delta de Entrevista

## Formato de Entrevista
- Formato detectado: Diseño de sistema / caso de estudio
- Fuente del formato: Estado de coaching (formato de Ronda 2 guardado durante preparación)
- Ajustes de peso de puntuación: Estructura + Sustancia con mayor peso
- Dimensiones específicas del formato puntuadas: Visibilidad del Proceso, Calidad del Alcance, Articulación de Compromisos, Adaptabilidad
- Alcance del coaching: Estoy haciendo coaching sobre cómo comunicas tu pensamiento — cómo defines el alcance, narras decisiones y articulas compromisos. No estoy evaluando si tu arquitectura es técnicamente correcta.

## Análisis de Fases

### F1: Alcance (4 minutos — 8% de la sesión)
- Puntajes: Sus 3 / Est 4 / Rel 4 / Cre 3 / Dif 2 / Per 2
- Específico del formato: Visibilidad del Proceso 4 / Calidad del Alcance 2
- Qué funcionó: Inmediatamente comenzaste a hacer preguntas clarificadoras — "¿Cuántos usuarios concurrentes?" "¿Cuál es el requerimiento de latencia?" Buen instinto.
- Mayor gap: Hiciste 3 preguntas clarificadoras pero no preguntaste sobre la restricción más importante: los requerimientos de consistencia de datos. El entrevistador tuvo que introducirlos más tarde, lo que forzó un pivote a mitad del diseño.
- Causa raíz: La lista de verificación de alcance está incompleta — tienes un modelo mental para preguntas de escala pero no para preguntas de consistencia/confiabilidad.
- Evidencia: "Déjame empezar entendiendo la escala..." — buen inicio, pero las 3 preguntas fueron todas relacionadas con escala.

### F2: Enfoque (8 minutos — 16%)
- Puntajes: Sus 4 / Est 4 / Rel 4 / Cre 4 / Dif 3 / Per 3
- Específico del formato: Visibilidad del Proceso 5 / Articulación de Compromisos 3
- Qué funcionó: Excelente calidad de pensamiento en voz alta. "Estoy considerando dos enfoques aquí — una cola centralizada versus un modelo pub/sub distribuido. Déjame explicar los compromisos..." Esto es exactamente lo que los entrevistadores quieren escuchar.
- Mayor gap: Nombraste dos enfoques pero solo exploraste uno en detalle. El entrevistador tuvo que preguntar "¿Por qué no el enfoque pub/sub?" — deberías haberlo abordado de manera proactiva.
- Causa raíz: La articulación de compromisos es unilateral — explicas por qué funciona tu enfoque preferido, pero no abordas preventivamente por qué la alternativa no aplica.

### F3: Profundización (20 minutos — 40%)
- Puntajes: Sus 4 / Est 3 / Rel 3 / Cre 4 / Dif 3 / Per 3
- Específico del formato: Visibilidad del Proceso 3 / Adaptabilidad 3
- Qué funcionó: Profundidad técnica sólida. Cuando describiste la capa de caché, el entrevistador dijo "Ese es un buen insight" — señal positiva clara.
- Mayor gap: Pasaste 20 de 50 minutos aquí, lo que comprimió las fases posteriores. La Estructura bajó porque profundizaste en la capa de caché pero luego tuviste que acelerar el diseño de base de datos. El "Avancemos a..." del entrevistador fue una señal de gestión del tiempo que deberías haber captado antes.
- Causa raíz: Madriguera de profundización — la experiencia genuina en un área te atrae, y pierdes de vista el diseño más amplio.

### F4: Adaptación (10 minutos — 20%)
- Puntajes: Sus 3 / Est 3 / Rel 4 / Cre 3 / Dif 2 / Per 2
- Específico del formato: Visibilidad del Proceso 3 / Adaptabilidad 4
- Qué funcionó: Cuando el entrevistador introdujo la restricción de consistencia de datos que habías omitido en el alcance, pivotaste bien: "Eso cambia las cosas. Necesitaría añadir una capa de coordinación..." Buena recuperación.
- Mayor gap: El pivote fue reactivo, no proactivo. Si hubieras preguntado sobre consistencia en F1, esta fase habría sido sobre optimización, no recuperación. Además, tu narración cayó durante el pivote — guardaste silencio por unos 20 segundos mientras repensabas.
- Causa raíz: Pensamiento silencioso bajo presión. Cuando el diseño cambia, te retretas a tu mente en vez de narrar el replanteamiento.

### F5: Resumen (8 minutos — 16%)
- Puntajes: Sus 3 / Est 4 / Rel 4 / Cre 3 / Dif 3 / Per 3
- Específico del formato: Visibilidad del Proceso 4 / Articulación de Compromisos 4
- Qué funcionó: Estructura de resumen sólida — recorriste el diseño completo de arriba a abajo y nombraste compromisos en cada capa. "Si tuviera más tiempo, exploraría..." mostró madurez.
- Mayor gap: No conectaste el diseño de vuelta con los requerimientos originales. El entrevistador preguntó "¿Esto cumple el requerimiento de latencia?" — deberías haber mapeado proactivamente las decisiones de diseño a las restricciones.

## Scorecard
- Sustancia: 3.4
- Estructura: 3.6
- Relevancia: 3.8
- Credibilidad: 3.4
- Diferenciación: 2.6
- Persuasión: 2.6
- Visibilidad del Proceso: 3.8
- Calidad del Alcance: 2
- Articulación de Compromisos: 3.4
- Adaptabilidad: 3.5
- Banda de calibración usada: Senior/Lead
- Señal de Contratación: Mixto

## Decisión de Triage
- Cuello de botella principal: Calidad del Alcance (2) — esta es una entrevista de diseño de sistema, y el alcance incompleto generó problemas en cascada a través de cada fase subsiguiente.
- Secundario: Diferenciación (2.6) — tu diseño fue competente pero no mostró una perspectiva de ingeniería distintiva. ¿Cuál es tu secreto ganado sobre diseño de sistemas?
- Triage consciente del formato: Visibilidad del Proceso < 3 anularía el triage estándar, pero la tuya es 3.8 — bien. Calidad del Alcance en 2 es la prioridad específica del formato.
- Camino de coaching: Enfocarse primero en el protocolo de alcance (lista de verificación sistemática para restricciones), luego en la articulación de compromisos (abordar alternativas de manera proactiva).

## Top 3 Gaps a Cerrar
1. Gap: Alcance incompleto — omitió requerimientos de consistencia de datos
   Por qué importa: En diseño de sistemas, los errores de alcance generan cascadas. Todo después de F1 estuvo ligeramente desviado por la restricción omitida.
   Causa raíz: El modelo mental de alcance cubre escala pero no consistencia/confiabilidad/durabilidad
   Práctica: Construye una lista de verificación de alcance: escala, consistencia, disponibilidad, latencia, durabilidad, costo. Practica abrir 5 problemas de diseño diferentes usando la lista completa.

2. Gap: Articulación de compromisos unilateral
   Por qué importa: Nombrar dos enfoques pero solo explorar uno hace que parezca que ya decidiste y la "alternativa" fue performativa.
   Causa raíz: Preferencia genuina por tu enfoque te lleva a subestimar la comparación
   Práctica: "Fortalecer el argumento de la alternativa" — para cada decisión de diseño, pasa 30 segundos haciendo el argumento más sólido a favor del enfoque que no elegiste antes de explicar por qué prefieres el tuyo.

3. Gap: Pensamiento silencioso durante pivotes
   Por qué importa: 20 segundos de silencio en una entrevista de diseño colaborativa se lee como "atascado." El entrevistador no puede ayudarte si no sabe qué estás pensando.
   Causa raíz: El hábito de pensar en voz alta se rompe bajo presión cuando el diseño necesita revisión significativa
   Práctica: Practica narrar la incertidumbre: "El requerimiento de consistencia cambia mi enfoque. Déjame pensar en qué necesita cambiar... La capa de caché necesita una política write-through en vez de write-behind, y necesitaré añadir un servicio de coordinación..."

## Carry Forward
- Tu calidad de pensamiento en voz alta en F2 fue excelente — "Estoy considerando dos enfoques..." es exactamente la manera correcta de abrir una fase de diseño. Conviértelo en tu modo predeterminado, especialmente durante pivotes.

## Nota de Alcance del Coaching
Punteé la calidad de comunicación de tu proceso de diseño — cómo definiste el alcance, narraste y articulaste compromisos. No evalué si tu arquitectura era técnicamente sólida. Para validación técnica, practica con un par ingeniero senior.
```

**Por qué este ejemplo importa**: Demuestra el parseo basado en fases (F1-F5 en vez de P1-P5 para preguntas conductuales), dimensiones de puntuación específicas del formato junto a las 5 dimensiones centrales más Persuasión, triage consciente del formato (Calidad del Alcance en 2 anula las prioridades de dimensión estándar), análisis de asignación de tiempo (8% en alcance vs. 40% en profundización), y la nota de límite del alcance de coaching al final. Muestra cómo el análisis de diseño de sistema se enfoca en el proceso de comunicación, no en la solución técnica. También demuestra cómo una pregunta de alcance omitida genera cascadas a través de todo el diseño — haciendo concreto por qué el alcance es la intervención de mayor prioridad.

---

## Ejemplo 12: Extracto de Decodificación de JD Mostrando Análisis de 6 Lentes

**Contexto**: PM de carrera media evaluando un rol de PM Senior en una empresa B2B SaaS en etapa de crecimiento. Decodificación de profundidad estándar. El candidato tiene perfil de inicio y banco de historias con 8 historias.

```markdown
## Decodificación de JD: DataPlatform Inc — Product Manager Senior

## Resumen de Decodificación
- Tipo de rol: PM IC dueño de un producto de plataforma que sirve a equipos de ingeniería internos y consumidores externos de API
- Señal de seniority: IC senior verdadero — verbos "ser dueño del roadmap" y "impulsar la estrategia," pero sin mención de gestión de personas. Confianza MEDIA — podría ser un PM lead bajo un Director, o podría ser el único PM en este producto.
- Señal del equipo: Organización de producto pequeña (el JD menciona "serás el PM para esta área de producto" — singular), probablemente 1 diseñador + 2-3 equipos de ingeniería. Confianza MEDIA.
- Calidad del JD: Bien escrito — responsabilidades claras, requerimientos realistas, nice-to-haves distintos. Sugiere un proceso de contratación maduro.

## Mapa de Competencias (orden de prioridad)
| # | Competencia | Confianza | Tipo | Repetición | Fuente |
|---|---|---|---|---|---|
| 1 | Liderazgo interfuncional (sin autoridad directa) | ALTA | Screening | 4x | Requerimientos ×2, Responsabilidades ×2 |
| 2 | Priorización de producto basada en datos | ALTA | Screening | 3x | Requerimientos, Responsabilidades, Nice-to-have |
| 3 | Profundidad técnica (diseño de API, pensamiento de plataforma) | ALTA | Screening | 2x | Requerimientos, Responsabilidades |
| 4 | Gestión de stakeholders (ing + negocio) | MEDIA | Screening | 2x | Responsabilidades ×2 |
| 5 | Comunicación orientada al cliente | MEDIA | Diferenciadora | 1x | Nice-to-have |

## Análisis de 6 Lentes

### Lente 1: Frecuencia de Repetición
"Interfuncional" aparece 4 veces a través de las secciones — más que cualquier otro tema. Esta es la lente de evaluación primaria. Espera al menos 2 preguntas de entrevista probando esta competencia directamente.

### Lente 5: Entre Líneas
| Señal | Significado Probable | Confianza | Verificar |
|---|---|---|---|
| "Cómodo operando con ambigüedad en un entorno de ritmo acelerado" | El alcance del rol puede no estar completamente definido aún. Podría significar producto en etapa temprana, reestructura del equipo, o pivote estratégico en progreso. | BAJA | "¿Puedes contarme más sobre dónde está este producto en su ciclo de vida? ¿El roadmap está establecido o se está construyendo desde cero?" |
| "Asociarse estrechamente con el liderazgo de ingeniería" | La toma de decisiones puede requerir trabajo de influencia significativo — ingeniería puede tener opiniones fuertes sobre la dirección del producto. | MEDIA | "¿Cómo funciona la relación producto-ingeniería para las decisiones de roadmap? ¿Es colaborativa, o un lado típicamente lidera?" |

### Lente 6: Qué Falta
No hay mención de investigación de usuarios, descubrimiento o entrevistas con clientes en ninguna parte del JD. Para un rol de PM, esto es notable. Podría significar: (a) la investigación de usuarios la maneja un equipo de investigación separado y el PM sintetiza su trabajo, (b) la empresa no ha construido una práctica de investigación y espera que los PMs entreguen basándose en datos e intuición, o (c) el escritor del JD simplemente lo omitió. La interpretación importa — (a) es una organización madura, (b) es un gap que podrías llenar, (c) es ruido. Pregunta al reclutador.

## Evaluación de Ajuste
- **Veredicto**: Ajuste Fuerte
| Competencia | Coincidencia | Evidencia |
|---|---|---|
| Liderazgo interfuncional | Coincidencia | H003, H007 — ambas demuestran influenciar a ingeniería sin autoridad, resultados cuantificados |
| Priorización basada en datos | Coincidencia | H007 — "Maté el feature que todos querían" es un ejemplo directo. CV: "Reduje la deserción 18% mediante segmentación basada en datos" |
| Profundidad técnica (API/plataforma) | Parcial | CV muestra B2B SaaS pero no experiencia específica de plataforma. Encuadrable: tu trabajo de integración de API de H004 tiende este puente. |
| Gestión de stakeholders | Coincidencia | H003, H005 — múltiples historias cubren esto |
| Comunicación orientada al cliente | Gap | Sin evidencia en el banco de historias de comunicación con clientes externos. Gap menor — listado como nice-to-have, no requerido. |
- **Gaps encuadrables**: Profundidad técnica (API/plataforma) — tender puente a través del trabajo de integración de API de H004 y enmarcar el dominio B2B SaaS como adyacente.
- **Gaps estructurales**: Ninguno identificado.

## Aprende a Leer Esto Tú Mismo
- **Patrón detectado**: Este JD lista "interfuncional" 4 veces — una vez sería lenguaje estándar, cuatro veces es una señal de prioridad. Cuando leas tu próximo JD, cuenta cuántas veces aparece el tema más repetido. 3+ repeticiones = tema de entrevista garantizado.
- **Trampa a evitar**: La lista de requerimientos tiene 9 ítems. Eso no significa que necesites todos los 9. Nota que los nice-to-haves están separados — la empresa te está diciendo cuáles ítems son verdaderamente requeridos vs. aspiracionales. Muchos candidatos se auto-eliminan de JDs como este porque cuentan 9 requerimientos y solo coinciden con 7. Coincidir con 6-7 de 9 es fuerte.
- **La próxima vez, prueba**: Lee la sección de responsabilidades ANTES que los requerimientos. Los requerimientos te dicen qué te hace pasar la puerta. Las responsabilidades te dicen qué es realmente el trabajo. A menudo cuentan historias diferentes.

**Recomendado a continuación**: `preparar [DataPlatform Inc]` para preparación completa de entrevista. **Alternativas**: `investigar [DataPlatform Inc]`, `decodificar` (triage en lote con más JDs)
```

**Por qué este ejemplo importa**: Muestra el análisis de 6 lentes en práctica — no todas las 6 lentes son igualmente valiosas para cada JD, entonces el ejemplo destaca las lentes de mayor señal (1, 5, 6) mientras demuestra el framework completo. Las etiquetas de confianza distinguen entre lo que el JD te dice (ALTA), lo que puedes inferir (MEDIA), y lo que estás adivinando (BAJA). La capa de enseñanza ("Aprende a Leer Esto Tú Mismo") es el diferenciador clave respecto al parseo de JD de `preparar` — enseña al candidato a decodificar JDs de manera independiente.

---

## Ejemplo 13: Extracto de Optimización de CV Mostrando Pipeline Banco-de-Historias-a-Bullet

**Contexto**: PM de carrera media, auditoría de profundidad estándar. El candidato tiene inicio, banco de historias con 8 historias (5 calificadas 4+), y está apuntando a roles de PM Senior. Mostrando las secciones de mayor impacto de la auditoría.

```markdown
## Auditoría de CV: Alejandro García

## Puntuación del CV
- Compatibilidad ATS: ATS-Listo — columna única, encabezados estándar, sin problemas de formato
- Escaneo de reclutador: Moderado — título/empresa actuales claros, pero el resumen es genérico y los bullets lideran con responsabilidades en vez de logros
- Calidad de bullets: Débil — 5 de 8 bullets en el rol más reciente son declaraciones de responsabilidad, no de logros
- Calibración de seniority: No coincide — el CV se lee como nivel IC (verbos de implementación) a pesar de apuntar a roles de PM Senior
- Cobertura de palabras clave: Moderada — falta "estrategia de producto," "priorización de roadmap," y "interfuncional" que aparecen en 3+ JDs objetivo
- General: Necesita Trabajo

## Sección por Sección

### Resumen Profesional
- Evaluación: Genérico. "Product Manager con 6 años de experiencia construyendo productos B2B SaaS" — esto es una etiqueta de categoría, no un gancho. Sin diferenciación, sin gap de curiosidad, sin indicación de qué hace diferente a este PM de los otros 500 PMs aplicando.
- Recomendado:
  > Líder de producto que ha aprendido que matar los features correctos importa más que enviar los incorrectos. 6 años impulsando estrategia B2B SaaS — desde una línea de producto de $0 a $8M en TechCo hasta una reducción de deserción del 40% construida sobre el insight de que los datos de uso superan a los datos de encuestas para predecir el riesgo de renovación. Apuntando a roles de PM Senior donde la priorización basada en datos se encuentra con la influencia interfuncional.
- Por qué: Abre con el secreto ganado más fuerte del candidato (de H007 — "Maté el feature que todos querían"). La cifra de reducción de deserción pone un resultado cuantificado al frente. "La priorización basada en datos se encuentra con la influencia interfuncional" refleja el lenguaje en sus 3 JDs objetivo principales.

### Experiencia — Product Manager, TechCo (Actual)
- Calidad de bullets: 5 de 8 bullets son declaraciones de responsabilidad. El patrón: "Responsable de..." / "Gestioné..." / "Supervisé..."
- Calibración de seniority: "Gestioné" y "supervisé" son verbos de nivel gerencial, pero el alcance descrito es IC. "Lideré la estrategia de producto" señalaría mejor el seniority sin malrepresentar el rol.
- Bullets reescritos:
  - "Responsable del roadmap de producto para la plataforma de billing" → "Fui dueño del roadmap end-to-end de la plataforma de billing ($8M ARR), priorizando entre 3 equipos de ingeniería basándome en impacto en ingresos y datos de retención de clientes"
  - "Gestioné relaciones con stakeholders a través de ventas, ingeniería y diseño" → "Impulsé la alineación entre ventas, ingeniería y diseño en las prioridades de roadmap trimestrales — incluyendo despriorizar un feature prometido por el CEO después de que los datos mostraron que los $200K en riesgo de ingresos se servían mejor con una inversión diferente (H007)"
  - "Supervisé el lanzamiento de los features de billing enterprise" → "Lancé la plataforma de billing enterprise que expandió el mercado objetivo de PyMEs a mid-market, contribuyendo a un aumento del 32% en el tamaño promedio de deal dentro de dos trimestres"

## Pipeline Banco-de-Historias-a-Bullet
- Gaps de impacto (resultados del banco de historias ausentes del CV):
  - La preservación de $200K en ingresos de socios de H007 — no está en el CV en absoluto. Esta es la historia más diferenciada del candidato.
  - El proceso de alineación interfuncional de H003 — descrito en 3 respuestas de entrevista pero invisible en el CV.
  - El mecanismo de reducción de deserción de H002 (datos de uso > datos de encuestas) — el CV dice "redujo la deserción 18%" pero no explica el insight detrás.
- Mapeo historia-a-bullet:
  - H007: "Maté el feature que todos querían" → "Redirigí 3 sprints de ingeniería de un feature prometido por el CEO a una migración de API después de probar que $200K en ingresos de socios estaban en riesgo — la activación en la iniciativa de reemplazo aumentó un 25%"
  - H002: "Predicción de deserción con datos de uso" → "Construí un modelo de predicción de deserción al descubrir que las señales de uso de producto superan a las encuestas NPS para identificar cuentas en riesgo — reduje la deserción un 18% en un trimestre, ahorrando ~$1.4M ARR"
- Gap de habilidades: Las etiquetas del banco de historias "influencia sin autoridad" y "toma de decisiones basada en datos" — ambas se demuestran en historias pero están ausentes de la sección de habilidades del CV.

## Movimientos Prioritarios (en orden)
1. Reescribir los 3 bullets principales en el rol actual — cambiar declaraciones de responsabilidad por declaraciones de logro con secretos ganados del banco de historias. Esta es la corrección de mayor apalancamiento.
2. Reemplazar el resumen con la versión recomendada arriba — es lo primero que ven los reclutadores, y la versión actual es invisible.
3. Añadir "estrategia de producto," "priorización de roadmap," y "liderazgo interfuncional" a la sección de habilidades — aparecen en 3+ JDs objetivo y están ausentes.

**Recomendado a continuación**: `linkedin` — asegura que tu LinkedIn y CV cuenten una historia consistente. **Alternativas**: `historias`, `cv` (Optimización Profunda), `preparar [empresa]`
```

**Por qué este ejemplo importa**: Demuestra el pipeline banco-de-historias-a-bullet — el mecanismo que conecta las historias de entrevista con el contenido del CV. El candidato tiene historias sólidas (H007 calificada 5, H002 calificada 4) pero ninguna de esa fortaleza aparece en el CV. Las reescrituras de bullets antes/después muestran cómo los secretos ganados transforman bullets genéricos de responsabilidad en declaraciones de logro diferenciadas. También muestra el problema de calibración de seniority: verbos de nivel IC en un CV que apunta a roles Senior.

---

## Ejemplo 14: Declaración de Posicionamiento Mostrando Anclaje en Secreto Ganado

**Contexto**: PM de carrera media, profundidad estándar. Tiene banco de historias con secretos ganados extraídos, apuntando a roles de PM Senior en empresas en etapa de crecimiento. Mostrando el proceso de desarrollo de posicionamiento — borrador débil de entrada, versiones sólidas de salida.

```markdown
## Declaración de Posicionamiento: Alejandro García

## Evaluación del Borrador

Pitch inicial del candidato: "Soy un Product Manager con 6 años de experiencia en B2B SaaS. He trabajado en plataformas de billing, productos de growth y features enterprise. Busco un rol de PM Senior donde pueda tener más impacto estratégico."

**Evaluación**: Esta es una oración de CV leída en voz alta. Sin gap de curiosidad, sin diferenciación, sin gancho. Un reclutador que escuche esto pensaría "okay, otro PM" — no "cuéntame más." Tres problemas específicos:
1. **Sin gancho** — lidera con una etiqueta de categoría ("Product Manager con 6 años"). El oyente ya te ha categorizado y archivado antes de que llegue la parte interesante.
2. **Lista de features, no una historia** — "billing, growth, enterprise" es una lista de productos. No le dice al oyente cómo ERES como PM.
3. **Final pasivo** — "busco un rol donde pueda tener más impacto estratégico" te pone en postura de espera. Reencuadra: ¿qué impacto estratégico ya HAS tenido?

## Declaración de Posicionamiento Central

> Soy un PM que ha aprendido que las decisiones de producto más difíciles no son sobre qué construir — son sobre qué matar. En TechCo, construí una línea de producto de $8M, pero la decisión de la que estoy más orgulloso es haber cerrado un feature prometido por el CEO después de probar que la inversión de ingeniería se desplegaba mejor en otro lugar — esa redirección impulsó un aumento del 25% en activación. Busco equipos donde la priorización basada en datos importe más que la velocidad de features.

**Por qué funciona**:
- **Gancho**: "Las decisiones de producto más difíciles no son sobre qué construir — son sobre qué matar." Este es el secreto ganado de H007, comprimido en una oración. Crea un gap de curiosidad — el oyente quiere escuchar la historia.
- **Evidencia**: Línea de producto de $8M + la historia específica de matar-el-feature-del-CEO. Esto es una micro-historia, no una recitación del CV.
- **Aterrizaje**: "Equipos donde la priorización basada en datos importe más que la velocidad de features" — esta es una postura de posicionamiento. Atrae empresas que valoran el juicio y repele a las que quieren fabricas de features. Es intencional.

## Variantes de Contexto

### TMAY de Entrevista (60-90 segundos)
[Declaración central de arriba, expandida]:
> "...He pasado los últimos 6 años en B2B SaaS, y el hilo a través de todo lo que he hecho es la priorización bajo restricción. En TechCo, tengo una línea de producto que creció de cero a $8M ARR, pero el momento que más moldeó cómo pienso como PM fue cuando tuve que matar un feature que nuestro CEO le había prometido a un cliente clave. Los datos mostraban que la inversión de ingeniería generaría más valor redirigida a una migración de API que preservaba $200K en ingresos de socios. Hacer ese argumento — y ganarlo — me enseñó que los mejores PMs no son enviadores de features, son asignadores de recursos. Eso es lo que quiero hacer más a nivel senior."

### Gancho de Networking (30-45 segundos)
> "Soy PM en TechCo — he aprendido que las decisiones de producto más difíciles son sobre qué NO construir. Recientemente maté un feature prometido por el CEO después de probar que el tiempo de ingeniería valía más en otro lugar, y funcionó bien. Estoy explorando roles de PM Senior en empresas en etapa de crecimiento donde ese tipo de priorización basada en datos es valorada. ¿Conoces a alguien en [Empresa] con quien deba hablar?"

## Verificación de Consistencia de Posicionamiento
- Resumen del CV: Actualmente genérico ("Product Manager con 6 años de experiencia..."). No alineado — el CV debería hacer eco del posicionamiento central.
- Titular de LinkedIn: "Product Manager en TechCo" — invisible. Debería reflejar la postura de posicionamiento.
- Recomendado: Después de finalizar esta declaración de posicionamiento, ejecutar `cv` y `linkedin` para propagar el mensaje central a través de todas las superficies.

**Recomendado a continuación**: `cv` — actualiza tu resumen para que coincida con este posicionamiento. **Alternativas**: `linkedin`, `practicar escalera` (practica entregar la versión TMAY)
```

**Por qué este ejemplo importa**: Muestra la transformación antes/después de un pitch genérico de volcado-de-credenciales a una declaración de posicionamiento anclada en el secreto ganado. El mecanismo central: comprimir el mejor secreto ganado del candidato (de H007) en la oración de gancho, luego construir evidencia a su alrededor. También demuestra la verificación de consistencia — el posicionamiento solo funciona si aparece en cada superficie que el candidato toca.

---

## Ejemplo 15: Auditoría de Sección de LinkedIn Mostrando Impacto en Búsqueda de Reclutadores

**Contexto**: PM de carrera media, profundidad estándar. Mostrando la auditoría del titular y sección Acerca de en detalle — estas son las dos secciones de mayor impacto para el descubrimiento por reclutadores.

```markdown
## Auditoría de LinkedIn: Alejandro García

## Sección por Sección

### 1. Titular
- Actual: "Product Manager en TechCo"
- Evaluación: Invisible. Este titular le dice a los reclutadores tu trabajo actual — no te ayuda a que te encuentren. Cuando un reclutador busca "Senior Product Manager B2B SaaS," tu titular no coincide. Cuando te ven en los resultados, no hay nada que los haga hacer clic.
- Análisis de búsqueda de reclutadores: Las consultas probables de reclutadores para tu rol objetivo incluyen: "Senior Product Manager," "B2B SaaS PM," "Product Manager plataforma," "PM basado en datos." Tu titular actual no coincide con ninguna de estas.
- Recomendado:
  > Senior Product Manager | B2B SaaS | Plataforma & Growth | Priorización Basada en Datos
- Por qué: Contiene las 4 palabras clave más probables de aparecer en búsquedas booleanas de reclutadores para tus roles objetivo. "Senior" señala seniority aunque tu título actual sea PM. El formato separado por barras es legible y denso en palabras clave.
- Alternativa (si existe Declaración de Posicionamiento):
  > PM que sabe cuándo matar features, no solo enviarlos | B2B SaaS | Plataforma & Growth
- Por qué: Lidera con diferenciación (gancho de secreto ganado) mientras aún contiene palabras clave buscables. Más arriesgado — algunos reclutadores prefieren titulares convencionales — pero significativamente más memorable. Elige basándote en si estás optimizando para volumen (estándar) o destacar (atrevido).

### 2. Sección Acerca De
- Actual: "Product Manager experimentado con historial comprobado de entrega de resultados en entornos de ritmo acelerado. Apasionado por construir productos que los usuarios amen. Hábil en metodologías ágiles, gestión de stakeholders y liderazgo interfuncional."
- Evaluación: Este es el equivalente en LinkedIn de una foto de stock. Cada palabra es verdadera y ninguna es memorable. Tres problemas:
  1. Abre con "Product Manager experimentado" — la misma apertura que ~200,000 otros Acerca De en LinkedIn
  2. "Apasionado por construir productos que los usuarios amen" — infalsificable y no diferenciado
  3. La lista de habilidades al final no añade valor — las habilidades pertenecen a la sección de Habilidades, no al Acerca De
- Recomendado:
  > La decisión de producto más difícil que he tomado no fue sobre qué construir — fue convencer a nuestro CEO de matar un feature que le había prometido a un cliente clave. Los datos mostraban que la inversión de ingeniería se desplegaba mejor en otro lugar, y la redirección impulsó un aumento del 25% en activación.
  >
  > Así es como pienso sobre la gestión de producto: no como entrega de features, sino como asignación de recursos bajo restricción. En 6 años en B2B SaaS, he hecho crecer una línea de producto de $0 a $8M ARR, reducido la deserción un 18% al descubrir que los datos de uso superan a las encuestas para predecir el riesgo de renovación, y aprendido que los PMs que dicen "no" con datos crean más valor que los que dicen "sí" a todo.
  >
  > Actualmente explorando roles de PM Senior en empresas en etapa de crecimiento donde el rigor en la priorización importa.
- Por qué: Abre con una historia, no un título. Las primeras dos líneas aparecen "sobre el pliegue" en la vista truncada de LinkedIn — necesitan ganarse el clic "ver más." El secreto ganado ("asignación de recursos bajo restricción") es el hilo conductor. Los resultados cuantificados ($8M, 18%, 25%) construyen credibilidad sin sonar como un CV.

**Recomendado a continuación**: `contacto` — con un perfil más fuerte, tus mensajes de contacto aterrizarán mejor. **Alternativas**: `cv` (asegura consistencia entre superficies), `pitch` (si aún no se ha construido la declaración de posicionamiento)
```

**Por qué este ejemplo importa**: Muestra la diferencia entre un perfil optimizado para existencia (estado actual) y uno optimizado para descubrimiento y conversión (estado recomendado). El análisis del titular conecta palabras clave específicas con el comportamiento de búsqueda de reclutadores — no es solo "mejóralo," es "aquí está por qué un reclutador no te encontrará con el titular actual." La sección Acerca De demuestra el enfoque de secreto-ganado-primero: lidera con una historia, no una credencial.

---

## Ejemplo 16: Crítica de Mensaje de Contacto + Reescritura

**Contexto**: PM de carrera media, profundidad estándar. El candidato ha redactado una solicitud de conexión de LinkedIn en frío a un VP de Producto en una empresa objetivo. Tiene una Declaración de Posicionamiento y banco de historias. Mostrando la crítica y reescritura.

```markdown
## Coaching de Contacto: Solicitud de Conexión de LinkedIn en Frío

## Borrador del Candidato
> Hola Sarah, soy Product Manager en TechCo y estoy muy interesado en el rol de PM Senior en GrowthCo. He seguido el crecimiento de tu empresa y creo que mi experiencia en B2B SaaS sería un gran ajuste. Me encantaría conectar y aprender más sobre el rol y el equipo. ¿Estarías abierta a una conversación rápida? Gracias, Alejandro

## Crítica (5 problemas, orden de prioridad)

1. **Sin gancho** — La primera oración es un título de trabajo y una solicitud de empleo. Sarah lee 20 de estas por semana. No hay razón para seguir leyendo después de "soy Product Manager en TechCo y estoy muy interesado en el rol." Le has dicho todo: quieres un trabajo. No hay gap de curiosidad.

2. **Centrado en mí a lo largo** — Cuenta las declaraciones de yo/mi: 5. Cuenta las declaraciones de tú/tu: 1 ("el crecimiento de tu empresa" — y aun esa es sobre tu interés en ella). Invierte la proporción. El mensaje debería ser sobre qué es interesante de SU trabajo, no sobre tu interés en SU rol.

3. **Credibilidad genérica** — "Mi experiencia en B2B SaaS sería un gran ajuste" — ¿dice quién? ¿Basado en qué? Esta es una afirmación sin evidencia. Un insight específico vale más que diez afirmaciones de ajuste.

4. **Solicitud vaga** — "Una conversación rápida" ¿sobre qué? Dale una razón para decir sí más allá de "porque quiero un trabajo." ¿Qué obtendría ella de la conversación?

5. **Muy largo para el formato** — Las solicitudes de conexión de LinkedIn tienen un límite de 300 caracteres. Este borrador tiene ~380 caracteres y necesitaría recortarse de todas formas. La brevedad es una característica, no un defecto.

## Reescritura
> Hola Sarah — noté que GrowthCo acaba de lanzar acceso API para la plataforma. Pasé los últimos 2 años construyendo un producto de plataforma en TechCo y aprendí de la manera difícil que el mayor riesgo no es la adopción, es que los primeros clientes construyan sobre tu API antes de que sepas cuál es la API correcta. Me encantaría intercambiar notas sobre estrategia de plataforma.

**Por qué funciona** (con anotación):
- **Gancho**: Abre con algo específico sobre SU empresa (lanzamiento de API), no sobre ti queriendo un trabajo. Muestra que hiciste tu investigación.
- **Secreto ganado como puente**: "El mayor riesgo no es la adopción, es que los primeros clientes construyan sobre tu API antes de que sepas cuál es la API correcta" — este es un secreto ganado comprimido de H004. Es lo suficientemente específico para señalar experiencia y lo suficientemente provocador para despertar curiosidad.
- **Solicitud de valor mutuo**: "Intercambiar notas sobre estrategia de plataforma" — esto es un intercambio, no una solicitud. Ella podría realmente querer escuchar tu perspectiva.
- **Sin mención de trabajo**: La palabra "rol" no aparece. La palabra "empleo" no aparece. Si la conexión lleva a una conversación, el trabajo sale naturalmente. Si lideras con el trabajo, la conversación nunca ocurre.
- **Dentro de 300 chars**: 298 caracteres. Cabe en el formato de solicitud de conexión.

## Plan de Seguimiento (si acepta)
- **Espera 24h**, luego envía un mensaje expandiendo el insight de plataforma: "¡Gracias por conectar! Si estás navegando la pregunta de la API de plataforma, escribí mis lecciones de la experiencia de TechCo — [expansión de 1-2 oraciones del secreto ganado]. Con gusto me uno a una llamada de 15 minutos si es útil."
- **Si no hay respuesta al seguimiento**: Un toque más en 5-7 días — breve, añade nuevo valor. "Vi [algo relevante sobre GrowthCo] — pensé en nuestra conversación sobre estrategia de plataforma. [1 oración de insight]. Avísame si quieres conectar." Luego para.
- **Si responde**: Deja que la conversación se desarrolle naturalmente. No te autopromocionas — comparte insights, pregunta sobre sus desafíos. La conversación de trabajo emerge de la relación, no al revés.

**Recomendado a continuación**: `contacto` para otro objetivo, o `linkedin` para asegurar que tu perfil sea sólido antes de que ella haga clic. **Alternativas**: `pitch`, `preparar [GrowthCo]`
```

**Por qué este ejemplo importa**: Muestra el antes/después de un mensaje de contacto en frío. El mecanismo clave: reemplazar "quiero un trabajo" con "tengo un insight que podría encontrarte valioso." El secreto ganado del banco de historias se convierte en el gancho que diferencia este mensaje de las 20 solicitudes de conexión genéricas que el VP recibe semanalmente. También demuestra las restricciones específicas de la plataforma (límite de 300 caracteres) y la cadencia de seguimiento.

---

## Ejemplo 17: Extracto de Coaching de Presentación Mostrando Calibración de Tiempo

**Contexto**: PM Senior preparando una presentación de estrategia de producto de 15 minutos para una ronda final. Profundidad estándar. El candidato ha descrito la estructura de sus slides y el guion. Mostrando las secciones de calibración de tiempo y preparación de Q&A.

```markdown
## Coaching de Presentación: GrowthCo — Ronda Final

## Alcance del Coaching
Haré coaching sobre la estructura, narrativa, tiempo y preparación de Q&A. No puedo evaluar tu diseño visual ni la corrección técnica de tu contenido de dominio — para eso, obtén retroalimentación de un par del dominio.

## Calibración de Tiempo

**Tiempo total**: 15 minutos de presentación + 15 minutos de Q&A (confirmado con reclutador)

**Tu estructura actual** (esquema del candidato):
| Sección | Slides | Tiempo Estimado | % del Total |
|---|---|---|---|
| Apertura + contexto | 3 slides | ~4 min | 27% |
| Análisis de mercado | 4 slides | ~5 min | 33% |
| Recomendación estratégica | 3 slides | ~4 min | 27% |
| Plan de implementación | 3 slides | ~3 min | 20% |
| Conclusión | 1 slide | ~1 min | 7% |
| **Total** | **14 slides** | **~17 min** | **113%** |

**Problemas detectados**:
1. **Estás 2 minutos sobre tiempo antes de empezar.** 14 slides a la profundidad que describes = ~17 minutos. Eso significa que o bien apresurarás el final (la parte con tu recomendación — el punto central) o invadirás el tiempo de Q&A (lo que señala mala gestión del tiempo — el modo de fallo #1 en rondas de presentación).
2. **El contexto está inflado.** 27% de tu tiempo en setup es demasiado. La audiencia (VP de Producto + 2 PMs senior) ya conoce el mercado. Te invitaron a presentar TU pensamiento, no a enseñarles su negocio. Objetivo: 10-15% en contexto.
3. **El plan de implementación tiene demasiado detalle para esta audiencia.** Esta es una presentación de estrategia para ejecutivos, no un kickoff de proyecto. Quieren saber tu apuesta estratégica y el porqué — los detalles de implementación pertenecen a una conversación de seguimiento.

**Reestructura recomendada**:
| Sección | Slides | Tiempo Objetivo | % del Total |
|---|---|---|---|
| Gancho de apertura + contexto | 2 slides | ~2 min | 13% |
| Análisis de mercado (comprimido) | 2 slides | ~3 min | 20% |
| Recomendación estratégica | 4 slides | ~6 min | 40% |
| Riesgos clave + mitigaciones | 1 slide | ~2 min | 13% |
| Conclusión + "¿y qué?" | 1 slide | ~2 min | 13% |
| **Total** | **10 slides** | **~15 min** | **100%** |

**Qué cambió y por qué**:
- Eliminar 4 slides (14 → 10). Cada slide eliminado te gana ~90 segundos.
- Contexto comprimido de 3 slides a 2. Regla: solo incluye contexto que la audiencia no conoce ya o que configura directamente tu recomendación.
- Estrategia expandida de 3 a 4 slides — esta es tu tesis, recibe el mayor espacio.
- Plan de implementación reemplazado con "Riesgos clave + mitigaciones" — muestra que has pensado en qué podría salir mal sin descender a gestión de proyectos.
- Arco "Gancho-Construir-Entregar-Aterrizar": Abre con el remate (tu recomendación), construye la evidencia, cierra con la solicitud. Los ejecutivos deciden en los primeros 30 segundos si prestar atención.

## Preparación de Q&A

**Preguntas predichas** (clasificadas por probabilidad, basadas en la audiencia y el contenido):

1. **"¿Por qué esta estrategia en vez de [alternativa]?"** (MUY PROBABLE — quieren ver cómo piensas sobre compromisos)
   - Estrategia de respuesta: Nombra las 2 alternativas principales que consideraste. Para cada una, da el argumento más sólido A FAVOR, luego explica por qué tu recomendación sigue siendo mejor. Muestra que no solo elegiste la primera idea.

2. **"¿En qué datos se basa esto?"** (PROBABLE — "basado en datos" apareció 3x en el JD)
   - Estrategia de respuesta: Cita tus 2-3 puntos de datos más sólidos. Si algún dato es incierto, dilo: "Esto es direccional — el tamaño de muestra es [X]. Querría validar con [Y] antes de comprometerse." La honestidad sobre la calidad de los datos construye más credibilidad que la confianza sobre datos débiles.

3. **"¿Qué harías en los primeros 30 días?"** (PROBABLE — prueba si puedes traducir estrategia en acción)
   - Estrategia de respuesta: Ten lista una respuesta clara de 3 pasos. No un plan de proyecto — una secuencia de prioridades: "Primero, validar [supuesto]. Segundo, [victoria rápida]. Tercero, [base para la gran apuesta]." Máximo 60 segundos.

4. **"¿Qué pasa si [supuesto clave] está equivocado?"** (POSIBLE — prueba adaptabilidad)
   - Estrategia de respuesta: No defiendas el supuesto. En cambio: "Si [supuesto] está equivocado, esto es lo que cambia en la estrategia..." Muestra que tu pensamiento es modular, no frágil.

**Principios de Q&A para esta audiencia**:
- Las respuestas deben ser de 30-60 segundos. Más largo = los estás perdiendo.
- "No sé, pero así es como lo descubriría" siempre es mejor que un farol — especialmente con PMs senior que detectarán el farol.
- Si una pregunta es realmente sobre un slide que ya cubriste, no repitas el slide. Puente: "Buena pregunta — eso conecta con [slide X]. El punto clave ahí era [una oración]."

**Recomendado a continuación**: `motivar` — construye tu plan de confianza pre-presentación. **Alternativas**: `practicar escalera` (ensaya los primeros 2 minutos de apertura), `simular presentación`
```

**Por qué este ejemplo importa**: Demuestra la calibración de tiempo — el coaching más concreto que una herramienta basada en texto puede proporcionar para presentaciones. La estructura antes/después muestra al candidato que se pasa de tiempo antes de siquiera pararse. La sección de preparación de Q&A predice preguntas desde la audiencia y el contenido, no genéricamente. También muestra el límite del alcance del coaching en acción: tiempo, estructura y estrategia de Q&A están dentro del alcance; diseño visual y corrección del dominio no lo están.

---

## Ejemplo 18: Coaching de Salario Mostrando Guion para Pantalla de Reclutador

**Contexto**: PM de carrera media, profundidad Guion Rápido. Pantalla de reclutador mañana, el candidato no sabe qué decir sobre las expectativas salariales. Tiene perfil de inicio (apuntando a PM Senior, 6 años de experiencia, base actual $135K en Ciudad de México — ajustado para contexto LATAM).

```markdown
## Guion Rápido de Salario: Preparación para Pantalla de Reclutador

## Tu Situación
- Base actual: $135K (Ciudad de México — o convertido al equivalente local)
- Objetivo: Roles de PM Senior en empresas en etapa de crecimiento
- Ubicación: CDMX (algunos roles son remotos con empresas de EEUU/Europa)
- Datos de comp: Aún no investigados
- Urgencia: Pantalla de reclutador mañana

## Guion: "¿Cuáles son tus expectativas salariales?"

**Opción 1: Desviar + redirigir (recomendado para primera llamada)**
> "Soy flexible en compensación — estoy más enfocado en encontrar el rol correcto y el ajuste de equipo por ahora. ¿Tienen un rango presupuestado para esta posición?"

**Por qué funciona**: Pone la pelota de vuelta sin ser evasivo. La mayoría de los reclutadores compartirán el rango. Si lo hacen, ahora tienes su ancla, no la tuya.

**Si presionan** ("Necesitamos un número para avanzar"):
> "Basándome en mi investigación para roles de PM Senior en esta etapa de empresa, estoy apuntando al rango de $X-Y en base (o el equivalente en moneda local), pero estoy abierto a discutir la compensación total de manera holística — capital, estructura de bono y trayectoria de crecimiento todos factoran."

**Por qué este rango**: Tu base actual refleja el mercado de tu ciudad/región. Ajusta el rango objetivo +15-25% sobre tu comp actual para señalar el salto de seniority sin precios de salida. Para roles remotos con empresas de EEUU o Europa, investiga las bandas de su mercado doméstico — pueden ajustar por ubicación o no.

**Crítico**: NO reveles tu salario actual si puedes evitarlo. Si preguntan directamente: "Prefiero enfocarme en el valor que aportaría a este rol en vez de anclarme a mi comp actual. El rango que mencioné refleja lo que veo en el mercado para este nivel."

**Nota LATAM**: En muchos países latinoamericanos, las empresas aún piden historial salarial y puede sentirse culturalmente incómodo no responder directamente. Puedes suavizarlo: "Estoy feliz de discutir eso en más detalle, pero primero me gustaría entender el rango de este rol para asegurar que estamos alineados." Esto es directo sin ser confrontacional.

**Opción 2: Si la empresa tiene un rango publicado**
> "Vi que el rango publicado es $X-Y. Eso está en el rango correcto para mí. Me gustaría entender la estructura completa de comp — capital, bono y beneficios — para evaluar dónde en ese rango tiene sentido."

**Si es un rol remoto con empresa de EEUU/Europa**:
Pregunta temprano: "¿Ajusta la empresa la comp por ubicación, o es una banda única independientemente de dónde esté alguien basado?" Esto determina si estás comparando contra tasas de EEUU ($170-210K) o tasas ajustadas por ubicación. No asumas — pregunta.

## Tarea de Investigación de Comp (antes de mañana)
Aún no has investigado, entonces haz esto esta noche:
1. **Levels.fyi**: Busca "Product Manager" + el nombre de la empresa (o empresas en etapa similar). Nota: Levels.fyi es más fuerte para empresas tecnológicas más grandes — la cobertura puede ser escasa para etapas de crecimiento.
2. **Postings de trabajo**: Busca otros roles de PM abiertos de la empresa — algunos pueden tener rangos salariales (requerido por ley en algunos estados de EEUU y países de Europa para roles remotos).
3. **Glassdoor / LinkedIn Salary**: Busca la empresa + "Product Manager." Direccional, no preciso — trátalo como estimado de piso.
4. **Comunidades LATAM**: Revisa comunidades de Slack o LinkedIn de PMs en LATAM — a menudo tienen benchmarks regionales más relevantes que fuentes de EEUU.
5. Cruza referencias los tres/cuatro. Tu rango debería ser: piso = mínimo que aceptarías, objetivo = percentil 50 del mercado para PM Senior en esta etapa, stretch = percentil 75 o lo que obtendrías con una oferta competidora.

## Qué NO Decir
- "Soy flexible" (sin nada más) — señala que no has investigado y aceptarás lo que ofrezcan
- Tu salario actual — ancla a tu nivel actual, no al objetivo
- "Lo que sea justo" — no existe la comp universalmente justa; esto es una negociación
- Un número único en vez de un rango — un rango te da espacio; un número único se convierte en un techo

**Recomendado a continuación**: `preparar [empresa]` — prepárate para la entrevista completa más allá de la comp. **Alternativas**: `salario` (Estándar — para estrategia completa de comp después de que tengas datos), `motivar`
```

**Por qué este ejemplo importa**: Demuestra la profundidad de Guion Rápido — lo que un candidato necesita cuando la pantalla de reclutador es mañana y no se ha preparado. Muestra la estrategia de desvío primero con un rango de respaldo, el coaching crítico de "no revelar comp actual," y la tarea de investigación de homework. El coach no fabrica datos salariales — guía al candidato hacia fuentes de investigación y ayuda a construir un rango defendible. También maneja la complejidad de comp remota/ubicación que confunde a muchos candidatos, con adaptaciones específicas para el contexto LATAM incluyendo sensibilidad cultural sobre historial salarial y recursos de comunidades regionales.
