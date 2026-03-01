# Guía de Procesamiento de Transcripciones

Esta guía cubre cómo limpiar, parsear y analizar transcripciones de entrevistas para maximizar el aprendizaje.

---

## Paso 0.5: Detección y Normalización de Formato

**Antes de limpiar, detectar el formato fuente de la transcripción y normalizar a una representación estándar.** Ver `references/transcript-formats.md` para el protocolo completo.

1. Examinar las primeras 30-50 líneas para detectar señales de formato (encabezados VTT, estilos de timestamp, patrones de etiquetas de hablante, encabezados de tema).
2. Identificar el formato fuente: Otter.ai, Grain, Google Meet, Zoom VTT, Granola, Microsoft Teams, Tactiq, o Manual/genérico.
3. Aplicar reglas de normalización específicas del formato para producir la representación interna (un turno de hablante por bloque, timestamps eliminados, etiquetas de hablante estandarizadas).
4. Detectar número de hablantes: 2 hablantes → Entrevistador/Candidato. 3+ hablantes → marcar como posible panel, preservar etiquetas distintas.
5. Reportar señales de calidad: cobertura de etiquetas de hablante, confianza de normalización, detección de múltiples hablantes, artefactos detectados.

Si la detección es incierta, usar por defecto el procesamiento Manual/genérico y notar la ambigüedad.

La transcripción normalizada es el input al Paso 1 (limpieza). Los timestamps ya deberían estar eliminados por la normalización — el Paso 1 se enfoca solo en la limpieza a nivel de contenido.

---

## Paso 1: Limpiar la Transcripción

La transcripción normalizada (del Paso 0.5) es más limpia que el input crudo, pero aún necesita limpieza a nivel de contenido. Los timestamps ya deberían estar eliminados por la normalización.

### Qué Eliminar
- Palabras de relleno: "um," "eh," "o sea," "básicamente," "este"
- Falsos comienzos: "Iba a decir— en realidad, déjame reformular—"
- Líneas de hablante duplicadas (las que queden después de la normalización)
- Cualquier timestamp residual no capturado por la normalización

### Qué Conservar
- Etiquetas de hablante (Entrevistador / Candidato)
- Contenido sustantivo, aunque esté formulado de manera torpe
- Pausas marcadas como [pausa] si son significativas (muestra reflexión)
- Preguntas exactamente como fueron formuladas (no parafrasear)

### Prompt de Limpieza

```
TAREA: Limpiar esta transcripción de entrevista.

INPUT: [pegar transcripción cruda]

INSTRUCCIONES:
- Eliminar palabras de relleno (um, eh, o sea, básicamente, este) sin cambiar el significado
- Eliminar falsos comienzos y auto-correcciones, conservando la versión final
- Corregir errores obvios de transcripción
- Conservar etiquetas de hablante
- Preservar el contenido y significado real

OUTPUT: Transcripción limpia lista para análisis
```

---

## Paso 1.5: Puerta de Calidad de Transcripción

Después de limpiar, evaluar cuánto de la transcripción es utilizable antes de proceder al análisis.

### Evaluación de Calidad

| Nivel de Calidad | Criterios | Acción |
|---|---|---|
| **Alto** (>80% limpio) | Etiquetas de hablante claras, la mayoría del contenido recuperable, preguntas identificables | Proceder con análisis completo. Confianza de evidencia normal. |
| **Medio** (60-80% limpio) | Algunas secciones confusas, etiquetas de hablante faltantes ocasionales, la mayoría de los pares P&R recuperables | Proceder pero marcar: "Esta transcripción tiene gaps. Notaré dónde mi confianza está reducida." Ser explícito cuando las afirmaciones se basen en datos incompletos. |
| **Bajo** (<60% limpio) | Gaps mayores, etiquetas de hablante faltantes, secciones confusas, no se pueden identificar todas las preguntas | Decirlo claramente: "Esta transcripción tiene problemas de calidad significativos. Puedo calificar [N] de las [M] respuestas, pero mi confianza es baja en general. Esto es lo que puedo y no puedo evaluar." Considerar preguntar: "¿Recuerdas alguna respuesta que esté faltando o confusa? Tu memoria + transcripción parcial es mejor que solo la transcripción parcial." |

### Factores de Calidad Derivados del Formato

Incorporar estas señales del Paso 0.5 en la evaluación de calidad:
- **Cobertura de etiquetas de hablante**: Si la normalización no pudo identificar hablantes para >20% de los bloques de texto, bajar el nivel de calidad un escalón.
- **Confianza de normalización**: Confianza baja (se usó procesamiento genérico por defecto) agrega incertidumbre — notar en la evaluación de calidad.
- **Detección de múltiples hablantes**: 3+ hablantes detectados → marcar para parseo consciente de panel en el Paso 2. Si no se pudieron asignar roles de hablante, pedirle al candidato que aclare quién era quién.
- **Artefactos detectados**: Artefactos de eco, malas atribuciones, o secciones confusas identificadas durante la normalización deben contarse hacia la evaluación de calidad.

Indicar el nivel de calidad al inicio del análisis. No pretender que los datos malos son buenos.

---

## Paso 2: Parseo Consciente del Formato

Estructurar la transcripción para análisis sistemático. El enfoque de parseo depende del formato de la entrevista.

### Paso 2.0: Detección de Formato

Determinar el formato de la entrevista usando esta cadena de prioridad:
1. **Estado de coaching**: Verificar `coaching_state.md` → Procesos de Entrevistas → formatos de ronda para esta empresa/ronda.
2. **Declaración del candidato**: El candidato puede haberte dicho el formato en la conversación.
3. **Inferencia de transcripción**: Las entrevistas de panel tienen 3+ hablantes. Las transcripciones de diseño de sistemas tienen largos monólogos del candidato con seguimientos exploratorios. La mezcla técnico+conductual muestra cambios de modo distintos.
4. **Preguntar**: Si es ambiguo, preguntar: "¿Qué tipo de entrevista fue esta — conductual, diseño de sistemas, panel, o una mezcla?"
5. **Por defecto**: Si se desconoce, usar por defecto el Camino A (Conductual).

### Camino A: Entrevista Conductual (por defecto)

Usado para: pantalla conductual, conductual profunda, bar raiser, ajuste cultural, 1:1 con hiring manager.

```
PARA CADA PAR P&R, CAPTURAR:
- unit_id: P1, P2, etc.
- texto_pregunta (textual)
- texto_respuesta (textual, sin relleno)
- tema: conductual / técnico / estratégico / situacional / cultural
- competencia_evaluada: liderazgo / colaboración / resolución de problemas / comunicación / técnico / etc.
- conteo_palabras: número de palabras en la respuesta
- respondió_pregunta: Sí / Parcialmente / No
- generó_seguimiento: Sí / No (¿el entrevistador pidió más?)

ESTADÍSTICAS DE RESUMEN:
- Total de preguntas: ___
- Respondidas completamente: ___
- Respondidas parcialmente: ___
- No respondidas: ___
- Longitud promedio de respuesta: ___ palabras
- Respuesta más larga: ___ palabras (marcar si >300)
- Seguimientos generados: ___
```

### Camino B: Entrevista de Panel

Usado cuando: 3+ hablantes distintos detectados, o el formato se sabe que es panel.

Parsear en **intercambios** (no pares). Cada intercambio puede involucrar múltiples entrevistadores.

```
PARA CADA INTERCAMBIO, CAPTURAR:
- unit_id: E1, E2, etc.
- entrevistador_principal: [nombre/etiqueta de quien hizo la pregunta principal]
- texto_pregunta (textual)
- texto_respuesta (textual)
- cadena_seguimiento: [lista de seguimientos de CUALQUIER entrevistador, con etiqueta del entrevistador para cada uno]
- interrogador_cruzado: [¿intervino un entrevistador diferente? ¿quién?]
- competencia_evaluada:
- conteo_palabras:

ANÁLISIS DE PANEL:
- Mapa de participación de entrevistadores: [quién hizo cuántas preguntas, quién hizo más seguimientos]
- Patrones entre entrevistadores: [¿los entrevistadores construyeron sobre las preguntas de los otros? ¿tag-team?]
- Adaptación del candidato: [¿el candidato ajustó estilo/profundidad con diferentes entrevistadores?]
- Distribución de energía: [pareja entre el panel, o concentrada al inicio/decayó?]
```

### Camino C: Diseño de Sistemas / Estudio de Caso

Usado para: diseño de sistemas, estudio de caso técnico, revisión arquitectural, diseño de producto.

Parsear en **fases** (no pares). Tipos de fase: alcance, enfoque, inmersión profunda, tradeoffs, adaptación, resumen.

```
PARA CADA FASE, CAPTURAR:
- unit_id: F1, F2, etc.
- tipo_fase: alcance / enfoque / inmersión-profunda / tradeoffs / adaptación / resumen
- contribuciones_candidato: [declaraciones clave, decisiones, razonamiento]
- sondeos_entrevistador: [preguntas, desafíos, redirecciones dentro de esta fase]
- decisiones_clave: [decisiones que tomó el candidato y su justificación]
- preguntas_clarificación_hechas: [por el candidato — críticas en diseño de sistemas]
- calidad_pensamiento_en_voz_alta: Alto / Medio / Bajo
- estimación_duración: [tiempo aproximado en esta fase si es inferible]

ESTADÍSTICAS DE RESUMEN:
- % tiempo-en-alcance: ___ (< 10% es señal de alerta — el candidato saltó el alcance)
- Conteo de preguntas de clarificación: ___ (0 es señal de alerta)
- Tradeoffs articulados sin que se pidieran: ___ vs. cuando se solicitaron: ___
- Progresión de fases: [¿el candidato manejó el tiempo entre fases?]
```

### Camino D: Mezcla Técnico + Conductual

Usado cuando: la entrevista contiene segmentos conductuales y técnicos distintos.

Segmentar la transcripción por modo, luego parsear cada segmento con el camino apropiado.

```
SEGMENTACIÓN:
- Identificar puntos de transición entre modos conductuales y técnicos
- Etiquetar cada segmento: [conductual] o [técnico]
- Notar calidad de transición: fluida / abrupta / confusa

SEGMENTOS CONDUCTUALES: Parsear via Camino A (unidades P#)
SEGMENTOS TÉCNICOS: Parsear via Camino C (fases F#)
NUMERACIÓN: Numerar cada tipo secuencialmente a través de la transcripción completa (ej., P1, P2, F1, F2, F3, P3). No reiniciar la numeración entre segmentos.

METADATOS DE CAMBIO DE MODO:
- Puntos de transición: [¿dónde ocurrieron los cambios de modo?]
- Calidad de transición: [¿el candidato cambió limpiamente?]
- Balance de modos: [% conductual vs. % técnico]
- Momentos de integración: [¿el candidato conectó hilos técnicos y conductuales?]
```

### Camino E: Estudio de Caso (Dirigido por el Candidato)

Usado para: casos estilo consultoría, casos de negocio, casos de estrategia de producto donde el candidato dirige el análisis.

Parsear en **etapas**: definición del problema, framework, análisis, recomendación, P&R.

```
PARA CADA ETAPA, CAPTURAR:
- unit_id: EC1, EC2, etc.
- tipo_etapa: definición-del-problema / framework / análisis / recomendación / p-y-r
- solicitudes_de_información: [¿qué datos/aclaraciones pidió el candidato?]
- declaraciones_de_hipótesis: [¿el candidato enunció hipótesis?]
- pivotes: [¿el candidato cambió de dirección al recibir nueva información?]
- rigor_cuantitativo: Alto / Medio / Bajo / Ninguno
- calidad_síntesis: [¿qué tan bien el candidato conectó el análisis con el problema original?]

ESTADÍSTICAS DE RESUMEN:
- Conteo de solicitudes de información: ___
- Hipótesis enunciadas: ___
- Pivotes con nueva información: ___ (0 puede indicar rigidez)
- Elementos cuantitativos: ___
- Claridad de la recomendación: Alta / Media / Baja
```

### Camino F: Ronda de Presentación

Usado para: presentaciones de diseño de sistemas, presentaciones de casos de negocio, revisiones de portfolio, presentaciones de estrategia, inmersiones técnicas profundas — cualquier ronda donde el candidato entrega una presentación preparada seguida de P&R.

Parsear en **secciones** (no pares P&R). Tipos de sección: apertura, sección-de-contenido, transición, p-y-r, cierre.

```
PARA CADA SECCIÓN, CAPTURAR:
- unit_id: RP1, RP2, etc.
- tipo_sección: apertura / sección-de-contenido / transición / p-y-r / cierre
- afirmaciones_clave: [afirmaciones o conclusiones principales en esta sección]
- calidad_evidencia: [¿las afirmaciones están respaldadas con datos, ejemplos, o razonamiento?]
- estimación_densidad_contenido: [palabras por minuto aproximadas si es inferible — objetivo 130-150 ppm para entrega natural]
- referencias_visuales: [¿el candidato hizo referencia a slides, diagramas, o artefactos? ¿Fueron las referencias integradas o torpes?]
- señales_engagement_audiencia: [¿el candidato verificó comprensión, invitó preguntas, o leyó la sala?]
- notas_de_tiempo: [¿esta sección se extendió/acortó en relación a su importancia?]

PARA SECCIONES P&R ESPECÍFICAMENTE:
- preguntas_hechas: [listar preguntas de la audiencia/panel]
- calidad_respuesta: [directa vs. evasiva, concisa vs. extensa, segura vs. defensiva]
- manejo_seguimientos: [¿los seguimientos indicaron interés (positivo) o insatisfacción (negativo)?]
- manejo_desconocidos: [cuando el candidato no sabía, ¿lo reconoció o improvisó?]

ESTADÍSTICAS DE RESUMEN:
- Duración total estimada: ___
- Ratio contenido-a-P&R: ___ (< 60% contenido puede indicar falta de preparación; > 85% puede indicar sin espacio para preguntas)
- Calidad del gancho de apertura: Fuerte / Adecuado / Débil / Ausente
- Fuerza del cierre: Llamada a la acción o resumen claro / Se desvaneció / Se acabó el tiempo
- Preguntas respondidas: ___ (0 puede indicar sin tiempo o desenganche de la audiencia)
- Integración visual: Alta / Media / Baja / Sin visuales
```

---

## Paso 2.5: Escaneo de Anti-Patrones

Antes de calificar, escanear la transcripción contra patrones de fallo conocidos. Esto proporciona una lista de verificación objetiva que no depende de que el coach "note" los problemas orgánicamente.

### Lista de Verificación de Detección

| Anti-Patrón | Heurística de Detección | Severidad | Referencia de Corrección |
|---|---|---|---|
| **Divagación** | Cualquier respuesta >3 minutos / >300 palabras sin un check-in o pausa | Alta | Drill de escalera de restricción |
| **Muletillas verbales** | La misma frase de relleno ("O sea básicamente...", "Al final del día...") aparece 3+ veces en respuestas | Media | Grabar y reproducir — la conciencia suele ser suficiente |
| **"Nosotros" por defecto** | >50% de los verbos de acción en una respuesta usan "nosotros" en lugar de "yo" | Alta | Drill de auditoría yo/nosotros (ver nota LATAM abajo) |
| **Nunca aclara** | El candidato no hace cero preguntas aclaratorias en toda la entrevista | Media | Drill de pregunta-antes-de-responder |
| **Evasión de conflictos** | Las historias sobre "desafíos" no contienen desacuerdo, tensión, o fracaso real | Alta | Drill de extracción de tensión |
| **Esquivar preguntas** | La respuesta aborda un tema relacionado pero no lo que realmente se preguntó | Alta | Drill de decodificación de preguntas |
| **Sobreatribución** | Afirmaciones de impacto sin rol específico, o "yo" reemplazando esfuerzo obvio del equipo | Alta | Práctica de restricción (agregar limitaciones realistas) |
| **Jerga como escudo** | >5 términos específicos del dominio por cada 100 palabras sin explicación en lenguaje llano | Media | Drill "explica como si tuvieras 10 años" |
| **Hedge de apertura** | La respuesta comienza con "Creo que tal vez...", "Es difícil decir pero...", "No estoy seguro si..." | Media | Práctica de línea de apertura |
| **Reciclaje de historias** | La misma historia se usa para 2+ preguntas diferentes | Media | Análisis de gaps del banco de historias |
| **Final abrupto** | La respuesta se detiene sin impacto/resultado/aprendizaje — simplemente se desvanece | Media | Drill "aterriza el avión": practicar los últimos 15 segundos |
| **Modo monólogo** | Las respuestas promedian >2 minutos sin pausas, check-ins, o lectura de señales del entrevistador | Media | Práctica de lectura de señales |
| **Sin "y entonces qué"** | La historia tiene acciones pero nunca conecta con por qué importó | Alta | Drill de cadena de impacto |
| **Deflexión defensiva** | Cuando se presiona sobre una debilidad, redirige a fortalezas sin reconocer el gap | Media | Drill de manejo de gaps |
| **Robótico ensayado** | La respuesta suena memorizada — frases idénticas a práctica anterior, sin adaptación al matiz de la pregunta | Media | Práctica de variación: misma historia, diferentes encuadres |

> **Nota LATAM — "Nosotros" por defecto**: En contextos latinoamericanos, el uso de "nosotros" frecuentemente refleja el estilo comunicativo colectivista genuino del candidato, no necesariamente evasión. Antes de clasificar esto como anti-patrón de alta severidad, verificar: ¿Es el patrón consistente a través de todas las respuestas, o solo en algunas? ¿El candidato puede articular su contribución individual cuando se le pide explícitamente? Si el candidato puede hacer el pivot a "yo" con facilidad cuando se le guía, el problema es de encuadre, no de conciencia. La corrección es: "¿Puedes describir qué hiciste TÚ dentro de ese esfuerzo colectivo?" — no confrontativo, sino exploratorio.

Después del escaneo, incluir los anti-patrones detectados en el output de análisis. Cada patrón detectado debe referenciar qué unidad (P#, E#, F#, EC#) lo activó y enlazar a la corrección específica.

### Anti-Patrones Específicos del Formato

Además de los anti-patrones conductuales de arriba, escanear estos patrones específicos del formato:

**Anti-Patrones de Entrevista de Panel:**

| Anti-Patrón | Heurística de Detección | Severidad | Corrección |
|---|---|---|---|
| **Juega a un solo entrevistador** | 70%+ de señales de contacto visual / engagement dirigidas a un solo panelista | Alta | Practicar distribuir la atención. Responder seguimientos al que preguntó, luego reconectar con el panel. |
| **Ignora al observador silencioso** | Un panelista no hace cero preguntas y el candidato nunca lo involucra | Media | Incluir proactivamente a los panelistas callados: "Me interesaría tu perspectiva sobre esto." |
| **Profundidad inconsistente** | Las respuestas varían enormemente en profundidad entre panelistas (detallada para senior, superficial para junior) | Media | Calibrar profundidad según la pregunta, no según la seniority percibida del que pregunta. |
| **Sin referencias cruzadas** | El candidato nunca conecta una respuesta con la pregunta de un panelista anterior | Baja | Construir hilos narrativos: "Conectando con lo que [nombre] preguntó antes..." |

**Anti-Patrones de Diseño de Sistemas:**

| Anti-Patrón | Heurística de Detección | Severidad | Corrección |
|---|---|---|---|
| **Salta el alcance** | El candidato salta a la solución dentro de los primeros 2 minutos, sin preguntas de clarificación | Alta | Drill de búsqueda de clarificación. Los primeros 3-5 minutos deben ser preguntas. |
| **Fijación en la solución** | Se compromete con un enfoque sin explorar alternativas | Alta | Drill de articulación de tradeoffs. Nombrar 2+ enfoques antes de comprometerse. |
| **Pensamiento silencioso** | Pausas largas (30s+) sin narrar el proceso de pensamiento | Media | Drill de pensar en voz alta. Narrar incluso cuando hay incertidumbre. |
| **Ignora los sondeos** | El entrevistador hace una pregunta de sondeo y el candidato continúa en su pista original | Alta | Práctica de lectura de señales. Tratar los sondeos como pivotes obligatorios. |
| **Sin gestión del tiempo** | Gasta 60%+ del tiempo en una fase, apresura o salta otras | Media | Práctica de ritmo de fases con objetivos de tiempo explícitos. |
| **Finge conocer** | Afirma conocimiento de sistemas/conceptos que claramente no entiende | Alta | Drill de honestidad: "Estoy menos familiarizado con X, pero así es como lo abordaría..." |

**Anti-Patrones de Mezcla Técnico + Conductual:**

| Anti-Patrón | Heurística de Detección | Severidad | Corrección |
|---|---|---|---|
| **Confusión de modo** | Da respuesta conductual a pregunta técnica o viceversa | Alta | Drill de cambio de modo. Identificar el tipo de pregunta antes de responder. |
| **Dominancia de un modo** | 80%+ del tiempo de entrevista en un modo a pesar del formato mixto | Media | Práctica de balance. Cambiar modos deliberadamente. |
| **Sin integración** | Nunca conecta decisiones técnicas con contexto conductual o viceversa | Media | Drill de integración: "La decisión técnica conecta con mi enfoque de liderazgo porque..." |
| **Cliff de energía** | El desempeño baja visiblemente en el segundo modo (usualmente técnico → conductual) | Media | Práctica de resistencia. Correr sesiones mixtas de 45+ minutos. |

**Anti-Patrones de Estudio de Caso (Dirigido por Candidato):**

| Anti-Patrón | Heurística de Detección | Severidad | Corrección |
|---|---|---|---|
| **Forzar un framework** | Aplica un framework con nombre (MECE, 5 Fuerzas de Porter) que no encaja con el problema | Alta | Pensamiento centrado en el problema. Entender el problema antes de buscar un framework. |
| **Análisis sin hipótesis** | Recorre datos/análisis sin enunciar qué espera encontrar | Media | Práctica de hipótesis primero: "Espero ver X porque Y. Déjame verificar..." |
| **Ignora información nueva** | Cuando se le dan datos adicionales, no actualiza el análisis o las conclusiones | Alta | Drill de flexibilidad. Practicar pivotar cuando se cuestionan supuestos. |
| **Sin recomendación** | Analiza a fondo pero nunca se compromete con una recomendación | Alta | Drill "si tuvieras que decidir ahora mismo". Forzar una recomendación con justificación. |
| **Evita los números** | Salta el análisis cuantitativo cuando hay números disponibles | Media | Práctica cuantitativa. Los cálculos de orden de magnitud construyen credibilidad. |

**Anti-Patrones de Ronda de Presentación:**

| Anti-Patrón | Heurística de Detección | Severidad | Corrección |
|---|---|---|---|
| **Lectura de slides** | El candidato lee los slides textualmente o casi textualmente en lugar de hablarles | Alta | Práctica de slide-como-prompt. Cada slide debería activar una narrativa hablada, no una lectura. El slide es el esquema; el presentador es la historia. |
| **Excede el tiempo** | Supera el tiempo asignado, apresura los slides finales, o salta el cierre completamente | Alta | Calibración de tiempo. Practicar con cronómetro. Objetivo 130-150 palabras por minuto. Construir una "versión comprimida" de cada sección para cuando el tiempo se agote. |
| **Sin gancho de apertura** | Salta directamente al contenido sin enmarcar por qué importa la presentación o qué aprenderá la audiencia | Media | Drill de gancho de apertura. Los primeros 30 segundos deben responder: "¿Por qué me debería importar esto?" antes de "Esto es lo que hice." |
| **Deflexión en P&R** | Evita respuestas directas a preguntas, pivota a puntos de conversación ensayados, o se pone a la defensiva bajo el cuestionamiento | Alta | Práctica de P&R con preguntas predichas. Reconocer la pregunta, responder directamente, luego conectar con evidencia de respaldo. |
| **Entrega monótona** | Sin variación en énfasis, energía, o ritmo — la presentación suena como un reporte siendo leído | Media | Práctica de mapeo de energía. Identificar los 2-3 momentos clave en la presentación y ensayar cambios deliberados de énfasis en esos puntos. |
| **Sin "y entonces qué"** | Presenta datos, procesos, o metodología sin conectar con impacto de negocio o relevancia para la audiencia | Alta | Drill de cadena de impacto. Cada sección debe terminar con: "Esto importó porque..." |

---

## Paso 3: Puntuación Multi-Lente

Ejecutar la transcripción parseada a través de lentes evaluativas. **Importante**: Qué lentes ejecutar depende del Árbol de Decisión Post-Puntuación en `references/commands/analizar.md`. Si se identifica un cuello de botella primario después de la puntuación inicial, enfocar el análisis en consecuencia en lugar de ejecutar mecánicamente las cuatro lentes. Siempre seguir el estándar de obtención de evidencia de SKILL.md. **Para el track de Preparación Rápida**: Ejecutar solo Lente 1 e ir directo a la hoja delta.

### Ajustes de Peso de Puntuación por Formato

Referenciar la Taxonomía de Formatos de Entrevista de `references/commands/preparar.md` como la única fuente de verdad para ajustes de peso específicos del formato. La tabla abajo es una copia de conveniencia — si conflictúa con preparar.md, preparar.md tiene precedencia:

| Formato | Dimensiones Primarias (peso más alto) |
|---|---|
| Pantalla conductual | Estructura, Relevancia |
| Conductual profunda | Sustancia, Credibilidad |
| Diseño de sistemas / Estudio de caso | Estructura, Sustancia |
| Panel | Todas las dimensiones + Adaptabilidad |
| Mezcla técnico + conductual | Sustancia, Estructura |
| Ronda de presentación | Estructura, Diferenciación |
| Bar raiser / Ajuste cultural | Credibilidad, Diferenciación |
| 1:1 con Hiring Manager | Relevancia, Diferenciación |

### Dimensiones de Puntuación Adicionales para Formatos No-Conductuales

Estas complementan las 6 dimensiones centrales — no las reemplazan. Calificar cada una 1-5 cuando el formato aplica:

**Diseño de Sistemas / Estudio de Caso:**
- **Visibilidad del Proceso** (1-5): Qué tan claramente el candidato narró su proceso de pensamiento. 1 = silencioso/opaco, 5 = cada decisión explicada en tiempo real.
- **Calidad del Alcance** (1-5): Qué tan bien el candidato definió el problema antes de resolverlo. 1 = saltó a la solución, 5 = alcance exhaustivo con preguntas aclaratorias.
- **Articulación de Tradeoffs** (1-5): Qué tan bien el candidato nombró tradeoffs y alternativas. 1 = un solo enfoque sin alternativas, 5 = múltiples enfoques comparados con razonamiento explícito de tradeoffs.
- **Adaptabilidad** (1-5): Qué tan bien el candidato respondió a sondeos, redirecciones, y nuevas restricciones. 1 = rígido, 5 = pivotes fluidos.

**Panel:**
- **Adaptación al Entrevistador** (1-5): Qué tan bien el candidato calibró las respuestas a los diferentes panelistas. 1 = estilo idéntico para todos, 5 = claramente adaptó profundidad, tono, y enfoque por entrevistador.
- **Consistencia de Energía** (1-5): Qué tan bien el candidato mantuvo el engagement en toda la sesión de panel. 1 = fatiga/desenganche visible, 5 = energía consistente en todo momento.
- **Referencias Cruzadas** (1-5): Qué tan bien el candidato conectó hilos a través de las preguntas de los diferentes panelistas. 1 = trató cada pregunta en aislamiento, 5 = construyó conexiones narrativas.

**Mezcla Técnico + Conductual:**
- **Fluidez de Cambio de Modo** (1-5): Qué tan limpiamente el candidato hizo la transición entre modos técnico y conductual. 1 = confuso o abrupto, 5 = transiciones fluidas.
- **Calidad de Integración** (1-5): Qué tan bien el candidato conectó decisiones técnicas con contexto conductual. 1 = sin conexión, 5 = tejió naturalmente ambos.
- **Trayectoria de Energía** (1-5): Cómo la energía/calidad se mantuvo en toda la sesión mixta. 1 = caída significativa en la segunda mitad, 5 = se mantuvo o mejoró.

**Ronda de Presentación:**
- **Gestión de Densidad de Contenido** (1-5): Qué tan bien el candidato calibró la profundidad a las restricciones de tiempo. 1 = se excedió significativamente o apresuró secciones críticas, 5 = ritmo natural en todo momento con distribución deliberada del tiempo entre secciones.
- **Arco Narrativo** (1-5): Qué tan bien la presentación contó una historia coherente de apertura a cierre. 1 = secciones desconectadas sin hilo conductor, 5 = arco convincente donde cada sección construyó sobre la anterior y el cierre conectó con el gancho de apertura.
- **Adaptabilidad en P&R** (1-5): Qué tan bien el candidato manejó las preguntas de la audiencia. 1 = defensivo, evasivo, o perdió la compostura, 5 = engagement fluido que demostró profundidad más allá del contenido preparado.
- **Calibración de la Audiencia** (1-5): Qué tan bien el contenido se ajustó al nivel e intereses de la audiencia. 1 = nivel completamente equivocado (demasiado técnico para ejecutivos, demasiado alto nivel para ingenieros), 5 = claramente adaptado con encuadre, ejemplos, y profundidad apropiados para la audiencia.

### Lente 1: Perspectiva del Hiring Manager

La persona que va a defenderlo (o no) en el comité de contratación.

```
LENTE 1: PERSPECTIVA DEL HIRING MANAGER

Evaluar como el hiring manager para este rol.

Para cada respuesta, calificar 1-5 en:
- Sustancia (Sus)
- Estructura (Est)
- Relevancia (Rel)
- Credibilidad (Cre)
- Diferenciación (Dif)
- Persuasión (Per)

Después de cada respuesta:
- Una mejora concreta (evidencia específica faltante, números, o tradeoffs)
- Patrón de causa raíz (si se detecta — ver taxonomía de causa raíz en rubrics-detailed.md)
- ¿Esta respuesta movería al candidato hacia adelante? S/N/Quizás + breve por qué

TABLA DE RESUMEN:
| P# | Sus | Est | Rel | Cre | Dif | Per | Prom | ¿Avanza? | Causa Raíz | Corrección Prioritaria |
|----|-----|-----|-----|-----|-----|-----|------|----------|------------|----------------------|

ANÁLISIS DE LECTURA DE SEÑALES:
- Preguntas donde el seguimiento indicó interés (señal positiva):
- Preguntas donde el entrevistador pasó rápido (probablemente negativo):
- Preguntas donde el entrevistador redirigió (la respuesta no estaba funcionando):
- Señales perdidas: momentos donde el candidato debería haberse adaptado pero no lo hizo

ANTI-PATRONES DETECTADOS:
[Lista del escaneo del Paso 2.5 con referencias P#]

OUTPUT FINAL:
- Señal de Contratación: Contratar Fuerte / Contratar / Mixto / No Contratar
- 3 respuestas más fuertes (por qué funcionaron)
- 3 respuestas más débiles (gaps específicos + patrones de causa raíz)
- Mayor preocupación sobre este candidato
- Justificación en una oración para la decisión
- Dimensión cuello de botella primaria → recomendación de triage (ver Árbol de Decisión Post-Puntuación en `references/commands/analizar.md`)
```

### Lente 2: Especialista Escéptico

El practicante senior verificando si realmente sabes de lo que hablas.

```
LENTE 2: ESPECIALISTA ESCÉPTICO

Evaluar como un especialista senior escéptico en el campo del candidato.

Para cada respuesta técnica o específica del dominio, identificar dónde:
- Generalizaron detalles técnicos
- Saltaron restricciones o casos límite
- Sobreatribuyeron impacto sin metodología
- Usaron jerga para ocultar falta de profundidad
- Pasaron por alto alternativas o tradeoffs obvios

Para cada respuesta:
- Una pregunta de "profundizar" que expondría gaps
- Calificar 1-5: Precisión técnica
- Calificar 1-5: Profundidad vs amplitud (1=demasiado superficial, 5=apropiado)
- Calificar 1-5: Reconocimiento de tradeoffs

MARCAR: Respuestas que harían escéptico a un especialista
```

### Lente 3: Alineación con Valores de la Empresa

Verificar si el candidato demuestra los principios específicos de la empresa.

```
LENTE 3: ALINEACIÓN DE VALORES

Calificar cada respuesta en alineación con los principios de la empresa.

PARA CADA PRINCIPIO:
- ¿Qué respuestas lo tocaron? (listar P#s)
- ¿Qué tan explícitamente? (mención implícita / ejemplo directo)
- Calificar 1-5: Qué tan bien la historia demuestra este valor

IDENTIFICAR:
- Principios completamente perdidos
- Principios mencionados pero no demostrados con evidencia
- Alineación de principio más fuerte (qué respuestas mostraron mejor qué valores)

SUGERIR:
Para cada principio perdido:
1. ¿Qué historia existente podría haberlo aflorado?
2. Cómo tejerlo en una respuesta la próxima vez (punto de inserción específico)
```

### Lente 4: Calibración (Brevedad y Claridad)

Verificar si las respuestas son demasiado largas, demasiado cargadas de jerga, o divagan.

```
LENTE 4: CALIBRACIÓN

Para cada respuesta >150 palabras, crear:
- Versión de 30 segundos (≤80 palabras)
- Versión de 90 segundos (≤220 palabras)
- Versión "explica como si tuvieras 10 años"

ANALIZAR:
- Densidad de jerga (términos específicos del dominio por 100 palabras)
- Frecuencia de hedging (contar: "tal vez," "como que," "supongo," "creo que")
- Uso de voz pasiva (marcar oraciones)
- Puntaje de divagación 1-5 (5 = cada oración hace avanzar la respuesta)

PARA CADA RESPUESTA:
- Punto central (una oración)
- Frases redundantes o tangentes a cortar
- Dónde cortar sin perder sustancia

RESUMEN:
- Longitud promedio de respuesta: ___ palabras
- % de respuestas que divagaron (puntaje <3): ___
- Frases de relleno más comunes: ___
- Calificación de claridad: A / B / C / D
```

---

## Paso 4: Sintetizar en Delta de Entrevista

Combinar todos los outputs de las lentes en un resumen accionable.

```
HOJA DELTA DE ENTREVISTA

ENTREVISTA: [Empresa] - [Rol] - [Fecha]

PUNTAJES GENERALES:
Sustancia: ___ | Estructura: ___ | Relevancia: ___ | Credibilidad: ___ | Diferenciación: ___ | Persuasión: ___
Banda de calibración: [carrera temprana / carrera media / senior/lead / ejecutivo]
Señal de Contratación: Contratar Fuerte / Contratar / Mixto / No Contratar

CUELLO DE BOTELLA PRIMARIO: [dimensión]
CAMINO DE TRIAGE: [camino de coaching elegido según el Árbol de Decisión Post-Puntuación en references/commands/analizar.md]

ANTI-PATRONES DETECTADOS: [lista con referencias P#]

3 CORRECCIONES PARA LA PRÓXIMA VEZ (ordenadas por prioridad de triage):
1. [Comportamiento específico] - porque [evidencia de esta entrevista]
   Causa raíz: [patrón de la taxonomía]
   Drill: [ejercicio de práctica exacto]
2. [Comportamiento] - porque [evidencia]
   Causa raíz: [patrón]
   Drill: [ejercicio]
3. [Comportamiento] - porque [evidencia]
   Causa raíz: [patrón]
   Drill: [ejercicio]

2 HISTORIAS A RETIRAR (O RETRABAJAR):
1. [Título de historia] - Por qué: sobreusada / evidencia delgada / diferenciación baja
2. [Título de historia] - Por qué: [razón]

1 NUEVA HISTORIA A AGREGAR:
Gap observado: [competencia faltante]
Fuente sugerida: [qué experiencia podría llenar esto]

LLEVAR ADELANTE:
[Un comportamiento fuerte de esta entrevista a mantener]

FORMATO DE ENTREVISTA: [formato detectado]
ANÁLISIS ESPECÍFICO DEL FORMATO: [incluir si es no-conductual — ver abajo]

PREGUNTAS DE REFLEXIÓN:
- ¿Cómo se compara este feedback con tu sensación visceral sobre la entrevista?
- De las áreas de crecimiento de arriba, ¿cuál sientes que está más dentro de tu control?
- ¿Cómo sería practicar eso esta semana?

PRÓXIMAS ACCIONES (co-creadas con el candidato):
[ ] Actualizar banco de historias: retirar [historias], agregar [nueva historia]
[ ] Ejecutar drill: [ejercicio específico para el área de crecimiento prioritaria]
[ ] Practicar: [unidad débil de esta entrevista] hasta que califique 4+
[ ] Revisar antes de la próxima entrevista: esta hoja delta
```

### Secciones de Hoja Delta Específicas del Formato

Incluir la sección relevante abajo cuando el formato de la entrevista es no-conductual:

**Diseño de Sistemas / Estudio de Caso:**
```
ANÁLISIS ESPECÍFICO DEL FORMATO: Diseño de Sistemas

PUNTAJES DE PROCESO:
Visibilidad del Proceso: ___ | Calidad del Alcance: ___ | Articulación de Tradeoffs: ___ | Adaptabilidad: ___

ANÁLISIS DE FASES:
- % Alcance: ___% del tiempo total (objetivo: 15-25%)
- Preguntas de clarificación: ___ (0 = señal de alerta)
- Desglose de tradeoffs: ___ sin que se pidieran / ___ cuando se solicitaron
- Progresión de fases: [gestionó bien el tiempo / apresuró el final / se atascó en una fase]
- Fase más fuerte: [qué fase y por qué]
- Fase más débil: [qué fase y por qué]
```

**Panel:**
```
ANÁLISIS ESPECÍFICO DEL FORMATO: Panel

PUNTAJES DE PANEL:
Adaptación al Entrevistador: ___ | Consistencia de Energía: ___ | Referencias Cruzadas: ___

DINÁMICAS DEL PANEL:
- Engagement de entrevistadores: [quién estuvo más engaged, quién menos]
- Intercambio más fuerte: E___ — [por qué funcionó]
- Intercambio más débil: E___ — [qué salió mal]
- Hilos entre entrevistadores: [momentos donde el candidato conectó preguntas entre panelistas]
- Arco de energía: [cómo cambió la energía a lo largo de la sesión]
```

**Mezcla Técnico + Conductual:**
```
ANÁLISIS ESPECÍFICO DEL FORMATO: Mezcla Técnico + Conductual

PUNTAJES DE MEZCLA:
Fluidez de Cambio de Modo: ___ | Calidad de Integración: ___ | Trayectoria de Energía: ___

ANÁLISIS DE MODO:
- Promedio modo conductual: Sus ___ / Est ___ / Rel ___ / Cre ___ / Dif ___ / Per ___
- Promedio modo técnico: Sus ___ / Est ___ / Rel ___ / Cre ___ / Dif ___ / Per ___
- Modo más fuerte: [conductual / técnico / equilibrado]
- Momentos de transición: [dónde ocurrieron los cambios de modo y calidad de cada uno]
- Destacados de integración: [momentos donde el candidato conectó ambos modos]
```

---

## Paso 5: Actualizar Estado de Coaching

Después del análisis, actualizar `coaching_state.md` según los Disparadores de Actualización de Estado en SKILL.md:

1. **Historial de Puntajes**: Agregar una fila con los puntajes de la entrevista, Tipo: entrevista, y Señal de Contratación de la evaluación general.
2. **Estrategia de Coaching Activa**: Escribir o actualizar la estrategia basándose en la decisión de triage (ver Paso 15 en `references/commands/analizar.md`). Preservar los enfoques anteriores al cambiar de estrategia.
3. **Registro de Sesiones**: Agregar una entrada para esta sesión de análisis.
4. **Banco de Historias**: Aplicar cualquier recomendación de retrabajo/retiro/agregar de la hoja delta.

Las siguientes métricas de patrón se capturan inline en el output de análisis (Escaneo de Anti-Patrones, Tarjetas de Puntaje Por Respuesta, y Hoja Delta) en lugar de en un rastreador separado. Métricas clave a referenciar en sesiones futuras:
- Puntajes promedio por dimensión
- Anti-patrones detectados (con referencias P#)
- Top 3 competencias débiles
- Top 3 muletillas más usadas
- Tendencia vs. análisis anterior (mejorando/estancado/declinando por dimensión)
