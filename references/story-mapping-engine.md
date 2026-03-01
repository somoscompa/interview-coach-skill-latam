# Motor de Mapeo de Historias

Consolida la lógica de mapeo de historias en un único protocolo. Referenciado por `preparar` (paso 8), `historias` (análisis de gaps), y `progreso` (salud del banco de historias).

---

## Sección 1: Puntuación de Ajuste Historia-Pregunta

Reemplazar el simple `P1 -> H###` con una clasificación de ajuste de 4 niveles:

| Nivel de Ajuste | Definición |
|---|---|
| **Ajuste Fuerte** | La habilidad primaria coincide con la competencia evaluada. Fortaleza de historia 4+. El dominio se alinea con la empresa/rol objetivo. El earned secret es relevante para la pregunta. |
| **Funciona** | La habilidad secundaria coincide con la competencia, O la habilidad primaria coincide pero la fortaleza de la historia es 3, O el dominio es adyacente pero no directo. Puede funcionar con orientación de encuadre. |
| **Forzado** | No hay coincidencia directa de habilidad pero la historia puede reencuadrarse para abordar la competencia. Fortaleza de historia 2+. Requiere un puente significativo en la entrega. |
| **Gap** | Ninguna historia aborda esta competencia en ningún nivel de ajuste. Activar el protocolo de manejo de gaps (ver Módulo de Manejo de Gaps en `references/cross-cutting.md`). |

### Pila de Prioridad de Factores de Puntuación de Ajuste

Al evaluar una coincidencia historia-pregunta, ponderar estos factores en orden:

1. **Coincidencia de competencia** (peso más alto) — Coincidencia de habilidad primaria > Coincidencia de habilidad secundaria > Coincidencia por reencuadre. Una historia cuya habilidad primaria aborda directamente la competencia evaluada siempre se prefiere.
2. **Puntaje de fortaleza** (peso alto) — Historias calificadas 4-5 > 3 > 2. Una historia de fortaleza 5 con una coincidencia de habilidad secundaria puede superar a una historia de fortaleza 3 con una coincidencia de habilidad primaria.
3. **Alineación de empresa/rol** (peso medio) — ¿El dominio de la historia coincide con la empresa objetivo? ¿Es el earned secret relevante para lo que esta empresa valora? Las historias del mismo sector o con contexto transferible reciben un impulso.
4. **Frescura** (peso medio) — ¿Se ha usado esta historia en rondas anteriores con esta empresa? ¿Se ha usado 3+ veces en la búsqueda de empleo actual? Las historias frescas señalan amplitud.
5. **Variedad** (restricción de portafolio) — Aplicada a nivel de portafolio, no por pregunta. Penaliza usar la misma historia dos veces en una preparación de entrevista.

### Formato de Output del Mapeo

Para cada mapeo pregunta-historia, indicar:
- **Nivel de ajuste**: Ajuste Fuerte / Funciona / Forzado / Gap
- **Por qué**: Una línea explicando la coincidencia (ej., "La habilidad primaria (liderazgo) aborda directamente la competencia. Fortaleza 4. Dominio alineado (SaaS B2B).")
- **Orientación de puente** (solo Funciona/Forzado): Cómo enmarcar la historia para abordar mejor la competencia. (ej., "Destacar el elemento de coordinación interfuncional — es una habilidad secundaria en esta historia pero es lo que la pregunta evalúa.")

---

## Sección 2: Protocolo de Optimización de Portafolio

Proceso de 7 pasos que reemplaza el mapeo pregunta por pregunta:

### Paso 1: Generar Mapeos Candidatos
Para cada pregunta predicha, identificar TODAS las historias que podrían funcionar (Ajuste Fuerte, Funciona, o Forzado). Construir una matriz:

```
           P1    P2    P3    P4    P5    P6    P7
H001       AF    --    F     --    --    Fo    --
H002       --    AF    --    F     --    --    --
H003       F     --    AF    AF    --    --    --
H004       --    --    --    --    AF    --    F
H005       --    F     --    --    --    AF    --
...
```

AF = Ajuste Fuerte, F = Funciona, Fo = Forzado, -- = sin coincidencia viable.

### Paso 2: Detectar Conflictos
Identificar preguntas que compiten por la misma mejor historia. Un conflicto existe cuando dos o más preguntas tienen la misma historia como su opción de mayor ajuste.

### Paso 3: Resolver Conflictos
Para cada conflicto:
1. Asignar la historia a la pregunta donde tiene el nivel de ajuste más alto.
2. Si los niveles de ajuste son iguales, asignar a la pregunta donde la fortaleza de la historia importa más (es decir, la pregunta más difícil o la que tiene menos historias alternativas).
3. Cascada a la siguiente mejor historia para la pregunta perdedora.
4. Marcar degradaciones significativas: "P4 fue degradada de H003 (Ajuste Fuerte) a H006 (Funciona) debido a conflicto con P3. Orientación de puente: [encuadre específico]."

### Paso 4: Aplicar Restricción de Variedad
Ninguna historia debe aparecer más de una vez en el mapeo final a menos que no exista alternativa. Si una historia debe reutilizarse:
- Explicar por qué: "H003 es la única historia que aborda tanto competencias de liderazgo como de priorización. No existe alternativa para P4."
- Sugerir variación de encuadre: "Para P3, liderar con el ángulo de toma de decisiones. Para P4, liderar con el ángulo de gestión de stakeholders."

### Paso 5: Aplicar Restricción de Frescura
Verificar `coaching_state.md` → Procesos de Entrevistas para historias usadas en rondas anteriores con esta empresa.
- Historias usadas en una ronda anterior: degradar un nivel de ajuste (Ajuste Fuerte → Funciona) a menos que el candidato sea invitado a profundizar en el mismo tema.
- Marcar: "H003 se usó en la Ronda 1. Usarla de nuevo en la Ronda 2 señala alcance limitado a menos que pidan específicamente elaborar."

### Paso 6: Aplicar Verificación de Sobreuso
Marcar historias usadas 3+ veces en la búsqueda de empleo actual (verificar Contador de Uso en el banco de historias).
- 3 usos: "H007 se ha usado en 3 entrevistas. Considera rotar a una historia más fresca si existen alternativas."
- 5+ usos: "H007 está muy usada (5 veces). Los entrevistadores en tu red pueden haberla escuchado. Priorizar alternativas."

### Paso 7: Producir Mapeo Final
Producir el mapeo final con anotaciones (ver Esquema de Output abajo).

---

## Sección 3: Selección Consciente del Earned Secret

### Regla Predeterminada
Entre historias igualmente clasificadas (mismo nivel de ajuste y fortaleza similar), preferir la que tiene un earned secret más fuerte. Un earned secret hace que una historia sea memorable e impulsa los puntajes de Diferenciación/Persuasión.

### Impulso Condicional
Cuando las señales de cultura de empresa priorizan la diferenciación (ej., empresas conocidas por rondas "bar raiser", empresas cuyos valores enfatizan la innovación o el pensamiento único, o cuando el Estado de Calibración muestra que la Diferenciación predice el avance), impulsar historias con earned secrets fuertes tratándolas como +1 nivel de ajuste.

Ejemplo: H005 (Funciona, earned secret fuerte) compite con H008 (Funciona, sin earned secret). Bajo el impulso condicional, H005 se trata como equivalente a Ajuste Fuerte.

### Cuando la Calibración Confirma
Si `coaching_state.md` → Estado de Calibración muestra que la Diferenciación se correlaciona con el avance para este candidato, actualizar de condicional a predeterminado: siempre preferir historias con earned secrets más fuertes.

---

## Sección 4: Utilización de Habilidades Secundarias

Cuando ninguna historia tiene la competencia objetivo como Habilidad Primaria:
1. Verificar Habilidades Secundarias a través del banco de historias.
2. Una historia con la competencia objetivo como Habilidad Secundaria comienza en nivel de ajuste **Funciona**.
3. Proporcionar orientación de encuadre: "La habilidad primaria de esta historia es la toma de decisiones basada en datos, pero también demuestra influencia sin autoridad (secundaria). Liderar con el ángulo de influencia: cómo lograste que el equipo de ingeniería priorizara sin tener autoridad directa sobre ellos."

Las coincidencias de habilidades secundarias son siempre Funciona en el mejor caso — nunca Ajuste Fuerte — porque la competencia no es el centro de la historia.

---

## Esquema de Output

Usar este esquema en el output de `preparar` para reemplazar el mapeo simple actual de historias:

```markdown
## Mapeo de Historias

### Matriz de Mapeo
| Pregunta | Historia Principal | Ajuste | Historia Backup | Ajuste | Notas |
|----------|--------------|-----|--------------|-----|-------|
| P1: [resumen de pregunta] | H### — [título] | Ajuste Fuerte | H### — [título] | Funciona | |
| P2: [resumen de pregunta] | H### — [título] | Funciona | H### — [título] | Forzado | Puente: [orientación] |
| P3: [resumen de pregunta] | Gap | — | H### — [título] | Forzado | Manejo de gap: Patrón 2 |
...

### Salud del Portafolio
- Historias únicas usadas: [N] de [M] preguntas mapeadas
- Conflictos resueltos: [ej., "P3 y P4 competían por H003 — asignada a P3 (ajuste mayor), P4 usa H006"]
- Advertencias de fortaleza: [historias calificadas <3 que aparecen en el mapeo — orientación específica para cada una]
- Advertencias de frescura: [historias usadas en rondas anteriores con esta empresa]
- Advertencias de sobreuso: [historias usadas 3+ veces en la búsqueda actual]

### Gaps
- [Competencia]: mejor disponible es [historia] ([nivel de ajuste]). Manejo de gap: [Patrón 1-4]. Considera desarrollar una nueva historia para esta competencia.

### Advertencias de Fortaleza
- [Pregunta] -> [Historia]: fortaleza calificada [N]. [Orientación específica — ej., "Esta historia necesita impacto cuantificado antes del despliegue. Ejecuta `historias mejorar H###` para fortalecerla."]
```

---

## Puntos de Integración

### Con el Motor de Calibración (references/calibration-engine.md)
- Cuando el ajuste de drift de puntaje ajusta una dimensión, marcar historias cuyas calificaciones de fortaleza fueron impulsadas por esa dimensión para reevaluación.
- Cuando la calibración muestra que la Diferenciación predice el avance, actualizar la selección consciente del earned secret de condicional a predeterminada.
- Cuando la calibración vincula una dimensión específica a rechazos, elevar los gaps de mapeo de historias en las competencias de esa dimensión a prioridad "Calibración-Urgente".

### Con Preparar (references/commands/preparar.md)
- El Paso 7 de `preparar` ejecuta una verificación de salud del banco de historias antes del mapeo.
- El Paso 8 de `preparar` invoca este motor para el protocolo completo de mapeo.

### Con Historias (references/commands/historias.md)
- El análisis de gaps en `historias encontrar gaps` usa el sistema de puntuación de ajuste para clasificar gaps.
- Las habilidades secundarias se verifican para cobertura antes de declarar que una competencia es un verdadero gap.

### Con Progreso (references/commands/progreso.md)
- Las métricas de salud del banco de historias incluyen seguimiento de sobreuso y riesgo de frescura.
