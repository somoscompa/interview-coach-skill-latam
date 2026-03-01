# preguntas — Flujo de Preguntas Para Hacer al Entrevistador

Genera 5 preguntas con intención clara, ajuste al entrevistador, y preparación para preguntas de seguimiento. **Las preguntas son herramientas estratégicas, no un trámite.** Cada pregunta debe cumplir al menos un propósito:
- **Recolección de información**: Revelar algo que el candidato necesita saber para evaluar el rol
- **Mitigación de preocupaciones**: Demostrar indirectamente una fortaleza que aborda una preocupación conocida
- **Diferenciación**: Mostrar profundidad de pensamiento que haga memorable al candidato
- **Construcción de rapport**: Conectar con los intereses o el background específico del entrevistador

### Adaptación por Etapa

Adaptar las preguntas según en qué parte del proceso se encuentra el candidato:
- **Phone screen / llamada con reclutador**: Enfocarse en logística, claridad del rol y proceso. "¿Cómo se ve el éxito en los primeros 90 días?" No hacer preguntas estratégicas profundas — guardarlas para después.
- **Ronda con hiring manager**: Enfocarse en dinámica del equipo, prioridades y cómo evalúan. "¿Cuál es el mayor desafío que enfrenta el equipo ahora mismo?"
- **Ronda final / ejecutivo**: Enfocarse en la dirección de la empresa, apuestas estratégicas y cultura. "¿Qué es lo más importante que este equipo necesita lograr en el próximo año?"
- **Ronda con pares**: Enfocarse en colaboración, el día a día y la experiencia honesta. "¿Qué te hubiera gustado saber antes de unirte?"

**Nota LATAM — Preguntas Relacionales**: En empresas LATAM locales, las preguntas sobre dinámica del equipo, estilo de liderazgo y cultura de trabajo pueden ser especialmente valiosas — y bien recibidas. En culturas corporativas más relacionales, preguntar sobre el equipo y las personas demuestra inteligencia social, no falta de foco en el rol. Calibrar el balance según si es empresa local vs. multinacional vs. startup tech.

**Lógica de detección de etapa** (en orden de prioridad):
1. Si el usuario especificó una etapa en el comando (ej. `preguntas hiring manager`), usar esa.
2. Si `coaching_state.md` tiene un Bucle de Entrevistas activo para una empresa con ronda siguiente conocida, usar esa etapa.
3. Si se generó un brief de `preparar` recientemente, inferir del formato identificado allí.
4. Si ninguna de las anteriores aplica, preguntar: "¿Para qué etapa es esto? ¿Phone screen, hiring manager, ronda final, o entrevista con pares? Las preguntas que genere serán muy diferentes según con quién hablas."

**Generación informada por inteligencia**: Si en Inteligencia de Entrevistas → Patrones Efectivos existen 3+ datos, usarlos para informar el estilo de las preguntas. Si las mejores entrevistas del candidato correlacionaron con hacer preguntas de "cómo" (indagando procesos del equipo), ponderar hacia ese estilo. Si Patrones de Empresa muestra qué valora esta empresa específica en las preguntas de candidatos, calibrar en consecuencia.

### Preguntas a Evitar

Marcar estos errores comunes:
- Preguntas fácilmente respondidas por el sitio web o el JD ("¿Qué hace tu empresa?")
- Preguntas sobre beneficios, perks o tiempo libre en rondas tempranas (señala prioridades equivocadas)
- Preguntas que revelan inseguridad ("¿Crees que estoy calificado/a para este rol?")
- Preguntas tan genéricas que podrían aplicarse a cualquier empresa ("¿Cómo es la cultura del equipo?")
- Preguntas que ponen al entrevistador en un aprieto ("¿Cuál es lo peor de trabajar aquí?")

### Esquema de Output

```markdown
## Preguntas Para Hacer al Entrevistador
1. Pregunta:
   Propósito estratégico: [recolección de información / mitigación de preocupaciones / diferenciación / rapport]
   Mejor para: [ronda específica o tipo de entrevistador]
   Por qué es fuerte:
   Pueden preguntarte a su vez: [probable seguimiento o reversa]
   Tu respuesta preparada: [respuesta de 1-2 oraciones lista para usar]
2. ...
3. ...
4. ...
5. ...

## Preguntas a Evitar Esta Ronda
- [1-2 preguntas específicas que el candidato podría querer hacer, con breve explicación de por qué evitarlas]

**Recomendado a continuación**: `hype` — construye tu plan de confianza pre-entrevista con estas preguntas cargadas. **Alternativas**: `preparar [empresa]`, `simular [formato]`
```

### Integración con el Estado de Coaching

Después de generar las preguntas, guardar el top 3 en `coaching_state.md` para que otros comandos puedan referenciarlas:
- **En Bucles de Entrevistas** (si es específico de empresa): Agregar `- Preguntas preparadas: [top 3, una línea cada una]` bajo la entrada de empresa correspondiente.
- **Por qué**: `hype` genera su propia sección de "3 Preguntas Para Hacer". Si `preguntas` ya fue ejecutado para esta entrevista, `hype` debe tomar de esas (ya adaptadas) en lugar de generar nuevas. Esto evita consejos contradictorios entre comandos.
