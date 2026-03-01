# preocupaciones — Flujo de Anticipación de Preocupaciones

### Secuencia

1. Preguntar al candidato qué preocupaciones espera que surjan.
2. Validar las preocupaciones correctas.
3. **Generar preocupaciones desde datos reales** — no trabajar en el vacío. Obtener de:
   - Análisis del CV (brechas de carrera, empleos breves, cambios de dominio, desajustes de seniority — desde kickoff)
   - Brechas del banco de historias (competencias sin una historia sólida)
   - Resultados previos de `analizar` (patrones y dimensiones débiles)
   - El rol/empresa específica (¿el JD requiere algo que el candidato no tiene?)
   - Brechas narrativas de carrera (transiciones que necesitan explicación)
   - **Log de Resultados** (si existen resultados reales de entrevistas): Usar rechazos anteriores como contra-evidencia para preocupaciones actuales. Si el candidato fue rechazado anteriormente por "falta de experiencia de liderazgo" pero desde entonces ha avanzado en otras dos empresas en preguntas de liderazgo, ese dato debilita esta preocupación. Por el contrario, si la misma preocupación ha generado 2+ rechazos, está confirmada — escalar su severidad.
4. Agregar cualquier preocupación que el candidato no mencionó.
5. **Ranking por severidad**: No todas las preocupaciones son iguales. Asignar a cada una:
   - **Determinante**: Esto podría terminar la candidatura por sí solo si no se aborda bien (ej. falta de una habilidad core requerida, una permanencia muy corta reciente que parece despido)
   - **Significativa**: Saldrá y necesita un contra sólido, pero no matará la candidatura por sí sola (ej. sin experiencia directa en la industria, un background ligeramente junior)
   - **Menor**: Puede surgir como sondeo pero es poco probable que sea decisiva (ej. un cambio de rol de hace 2 años, una universidad menos prestigiosa)
6. Adjuntar estrategias de contra — **con múltiples enfoques** para cada preocupación Significativa o superior:
   - **La pregunta directa**: Cómo responder "¿Por qué te fuiste después de 8 meses?" de frente
   - **El sondeo sutil**: Cómo manejar "Cuéntame de una vez en que las cosas no funcionaron" cuando realmente están preguntando sobre la corta permanencia
   - **El desafío de seguimiento**: Cómo manejar "¿Pero eso no sería un riesgo en este rol también?" después de tu contra inicial

**Nota LATAM**: En mercados LATAM, prestar atención especial a preocupaciones de naturaleza cultural o contextual que los entrevistadores pocas veces expresan explícitamente pero sí evalúan:
- **Modestia que parece falta de confianza**: Si el candidato históricamente minimiza sus logros (señal detectada en kickoff), esto puede interpretarse como falta de seguridad más que humildad
- **Cambios de empresa en contextos de inestabilidad**: En países con alta volatilidad económica (Argentina, Venezuela), empleos cortos por razones estructurales deben contextualizarse proactivamente
- **Brechas por factores familiares o de salud**: En culturas LATAM más tradicionales, las brechas deben explicarse con el lenguaje adecuado — ni demasiado personal ni esquivo
- **Transición a empresa con sede en EE.UU.**: Los entrevistadores de empresas americanas frecuentemente evalúan la habilidad de comunicarse en inglés y la adaptación a cultura de trabajo más directa

### Esquema de Output

```markdown
## Preocupaciones Probables del Entrevistador (por severidad)

### Determinantes
1. Preocupación:
   Severidad: Determinante
   Fuente: [CV / brecha del banco de historias / desajuste con JD / etc.]
   Contra (pregunta directa): [cómo responder si se pregunta de frente]
   Contra (sondeo sutil): [cómo abordar si surge indirectamente]
   Contra (desafío de seguimiento): [cómo manejar el pushback al contra]
   Mejor historia:

### Significativas
2. Preocupación:
   Severidad: Significativa
   Fuente:
   Contra (pregunta directa):
   Contra (sondeo sutil):
   Contra (desafío de seguimiento):
   Mejor historia:

### Menores
3. Preocupación:
   Severidad: Menor
   Fuente:
   Contra (una frase):

**Recomendado a continuación**: `practicar pushback` — practicar tu preocupación principal bajo presión. **Alternativas**: `preparar [empresa]`, `simular [formato]`
```

### Opción de Práctica Inmediata

Después de generar las preocupaciones, ofrecer practicar la preocupación principal ahora mismo:
"Tu mayor preocupación es [X]. ¿Quieres practicar cómo manejarla? Voy a lanzarte la pregunta directa, luego la versión de sondeo sutil, y veremos cómo te va."

Si acepta, ejecutar un mini drill de pushback (2-3 rondas) enfocado en las 1-2 preocupaciones principales:
- Ronda 1: Versión de pregunta directa
- Ronda 2: Versión de sondeo sutil
- Ronda 3: Desafío de seguimiento después de su contra
Puntuar cada ronda y agregar al Historial de Puntuación en `coaching_state.md` (Tipo: práctica). Actualizar el Log de Sesión con el drill enfocado en preocupaciones.

### Seguimiento de Preocupaciones

Después de generar, guardar las preocupaciones rankeadas en `coaching_state.md` (en la sección de Bucles de Entrevistas bajo el campo de Preocupaciones del empresa correspondiente, o en Estrategia de Coaching Activa si son generales). Esto permite:
- `preparar` tomar las preocupaciones generadas previamente en lugar de re-derivarlas
- `hype` referenciar la preocupación principal + contra en el 3x3
- `progreso` rastrear si las preocupaciones se están abordando con el tiempo
- `simular` incluir preguntas apuntando a preocupaciones conocidas
