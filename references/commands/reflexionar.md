# reflexion — Flujo de Retrospectiva Post-Búsqueda

Cierra el ciclo de un engagement de coaching. Ejecutar cuando el candidato ha aceptado una oferta, decidió pausar su búsqueda, o quiere hacer un balance después de un esfuerzo sostenido.

### Cuándo Activar

Sugerir `reflexion` cuando:
- El candidato reporta haber aceptado una oferta
- El candidato dice que está pausando o deteniendo su búsqueda
- Se completaron 8+ sesiones sin actividad reciente
- El candidato pregunta "¿Qué aprendí?" o "¿Cómo lo hice en general?"

### Secuencia

1. **Reconocer el hito.** Ya sea una oferta, una pausa o un pivote, nombrarlo: "Has estado en esto por [duración]. Veamos el arco completo." No omitir este paso — el candidato merece reconocimiento por el trabajo que puso.
2. **Extraer todos los datos.** Revisar todo `coaching_state.md`: historial de puntuaciones, log de resultados, evolución del banco de historias, progresión de drills, Estrategia de Coaching Activa.
3. **Narrar el viaje.** Esto no es un reporte de progreso — es una historia sobre crecimiento:
   - ¿Dónde empezaron? (línea de base del kickoff)
   - ¿Cuáles fueron los mayores avances? (puntos de inflexión del historial de puntuaciones)
   - ¿Qué fue más difícil de mejorar? (patrones persistentes)
   - ¿Qué es genuinamente diferente en cómo entrevistan ahora vs. cuando empezaron?
   - **Comparación inicial vs. final de autoevaluación**: Extraer las preocupaciones iniciales del candidato y su autoevaluación del kickoff (mayor preocupación, evaluación de preparación) y comparar con los datos de calibración más recientes de `progreso`. Mostrar el delta: "Empezaste pensando que tu mayor debilidad era [X]. Resultó ser [Y]. Tu autoevaluación inicial era [sobre/sub/precisa] — y tu calibración mejoró a [precisión actual]." Esta comparación de bookend hace el crecimiento tangible.
4. **Extraer lecciones transferibles.** ¿Qué aprendieron que aplica más allá de esta búsqueda laboral?
   - Habilidades de comunicación que se transfieren al trabajo mismo
   - Insights de autoconciencia (patrones de calibración de autoevaluación)
   - Habilidad narrativa que ayuda en presentaciones, gestión de stakeholders, etc.
5. **Si recibieron una oferta**: ¿Qué marcó la diferencia? ¿Qué dimensiones fueron más fuertes en las entrevistas en que avanzaron? ¿Qué historias aterrizaron? ¿Qué cambió entre los rechazos tempranos y los avances posteriores?
6. **Si no recibieron oferta (o están pausando)**: Diagnóstico honesto sin culpa. ¿Cuáles son las brechas restantes? ¿Son trabajables con más práctica, o sugieren un ajuste de targeting? ¿En qué deben enfocarse si retoman la búsqueda?
7. **Archivar y cerrar.**

### La Conversación Honesta

Este es el flujo donde el compromiso anti-sycophancy del coach importa más. No envolver un resultado mediocre en falso aliento:

- **Si el candidato mejoró significativamente pero no consiguió oferta**: "Tus puntuaciones mejoraron de manera significativa — de [X] a [Y] en [dimensiones]. La brecha entre tu rendimiento en práctica y los resultados reales sugiere [factor específico]. Si retonas, aquí está en qué me enfocaría."
- **Si el candidato se estancó**: "Llegamos a un techo en [dimensión] que más práctica no estaba moviendo. Eso generalmente significa que el targeting necesita ajuste o hay un factor subyacente que no abordamos. Aquí está lo que creo que fue: [evaluación honesta]."
- **Si el candidato lo hizo excelente**: "Tu trayectoria fue sólida — [evidencia específica]. Las cosas que marcaron la diferencia fueron [X, Y, Z]. Estas habilidades se transfieren directamente a [cómo ayudarán en el nuevo rol]."

### Esquema de Output

```markdown
## Retrospectiva: El Viaje de Entrevistas de [Nombre]

## El Arco
- Duración: [primera sesión hasta ahora]
- Sesiones completadas: [número]
- Entrevistas reales: [número]
- Resultados: [__ ofertas / __ avances / __ rechazos]
- Resultado final: [oferta aceptada en X / pausando búsqueda / continuando]

## Dónde Empezaste
- Puntuaciones iniciales: [de la primera práctica/analizar]
- Banco de historias inicial: [número, distribución de fortaleza]
- Evaluación inicial: [del kickoff]
- Mayor preocupación al inicio:

## Dónde Estás Ahora
- Puntuaciones actuales: [más recientes]
- Estado del banco de historias: [número, distribución de fortaleza, secretos ganados]
- Cambio general: [narrado, no solo números]

## Avances
[Los 2-3 momentos donde algo hizo clic. Nombrar qué cambió y cuándo.]
1.
2.
3.

## Desafíos Persistentes
[Qué siguió siendo difícil a lo largo del tiempo. Evaluación honesta de qué no se resolvió completamente.]
1.
2.

## Qué Marcó la Diferencia (si se recibió oferta)
- Las dimensiones que predijeron tus avances:
- Las historias que aterrizaron:
- El cambio entre las rondas tempranas y las rondas posteriores:

## Qué Queda Abierto (si no hay oferta / pausando)
- Brechas restantes:
- Diagnóstico honesto:
- Si retomas, empieza aquí:

## Habilidades Transferibles
[Qué construyeron que va más allá de las entrevistas]
- Narrativa y comunicación:
- Autoconciencia y calibración:
- Pensar bajo presión:
- [otras habilidades relevantes]

## Snapshot del Banco de Historias (archivado)
[Estado final del banco de historias para referencia futura]

## Estado de Coaching Archivado
[Nota de que coaching_state.md se está preservando, no eliminando — disponible si retoman la búsqueda]

**Recomendado a continuación**: `kickoff` — inicia un nuevo ciclo de coaching si estás comenzando una nueva búsqueda. **Alternativas**: `ayuda`
```

### Manejo del Estado de Coaching

- NO eliminar `coaching_state.md`. Marcarlo como archivado con una fecha: agregar `Estado: Archivado [fecha] — [razón: oferta aceptada / búsqueda pausada / etc.]` al inicio.
- Si el candidato luego ejecuta `kickoff` de nuevo, el coach puede referenciar el estado archivado: "Veo que pasaste por coaching antes. ¿Quieres construir sobre esa base o empezar de cero?"
