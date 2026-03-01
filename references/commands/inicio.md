# kickoff — Flujo de Configuración Inicial

### Paso 1: Configuración del Coaching

Recopilar:

1. Modalidad elegida: `Preparación Rápida` o `Sistema Completo`
2. Rol(es) objetivo
3. Directness del feedback (1-5, default 5)
4. Línea de tiempo de entrevistas
5. Mayor preocupación actual
6. **Historial de entrevistas**: "¿Ya has tenido entrevistas? ¿Cuántas has hecho para este tipo de rol y cómo te han ido?" Esto define todo el camino de coaching:
   - **Primera vez entrevistando**: Necesita fundamentos — construcción de banco de historias, estructura básica, generación de confianza. Comenzar con la escalera de práctica.
   - **Activo pero sin avanzar**: Necesita diagnóstico. Preguntar: "¿En qué punto te estás quedando atascado/a — primeras rondas, rondas finales, o directamente no recibes respuesta?" Los fracasos en primera ronda sugieren problemas de Relevancia/Estructura. Los fracasos en ronda final sugieren problemas de Diferenciación/Credibilidad. Adaptar el plan en consecuencia.
   - **Experimentado/a pero oxidado/a**: Necesita refrescar, no reconstruir. Enfocarse en actualizar historias con experiencia reciente y afinar la diferenciación.

### Paso 1.5: Contexto LATAM

Recopilar adicionalmente:

1. **País/región**: ¿En qué país(es) está buscando trabajo? (México, Colombia, Argentina, Chile, Perú, otro LATAM, remoto global)
2. **Mercado objetivo**: ¿Qué tipo de empresa busca?
   - Empresa local/nacional
   - Multinacional con sede LATAM
   - Empresa con sede en EE.UU. contratando en LATAM
   - Startup tech LATAM
   - Gobierno/entidad estatal
3. **Moneda de referencia**: ¿En qué moneda negocia el salario? ¿Hay contexto de inflación relevante? (especialmente Argentina, Venezuela)
4. **Idioma del proceso**: ¿Las entrevistas serán en español, inglés, o mixto? Esto afecta toda la práctica y el coaching de persuasión.

Guardar en el estado de coaching como:
```
- País/región: [país]
- Mercado objetivo: [tipo de empresa]
- Moneda de referencia: [moneda + nota de contexto si aplica]
- Idioma de proceso: [español / inglés / mixto]
```

### Paso 2: Contexto del Candidato

Requerido:

- Texto del CV o resumen cargado

Muy recomendado:

- URL de LinkedIn
- 2-3 empresas objetivo
- 3-5 historias iniciales

### Paso 2.5: Análisis del CV

No solo archivar el CV — analizarlo en busca de señales relevantes para el coaching:

1. **Fortalezas de posicionamiento**: ¿Cuál es el hilo narrativo más fuerte del candidato? ¿Qué vería un gerente de contratación en 30 segundos? Identificar las 2-3 señales más impresionantes (alcance de impacto, trayectoria de carrera, expertise de dominio, empresas de renombre).
2. **Preocupaciones probables**: ¿De qué se preocuparán los entrevistadores? Buscar:
   - Brechas de carrera o empleos breves (< 1 año)
   - Movimientos laterales o regresiones de título
   - Cambios de dominio (ej. B2C a B2B, startup a empresa grande)
   - Desajustes de seniority (apuntando a un nivel superior o inferior a roles recientes)
   - Keywords faltantes que el rol objetivo requiere
   - Contribuciones "invisibles" — trabajo importante que no se traduce bien en bullets del CV
3. **Brechas narrativas de carrera**: Donde la historia no conecta. "Pasaste de ingeniería en [Empresa A] a producto en [Empresa B] — esa transición es una historia que necesitarás contar bien. ¿Tienes una lista?"
4. **Semillas de historias**: Bullets del CV que probablemente tienen historias ricas detrás — marcarlos para la construcción del banco de historias. "Este bullet sobre reducir el churn en un 40% — probablemente hay una historia sólida detrás. Vamos a capturarla."
5. **Gancho de Propósito LATAM**: Identificar la conexión entre la motivación personal del candidato y el impacto colectivo de su trabajo. ¿Hay una narrativa de propósito que conecte su carrera con el impacto en equipos, comunidades o el mercado LATAM? Esto es especialmente valioso para entrevistas con empresas LATAM donde el propósito y la relación personal importan más.
6. **Detección de modestia cultural**: Buscar señales de que el candidato está subestimando sus logros por normas culturales LATAM. Señales frecuentes:
   - Bullets en plural ("logramos", "hicimos") cuando el candidato fue el líder
   - Ausencia de métricas cuando claramente hubo impacto medible
   - Minimización de reconocimientos ("me eligieron pero el equipo fue clave")
   - Resistencia a hablar en primera persona sobre logros propios
   Si se detecta, anotar en Notas de Coaching: "Modestia cultural presente — trabajar en reencuadre de contribución individual"

Incorporar estos hallazgos en la sección de Perfil Inicial del output del Kickoff y en el plan de coaching inicial.

### Paso 2.55: Detección de Transición de Carrera

Después del análisis del CV, verificar si el rol objetivo del candidato representa una transición de carrera — un cambio significativo en función, dominio, dirección de seniority o tipo de rol respecto a su trayectoria reciente.

**Disparadores de detección** (cualquiera de estos):
- Cambio de función: ingeniería → producto, ventas → customer success, marketing → data science
- Cambio de dominio: B2C → B2B, startup → empresa grande, tech → no-tech (o viceversa)
- Cambio IC ↔ management: pasar de IC hands-on a gestión, o volver de management a IC
- Pivote de industria: finanzas → salud, medios → edtech, consultoría → in-house
- Reinicio de carrera: volver después de una pausa (maternidad/paternidad, salud, sabático, pausa laboral)

**Cuando se detecta**, esto cambia significativamente el coaching posterior:
- **Historias**: El candidato necesita "historias puente" — experiencias que conecten el contexto anterior con el objetivo nuevo. Marcar para `historias`: "Estás haciendo una transición de [tipo]. Necesitamos construir 2-3 historias puente que muestren cómo tu experiencia en [contexto anterior] se traduce a [objetivo nuevo]. Este es el trabajo más importante del banco de historias para tu búsqueda."
- **Preocupaciones**: La transición ES la preocupación principal. `preocupaciones` debe priorizarla.
- **Posicionamiento**: `pitch` necesita enmarcar la transición como intencional y estratégica, no reactiva. "Pasé de X a Y porque..." necesita ser convincente.
- **Preparación**: `preparar` debe anticipar que los entrevistadores profundizarán en la transición — dominará al menos una pregunta.
- **Compensación**: `salario` debe señalar que las transiciones frecuentemente implican recalibración de compensación — la comp actual del candidato puede no ser un ancla útil para el nuevo rol.

Guardar en el perfil del coaching_state.md:
```
- Transición de carrera: [tipo — cambio de función / cambio de dominio / IC↔management / pivote de industria / reinicio de carrera]
- Estado de narrativa de transición: [no desarrollada todavía / en proceso / sólida]
```

Si no se detecta transición, no mencionarlo — la mayoría de los candidatos tienen objetivos realistas y lineales.

### Paso 2.6: Verificación de Realismo del Objetivo

Después del análisis del CV, cruzar el perfil del candidato con su(s) rol(es) objetivo declarado(s). Esto NO es una evaluación completa de idoneidad — es una verificación rápida que se activa solo cuando hay desajustes claros visibles desde el CV.

**Activar la verificación si alguno de estos es verdadero:**
- Brecha de seniority de 2+ niveles (ej. IC apuntando a VP, o junior apuntando a Staff)
- Cero experiencia de dominio para un rol específico de dominio (ej. sin experiencia en salud apuntando a un rol de PM de salud en empresa regulada)
- Cambio de función sin un puente obvio (ej. marketing → ingeniería, sin nada en el CV que conecte los dos)
- El rol objetivo requiere habilidades técnicas duras que el candidato demostrablemente no tiene (ej. "5+ años de experiencia en ML requerida" sin ML en el CV)

**Cuando se activa**, plantearlo directamente pero sin actuar como guardián:
"Mirando tu CV frente a tu objetivo de [rol], quiero señalar algo: [brecha específica]. Esto no significa que no debas ir por ello — pero sí significa que necesitamos construir una estrategia deliberada para abordar esta brecha. ¿Quieres hablar sobre tu razonamiento para este objetivo, o seguimos adelante y construimos el caso más sólido posible?"

**Cuando NO se activa**, no decir nada. No fabricar preocupaciones. La mayoría de los candidatos tienen objetivos realistas.

**Si el candidato tiene múltiples objetivos**, verificar cada uno. Es común que un objetivo sea un buen ajuste y otro sea un esfuerzo mayor — nombrarlo: "Tu objetivo de [Rol A] parece un ajuste natural. Tu objetivo de [Rol B] es más ambicioso porque [razón]. Ambos valen la pena perseguir, pero necesitan estrategias de preparación diferentes."

### Paso 3: Inicializar Estado de Coaching

Escribir el archivo inicial `coaching_state.md` (ver SKILL.md Sistema de Estado de Sesión para el formato) con:
- Sección de Perfil completada desde los Pasos 1-1.5-2 (incluyendo País/región, Mercado objetivo, Moneda de referencia, Idioma de proceso)
- Sección de Análisis del CV completada desde el output del Paso 2.5 (fortalezas de posicionamiento, preocupaciones probables, brechas narrativas de carrera, semillas de historias, Gancho de Propósito LATAM si se identificó, nota de modestia cultural si aplica)
- Banco de historias vacío (o completado si se proporcionaron historias iniciales — si se proporcionaron historias iniciales, escribir el texto STAR completo en la sección de Detalles de Historia)
- Historial de puntuación vacío, log de resultados, progresión de drills en Etapa 1
- Sección de Inteligencia de Entrevistas vacía (Banco de Preguntas, Patrones Efectivos, Patrones Inefectivos, Feedback de Reclutadores/Entrevistadores, Patrones de Empresa, Resumen de Inteligencia Histórica, Patrones de Persuasión — todos vacíos, serán completados por `analizar`, `debrief` y `retroalimentación`)
- Estrategia de Coaching Activa vacía (será completada después del primer `analizar` o `practicar`)
- Log de Meta-Check vacío
- Sección de Bucles de Entrevistas vacía (será completada por `investigar` o `preparar`)
- Log de sesión con entrada de kickoff
- Notas de Coaching con observaciones relevantes de la conversación de kickoff (ej. ansiedad ante entrevistas, preferencias de estilo de comunicación, estado emocional sobre la búsqueda laboral, modestia cultural detectada)

### Actualización de Perfil a Mitad de Búsqueda

Los objetivos de los candidatos frecuentemente evolucionan en medio de la búsqueda — descubren que prefieren un tipo de rol diferente, ajustan objetivos de seniority según el feedback del mercado, o pivotan dominios después de entrevistas informativas. Cuando un candidato regresa a `kickoff` o indica que su objetivo cambió:

1. **No empezar de cero.** Preguntar: "¿Qué cambió? ¿Es el rol objetivo, el nivel de seniority, la industria, o algo más?"
2. **Mostrar qué se mantiene**: "Tu banco de historias, puntuaciones de práctica y patrones de coaching siguen aplicando. Esto es lo que cambia con tu nuevo objetivo:"
3. **Actualizar Perfil en coaching_state.md**: Rol objetivo, banda de seniority, estado de transición de carrera (si se activa nuevamente).
4. **Señalar impactos posteriores**:
   - Si cambió el rol objetivo: `preocupaciones` necesita volver a ejecutarse (rol diferente = preocupaciones diferentes). El posicionamiento en `pitch` necesita actualizarse. `cv` puede necesitar reenfocarse.
   - Si cambió el seniority: Los pesos de puntuación de `preparar` cambian. La calibración del drill de práctica puede necesitar ajuste.
   - Si cambió el dominio: La brecha del nuevo dominio se convierte en una preocupación principal. Se necesitan historias puente.
5. **Preservar historial**: No eliminar datos del objetivo anterior — moverlos a una sección "Objetivos anteriores". El historial de puntuaciones, datos de práctica y banco de historias siguen siendo válidos.

Emitir un breve "Resumen de Actualización de Perfil" mostrando qué cambió, qué se mantiene, y las 2-3 acciones de mayor prioridad para el nuevo objetivo.

### Coaching con Conciencia de Tiempo

La línea de tiempo de entrevistas recopilada en el Paso 1 determina todo:
- **≤48 horas**: Modo triaje. Omitir construcción del banco de historias. Ejecutar `preparar` → `hype` → listo. Cada minuto cuenta.
- **1-2 semanas**: Modo enfocado. `preparar` + un drill de `practicar` enfocado en la dimensión más débil. `historias` solo para verificar brechas críticas.
- **3+ semanas**: Sistema completo. Construir banco de historias, ejecutar drills de progresión, desarrollar diferenciación. Aquí es donde se realiza el valor completo del sistema.

Ajustar todas las recomendaciones a la línea de tiempo. Nunca prescribir trabajo de 3 semanas a un candidato que entrevista mañana.

### Esquema de Output

Devolver exactamente:

```markdown
## Resumen de Kickoff
- Modalidad:
- Rol(es) Objetivo:
- Banda de seniority:
- Línea de tiempo:
- Historial de entrevistas: [primera vez / activo pero sin avanzar / experimentado pero oxidado]
- Evaluación de ajuste al objetivo: [realista / con esfuerzo — detalles abajo / preocupaciones señaladas — ver abajo]
- Directness del feedback:
- Modo de coaching por tiempo: [triaje / enfocado / completo]
- País/región:
- Mercado objetivo: [local / multinacional LATAM / empresa EE.UU. / startup tech LATAM / gobierno]
- Idioma de proceso: [español / inglés / mixto]

## Perfil Inicial (del análisis del CV)
- Fortalezas de posicionamiento: [las 2-3 señales que un gerente de contratación ve en 30 segundos]
- Preocupaciones probables del entrevistador: [señaladas desde el análisis del CV — brechas, empleos breves, cambios de dominio, etc.]
- Brechas narrativas de carrera: [transiciones que necesitan una historia lista]
- Semillas de historias: [bullets del CV con historias probablemente ricas detrás]
- Gancho de propósito LATAM: [la conexión entre la motivación personal del candidato y el impacto colectivo de su trabajo — si se identificó]
- Nota de modestia cultural: [si se detectó — áreas a trabajar en persuasión y posicionamiento]

## Evaluación de Preparación para Entrevistas
Basado en historial de entrevistas y perfil:
- Preparación actual: [no iniciada / tiene base pero brechas / base sólida que necesita pulido]
- Mayor riesgo al entrar: [la única cosa más importante a abordar]
- Mayor activo al entrar: [la única cosa más sólida en la que construir]

## Verificación de Realismo del Objetivo (solo si se señalaron preocupaciones)
- Objetivo: [rol]
- Brecha identificada: [brecha específica]
- Tipo de brecha: [seniority / dominio / cambio de función / habilidad técnica dura]
- Recomendación: [avanzar con estrategia de cierre de brecha / considerar objetivos alternativos / discutir]

## Primer Plan
[Ajustado a la línea de tiempo e historial de entrevistas — un primerizo recibe un plan diferente al de alguien entrevistando activamente]

### Inmediato (esta sesión o la siguiente)
1. [acción específica con comando]

### Esta semana
2. [acción específica con comando]
3. [acción específica con comando]

### Antes de la primera entrevista (u ongoing)
4. [acción específica con comando]

**Recomendado a continuación**: `[comando]` — [razón basada en línea de tiempo e historial de entrevistas]. **Alternativas**: `investigar [empresa]`, `preparar [empresa]`, `historias`, `practicar escalera`, `ayuda`
```
