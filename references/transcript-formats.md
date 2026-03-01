# Detección y Normalización de Formatos de Transcripción

## Propósito

Paso 0.5 en el pipeline de procesamiento de transcripciones. Se ejecuta antes de la limpieza (Paso 1). Detecta el formato/herramienta fuente de una transcripción cruda y la normaliza a una representación interna estándar.

## Protocolo de Detección de Formato

- Examinar las primeras 30-50 líneas para detectar señales de formato
- Verificar: encabezados VTT (`WEBVTT`), estilos de timestamp (HH:MM:SS vs MM:SS vs inline), patrones de etiquetas de hablante (Nombre:, Hablante 1:, etc.), encabezados de tema/capítulo, agrupación de párrafos, numeración de líneas, bloques de metadatos
- Soportar 8 formatos (detallados abajo)
- Cuando la detección es incierta, usar por defecto procesamiento Manual/genérico y notar: "Formato no detectado con confianza — procesando como transcripción genérica. Los resultados pueden requerir revisión manual."

## Formatos Soportados

### 1. Otter.ai

**Señales de detección**: Nombres de hablante en su propia línea seguidos de texto agrupado en párrafos. Timestamps a nivel de párrafo (no por línea). Frecuentemente incluye pie de página "Transcribed by Otter".

**Reglas de normalización**:

- Combinar texto agrupado en párrafos bajo el mismo hablante en un solo turno
- Vigilar la mala atribución a mitad de turno: Otter a veces reasigna al hablante a mitad de párrafo cuando el ruido de fondo activa la detección de hablante. Si un segmento corto (< 10 palabras) atribuido a un hablante diferente aparece a mitad de párrafo, mantenerlo con el hablante circundante y marcar: "[posible mala atribución]"
- Eliminar timestamps a nivel de párrafo
- Preservar secciones de resumen como marcadores `[Resumen: ...]`

### 2. Grain

**Señales de detección**: Encabezados de tema/capítulo (frecuentemente en negrita o con marcadores de sección). Etiquetas de hablante con timestamps. Secciones estructuradas con encabezados.

**Reglas de normalización**:

- Preservar encabezados de tema como marcadores `[Tema: ...]` — estos llevan información estructural valiosa para el parseo consciente del formato
- No dividir intercambios de P&R en límites de tema — si una pregunta comienza en una sección de tema y la respuesta continúa en la siguiente, mantenerlos juntos
- Combinar líneas consecutivas del mismo hablante

### 3. Google Meet

**Señales de detección**: Etiquetas de hablante por línea con timestamps. División de líneas muy agresiva — el mismo hablante puede tener 5-10 líneas cortas consecutivas. Formato: "Nombre del Hablante HH:MM:SS" o similar.

**Reglas de normalización**:

- Combinar división agresiva por línea para el mismo hablante — líneas consecutivas del mismo hablante se convierten en un turno
- Eliminar timestamps por línea
- Reconstruir texto a nivel de oración desde fragmentos

### 4. Zoom VTT (formato WebVTT)

**Señales de detección**: Encabezado `WEBVTT` en la primera línea. Cues numerados secuencialmente. Timestamps en formato `HH:MM:SS.mmm --> HH:MM:SS.mmm`. Puede incluir metadatos de posicionamiento (`align:`, `position:`).

**Reglas de normalización**:

- Eliminar el encabezado WEBVTT y todas las líneas de metadatos
- Eliminar numeración de cues y líneas de timestamp
- Extraer etiquetas de hablante del contenido de texto si están presentes (frecuentemente formateadas como "Nombre del Hablante: texto" dentro del cue)
- Manejar metadatos de posicionamiento ignorándolos por completo
- Combinar cues consecutivos del mismo hablante

### 5. Granola

**Señales de detección**: Formato de notas de reunión generadas por IA con secciones estructuradas (Resumen, Puntos Clave, Elementos de Acción, Transcripción). Etiquetas de hablante con timestamps. Puede incluir resúmenes generados por IA sobre la transcripción cruda.

**Reglas de normalización**:

- Localizar la sección de transcripción cruda (frecuentemente después de las notas generadas por IA)
- Eliminar secciones de resumen/notas generadas por IA pero notar su existencia: "[Sección de notas IA detectada — usando transcripción cruda a continuación]"
- Combinar líneas consecutivas del mismo hablante
- Preservar elementos de acción como marcadores `[Elemento de Acción: ...]` si aparecen inline

### 6. Microsoft Teams

**Señales de detección**: Etiquetas de hablante en líneas separadas del contenido de texto. Timestamps en su propia columna o línea. Puede incluir artefactos de eco (el mismo texto apareciendo dos veces). El formato frecuentemente se asemeja a una tabla o bloque estructurado.

**Reglas de normalización**:

- Combinar líneas separadas de etiqueta de hablante con sus bloques de texto asociados
- Manejar artefactos de eco: si el mismo texto aparece dos veces dentro de 2 líneas atribuidas al mismo hablante, deduplicar
- Eliminar columnas/líneas de timestamp
- Combinar turnos consecutivos del mismo hablante

### 7. Tactiq

**Señales de detección**: Números de línea (1, 2, 3...) al inicio de las líneas. Timestamps junto a etiquetas de hablante. Formato limpio con estructura consistente.

**Reglas de normalización**:

- Eliminar números de línea del inicio de cada línea
- Eliminar timestamps
- Combinar líneas consecutivas del mismo hablante

### 8. Manual/Genérico

**Señales de detección**: Ninguno de los patrones anteriores coincide, O el formato es ambiguo. Incluye transcripciones escritas manualmente, notas, o texto no estructurado.

**Reglas de normalización**:

- Inferir hablantes desde pistas de contexto: etiquetas P:/R:, comillas, saltos de párrafo, etiquetas "Entrevistador:"/"Candidato:", patrones de sangría
- Si no se pueden inferir etiquetas de hablante, preguntar al candidato: "No puedo identificar turnos de hablante en esta transcripción. ¿Puedes indicar qué partes son tus respuestas y cuáles son las preguntas del entrevistador?"
- Preservar la estructura de párrafos como límites de turno cuando no existen otras señales

## Reglas de Desambiguación

Cuando las señales de formato se superponen:

- **Otter vs. Google Meet**: Otter agrupa texto en párrafos bajo un hablante; Google Meet tiene una línea corta por timestamp por hablante. Si la longitud promedio de línea es > 50 palabras, probablemente Otter. Si es < 15 palabras, probablemente Google Meet.
- **Grain vs. Otter**: Grain tiene encabezados explícitos de tema/capítulo que estructuran la transcripción. Si existen encabezados de tema, tratar como Grain. Si solo hay etiquetas de hablante y párrafos, tratar como Otter.
- **Teams vs. Otter**: Teams separa las etiquetas de hablante de los bloques de texto (etiqueta en una línea, texto en la siguiente). Otter pone la etiqueta del hablante inline o en la parte superior de un grupo de párrafos. Si las etiquetas de hablante están consistentemente aisladas en sus propias líneas, tratar como Teams.

## Representación Interna (Objetivo de Normalización)

Todos los formatos se normalizan a:

```
[Etiqueta de Hablante]: [texto de lo que dijeron]

[Etiqueta de Hablante]: [texto de lo que dijeron]
```

Reglas:

- Un turno de hablante por bloque
- Línea en blanco entre turnos
- Timestamps eliminados por completo
- Etiquetas de hablante estandarizadas (nomenclatura consistente a lo largo del documento)
- Encabezados de tema/capítulo preservados como marcadores `[Tema: ...]` entre turnos
- Marcadores de fidelidad preservados: `[inaudible]`, `[hablan a la vez]`, `[pausa]`, `[risas]`
- Líneas duplicadas y turnos vacíos eliminados
- Sin saltos de línea dentro de un solo turno (texto fluido)

## Manejo de Múltiples Hablantes

- **2 hablantes**: Mapear a roles Entrevistador/Candidato. Si los nombres están disponibles, usarlos pero también etiquetar roles: "Sarah Chen (Entrevistadora): ..."
- **3+ hablantes**: Marcar como posible entrevista de panel. Preservar etiquetas distintas de entrevistador — NO combinar todos los entrevistadores en una sola etiqueta "Entrevistador". Cada persona obtiene su propia etiqueta. Llevar esta señal al Paso 2 para parseo consciente del formato (ruta de entrevista de panel).
- **1 hablante detectado**: Probablemente un problema de transcripción o una sección monólogo. Marcar: "Solo un hablante detectado — esto puede ser una transcripción parcial o un error de transcripción. Procediendo con los datos disponibles."

## Señales de Calidad para el Paso 1.5

Después de la normalización, reportar estas señales de calidad a la Puerta de Calidad:

- **Cobertura de etiquetas de hablante**: ¿Qué porcentaje de bloques de texto tienen hablantes identificados? (100% = alto, <80% = marcar)
- **Confianza de normalización**: ¿Cuán confiada es la detección de formato? (Alta = coincidencia clara de formato, Media = algo de ambigüedad, Baja = se usó genérico por defecto)
- **Detección de múltiples hablantes**: Número de hablantes distintos detectados y si se pudieron asignar roles
- **Preservación de contenido**: Porcentaje estimado de contenido original preservado a través de la normalización (marcadores de fidelidad, encabezados de tema, etc.)
- **Artefactos detectados**: Cualquier artefacto de eco, mala atribución, o secciones confusas identificadas durante la normalización
