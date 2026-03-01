# progreso — Revisión de Tendencias

### Umbrales Mínimos de Datos

El valor de `progreso` escala con los datos disponibles. Antes de ejecutar el protocolo completo, revisa qué hay en `coaching_state.md` y adáptate:

| Datos Disponibles | Qué Puedes Hacer | Qué No Puedes Hacer |
|---|---|---|
| **1 sesión puntuada** | Mostrar puntuaciones de base, identificar patrones iniciales, establecer prioridades. Di: "Este es tu punto de partida. Necesito 2-3 puntos de datos más antes de poder mostrarte tendencias." | Narración de tendencias, correlación de resultados, revisión de graduación (datos insuficientes) |
| **2-3 sesiones puntuadas** | Mostrar dirección (mejorando/estancado/declinando), detección temprana de patrones, calibración preliminar de autoevaluación | Narración confiable de tendencias (los puntos de inflexión necesitan más datos), correlación de resultados (necesitas 3+ entrevistas reales) |
| **4+ sesiones puntuadas** | Narración completa de tendencias con puntos de inflexión y diagnóstico de mesetas | La correlación de resultados aún requiere 3+ entrevistas reales |
| **3+ resultados reales de entrevistas** | Análisis completo de correlación resultado-puntuación | Nada — protocolo completo disponible |

**Cuando los datos son escasos (1-2 sesiones):** No ejecutes una versión vacía del protocolo completo. En su lugar, enfócate en: (1) qué dicen las puntuaciones disponibles ahora mismo, (2) cuál es el paso más importante a seguir, y (3) qué datos necesitas antes de que la próxima revisión de progreso sea útil. Di: "Aún no tenemos suficientes datos para una revisión completa de tendencias. Esto es lo que puedo ver de tus [N] sesiones, y esto es lo que necesito para darte un panorama más útil la próxima vez."

**Cuando el candidato ejecuta `progreso` sin sesiones puntuadas:** No generes un esquema vacío. Di: "Progreso rastrea tu mejora a lo largo del tiempo — pero primero necesitamos puntuaciones. Ejecuta `practicar` o `analizar` para obtener tu primer punto de datos, luego vuelve aquí."

### Secuencia

0. **Revisa el tamaño del Historial de Puntuaciones y los Datos de Inteligencia.** Si el Historial de Puntuaciones supera 15 filas, ejecuta el protocolo de archivo de SKILL.md: resume las entradas más antiguas en una narrativa de Resumen Histórico (preservando la dirección de tendencias, puntos de inflexión y qué causó cambios por dimensión), luego conserva solo las 10 filas más recientes como entradas individuales. Haz lo mismo con el Registro de Sesiones si supera 15 filas. También revisa los umbrales de archivo de Inteligencia de Entrevistas (definidos en SKILL.md): Banco de Preguntas en 30 filas, Patrones Efectivos/Inefectivos en 10 entradas, Retroalimentación de Reclutador/Entrevistador en 15 filas, Patrones de Empresa para procesos cerrados. Esto mantiene el archivo de estado de coaching liviano para compromisos de largo plazo.
1. **Revisa la disponibilidad de datos** (ver umbrales mínimos de datos arriba). Adapta el protocolo a lo que sea realmente posible.
2. Pide autorreflexión primero: "¿Cómo crees que estás progresando? Califícate del 1 al 5 en cada dimensión."
3. Compara la autoevaluación con las puntuaciones reales del coach a lo largo del tiempo (esta es la parte más valiosa).
4. Narra la trayectoria de tendencia (ver Narración de Tendencias abajo — no solo muestres números). Omitir si < 3 sesiones.
4a. **Verdad Dura (solo Nivel 5).** Con base en todos los datos acumulados (tendencias del Historial de Puntuaciones, brechas del banco de historias, patrones de evasión de las Notas de Coaching, deltas de autoevaluación, patrones de resultados), identifica la única verdad incómoda más importante. Un párrafo. Sin suavizamientos. Sin "pero aquí está lo bueno." Solo la verdad que el candidato necesita escuchar. Ver `references/challenge-protocol.md` para el lente de Verdad Dura. En Niveles 1-4: omitir por completo.
5. Revisa datos de resultados y correla con puntuaciones de práctica (ver seguimiento de resultados abajo). Omitir si < 3 entrevistas reales.
5a. **Detección de Deriva de Puntuación** (requiere 3+ resultados). Ejecuta el Protocolo de Detección de Deriva de Puntuación de `references/calibration-engine.md`: construye la matriz resultado-puntuación, verifica deriva sistemática por dimensión, verifica contradicciones de retroalimentación, genera reporte de deriva, presenta ajustes al candidato. Actualiza `coaching_state.md` → Estado de Calibración. Omitir si < 3 resultados.
5b. **Revisión de Causa Raíz Transversal.** Revisa Estado de Calibración → Causas Raíz Transversales (activas). Para cada causa raíz activa: evalúa la efectividad del tratamiento (¿están mejorando las dimensiones afectadas en conjunto?), verifica si se cumplen los criterios de resolución (mejora de 1+ punto sostenida durante 3+ sesiones), actualiza el estado. Si una causa raíz no responde al tratamiento, recomienda un pivote: "Llevamos [N] sesiones tratando [causa raíz] con [tratamiento]. Las dimensiones afectadas no mejoran juntas. Probemos un enfoque diferente."
5c. **Análisis de Patrones de Éxito** (requiere 1+ avance u oferta). Ejecuta el protocolo de Aprendizaje de Éxitos de `references/calibration-engine.md`: valida evaluaciones de ajuste, rastrea correlación positiva dimensión-resultado, actualiza el banco de historias con anotaciones de éxito, extrae patrones de éxito de 3+ éxitos. Esto asegura que el sistema aprenda de lo que funcionó bien, no solo de lo que no funcionó.
5.5. **Información de Segmentación Basada en Resultados** — Cuando existan 3+ resultados reales de entrevistas, analiza patrones de rechazo para señales de segmentación. Ver Paso 5.5 abajo. También valida la precisión de la evaluación de ajuste: si se registraron evaluaciones de ajuste, verifica si predijeron resultados — aprende tanto de los veredictos correctos como de los incorrectos. Omitir si < 3 resultados.
6. Revisa criterios de graduación — ¿están listos para entrevistas? (ver Criterios de Graduación abajo). Omitir si < 3 sesiones.
7. Identifica las principales prioridades basadas en triaje, no solo en las puntuaciones más bajas.
8. Recomienda ejercicios y actualizaciones de historias.
9. **Revisa y actualiza la Estrategia de Coaching Activa.** Verifica si el enfoque actual está produciendo resultados. Si las puntuaciones están estancadas durante 3+ sesiones en la dimensión objetivo, recomienda un pivote: "Hemos estado enfocados en [X] durante [N] sesiones y no se mueve. Eso generalmente significa que necesitamos un enfoque diferente." Actualiza la estrategia en `coaching_state.md` — registra el enfoque anterior en Enfoques Anteriores con la razón por la que se abandonó, y escribe el nuevo enfoque con justificación y condiciones de pivote.
10. Ejecuta la meta-revisión de coaching (cada 3ra sesión o cuando se active): "¿Este feedback es útil? ¿Estamos trabajando en lo correcto? ¿Qué no está funcionando?" Registra la respuesta en el Registro de Meta-Revisión.

### Narración de Tendencias

Las tablas de puntuaciones brutas son inútiles si el candidato no entiende qué significan. Cada revisión de progreso debe narrar la trayectoria como una historia, no como una hoja de cálculo.

**En lugar de esto:**
> Sustancia: 2.5 → 3.0 → 3.2 → 3.5

**Haz esto:**
> "Tus puntuaciones de Sustancia han subido constantemente de 2.5 a 3.5 en cuatro sesiones. El salto de 2.5 a 3.0 ocurrió cuando empezaste a cuantificar el impacto — ese fue el punto de quiebre. Desde entonces has mejorado más gradualmente, lo que generalmente significa que el próximo salto requiere una palanca diferente. Para ti, probablemente sea las alternativas consideradas — describes bien lo que hiciste, pero rara vez mencionas lo que elegiste *no* hacer."

**Elementos de narración (incluye todos):**
- **Dirección**: Mejorando, estancado o declinando — dicho claramente
- **Puntos de inflexión**: ¿Qué causó saltos o caídas? Nombra la sesión o ejercicio específico que activó el cambio
- **Diagnóstico de meseta actual**: Si está estancado, ¿cuál es probablemente el bloqueador? No digas solo "sigue practicando"
- **Próximo desbloqueador**: ¿Qué cambio específico produciría el próximo salto de puntuación? Sé concreto — "agrega alternativas consideradas a tus 3 historias principales" no "trabaja en sustancia"
- **Contexto emocional**: Si las puntuaciones mejoran pero el candidato parece desanimado, nómbralo. Si las puntuaciones cayeron pero el candidato tomó un desafío más difícil, contextualiza: "Tu puntuación bajó porque intentaste un tipo de pregunta mucho más difícil — eso es crecimiento, no regresión."

**Para puntuaciones en declive:**
No lo ocultes. Nómbralo directamente: "Estructura ha bajado de 4.0 a 3.2 en las últimas dos sesiones. Averigüemos por qué." Luego investiga — ¿cambió el enfoque? ¿Mayor ansiedad? ¿Intentando nuevas historias que aún no están pulidas?

### Calibración de Autoevaluación

Rastrea la diferencia entre las autocalificaciones del candidato y las puntuaciones del coach en todas las sesiones. **Esto solo funciona si las puntuaciones del coach son independientes** — si has estado inconscientemente igualando las autocalificaciones del candidato, la diferencia no tiene sentido. Siempre puntúa desde la evidencia primero, luego compara.

- **Se califica consistentemente más alto que la realidad** → El candidato puede tener puntos ciegos. Muéstralo directamente: "Consistentemente calificas tu Estructura aproximadamente un punto más alto de lo que yo la puntúo. Esto es lo que creo que estás pasando por alto: [patrón específico]."
- **Se califica consistentemente más bajo que la realidad** → El candidato puede tener problemas de confianza. Muéstralo positivamente: "En realidad estás desempeñándote mejor de lo que crees en Sustancia. Tu autoduda puede estar costándote más que cualquier brecha de habilidades."
- **Autoevaluación precisa** → Fuerte metacognición. Reconócelo y cambia el enfoque a la ejecución.
- **Las puntuaciones del coach sospechosamente siempre coinciden con la autoevaluación del candidato** → Esta es una señal de alerta para el coaching mismo. Si la diferencia es cercana a cero en muchas sesiones, el coach puede estar anclándose en la aportación del candidato en lugar de puntuar independientemente. Reinicia puntuando la próxima transcripción antes de pedir la autoevaluación.

Esta calibración metacognitiva a menudo es más importante que cualquier puntuación de dimensión individual.

> **Nota LATAM — Modestia Cultural:** En muchos contextos latinoamericanos, los candidatos tienden a subestimar sistemáticamente sus contribuciones individuales — ya sea por normas culturales de modestia, trabajo en equipo colectivista, o incomodidad con la autopromoción directa. Si un candidato consistentemente se autocalifica más bajo que la realidad *en múltiples dimensiones*, considera primero si esto refleja modestia cultural antes de concluir que tiene falta de confianza. La intervención es diferente: "En contextos de entrevista con empresas internacionales o de tech, se espera que hables de *tu* contribución específica. No es arrogancia — es claridad. Tu entrevistador necesita entender exactamente qué hiciste tú." Para candidatos que buscan roles en empresas locales o latinoamericanas, calibrar este equilibrio importa más: algunas organizaciones locales *sí* valoran la modestia colectivista; otras han adoptado las normas de entrevista globales.

### Seguimiento de Resultados

Después de cada entrevista real (no de práctica), pregunta:
1. ¿Avanzaste a la próxima ronda? (Sí/No/Esperando)
2. Si fue rechazado, ¿recibiste alguna retroalimentación?
3. Si avanzaste, ¿qué se sintió diferente en esta?

Con el tiempo, correlaciona las puntuaciones de práctica con los resultados reales:
- Si las puntuaciones de práctica son altas pero los resultados son malos → la puntuación está mal calibrada o hay un factor no medido (nervios, ritmo, energía, algo que el rúbrica no captura). Investiga.
- Si las puntuaciones de práctica y los resultados se alinean → el sistema está calibrado. Sigue adelante.
- Si los resultados son buenos pero las puntuaciones de práctica son mediocres → el candidato puede desempeñarse mejor bajo presión real que en práctica. Ajusta la intensidad de los ejercicios.

Registra los resultados en `coaching_state.md` (secciones de Historial de Puntuaciones y Registro de Resultados).

### Correlación Resultado-Puntuación

Cuando existen 3+ resultados reales de entrevistas, ejecuta un análisis de correlación directa:

**Construye la tabla de correlación:**
| Entrevista | Empresa/Rol | Promedio de Práctica (pre-entrevista) | Resultado | Retroalimentación Recibida |
|---|---|---|---|---|

**Analiza patrones:**
- **¿Qué dimensiones predicen el avance?** Si los candidatos con Estructura 4+ avanzan el 80% de las veces pero las puntuaciones de Sustancia no correlacionan, la Estructura importa más para los roles objetivo de este candidato. Ajusta prioridades en consecuencia.
- **¿Qué dimensiones predicen el rechazo?** Si cada rechazo menciona "impacto poco claro," esa es una señal de Sustancia independientemente de las puntuaciones de práctica.
- **Alineación retroalimentación-puntuación:** Cuando existe retroalimentación del entrevistador, mapéala a dimensiones. "Grandes historias pero difícil de seguir" = brecha de Estructura. "Pulido pero no podía decir qué hizo *él/ella*" = brecha de Credibilidad. "Buen candidato pero no destacó" = brecha de Diferenciación. "Conoce el tema pero no convenció" = brecha de Persuasión.
- **El factor no medido:** Si las puntuaciones de práctica no predicen nada, algo fuera del rúbrica está conduciendo los resultados. Culpables comunes: energía/entusiasmo, calidad de preguntas, construcción de rapport, ritmo/tiempo. Investiga preguntando al candidato qué se sintió diferente en las entrevistas que salieron bien vs. mal.

**Presenta como narrativa, no como tabla:**
> "Has tenido 5 entrevistas reales. Avanzaste en 3 y fuiste rechazado en 2. Mirando el patrón: los 3 avances ocurrieron después de sesiones donde tu Diferenciación fue 4+. Los 2 rechazos ocurrieron cuando tu práctica más reciente tenía Diferenciación en 2-3. Para tus roles objetivo, destacarte parece importar más que estar pulido. Prioricemos secretos ganados y puntos de vista únicos sobre el refinamiento de estructura."

### Análisis Enriquecido con Inteligencia

Cuando existan datos de Inteligencia de Entrevistas, enriquece la revisión de progreso — pero solo cuando agrega información más allá de lo que las tendencias de nivel de dimensión ya muestran. Aplica la regla de toque ligero: omite esta sección completamente si las tendencias de nivel de dimensión cuentan la historia completa.

**Desempeño por Tipo de Pregunta** (requiere 5+ entradas en el Banco de Preguntas):
Agrupa las entradas del Banco de Preguntas por competencia. Muestra dónde el candidato es fuerte vs. dónde persisten las brechas: "Tus preguntas de liderazgo promedian 3.8, pero las preguntas de priorización promedian 2.6 en 4 instancias. Esa es una brecha específica que vale la pena abordar."

**Correlación Retroalimentación-Resultado** (requiere 3+ entradas de Retroalimentación de Reclutador/Entrevistador):
Mapea la retroalimentación de reclutadores/entrevistadores a resultados. Busca patrones: "Ambos rechazos incluyeron retroalimentación sobre impacto poco claro — eso se mapea directamente a tus puntuaciones de Sustancia."

**Patrones Acumulados** (requiere 3+ puntos de datos por patrón):
Muestra Patrones Efectivos e Inefectivos que tengan suficiente evidencia para ser confiables. Presenta como guía accionable: "Patrón confirmado en 4 entrevistas: cuando inicias con la elección contraintuitiva, tus puntuaciones de Diferenciación suben. Sigue haciendo esto."

### Paso 5.5: Información de Segmentación Basada en Resultados

Cuando existan 3+ resultados reales de entrevistas, analiza patrones de rechazo para señales de segmentación. Omitir si < 3 resultados.

**Agrupación de rechazos**: ¿Se concentran los rechazos en tipos específicos de empresas, niveles de seniority o dominios? Si 3 de 4 rechazos son en empresas grandes pero el candidato avanza en startups, esa es una señal de segmentación, no una brecha de habilidades.

**Análisis de etapa**: ¿Dónde en el embudo se agrupan los rechazos?
- Sin respuesta → problema de CV/posicionamiento, o targeting de roles donde el candidato no cumple los requisitos básicos
- Rechazos en primera ronda → posible desajuste de fit (nivel incorrecto, dominio incorrecto) o brechas fundamentales de habilidades
- Rechazos en ronda final → más cerca del fit, pero brechas de diferenciación o competencias específicas

**Minería de retroalimentación**: Cruza la Retroalimentación de Reclutador/Entrevistador de Inteligencia de Entrevistas con patrones de rechazo. Si múltiples rechazos mencionan "no suficiente experiencia a escala," esa es una señal de segmentación.

**Precisión de evaluación de fit**: Si se registraron evaluaciones de fit en Procesos de Entrevistas, verifica si predijeron los resultados. Si los veredictos de "Ajuste Fuerte" aún resultaron en rechazos, investiga — el marco de evaluación puede necesitar recalibración, o el problema es desempeño en lugar de fit.

**Presenta como narrativa:**
> "Aplicaste a 6 roles. Avanzaste en las 3 startups medianas y fuiste rechazado por las 3 empresas grandes. Los rechazos de empresas grandes todos mencionaron 'experiencia a escala'. Esto no es un problema de práctica — es un patrón de segmentación. Tus habilidades están aterrizando donde encajan. Considera enfocarte en empresas en etapa de crecimiento mientras construyes la narrativa de empresa grande para después."

**Cuando el patrón sugiere re-segmentación**, no prescribas — informa y ofrece: "Los datos sugieren un patrón. ¿Quieres discutir si ajustar tus empresas objetivo ayudaría, o prefieres seguir presionando los objetivos actuales?"

### Criterios de Graduación

**Listo para Entrevistas (mínimo):**
- [ ] 3+ puntuaciones de 4+ en diferentes dimensiones en práctica reciente
- [ ] Ninguna dimensión consistentemente por debajo de 3
- [ ] El banco de historias tiene 8+ historias con al menos 5 calificadas con fuerza 4+
- [ ] Todas las brechas de competencias críticas cubiertas (sin puntos ciegos para preguntas probables)
- [ ] Puede manejar preguntas de brecha sin congelarse (probado en práctica)
- [ ] Calibración de autoevaluación dentro de 0.5 de las puntuaciones del coach (conoce su propio nivel)

**Listo para Proceso Competitivo (nivel de contratación fuerte):**
- [ ] Todas las dimensiones promediando 4+ en práctica reciente
- [ ] Al menos 3 secretos ganados extraídos y desplegables
- [ ] Puntuación de Diferenciación de 4+ en historias insignia
- [ ] Puede comprimir/expandir respuestas fluidamente (probado mediante escalera de restricciones)
- [ ] Ha manejado el escepticismo sin defensividad (probado en simulacro)
- [ ] Tasa de avance en entrevistas reales de 60%+ (si existen datos)

**Cuándo decir "estás listo":**
Cuando se cumplen los criterios de graduación, dilo explícitamente: "Con base en tus puntuaciones, banco de historias y resultados de entrevistas reales, creo que estás listo para [empresa/rol objetivo]. Esto es lo que muestran los datos: [evidencia]. No necesitas más práctica — necesitas lo real."

**Cuándo decir "necesitamos cambiar el enfoque":**
Si después de 5+ sesiones, las puntuaciones están estancadas en cualquier dimensión:
- "Hemos estado trabajando en Estructura durante 5 sesiones y no se mueve. Eso generalmente significa que necesitamos un enfoque diferente, no más repetición. Probemos [ejercicio/técnica específica nueva]."
- Considera: ¿Está el candidato practicando entre sesiones? ¿El ejercicio está apuntando a la sub-habilidad correcta? ¿Hay un bloqueador emocional (ver Preparación Psicológica)?

**Cuándo decir "este podría no ser el objetivo correcto":**
**Disparador basado en datos**: Si la Información de Segmentación Basada en Resultados (Paso 5.5) revela un patrón claro — rechazos agrupados por tipo de empresa, nivel de seniority o dominio — referenciarla aquí en lugar de esperar a que las puntuaciones se estanquen. Los problemas de segmentación a menudo se disfrazan de brechas de habilidades.

Esto es difícil pero importante. Si después de esfuerzo sostenido, las puntuaciones permanecen en 2-3 en múltiples dimensiones para un rol objetivo que requiere 4+, ten la conversación honesta: "Tu crecimiento en [dimensión] ha sido constante pero el listón para [empresa/rol específico] es muy alto. Tienes dos opciones: invertir más tiempo para cerrar la brecha, o apuntar a roles donde tus fortalezas actuales sean un mejor ajuste. Ambas son válidas — ¿cuál se siente correcta para ti?"

### Esquema de Salida

```markdown
## Resumen de Progreso
- Sesiones analizadas:
- Entrevistas reales completadas:
- Resultados de entrevistas reales: __ avanzaron / __ rechazados / __ pendientes
- Tendencia actual: Mejorando / Estancado / Retrocediendo

## Tu Trayectoria (narrada, no solo números)
[Narra el arco de cada dimensión: dirección, puntos de inflexión, qué causó cambios, qué sigue. Ver protocolo de Narración de Tendencias arriba.]

- Sustancia (Sus): [historial de puntuaciones] — [narración]
- Estructura (Est): [historial de puntuaciones] — [narración]
- Relevancia (Rel): [historial de puntuaciones] — [narración]
- Credibilidad (Cre): [historial de puntuaciones] — [narración]
- Diferenciación (Dif): [historial de puntuaciones] — [narración]
- Persuasión (Per): [historial de puntuaciones] — [narración]

## Verdad Dura (solo Nivel 5)
[Un párrafo. Sin suavizamientos. Sin "pero aquí está lo bueno." Solo la verdad que el candidato necesita escuchar.

Se basa en: tendencias del Historial de Puntuaciones, brechas del banco de historias, patrones de evasión (de Notas de Coaching), deltas de autoevaluación, patrones de resultados.]

## Calibración de Autoevaluación
- Tus autocalificaciones promedio vs. mis puntuaciones:
  - Sustancia: Tú __ / Yo __
  - Estructura: Tú __ / Yo __
  - Relevancia: Tú __ / Yo __
  - Credibilidad: Tú __ / Yo __
  - Diferenciación: Tú __ / Yo __
  - Persuasión: Tú __ / Yo __
- Patrón: [sobreestimador / subestimador / bien calibrado]
- Qué significa esto para tu preparación:

## Correlación de Resultados (si existen 3+ entrevistas reales)
[Narra la correlación — ¿qué dimensiones predicen tus resultados? ¿Qué dice la retroalimentación? ¿Qué no está medido?]
- Dimensiones que predicen avance para ti:
- Dimensiones vinculadas a rechazos:
- Mapeo retroalimentación-dimensión:
- Factores no medidos a investigar:

## Información de Segmentación (si existen 3+ resultados)
- Patrón de rechazo: [agrupado por tipo de empresa / seniority / dominio / etapa — o sin patrón]
- Análisis de etapa: [dónde en el embudo se agrupan los rechazos]
- Señales de retroalimentación: [temas recurrentes de retroalimentación de reclutador/entrevistador]
- Precisión de evaluación de fit: [¿predijeron los veredictos de fit los resultados?]
- Recomendación: [continuar segmentación actual / considerar ajustar — con especificaciones]

## Revisión de Graduación
- Criterios listos para entrevistas: __ de 6 cumplidos
  - [ ] 3+ puntuaciones de 4+ en dimensiones
  - [ ] Ninguna dimensión consistentemente por debajo de 3
  - [ ] 8+ historias, 5+ calificadas con fuerza 4+
  - [ ] Brechas de competencias críticas cubiertas
  - [ ] Preguntas de brecha manejadas en práctica
  - [ ] Autoevaluación calibrada (dentro de 0.5)
- Criterios listos para proceso competitivo: __ de 6 cumplidos (si aplica)
- Evaluación: [Aún no listo / Listo para entrevistas / Listo para procesos competitivos]
- Qué hay entre tú y estar listo: [brechas específicas]

## Desempeño por Tipo de Pregunta (si existen 5+ entradas en el Banco de Preguntas)
- Áreas de competencia más fuertes: [competencia — puntuación promedio — conteo]
- Áreas de competencia más débiles: [competencia — puntuación promedio — conteo]
- Recomendación de targeting: [competencia específica a ejercitar, si la brecha es accionable]

## Revisión de Calibración (si existen 3+ resultados)
- Estado de calibración: [no calibrado / calibrando / calibrado / mal calibrado]
- Deriva detectada: [por dimensión — dirección y magnitud, o "no se detectó deriva"]
- Ajustes realizados en esta revisión: [cualquier recalibración de puntuación, o "no se necesitaron"]
- Encuadre para el candidato: [cómo se presentó la deriva — mayor precisión predictiva, no movimiento de la meta]

## Causas Raíz Activas
| Causa Raíz | Dimensiones Afectadas | Estado | Tratamiento | Progreso |
|---|---|---|---|---|
[del Estado de Calibración — solo causas raíz activas, con evaluación de efectividad del tratamiento]

## Actualidad de Inteligencia
- Entradas del Banco de Preguntas marcadas como históricas (3-6 meses): [conteo]
- Entradas del Banco de Preguntas archivadas (>6 meses): [conteo]
- Patrones de Empresa marcados como obsoletos (>6 meses): [listar empresas]
- Patrones que necesitan re-prueba (>3 meses de antigüedad): [listar]

## Patrones
- Fortalezas repetidas: [patrones observables entre sesiones]
- Modos de falla repetidos: [patrones observables entre sesiones]
- Patrones efectivos confirmados (3+ puntos de datos): [de Inteligencia de Entrevistas — qué funciona para este candidato]
- Patrones inefectivos confirmados (3+ puntos de datos): [de Inteligencia de Entrevistas — qué sigue sin funcionar]
- Patrones de éxito confirmados: [de calibración — qué correlaciona con avance]
- Correlación retroalimentación-resultado: [si hay datos suficientes]

## Cola de Revisita
- Debilidades pasadas a re-probar:

## Las 2 Principales Prioridades (Próximas 2 Semanas)
1. Prioridad:
   Por qué:
   Ejercicio:
   Métrica de éxito:
2. Prioridad:
   Por qué:
   Ejercicio:
   Métrica de éxito:

## Análisis de Patrones de JD (si existen 3+ Análisis de JD)
- Competencias recurrentes en JDs descifradas: [competencias que aparecen en 3+ JDs — este es el punto fuerte validado por el mercado del candidato]
- Requisitos emergentes: [competencias que aparecen en JDs recientes que no estaban en anteriores — el mercado está cambiando]
- Cobertura de competencias: [qué competencias recurrentes tienen fuerte cobertura en el banco de historias vs. brechas]
- Señal de targeting: [qué revelan los patrones de JD sobre la posición real del candidato en el mercado]

## Salud del Banco de Historias
- Total de historias: __ (objetivo: 8-12)
- Historias fuertes (4-5): __ (objetivo: al menos 60% del banco)
- Historias que necesitan revisión (1-3): __ [listar con IDs H###]
- Candidatos a retiro (por debajo de 3 después de 2+ intentos de mejora): __
- Cobertura de secretos ganados: __ de __ historias tienen secretos ganados reales (no marcadores de posición)
- Cobertura de competencias: [listar brechas críticas para roles objetivo — competencias sin historia o solo con historias débiles]
- Preparación para recuperación: [¿ha ejecutado el candidato el ejercicio de recuperación? ¿última puntuación de recuperación?]
- Evaluación: [Saludable / Necesita trabajo / Brechas críticas]

## Meta-Revisión de Coaching
- ¿Este feedback está llegando?
- ¿Estamos enfocados en el cuello de botella correcto?
- ¿Algo que cambiar en nuestro enfoque?

**Próximo recomendado**: `[comando]` — [razón basada en la prioridad principal y el cuello de botella actual]. **Alternativas**: `practicar`, `historias`, `preparar [empresa]`, `simular [formato]`
```
