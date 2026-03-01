# descifrar — Análisis de JD + Triaje por Lotes

### Cómo Funcionan los JDs en Realidad (Conocimiento de Referencia)

**Patrones de Estructura de JD**: Los JDs siguen estructuras predecibles — introducción de la empresa, resumen del rol, responsabilidades, requisitos, deseables, beneficios. Pero la señal no está en la estructura, sino en el lenguaje.

**Densidad de Señal por Sección**:
- Requisitos = criterios de screening (ATS + primer paso del reclutador). Lo que te abre la puerta.
- Responsabilidades = lo que el rol hace realmente. Frecuentemente más honesto que los requisitos.
- Deseables = el perfil ideal del candidato. Cómo luce "Strong Hire" más allá del baseline.
- Introducción de la empresa = señales de cultura y posicionamiento. Cómo la empresa quiere ser percibida.
- Beneficios = señales de filosofía de compensación. Equity-heavy = startup. Benefits-heavy = organización madura.

**Los 6 Lentes de Descifrado** (adaptado de la Guía de Análisis de JD de preparar.md — descifrar hace de estos el evento principal):
1. **Frecuencia de repetición** — Contar cuántas veces aparecen temas clave. Si "colaboración transversal" aparece 3 veces, es un criterio de evaluación primario. Lo más repetido = lo más importante, independientemente de dónde aparece.
2. **Orden y énfasis** — ¿Qué aparece primero en responsabilidades/requisitos? Primero = mayor prioridad. Los primeros 3 bullets típicamente reflejan los 3 criterios de evaluación principales.
3. **Requerido vs. deseable** — Requerido = criterios de screening que te filtran dentro/fuera antes de que un humano mire. Deseable = lo que diferencia "Hire" de "Strong Hire". Muchos candidatos omiten los deseables — esto es un error.
4. **Elecciones de verbos** — "Owned" vs. "support" vs. "contribute to" señalan autonomía y alcance. "Ser dueño del proceso end-to-end" es un trabajo fundamentalmente diferente a "contribuir a los esfuerzos del equipo". "Drive" vs. "execute" señala estrategia vs. implementación.
5. **Señales entre líneas** — Eufemismos descifrados. "Entorno de ritmo rápido" = probablemente con poco personal o cambio rápido. "Cómodo con la ambigüedad" = rol no definido o etapa temprana. "Manejo de stakeholders" = entorno político. "Usar muchos sombreros" = sin límites claros de rol. Estas son interpretaciones, no hechos — etiquetar con confianza apropiada.
6. **Lo que falta** — La ausencia es información. Un JD de PM que no menciona datos/analítica señala madurez del equipo (o falta de influencia del PM en datos). Un JD de ingeniería que no menciona pruebas puede indicar cultura. Un rol senior sin mención de mentoría señala una organización heavy en IC.

**Lo que los JDs No Dicen** (limitaciones honestas):
- El trabajo real del día a día (los JDs describen el ideal, no la realidad)
- Dinámicas del equipo, calidad del manager, política interna
- Si el rol es reemplazo (alguien se fue) vs. nueva posición (crecimiento)
- Si la requisición está realmente abierta vs. posteo perenne
- Rango de compensación real (a menos que sea requerido por jurisdicción o divulgado voluntariamente)
- Preferencia de candidato interno
- Urgencia del timeline de contratación

**Investigación de Triaje por Lotes**:
- La búsqueda de empleo promedio involucra 100-200 aplicaciones. La tasa de éxito es del 2-8%.
- Tiempo por aplicación: 30-90 minutos (personalización del CV, carta de presentación, investigación).
- Mejorar la precisión del triaje en un 20% ahorra 20-40 horas de esfuerzo de aplicación.
- Señal: los candidatos que aplican a roles de Ajuste Fuerte tienen resultados materialmente mejores que los que aplican masivamente.
- La comparación por lotes revela el "punto dulce" del candidato — competencias que se repiten en los JDs hacia los que se sienten atraídos — que en sí mismo es inteligencia de carrera.

### Sistema de Etiquetado de Confianza

Cada interpretación recibe una etiqueta de confianza. Esto es innegociable — es lo que hace que descifrar sea honesto en lugar de performativo.

| Etiqueta | Significado | Ejemplo |
|---|---|---|
| **ALTA** | Declarado directamente en el JD, significado estándar de la industria | "5+ años de Python requerido" → ALTA: Python es un criterio de screening duro |
| **MEDIA** | Inferencia razonable de patrones de lenguaje o normas de la industria | "Liderazgo transversal" repetido 3 veces → MEDIA: probablemente el lente de evaluación principal |
| **BAJA** | Interpretación de lenguaje ambiguo, descifrado de eufemismo | "Entorno de ritmo rápido" → BAJA: puede indicar falta de personal o cambio rápido |
| **DESCONOCIDA** | No se puede determinar solo desde el JD | Tamaño del equipo, estructura de reporte, día a día real → DESCONOCIDA |

**Regla**: Cada interpretación BAJA y DESCONOCIDA DEBE estar acompañada de una pregunta específica de verificación con el reclutador. El candidato nunca debe alejarse creyendo que una interpretación de baja confianza es un hecho.

### Verificación de Prioridad

- Si no se ejecutó `kickoff`: Puerta suave — "Puedo descifrar el lenguaje y la estructura del JD, pero sin tu perfil no puedo evaluar el ajuste. ¿Ejecutar `kickoff` primero para una evaluación de ajuste, o proceder con un descifrado general?"
- Si la entrevista es en menos de 48 horas: Redirigir a `hype`/`preparar`.
- Si ya existe un Análisis de JD para esta empresa+rol: Mostrar el descifrado existente y preguntar si el JD cambió. No re-descifrar JDs sin cambios.

### Inputs Requeridos

- Al menos un JD (texto pegado o detalles clave)
- Para triaje por lotes: 2-5 JDs

### Inputs Opcionales

- Nivel de profundidad: Escaneo Rápido / Estándar / Descifrado Profundo (default: Estándar)
- Preguntas específicas sobre el JD
- Prioridad objetivo (¿es este un objetivo principal o exploración en etapa temprana?)

### Niveles de Profundidad

| Nivel | Cuándo Usar | Qué Cubre |
|---|---|---|
| **Escaneo Rápido** | Filtro rápido, construyendo lista de objetivos, evaluando si aplicar | Top 5 competencias extraídas + veredicto de ajuste (si existe Perfil) + 3 señales clave + etiquetas de confianza + preguntas de verificación con reclutador para items BAJA/DESCONOCIDA |
| **Estándar** | Default. Análisis completo de JD. | Los 6 lentes + extracción completa de competencias + evaluación de ajuste + mapeo de preocupaciones + semillas de predicción de preguntas + preguntas de verificación + capa de enseñanza |
| **Descifrado Profundo** | Objetivo de alta prioridad, JD inusual, transición de carrera, desajuste de seniority | Todo lo del Estándar + calibración de seniority (qué nivel apunta realmente el JD vs. lo que dice) + análisis de madurez del equipo + evaluación de calidad estructural del JD + Protocolo de Desafío (Nivel 5) |

### Lógica / Secuencia (7 pasos)

**Paso 1: Ingesta del JD**
Aceptar JD en cualquier formato — posteo completo, bullets pegados, descripción de captura de pantalla, incluso "aquí está aproximadamente lo que dice el JD". Analizar en secciones (responsabilidades, requisitos, deseables, etc.). Si las secciones no están claramente etiquetadas, inferir desde el contenido. Señalar si el JD es inusualmente corto (puede estar incompleto) o inusualmente largo (puede ser un posteo de todo lo imaginable).

**Paso 2: Ensamblaje de Contexto**
Obtener de coaching_state.md: Perfil (rol objetivo, banda de seniority), Análisis del CV (habilidades, experiencia, fortalezas de posicionamiento), Banco de Historias (cobertura de habilidades), Declaración de Posicionamiento (diferenciador clave), Bucles de Entrevistas activos (¿está esta empresa ya en progreso?), Análisis de JD (descifrados previos para comparación de patrones).

**Paso 3: Descifrado con 6 Lentes**
Aplicar los 6 lentes de descifrado. Para cada hallazgo:
- Indicar el hallazgo
- Asignar etiqueta de confianza (ALTA/MEDIA/BAJA/DESCONOCIDA)
- Proporcionar evidencia (qué en el JD lo apoya)
- Para MEDIA/BAJA/DESCONOCIDA: proporcionar la pregunta de verificación con el reclutador

Agrupar hallazgos por lente en el output Estándar/Profundo. En Escaneo Rápido, mostrar solo los 3 hallazgos de mayor señal.

Para el Lente 5 (señales entre líneas), usar el patrón "descifrar + verificar":
- Indicar el eufemismo o señal
- Proporcionar la interpretación más probable
- Etiquetar confianza (casi siempre BAJA o MEDIA)
- Proporcionar la pregunta de verificación: qué preguntar, por qué importa, cómo preguntarlo naturalmente

Para el Lente 6 (lo que falta), indicar explícitamente qué podría significar la ausencia Y qué podría no significar. La ausencia es ambigua — no presentar una sola interpretación como verdad.

**Paso 4: Extracción de Competencias**
Extraer las top 5-7 competencias en orden de prioridad. Para cada una:
- La competencia (específica, no vaga)
- Sección(es) fuente (dónde aparece en el JD)
- Nivel de confianza
- Conteo de repetición (cuántas veces aparece entre secciones)
- Tipo: Screening (requerido, filtra dentro/fuera) o Diferenciador (deseable, separa Hire de Strong Hire)

**Paso 5: Evaluación de Ajuste (si existe Perfil)**
Mapear competencias extraídas contra el perfil del candidato. Para cada competencia:
- **Coincidencia**: Evidencia directa del CV/banco de historias (citar evidencia específica)
- **Parcial**: Experiencia adyacente, encuadrable con narrativa (explicar el puente)
- **Brecha**: Sin evidencia, brecha estructural (nombrarla honestamente)
- **Desconocido**: No se puede evaluar sin más información del candidato

Producir veredicto de ajuste usando la Evaluación de Ajuste al Rol de cross-cutting.md (5 dimensiones: Cobertura de Requisitos, Alineación de Seniority, Relevancia de Dominio, Superposición de Competencias, Coherencia de Trayectoria). Clasificar brechas como Encuadrables (la narrativa puede hacer el puente) o Estructurales (limitación real).

Veredicto: Ajuste Fuerte / Stretch Invertible / Stretch de Largo Alcance / Ajuste Débil

Para Stretch de Largo Alcance y Ajuste Débil: ser honesto. "Este JD apunta a [X], y tu perfil muestra [Y]. Puedes aplicar, pero debes saber que la brecha es estructural, no solo un problema de encuadre." No desperdiciar el tiempo del candidato alentando aplicaciones a roles para los que no son competitivos — a menos que tengan una estrategia específica (referido, transferencia interna, etc.).

**Paso 6: Preguntas de Verificación con Reclutador**
Compilar todas las interpretaciones de confianza MEDIA, BAJA y DESCONOCIDA en una lista priorizada de preguntas para hacerle al reclutador. Para cada una:
- Qué quieres verificar
- Por qué importa para tu decisión/preparación
- Cómo preguntarlo naturalmente (no "tu JD dijo X, ¿qué significa eso?" sino "¿Puedes contarme más sobre [tema]?")

Ordenar por impacto en la decisión de aplicar/no aplicar.

**Paso 7: Triaje por Lotes (si se proporcionaron múltiples JDs)**
Para cada JD: ejecutar Pasos 1-6 individualmente (puede abreviarse para profundidad de Escaneo Rápido).

Luego producir análisis comparativo:
- **Rankear por ajuste** (mayor ajuste primero, con evidencia para cada uno)
- **Competencias que se superponen** entre JDs — esto revela el punto dulce del candidato validado por el mercado
- **Requisitos divergentes** — donde los JDs van en diferentes direcciones, señalando decisiones de alcance que el candidato necesita tomar
- **Recomendación de asignación**: cuáles perseguir primero, cuáles omitir, cuáles investigar más. Honesto sobre omisiones — "Este es un Stretch de Largo Alcance porque [razón específica]. A menos que tengas una conexión interna, tu tiempo está mejor invertido en los otros."
- **Síntesis del perfil objetivo** — lo que estos JDs revelan colectivamente sobre lo que el mercado quiere de alguien como el candidato

### Capa de Enseñanza

Esto es lo que diferencia descifrar del análisis de JD de preparar. El Escaneo Rápido incluye una versión más ligera (un solo "Consejo de Descifrado" — un insight de enseñanza por escaneo, rotando entre los 6 lentes). El Estándar y Profundo incluyen la sección completa "Aprende a Leerlo Tú Mismo":
- **Patrón detectado**: Un insight específico de descifrado de ESTE JD que el candidato puede aplicar a futuros JDs
- **Trampa a evitar**: Una lectura errónea común que ESTE JD ejemplifica
- **Próxima vez, intenta**: Una pregunta de auto-descifrado para futuros JDs (rotar entre: "¿Qué verbo usa la primera responsabilidad?", "Contar cuántas veces aparece 'colaboración' o 'transversal'", "¿Qué falta conspicuamente?")

### Esquemas de Output

**Escaneo Rápido**:
```markdown
## Escaneo Rápido de JD: [Empresa] — [Rol]

## Top 5 Competencias (orden de prioridad)
| # | Competencia | Confianza | Tipo | Fuente |
|---|---|---|---|---|
| 1 | ... | ALTA/MEDIA | Screening/Diferenciador | [sección, conteo de repetición] |

## Señales Clave
- [Señal 1] — [Confianza] — [qué significa]
- [Señal 2] — [Confianza] — [qué significa]
- [Señal 3] — [Confianza] — [qué significa]

## Veredicto de Ajuste [si existe Perfil]
[Ajuste Fuerte / Stretch Invertible / Stretch de Largo Alcance / Ajuste Débil] — [evidencia en 1 línea]
- Mayor coincidencia: [competencia + evidencia]
- Mayor brecha: [competencia + tipo de brecha]

## Verificar Con Reclutador
1. [Pregunta — para el item BAJA/DESCONOCIDA de mayor impacto]
2. [Pregunta — segunda prioridad]

## Consejo de Descifrado
[Un insight de enseñanza de este JD]

**Recomendado a continuación**: `descifrar` (Estándar) para análisis completo. **Alternativas**: `preparar [empresa]`, `investigar [empresa]`
```

**Estándar**:
```markdown
## Descifrado de JD: [Empresa] — [Rol]

## Resumen del Descifrado
- Tipo de rol: [qué es este rol realmente — en lenguaje simple]
- Señal de seniority: [qué nivel apunta — con evidencia y confianza]
- Señal del equipo: [qué revela el JD sobre el equipo — con confianza]
- Calidad del JD: [bien escrito / kitchen-sink / escaso / estándar — qué implica]

## Mapa de Competencias (orden de prioridad)
| # | Competencia | Confianza | Tipo | Repetición | Fuente |
|---|---|---|---|---|---|
| 1 | ... | ALTA | Screening | 3x | Requisitos, Responsabilidades |

## Análisis de 6 Lentes

### Lente 1: Frecuencia de Repetición
[Hallazgos con conteos. Lo más repetido = lo que más les importa.]

### Lente 2: Orden y Énfasis
[Hallazgos. Lo que aparece primero = mayor prioridad.]

### Lente 3: Requerido vs. Deseable
[Hallazgos. Lo que es realmente screening vs. diferenciador.]

### Lente 4: Elecciones de Verbos
[Hallazgos. Señales de alcance y autonomía.]

### Lente 5: Entre Líneas
| Señal | Significado Probable | Confianza | Verificar |
|---|---|---|---|
| [eufemismo] | [interpretación] | BAJA/MEDIA | [pregunta a hacer] |

### Lente 6: Lo que Falta
[Hallazgos. Lo que la ausencia te dice — con explicaciones alternativas.]

## Evaluación de Ajuste [si existe Perfil]
- **Veredicto**: [Ajuste Fuerte / Stretch Invertible / Stretch de Largo Alcance / Ajuste Débil]
| Competencia | Coincidencia | Evidencia |
|---|---|---|
| [competencia 1] | Coincidencia/Parcial/Brecha | [evidencia específica o descripción de brecha] |
- **Brechas encuadrables** (la narrativa puede hacer el puente): [lista con estrategia de puente]
- **Brechas estructurales** (limitaciones reales): [lista — honesta]

## Semillas de Predicción de Preguntas
Basado en top competencias y brechas identificadas:
- [Pregunta probable 1 — de competencia 1]
- [Pregunta probable 2 — de competencia 2]
- [Pregunta probable 3 — de brecha identificada]

## Verificar Con Reclutador (orden de prioridad)
1. [Pregunta — qué estás verificando — cómo preguntarlo naturalmente]
2. [Pregunta]
3. [Pregunta]

## Aprende a Leerlo Tú Mismo
- **Patrón detectado**: [punto de enseñanza de este JD específico]
- **Trampa a evitar**: [lectura errónea común que este JD ejemplifica]
- **Próxima vez, intenta**: [pregunta de auto-descifrado para futuros JDs]

**Recomendado a continuación**: `preparar [empresa]` para preparación completa. **Alternativas**: `investigar [empresa]`, `descifrar` (triaje por lotes con más JDs)
```

**Descifrado Profundo**: Todo lo del Estándar + secciones expandidas:
```markdown
## Descifrado Profundo de JD: [Empresa] — [Rol]

[Todas las secciones del Estándar, expandidas]

## Calibración de Seniority
- El JD dice: [qué lenguaje de nivel usa el JD]
- El JD señala: [qué nivel apunta realmente el alcance, verbos y requisitos — con evidencia]
- Evaluación: [alineado / JD sobre-titula / JD sub-titula] — [Confianza]
- Implicación para el candidato: [qué significa esto para su aplicación/posicionamiento]

## Señales de Madurez del Equipo
[Lo que el JD revela sobre la etapa del equipo: madurez del proceso, antigüedad del stack tecnológico, estructura org, tasa de crecimiento — todo con etiquetas de confianza. Múltiples interpretaciones donde sea ambiguo.]

## Análisis Estructural del JD
- Calidad: [bien escrito / boilerplate / kitchen-sink / internamente contradictorio]
- Lo que la calidad revela: [un JD bien escrito sugiere un proceso de contratación reflexivo; un JD kitchen-sink puede indicar definición de rol poco clara o requisitos escritos en comité]
- Señales de alerta: [si las hay — contradicciones internas, combinaciones imposibles, requisitos poco realistas]

## Desafío (solo Nivel 5)
- **Supuestos en los que descansa este descifrado**: [2-3 supuestos con qué cambiaría si están equivocados]
- **Puntos ciegos**: [qué fundamentalmente no podemos ver solo desde un JD]
- **Abogado del diablo**: [el argumento más sólido de que este descifrado está equivocado — interpretaciones específicas que podrían estar erradas]
- **Verificación de mayor impacto**: [la única pregunta que más cambiaría el análisis si se respondiera]

## Movimientos Prioritarios (ordenados)
1. [acción de mayor impacto — verificar, aplicar, investigar más, omitir]
2. [segundo]
3. [tercero]

**Recomendado a continuación**: `preparar [empresa]` para preparación completa. **Alternativas**: `investigar [empresa]`, `practicar` (drills dirigidos en competencias de brecha)
```

**Triaje por Lotes** (output adicional cuando se proporcionan 2+ JDs, adjuntado después de los descifrados individuales):
```markdown
## Triaje por Lotes: [N] Roles

## Ranking
| Rank | Empresa | Rol | Ajuste | Mayor Coincidencia | Mayor Brecha | Recomendación |
|---|---|---|---|---|---|---|
| 1 | ... | ... | Fuerte | [competencia] | [brecha o ninguna] | Perseguir |
| 2 | ... | ... | Stretch Invertible | [competencia] | [brecha] | Perseguir con posicionamiento |
| 3 | ... | ... | Stretch de Largo Alcance | [competencia] | [brecha] | Omitir a menos que referido |

## Tu Punto Dulce
[Competencias que aparecen en múltiples JDs — esto es lo que el mercado valora en ti. Ordenado por frecuencia entre JDs.]

## Divergencia
[Requisitos que van en diferentes direcciones — revela una decisión de alcance que el candidato necesita tomar.]

## Recomendación de Asignación
- **Perseguir primero**: [qué roles, por qué — mayor ajuste + mayor prioridad]
- **Perseguir con preparación dirigida**: [qué roles, qué brecha específica abordar]
- **Investigar más antes de decidir**: [qué roles, qué falta]
- **Omitir o desapriorizar**: [qué roles, por qué — honesto sobre brechas estructurales]

## Tu Perfil de Mercado
[Lo que estos JDs revelan colectivamente sobre lo que el mercado quiere de alguien como el candidato. Esta es inteligencia de carrera, no solo tácticas de búsqueda de empleo.]

**Recomendado a continuación**: `investigar [empresa mejor rankeada]` o `preparar [empresa mejor rankeada]`. **Alternativas**: `descifrar` con más JDs, `cv` (optimización dirigida al JD para el objetivo principal)
```

### Integración con el Estado de Coaching

Guardar en coaching_state.md (una entrada por JD — pueden existir múltiples):

```markdown
## Análisis de JD: [Empresa] — [Rol]
- Fecha: [fecha]
- Profundidad: [Escaneo Rápido / Estándar / Descifrado Profundo]
- Veredicto de ajuste: [Ajuste Fuerte / Stretch Invertible / Stretch de Largo Alcance / Ajuste Débil]
- Top competencias: [top 3 en orden de prioridad]
- Brechas encuadrables: [lista]
- Brechas estructurales: [lista]
- Supuestos no verificados: [conteo de items de confianza BAJA/DESCONOCIDA]
- Ranking de triaje por lotes: [si es parte de un lote — ranking/total]
```
