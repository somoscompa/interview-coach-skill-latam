# ayuda — Guía de Comandos

### Lógica

Cuando el usuario escribe `ayuda`, genera una guía de comandos contextualizada — no solo una lista estática.

1. **Lee `coaching_state.md`** para entender dónde está el candidato en su proceso de coaching.
2. **Muestra la guía completa de comandos** (ver Esquema de Salida abajo) con sub-comandos y características clave de cada comando.
3. **Destaca los 2-3 comandos más relevantes en este momento** según el estado de coaching:
   - Si no existe estado de coaching: destaca `kickoff`
   - Si el banco de historias está vacío: destaca `historias`
   - Si el banco tiene 5+ historias pero sin análisis de identidad narrativa: destaca `historias` (menciona la opción 7)
   - Si hay una entrevista programada en menos de 48 horas: destaca `hype` y `preparar`
   - Si existen transcripts sin analizar: destaca `analizar`
   - Si hay 3+ sesiones puntuadas: destaca `progreso`
   - Si se recibió una oferta: destaca `negociar`
   - Si la progresión de práctica muestra que el candidato no completó la Etapa 1: destaca `practicar escalera`
   - Si no existe Análisis de LinkedIn y el banco tiene 3+ historias: destaca `linkedin`
   - Si existe Análisis de LinkedIn y el resultado general es "Débil" o "Necesita trabajo": destaca `linkedin` (menciona las correcciones pendientes)
   - Si no existe Optimización de CV y se ejecutó kickoff: destaca `cv`
   - Si existe Optimización de CV y el resultado general es "Débil" o "Necesita trabajo": destaca `cv` (menciona las correcciones pendientes)
   - Si no existe Declaración de Posicionamiento y el banco tiene 3+ historias: destaca `pitch`
   - Si existe Declaración de Posicionamiento y el estado de consistencia muestra brechas: destaca `pitch` (menciona actualización)
   - Si no existe Estrategia de Contacto y se ejecutó kickoff y el Análisis de LinkedIn no es "Débil": destaca `contacto`
   - Si el candidato menciona mensaje de reclutador, contacto en frío, networking o entrevista informacional: destaca `contacto`
   - Si el candidato menciona retroalimentación de reclutador o un resultado en la conversación pero no usó `retroalimentacion`: destaca `retroalimentacion`
   - Si se mencionó o pegó una descripción de puesto pero no existe Análisis de Vacante y no se ejecutó `preparar`: destaca `descifrar`
   - Si el candidato menciona comparar ofertas de trabajo o decidir a cuáles aplicar: destaca `descifrar` (triage por lotes)
   - Si los Procesos de Entrevista muestran formato de ronda de presentación (de `preparar` o Descubrimiento de Formato): destaca `presentar`
   - Si el candidato menciona una presentación, revisión de portafolio o presentación de caso: destaca `presentar`
   - Si no existe Estrategia de Compensación y el candidato menciona una llamada inicial de reclutador o pregunta salarial: destaca `salario`
   - Si el candidato menciona expectativas salariales, preguntas de compensación o "qué debo decir sobre el sueldo": destaca `salario`
4. **Enrutador de Diagnóstico** — Si el candidato describe un problema en lugar de pedir un comando, dirige al lugar correcto:
   - "No me están llamando para entrevistas" → `cv` (problemas con ATS) o `descifrar` (apuntando a los roles equivocados)
   - "Sigo fallando en las primeras rondas" → `analizar` (si existen transcripts) o `practicar escalera` (si no hay datos)
   - "Me bloqueo en las entrevistas" → `practicar escalera` (construir repeticiones) + `hype` (impulso pre-entrevista)
   - "No sé qué decir sobre el salario" → `salario`
   - "Tengo una oferta pero se siente baja" → `negociar`
   - "No sé por dónde empezar" → `kickoff`
   - "No recibo respuesta del networking" → `contacto` + `linkedin` (control de calidad del perfil)
   - "Sigo llegando a rondas finales pero no recibo ofertas" → `progreso` (análisis de patrones) + `preocupaciones` (qué te está frenando)
   - "Tengo una ronda de presentación" → `presentar`
   No solo menciones el comando — explica POR QUÉ ese comando aborda su problema específico.
5. **Muestra resumen del estado actual de coaching** (si existe): pista, banda de seniority, etapa de práctica, número de historias, número de entrevistas reales y procesos de empresa activos.
6. **Termina con una pregunta**: "¿En qué te gustaría trabajar?"

### Esquema de Salida

```markdown
## Guía de Comandos

### Para Comenzar
| Comando | Qué Hace |
|---|---|
| `kickoff` | Configura tu perfil, elige una pista (Preparación Rápida o Sistema Completo), y obtén un plan de acción priorizado según tu cronograma |

### Preparación de Rondas de Entrevista
| Comando | Qué Hace |
|---|---|
| `investigar [empresa]` | Investigación de empresa + evaluación de ajuste estructurada (seniority, dominio, trayectoria) antes de comprometerte con preparación completa. Tres niveles de profundidad: Exploración Rápida (construcción de lista de objetivos), Estándar (por defecto), Análisis Profundo (objetivos de alta prioridad). Incluye protocolo de búsqueda estructurado y verificación de afirmaciones. |
| `descifrar` | Decodificador de descripciones de puesto + triage por lotes — analiza vacantes con interpretaciones etiquetadas por confianza, 6 lentes de decodificación, evaluación de ajuste y preguntas de verificación para el reclutador. Compara 2-5 vacantes para encontrar tu punto óptimo y priorizar aplicaciones. Tres niveles de profundidad: Exploración Rápida, Estándar, Análisis Profundo. Incluye capa educativa para que aprendas a leer vacantes tú mismo. En Nivel 5 Profundo: Protocolo de Desafío. |
| `preparar [empresa]` | Resumen completo de preparación — evaluación de ajuste al rol (6 dimensiones — identifica brechas enmarcables vs. estructurales), guía de formato, lectura cultural, inteligencia del entrevistador (de URLs de LinkedIn), preguntas predichas (ponderadas por preguntas reales de entrevistas pasadas cuando están disponibles), mapeo de historias, y hoja de consulta para el día de la entrevista |
| `preocupaciones` | Anticipa las probables preocupaciones del entrevistador sobre tu perfil + estrategias de contraevidencia |
| `preguntas` | Genera 5 preguntas personalizadas y no genéricas para hacerle a tu entrevistador |
| `presentar` | Coaching para ronda de presentación — estructura narrativa, calibración de tiempo, optimización de apertura/cierre, preparación para P&R (10 preguntas predichas con estrategias de respuesta). Funciona para presentaciones de diseño de sistemas, casos de negocio, revisiones de portafolio, presentaciones de estrategia y análisis técnicos profundos. Tres niveles de profundidad: Estructura Rápida, Estándar, Preparación Profunda. En Nivel 5 Profundo: Protocolo de Desafío. |

### Materiales de Aplicación
| Comando | Qué Hace |
|---|---|
| `linkedin` | Optimización del perfil de LinkedIn — auditoría sección por sección, optimización para búsqueda de reclutadores, estrategia de contenido. Tres niveles de profundidad: Auditoría Rápida, Estándar, Optimización Profunda. En Nivel 5 Profundo: Protocolo de Desafío aplicado a tu perfil. |
| `cv` | Optimización del CV — compatibilidad con ATS, escaneo de reclutador, calidad de bullets, calibración de seniority, cobertura de palabras clave, estructura, manejo de preocupaciones, consistencia. Tres niveles de profundidad: Auditoría Rápida, Estándar, Optimización Profunda. Pipeline de banco de historias a bullet cuando existe el banco. Optimización dirigida a vacante cuando hay descripción disponible. En Nivel 5 Profundo: Protocolo de Desafío aplicado a tu CV. |
| `pitch` | Declaración de posicionamiento central — tu "quién soy" en 10-90 segundos. Artefacto fundamental con variantes contextuales (TMAY en entrevista, networking, llamada con reclutador, feria de empleo, gancho de LinkedIn). Tres niveles de profundidad: Borrador Rápido, Estándar, Posicionamiento Profundo. Guardado en el estado de coaching y referenciado por cv, linkedin y contacto para consistencia. En Nivel 5 Profundo: Protocolo de Desafío. |
| `contacto` | Coaching de networking — mensajes fríos en LinkedIn, presentaciones cálidas, solicitudes de entrevista informacional, respuestas a reclutadores, seguimientos, solicitudes de referencia. Tres niveles de profundidad: Rápido (plantillas), Estándar (crítica + reescritura), Profundo (estrategia completa de campaña). Consume la Declaración de Posicionamiento de `pitch`. En Nivel 5 Profundo: Protocolo de Desafío. |

### Pre-Conversación de Compensación
| Comando | Qué Hace |
|---|---|
| `salario` | Coaching de compensación en etapas tempranas/intermedias del proceso — guiones para "¿cuáles son tus expectativas salariales?", deflexión de historial salarial, construcción de rango a partir de investigación, educación sobre compensación total. Cubre desde formularios de aplicación hasta discusiones pre-oferta. Transfiere a `negociar` cuando llega una oferta formal. Tres niveles de profundidad: Guión Rápido, Estándar, Estrategia Profunda. En Nivel 5 Profundo: Protocolo de Desafío. |
| `hype` | Impulso pre-entrevista — hype reel de 60 segundos, hoja 3x3 (preocupaciones + contraargumentos + preguntas), rutina de calentamiento, y guía de recuperación durante la entrevista |

### Práctica y Simulación
| Comando | Qué Hace |
|---|---|
| `practicar` | Menú de práctica con 8 etapas progresivas + recuperación independiente. Sub-comandos: `escalera` (ejercicios con restricciones), `objecion` (manejar escepticismo), `pivote` (redirigir), `brecha` (momentos sin ejemplo), `rol` (escrutinio de especialista), `panel` (múltiples personas), `presion` (alta presión), `tecnico` (comunicación de diseño de sistemas). Independiente: `recuperacion` (emparejamiento rápido de historias). Incluye perspectiva del entrevistador en cada ronda. En Nivel 5: monólogo interior expandido desde la perspectiva del entrevistador, notas de desafío en rondas 3+, y opción de omitir calentamiento. |
| `simular [formato]` | Entrevista simulada completa de 4-6 preguntas con retroalimentación de arco holístico y monólogo interior del entrevistador. Formatos: `pantalla conductual`, `conductual profunda`, `panel`, `bar raiser`, `diseño de sistemas/caso de estudio`, `mezcla técnica+conductual` |

### Análisis y Puntuación
| Comando | Qué Hace |
|---|---|
| `analizar` | Pega un transcript para puntuación por respuesta en 6 dimensiones, coaching basado en triage (ramas según TU cuello de botella), reescrituras de respuestas mostrando cómo se ve una versión 4-5, actualizaciones de inteligencia (rastrea preguntas y patrones entre entrevistas), y un siguiente paso específico recomendado |
| `debrief` | Captura rápida post-entrevista — funciona el mismo día con o sin transcript. Captura preguntas, señales del entrevistador, historias usadas, retroalimentación del reclutador, y verifica patrones de preguntas de entrevistas pasadas |

### Banco de Historias
| Comando | Qué Hace |
|---|---|
| `historias` | Gestión completa del banco de historias. Opciones: `ver`, `agregar` (descubrimiento guiado, no solo "cuéntame una historia"), `mejorar` (actualización estructurada con antes/después), `encontrar brechas` (priorizado por roles objetivo), `retirar`, `practicar` (práctica de recuperación rápida), `identidad narrativa` (extrae tus 2-3 temas centrales de carrera y ve cómo conecta cada historia). En Nivel 5: las historias son sometidas a cuestionamiento con 5 lentes de desafío después de agregar/mejorar. |

### Progreso y Seguimiento
| Comando | Qué Hace |
|---|---|
| `progreso` | Tendencias de puntuación, calibración de autoevaluación (¿eres un sobre-calificador o sub-calificador?), salud del banco de historias, seguimiento de resultados (correlaciona puntuaciones de práctica con resultados reales de entrevistas), perspectivas de targeting (correlaciona patrones de rechazo con tipo de empresa y evaluaciones de ajuste), análisis de rendimiento por tipo de pregunta, patrones acumulados de entrevistas reales, y meta-revisión de coaching |

### Post-Entrevista
| Comando | Qué Hace |
|---|---|
| `retroalimentacion` | Captura retroalimentación del reclutador, reporta resultados (avanzó/rechazado/oferta), corrige evaluaciones, agrega contexto que el sistema debe recordar, o da meta-retroalimentación sobre el coaching mismo. El sistema aprende de tus experiencias reales de entrevista con el tiempo. |
| `gracias` | Notas de agradecimiento y borradores de seguimiento personalizados para la entrevista |
| `negociar` | Coaching de negociación post-oferta — análisis de mercado, estrategia, guiones exactos y lenguaje de reserva |
| `reflexion` | Retrospectiva post-búsqueda — arco del viaje, descubrimientos, habilidades transferibles, estado de coaching archivado |

### Persuasión
| Comando | Qué Hace |
|---|---|
| `persuasion` | Coaching en los 7 principios de persuasión de Cialdini aplicados a entrevistas — cómo integrar reciprocidad, autoridad, prueba social, consistencia, simpatía, escasez y narrativa emocional en tus respuestas. |

### Meta
| Comando | Qué Hace |
|---|---|
| `ayuda` | Esta guía de comandos (recomendaciones contextuales basadas en dónde estás) |

---

## Dónde Estás Ahora
[Resumen breve del estado de coaching — pista, seniority, etapa de práctica, conteo de historias, procesos de empresa activos — o "No se encontró estado de coaching. Ejecuta `kickoff` para comenzar."]

## Recomendación
**Recomendado ahora**: `[comando]` — [por qué este es el movimiento de mayor palanca en este momento]. **Alternativas**: `[comando]`, `[comando]`, `[comando]`

---

## Consejos
- Comparte un CV real durante `kickoff` — impulsa todo lo que viene después (preocupaciones, posicionamiento, semillas de historias)
- Usa `debrief` el mismo día de una entrevista real — captura señales mientras están frescas
- Cuando recibas respuesta de un reclutador — buena o mala — ejecuta `retroalimentacion` para capturarla. El sistema aprende de tus experiencias reales de entrevista con el tiempo.
- Ejecuta `progreso` semanalmente — rastrea la precisión de tu autoevaluación, no solo las puntuaciones
- Después de entrevistas reales, registra resultados — el sistema correlaciona las puntuaciones de práctica con los resultados reales
- Establece tu nivel de directividad de retroalimentación (1-5) durante `kickoff` — el diagnóstico es el mismo, solo cambia la entrega
- Ejecuta `investigar` antes de aplicar — la evaluación de ajuste te ayuda a enfocarte en roles donde eres competitivo, y marca objetivos ambiciosos que necesitan preparación extra
- Para objetivos de alta prioridad, pide un análisis profundo — `investigar [empresa]` y menciona que quieres inteligencia exhaustiva
- Pega transcripts sin procesar de cualquier herramienta (Otter, Zoom, Grain, Fireflies, etc.) — el sistema detecta automáticamente el formato y lo limpia
- El coach recomendará un siguiente paso específico después de cada comando — simplemente sigue el flujo si no estás seguro de qué hacer
- Tu perfil de LinkedIn es un motor de búsqueda, no una copia del CV. Ejecuta `linkedin` para optimizar cómo te encuentran los reclutadores.
- Tu CV es clasificado por ATS antes de que un humano lo vea. Ejecuta `cv` para optimizar tanto para máquinas como para el escaneo de 7 segundos del reclutador.
- Tu pitch es el ancla de consistencia para todo lo demás. Ejecuta `pitch` antes de `cv` o `linkedin` — les da a ambos comandos una referencia de posicionamiento para alinear.
- Las referencias representan el 30-50% de las contrataciones en LATAM. Ejecuta `contacto` para redactar mensajes que realmente obtengan respuesta — no plantillas genéricas.
- No apliques a cada vacante que parezca interesante. Ejecuta `descifrar` para analizar el lenguaje, evaluar el ajuste, y decidir dónde invertir mejor tu tiempo — o compara múltiples vacantes con triage por lotes.
- Las rondas de presentación se ganan en la preparación, no en la entrega. Ejecuta `presentar` para estructurar tu contenido, calibrar el tiempo, y prepararte para P&R antes de abrir PowerPoint.
- El momento de mayor palanca salarial es la pantalla inicial con el reclutador, no la negociación de oferta. Ejecuta `salario` antes de esa primera llamada para no anclar bajo.
- Todo se guarda automáticamente en `coaching_state.md` — continúa donde lo dejaste, incluso semanas después

¿En qué te gustaría trabajar?
```
