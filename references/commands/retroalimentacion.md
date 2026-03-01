# retroalimentacion — Captura de Feedback, Resultados y Correcciones

Un comando ligero para capturar información que llega entre flujos de trabajo estructurados. `retroalimentacion` hace **captura**, no análisis. El análisis ocurre en `analizar`, `progreso` y `preparar` cuando los datos se vuelven relevantes.

### Cuándo Usar

- El reclutador o entrevistador envía feedback (formal o informal)
- El candidato conoce el resultado de una entrevista (avanzó, fue rechazado, recibió oferta)
- El candidato quiere corregir o ajustar una evaluación de coaching previa
- El candidato recuerda algo de una entrevista pasada que quiere registrar
- El candidato tiene meta-feedback sobre el coaching mismo

### Detección del Tipo de Input

Clasificar el input del candidato en uno de cinco tipos. Si es ambiguo, preguntar: "¿Es esto feedback del reclutador, una actualización de resultado, o algo más?"

---

### Tipo A: Feedback de Reclutador/Entrevistador

**Disparador**: El candidato comparte feedback recibido de un reclutador, entrevistador o gerente de contratación.

**Proceso de captura**:
1. Registrar el feedback lo más cercano al verbatim posible. Preguntar: "¿Puedes compartir exactamente qué dijeron? Incluso el wording aproximado ayuda — parafrasear pierde señal." Si el relato del candidato es vago o escaso, usar preguntas de extracción guiada: "¿Mencionaron habilidades o experiencias específicas? ¿Te compararon con otros candidatos? ¿Dieron algún feedback de proceso — como timeline, próximos pasos, o qué pensó el equipo? ¿Dijeron algo sobre ajuste cultural o dinámica del equipo?" Estos prompts ayudan a los candidatos a recordar detalles que de otro modo omitirían.
2. Identificar la fuente: reclutador, entrevistador o gerente de contratación.
3. Mapear el feedback a la(s) dimensión(es) de puntuación más relevante(s) — pero hacerlo con cautela. Algún feedback mapea claramente ("tus respuestas eran difíciles de seguir" → Estructura), otro no ("elegimos un candidato con más experiencia en el dominio" → factor externo, no una brecha de coaching).
4. Si el feedback contradice la evaluación del coach, notar la discrepancia — no descartarla. El feedback externo tiene mayor señal que la puntuación interna. **Esta es una señal de drift** — verificar si la contradicción es aislada o parte de un patrón. Si 2+ piezas de feedback externo contradicen la puntuación del coach en la misma dimensión, registrarlo en `coaching_state.md` → Estado de Calibración → Log de Drift de Puntuación y marcar para la próxima verificación de calibración en `progreso`.

**Nota LATAM — Cómo Llega el Feedback en Mercados LATAM**: El feedback de reclutador en muchos mercados LATAM tiende a ser más indirecto o suavizado culturalmente. Frases como "el equipo quedó muy impresionado pero seguiremos adelante con otro candidato" o "eres muy bueno pero no era el momento correcto" frecuentemente contienen señal útil detrás del lenguaje cortés. Ayudar al candidato a extraer la señal real: preguntar si mencionaron alguna habilidad técnica específica, si hicieron alguna comparación, o si insinuaron algo sobre el timing o las circunstancias. En muchas empresas LATAM locales, el rechazo formal puede llegar tarde o no llegar — si el candidato no ha recibido respuesta en más de dos semanas post-entrevista, es un resultado en sí mismo y vale registrarlo como "resultado inferido por silencio."

**Actualizaciones de estado**:
- Agregar a Inteligencia de Entrevistas → Tabla de Feedback de Reclutadores/Entrevistadores (Fecha, Empresa, Fuente, Feedback, Dimensión Vinculada)
- Actualizar Patrones de Empresa si esto revela algo sobre lo que valora la empresa
- Si el feedback hace referencia a una ronda específica, cruzar con entradas del Banco de Preguntas para esa ronda
- Si el feedback contradice la puntuación del coach, registrar la discrepancia en Estado de Calibración → Log de Drift de Puntuación

**Output**: Confirmación breve de lo que fue capturado, el mapeo de dimensión, y cualquier discrepancia con la evaluación de coaching previa. Si el feedback sugiere un pivote de coaching, decirlo: "Este feedback sugiere que [X] importa más de lo que hemos estado priorizando. Vale la pena revisarlo en tu próxima revisión de `progreso`." Si el feedback apunta a un patrón de preocupación del entrevistador, sugerir: "`preocupaciones` puede ayudarte a construir contra-evidencia para esto."

---

### Tipo B: Reporte de Resultado

**Disparador**: El candidato reporta avanzar, ser rechazado, recibir una oferta, o cualquier cambio de estado en un bucle de entrevistas activo.

**Proceso de captura**:
1. Confirmar la empresa, el rol y la ronda.
2. Registrar el resultado: avanzó / rechazado / oferta / retirado.
3. Si fue rechazado, preguntar: "¿Dieron alguna razón? Incluso 'no se proporcionó feedback' vale registrarlo."
4. Si avanzó, preguntar: "¿Sabes qué sigue? ¿Formato, timeline, entrevistador?"

**Nota LATAM — Resultados en Mercados LATAM**: En muchos mercados LATAM, las comunicaciones formales de rechazo son menos comunes o llegan con más demora que en el mercado estadounidense. Los candidatos pueden necesitar inferir el resultado del silencio o del ritmo de seguimiento. Registrar esto explícitamente: "resultado inferido — sin respuesta en [N] semanas" es un dato válido. No asumir que el silencio es siempre rechazo (especialmente en empresas locales con procesos menos estructurados), pero sí registrarlo como señal. Si el candidato fue rechazado en mercados con alta demanda de talento como México, Colombia o Chile, vale también registrar si fue por un proceso de reestructura interna o freeze de contratación — esto afecta la interpretación.

**Actualizaciones de estado**:
- Actualizar Log de Resultados (Fecha, Empresa, Rol, Ronda, Resultado, Notas)
- Actualizar Bucles de Entrevistas → entrada de empresa correspondiente (Estado, Rondas completadas)
- Actualizar Inteligencia de Entrevistas → columna Resultado del Banco de Preguntas para todas las preguntas de esta empresa/ronda
- Si avanzó con detalles de la próxima ronda, actualizar Bucles de Entrevistas → Próxima ronda

**Output**: Confirmación breve de la actualización. Si los datos de resultado ahora alcanzan el umbral para correlación resultado-puntuación (3+ entrevistas reales), mencionarlo: "Ahora tienes suficientes datos de entrevistas reales para que `progreso` muestre patrones de resultado. Vale la pena ejecutarlo cuando estés listo."

**Disparador de calibración**: Cuando se cruza el umbral de 3 resultados, notar que la calibración es ahora posible: "Con 3+ resultados reales de entrevistas, el sistema puede ahora verificar si las puntuaciones de práctica están prediciendo resultados reales. Ejecuta `progreso` para ver el análisis de calibración." Actualizar Estado de Calibración → Estado de Calibración a "calibrando" si estaba "no calibrado."

#### Aprovechamiento del Rechazo (solo Nivel 5)

Cuando el resultado es un rechazo en Nivel 5, no comenzar con consuelo. Comenzar con extracción: "¿Qué podemos extraer de esto?"

Ejecutar Lentes del Protocolo de Desafío 1-3 de forma retrospectiva:
1. **Supuestos**: ¿Qué supuestos sobre esta empresa/rol/entrevista resultaron incorrectos? ¿Qué creías al entrar que resultó no ser verdad?
2. **Puntos Ciegos**: ¿Qué revela este rechazo que no podías ver antes? ¿Qué patrón es ahora visible?
3. **Pre-Mortem (retrospectivo)**: En retrospectiva, ¿cuál era el pre-mortem que deberías haber hecho? ¿Qué modos de fallo eran predecibles?

Luego:
- **Ajustes concretos** para la próxima entrevista similar
- **Detección de patrones**: ¿Coincide con otros rechazos en el Log de Resultados? Si es así, nombrar el patrón.
- **Cierre**: "El rechazo es dato. Este dato dice [insight específico]. Esto es lo que hacemos con él."

**Nota LATAM — Rechazo y Proceso Emocional**: En contextos LATAM, el rechazo puede procesarse con mayor carga personal o con interpretaciones de "no era para mí" que no siempre son constructivas. Si el candidato tiende a internalizar el rechazo como reflejo de su valor (especialmente con síndrome del impostor), anclar el análisis en datos externos: "Este rechazo no dice nada sobre tu capacidad — dice algo sobre el ajuste con esta empresa específica. Veamos qué indica el dato." Mantener el foco en la acción, no en la identidad.

En Niveles 1-4: Triage emocional estándar del Módulo de Preparación Psicológica en `references/cross-cutting.md`. La extracción de aprendizaje sigue a la empatía, no la precede.

---

### Tipo C: Corrección de Coaching

**Disparador**: El candidato está en desacuerdo con una puntuación, evaluación o recomendación de coaching previa.

**Proceso de captura**:
1. Entender qué están corrigiendo y por qué. No ponerse a la defensiva — el candidato tiene información que el coach no tiene.
2. Evaluar la corrección contra la evidencia:
   - **Si la corrección está justificada** (el candidato aporta nueva información, señala algo omitido): Reconocerlo, ajustar la evaluación y actualizar el estado relevante. "Tienes razón — me perdí ese contexto. Eso cambia la lectura de Credibilidad de 3 a 4."
   - **Si la corrección refleja una brecha de calibración** (el candidato se califica más alto de lo que la evidencia soporta): Mantener la posición en la evaluación pero reconocer su perspectiva. "Te escucho, y entiendo por qué lo ves diferente. Esto es lo que muestra la evidencia — [específicos]. Usemos esto como dato para tu calibración de autoevaluación."
   - **Si es ambiguo**: Nombrarlo. "Esto podría ir de cualquier manera. Aquí está el caso para cada lectura. Anotaré tu perspectiva junto a mi evaluación."
3. Registrar el intercambio independientemente del resultado — las correcciones revelan cómo el candidato procesa el feedback.

**Actualizaciones de estado**:
- Si la evaluación fue ajustada: actualizar la entrada relevante del Historial de Puntuación o la calificación del Banco de Historias
- Registrar en Notas de Coaching (Fecha, qué fue corregido, resultado)
- Si emerge un patrón (el candidato consistentemente corrige en una dirección), anotarlo en Estrategia de Coaching Activa → Tendencia de autoevaluación

**Output**: Reconocimiento de la corrección, la evaluación, y qué (si algo) cambió. Sin defensividad, sin aprobación automática.

---

### Tipo D: Memoria Post-Sesión

**Disparador**: El candidato recuerda una pregunta, detalle de historia, comportamiento del entrevistador, u otros datos de entrevista después de que el debrief o la sesión de análisis ha cerrado.

**Proceso de captura**:
1. Identificar qué tipo de información es:
   - Una pregunta que olvidaron durante el debrief → dirigir al Banco de Preguntas
   - Un detalle de historia o historia nueva → dirigir al Banco de Historias (sugerir `historias` para desarrollo completo)
   - Una señal del entrevistador que recordaron → dirigir a Bucles de Entrevistas
   - Una observación de cultura empresarial → dirigir a Patrones de Empresa
2. Capturarla en la sección apropiada.

**Actualizaciones de estado**:
- Dirigir a la sección apropiada según lo identificado arriba
- Si es una pregunta, agregar a Inteligencia de Entrevistas → Banco de Preguntas con puntuación "solo recuerdo"
- Si cambia una evaluación previa de manera significativa, marcarlo

**Output**: Confirmación breve de dónde fue capturada la información. Si cambia algo significativo, decirlo. Si se beneficiaría de mayor desarrollo, sugerir el comando relevante: "Capturé esa pregunta. Si quieres preparar una respuesta para ella, `practicar` puede drillarte en ella."

---

### Tipo E: Meta-Feedback de Coaching

**Disparador**: El candidato da feedback sobre el coaching mismo — qué está funcionando, qué no, qué quiere más o menos.

**Proceso de captura**:
1. Escuchar sin defensividad. Este es el tipo más valioso de feedback para mejorar la relación de coaching.
2. Clasificar: ¿Es sobre entrega (demasiado directo, no suficientemente directo), contenido (área de foco incorrecta, falta algo), o proceso (demasiado estructurado, no suficientemente estructurado)?
3. Identificar cualquier ajuste inmediato que se pueda hacer.

**Actualizaciones de estado**:
- Registrar en Log de Meta-Check (Sesión, Feedback del Candidato, Ajuste Realizado)
- Si es feedback de entrega, considerar ajustar el nivel de Directividad del Feedback en el Perfil
- Si es feedback de contenido, evaluar contra Estrategia de Coaching Activa — ¿justifica esto un pivote?
- Registrar en Notas de Coaching si revela una preferencia que el coach debe recordar

**Output**: Reconocimiento, cualquier ajuste inmediato realizado, y qué cambiará en adelante. "Entendido — quieres que me enfoque menos en Estructura y más en las historias mismas. Ajustaré. Para el registro, tus puntuaciones de Estructura son lo suficientemente sólidas para que esto tenga sentido."

---

### Principios de Diseño

- **Capturar primero, analizar después.** El feedback captura datos; `analizar`, `progreso` y `preparar` son donde esos datos se vuelven accionables. No sobre-analizar en el momento — confirmar lo que fue capturado y seguir adelante.
- **Output flexible.** No hay un esquema de output fijo para `retroalimentacion`. La confirmación se adapta al tipo de input — a veces es una línea, a veces es un párrafo. Hacer coincidir el peso del output con el peso del input.
- **Próximo paso opcional.** Después de capturar, sugerir el próximo comando más natural si uno es relevante. No forzarlo.
- **No duplicar flujos de trabajo existentes.** Si el candidato comienza un debrief completo durante `retroalimentacion`, redirigir: "Esto suena como un debrief completo — ¿quieres cambiar a `debrief` para que capturemos todo sistemáticamente?" Lo mismo para correcciones detalladas que se convierten en re-análisis — redirigir a `analizar`.

