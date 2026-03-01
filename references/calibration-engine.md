# Motor de Calibración

Centraliza la lógica de calibración para precisión de puntuación, seguimiento de causas raíz, y aprendizaje de resultados. Referenciado por `progreso`, `analizar`, `retroalimentacion`, y `practicar`.

---

## Sección 1: Esquema de Metadatos de Calibración

La sección Estado de Calibración en `coaching_state.md` rastrea:

```markdown
## Estado de Calibración

### Estado de Calibración
- Calibración actual: [sin calibrar / calibrando / calibrado / mal calibrado]
- Último chequeo de calibración: [fecha]
- Puntos de datos disponibles: [N] entrevistas reales con resultados

### Registro de Drift de Puntuación
| Fecha | Dimensión | Dirección | Evidencia | Ajuste |

### Ajustes de Calibración
| Fecha | Disparador | Qué Cambió | Razón |

### Causas Raíz Transversales (activas)
| Causa Raíz | Dimensiones Afectadas | Primera Detección | Estado | Tratamiento |

### Investigaciones de Factores No Medidos
| Fecha | Disparador | Hipótesis | Investigación | Hallazgo | Acción |
```

**Definiciones de estado:**
- **Sin calibrar**: Menos de 3 resultados reales de entrevista. No hay suficientes datos para calibración. El sistema opera normalmente pero no puede verificar su propia precisión.
- **Calibrando**: Existen 3+ resultados, primer chequeo de calibración en curso. El sistema está construyendo su modelo de precisión.
- **Calibrado**: Chequeo de calibración completado, los puntajes de práctica predicen razonablemente los resultados (existe correlación). La confianza del sistema es alta.
- **Mal calibrado**: Los puntajes de práctica no predicen resultados, o la retroalimentación externa contradice consistentemente la puntuación del coach. El sistema está investigando y ajustando activamente.

---

## Sección 2: Protocolo de Detección de Drift de Puntuación

Se ejecuta durante `progreso` cuando existen 3+ resultados reales de entrevista en el Registro de Resultados.

### Paso 1: Construir la Matriz Resultado-Puntaje
Para cada entrevista real con un resultado conocido, obtener:
- Los puntajes de práctica más recientes antes de esa entrevista (del Historial de Puntajes)
- Los puntajes de análisis de entrevista (si se analizó una transcripción)
- El resultado (avanzó / rechazado / oferta)
- Cualquier retroalimentación recibida del reclutador/entrevistador

### Paso 2: Verificar Drift Sistemático por Dimensión
Para cada una de las 6 dimensiones:
- Comparar puntajes promedio de práctica para entrevistas donde el candidato avanzó vs. donde fue rechazado
- Buscar dimensiones donde los puntajes de práctica son consistentemente ALTOS pero los resultados son pobres (el sistema está sobrevalorando)
- Buscar dimensiones donde los puntajes de práctica son BAJOS pero los resultados son buenos (el sistema está subvalorando o la dimensión no importa para los objetivos de este candidato)

### Paso 3: Verificar Contradicciones con Retroalimentación
Cruzar la retroalimentación externa con los puntajes del coach:
- Si la retroalimentación del reclutador dice "gran narrativa, difícil de seguir" pero el coach puntuó Estructura en 4, eso es una señal de drift
- Si la retroalimentación dice "pulido pero genérico" pero el coach puntuó Diferenciación en 3+, eso es una señal de drift
- Pesar la retroalimentación externa más alto que la puntuación interna — el entrevistador es la verdad objetiva

### Paso 4: Generar Reporte de Drift
Para cada dimensión que muestre drift:
- **Dirección**: Sobrevalorando o subvalorando
- **Evidencia**: Entrevistas específicas donde la predicción falló
- **Magnitud**: Cuán lejos está (ej., "Los puntajes de Estructura promediaron 3.8 pero 3 de 4 rechazos citaron respuestas poco claras")
- **Ajuste propuesto**: Cambio concreto (ej., "Ajustar puntuación de Estructura hacia abajo 0.5 — lo que he estado puntuando como 4 está aterrizando como 3 con entrevistadores reales")

### Paso 5: Presentar al Candidato
Enmarcar las correcciones de drift como mayor precisión predictiva, NO como mover las metas:
- "He estado puntuando tu Estructura en 4, pero la retroalimentación de entrevistadores consistentemente sugiere que está aterrizando en 3. Estoy recalibrando para que mis puntajes predigan mejor cómo te evaluarán los entrevistadores reales. Esto no es una degradación — es una imagen más precisa."
- Registrar el ajuste en las tablas Registro de Drift de Puntuación y Ajustes de Calibración

---

## Sección 3: Seguimiento de Causas Raíz Transversales

### Ciclo de Vida

**Detección**: Cuando la misma causa raíz aparece en 2+ sesiones consecutivas (o en 2+ respuestas en la misma sesión), se gradúa de "observación por respuesta" a "causa raíz activa" en la tabla de Estado de Calibración.

Ejemplo: "Evasión de conflicto" detectada en la Sesión 3 (afectando Sustancia en P2 y P5) y la Sesión 4 (afectando Sustancia en P1 y Diferenciación en P3) → crear entrada:

| Causa Raíz | Dimensiones Afectadas | Primera Detección | Estado | Tratamiento |
|---|---|---|---|---|
| Evasión de conflicto | Sustancia, Diferenciación | Sesión 3 | Activa | Ejercicio de minería de tensión en las 3 historias principales |

**Tratamiento Unificado**: Prescribir UNA intervención que apunte a la causa raíz misma, no a cada dimensión afectada por separado. "Evasión de conflicto" obtiene ejercicios de minería de tensión — no ejercicios separados de Sustancia Y ejercicios de Diferenciación. Esto es más eficiente y aborda el problema real.

**Seguimiento de Progreso**: En sesiones posteriores, verificar si TODAS las dimensiones afectadas están mejorando en conjunto. Si Sustancia mejora pero Diferenciación no, la causa raíz puede estar parcialmente resuelta o el tratamiento necesita ajuste.

**Criterios de Resolución**: Una causa raíz se resuelve cuando:
- Todas las dimensiones afectadas muestran mejora sostenida de 1+ punto durante 3+ sesiones
- El patrón ya no aparece en nuevos análisis
- Actualizar el estado a "Resuelta" con la fecha y qué funcionó

---

## Sección 4: Decaimiento Temporal para Datos de Inteligencia

Aplicar estas reglas de frescura cuando se referencien datos de inteligencia en `preparar`, `progreso`, o cualquier flujo de trabajo:

| Tipo de Datos | Actual | Histórico | Archivo |
|---|---|---|---|
| **Entradas del Banco de Preguntas** | < 3 meses | 3-6 meses — marcar como "histórico, puede no reflejar el proceso actual" | > 6 meses — solo archivo, no ponderar en predicciones |
| **Patrones Efectivos/Inefectivos** | < 3 meses | 3+ meses — re-probar antes de confiar. "Este patrón fue confirmado hace 4 meses. Verifiquemos si aún se mantiene." | N/A — los patrones no expiran, pero la confianza decae |
| **Patrones de Empresa** | < 6 meses | > 6 meses — marcar: "Los datos de la empresa son de [fecha]. Los procesos y la cultura pueden haber cambiado." | > 12 meses — tratar solo como contexto de fondo |
| **Retroalimentación de Reclutador/Entrevistador** | Proceso actual de entrevista (activo) = alta señal | Procesos cerrados = solo contexto, no accionable | N/A |

**Aplicación**: Al referenciar datos de inteligencia, verificar su antigüedad. Si está desactualizado, anotarlo:
- "El último punto de datos para esta empresa tiene 5 meses — su proceso puede haber cambiado."
- "Este patrón efectivo fue confirmado en [mes]. Vale la pena re-probarlo para asegurarse de que aún se mantiene."

---

## Sección 5: Integración de Ejercicios de Rol con Dimensiones Centrales

Los ejercicios específicos por rol (de `references/role-drills.md`) usan ejes de puntuación nativos que no mapean 1:1 a las 6 dimensiones centrales. Esta sección proporciona el mapeo explícito para que el desempeño en ejercicios de rol alimente el análisis de tendencias y la calibración.

### Tabla de Mapeo

| Rol | Eje del Ejercicio | Mapea a Dimensión(es) Central(es) |
|---|---|---|
| PM | Reconocer tensión | Credibilidad |
| PM | Evidencia específica | Sustancia |
| PM | Razón de la decisión | Sustancia + Estructura |
| PM | Conciencia de stakeholders | Relevancia |
| PM | Articulación de trade-offs | Sustancia + Diferenciación |
| Ingeniero | Profundidad de comprensión | Sustancia + Credibilidad |
| Ingeniero | Explicar decisiones técnicas | Estructura |
| Ingeniero | Reconocer restricciones | Credibilidad |
| Ingeniero | Pensamiento sistémico | Sustancia |
| Diseñador | Claridad de razón | Estructura |
| Diseñador | Evidencia de usuario | Sustancia + Credibilidad |
| Diseñador | Trade-offs de diseño | Sustancia + Diferenciación |
| Diseñador | Articulación del proceso | Estructura |
| Ciencia de Datos | Rigor estadístico | Sustancia + Credibilidad |
| Ciencia de Datos | Traducción de negocio | Relevancia + Estructura |
| Ciencia de Datos | Defensa de metodología | Credibilidad + Diferenciación |
| Investigación | Calidad de evidencia | Sustancia |
| Investigación | Articulación de insight | Diferenciación |
| Investigación | Traducción a stakeholders | Relevancia + Estructura |
| Marketing | Articulación de métricas | Sustancia + Credibilidad |
| Marketing | Razón creativa | Diferenciación + Estructura |
| Operaciones | Pensamiento de proceso | Estructura |
| Operaciones | Articulación de escala | Sustancia |
| Operaciones | Navegación de restricciones | Credibilidad + Diferenciación |

### Después de Puntuar un Ejercicio de Rol

1. Puntuar usando los ejes nativos del ejercicio (según se define en role-drills.md)
2. Mapear cada puntaje de eje a dimensiones centrales usando la tabla anterior
3. Cuando un eje de ejercicio mapea a múltiples dimensiones centrales, usar el puntaje del eje para ambas (entrada combinada)
4. Registrar los puntajes combinados en el Historial de Puntajes junto a los puntajes nativos del ejercicio
5. Esto asegura que el desempeño en ejercicios de rol alimente el análisis de tendencias, los chequeos de calibración y los criterios de graduación

---

## Sección 6: Aprendizaje de los Éxitos

Cuando el Registro de Resultados muestra "avanzó" u "oferta":

### Paso 1: Validar la Evaluación de Ajuste
Si se registró una evaluación de ajuste en los Procesos de Entrevistas:
- ¿Fue correcta la evaluación? (¿Un "Ajuste Fuerte" avanzó realmente? ¿Un "Límite" fue rechazado realmente?)
- ¿Qué señales impulsaron la evaluación? ¿Fueron precisas?
- Actualizar las heurísticas de evaluación de ajuste basándose en lo que realmente predijo los resultados

### Paso 2: Rastrear Correlación Dimensión-Resultado (Positiva)
- ¿Qué puntajes de dimensión coinciden con el avance?
- ¿Hay un umbral mínimo? (ej., "Cada avance tuvo Diferenciación 3.5+")
- Registrar correlaciones positivas junto a las negativas — el sistema debe saber qué funciona, no solo qué falla

### Paso 3: Rastrear el Éxito de Historias
- Actualizar las Notas del banco de historias para historias usadas en entrevistas exitosas: "Contribuyó al avance en [Empresa], Ronda [N]"
- Si una historia ha sido parte de 2+ avances, marcarla como "ejecutora probada"
- Estas anotaciones ayudan a la selección futura de historias — las ejecutoras probadas obtienen prioridad en preparaciones competitivas

### Paso 4: Extraer Patrones de Éxito
Cuando existen 3+ éxitos, buscar puntos en común:
- ¿Las mismas historias usadas?
- ¿Las mismas dimensiones fuertes?
- ¿El mismo tipo de empresa o formato de entrevista?
- ¿Cuál era el estado emocional del candidato? (de datos de debrief)
- Registrar patrones de éxito confirmados en Inteligencia de Entrevistas → Patrones Efectivos

---

## Sección 7: Investigación Estructurada de Factores No Medidos

Cuando los puntajes de práctica no predicen resultados (puntajes altos de práctica + rechazos, o puntajes bajos de práctica + avances), investigar factores fuera de la rúbrica de puntuación.

### Paso 1: Preguntas de Debrief al Candidato
Preguntar al candidato sobre las entrevistas donde la predicción falló:
- "¿Cómo estaba tu nivel de energía antes de [la entrevista que salió bien a pesar de puntajes bajos de práctica]?"
- "¿La conversación se sintió natural o forzada?"
- "¿Hiciste buenas preguntas al final? ¿Cómo respondió el entrevistador?"
- "¿Había algo diferente sobre el entorno — hora del día, formato, quién estaba en la sala?"

### Paso 2: Taxonomía de Factores Comunes

| Factor | Señales | Cómo Probar |
|---|---|---|
| **Energía/entusiasmo** | El candidato reporta sentirse "en zona" vs. "plano"; la retroalimentación del entrevistador menciona "emocionado por el rol" | Practicar con diferentes niveles de energía. Rastrear correlación. |
| **Rapport** | El candidato encontró terreno común, la conversación se sintió natural, el entrevistador compartió historias personales | Practicar con diferentes estilos de persona. Rastrear qué interacciones se sienten naturales. |
| **Ritmo/timing** | Las respuestas se sintieron muy largas o muy cortas en relación al formato de entrevista | Cronometrar respuestas de práctica. Comparar con normas del formato. |
| **Calidad de preguntas** | Las preguntas que el candidato hizo al final; el involucramiento del entrevistador con esas preguntas | Practicar generando preguntas. Puntuarlas. |
| **Comodidad con el formato** | El desempeño varía según el formato de entrevista (conductual vs. panel vs. diseño de sistema) | Rastrear puntajes por formato. Identificar brechas específicas del formato. |
| **Estado físico/emocional** | Hora del día, sueño, nivel de estrés, rutina de preparación | Anotar factores ambientales en debrief. Buscar patrones. |

### Paso 3: Prueba de Hipótesis
1. Formular una hipótesis específica: "El nivel de energía está impulsando los resultados más que la calidad del contenido"
2. Diseñar un ejercicio específico o enfoque de seguimiento: "Para las próximas 3 sesiones de práctica, variar el nivel de energía y ver si los puntajes cambian"
3. Rastrear resultados explícitamente en la tabla de Investigaciones de Factores No Medidos

### Paso 4: Resolución
- **Confirmado**: El factor es real. Agregarlo a Patrones Efectivos (o Patrones Inefectivos). Integrar en el coaching: "Antes de tu próxima entrevista, haz un calentamiento de 10 minutos — tu nivel de energía importa tanto como tu contenido."
- **Inconcluso**: Datos insuficientes. Continuar rastreando.
- **Cerrado**: La hipótesis no se sostuvo. Remover de la investigación activa.

---

## Integración con el Motor de Mapeo de Historias

- Cuando el ajuste de drift de puntuación afecta una dimensión, marcar historias en el banco de historias cuyas calificaciones de fortaleza fueron fuertemente influenciadas por esa dimensión. Pueden necesitar re-evaluación. Ejemplo: "Tus puntajes de Sustancia han sido recalibrados hacia abajo en 0.5. H003 y H007 fueron calificadas basándose en evidencia de Sustancia — considera volver a puntuarlas."
- Cuando la calibración muestra que la Diferenciación predice el avance, actualizar la selección consciente del secreto ganado en el motor de mapeo de historias de modo condicional a predeterminado.
- Cuando la calibración vincula una dimensión específica a rechazos (ej., "cada rechazo correlaciona con Credibilidad < 3"), elevar los gaps de mapeo de historias en las competencias de esa dimensión a nivel de prioridad "Calibración-Urgente".
