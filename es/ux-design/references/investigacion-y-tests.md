# Investigación con usuarios y tests de usabilidad

## Índice
1. Qué método usar
2. Entrevistas con usuarios
3. Test de usabilidad ligero (estilo Krug)
4. Guion para el facilitador
5. Tareas, métricas e informe
6. Investigación de guerrilla
7. Organizar y compartir resultados

---

## 1. Qué método usar

| Pregunta | Método | Cuándo |
|---|---|---|
| ¿Qué necesitan, cómo trabajan hoy? | Entrevistas, observación en contexto, estudios de diario | Antes de diseñar |
| ¿Qué piensan los responsables / el negocio? | Entrevistas con stakeholders | Al arrancar |
| ¿Cómo agrupan y nombran el contenido? | Card sorting abierto | Antes de definir la estructura |
| ¿Encuentran las cosas en la estructura propuesta? | Tree testing | Antes de diseñar pantallas |
| ¿Entienden y completan la tarea? | Test de usabilidad (moderado o no, presencial o remoto) | Desde el primer boceto y en cada iteración |
| ¿Qué versión prefieren / transmite mejor? | Test de preferencia, A/B | Con alternativas concretas |
| ¿Cómo lo hace la competencia? | Estudio de competidores, evaluación heurística | En cualquier momento |
| ¿Mejora con el tiempo / tras el rediseño? | Benchmark (misma tarea y métricas, repetido) | Antes y después de cambios |
| ¿Cómo evoluciona el uso real? | Longitudinal, diario, analítica | Tras el lanzamiento |
| ¿Cuántos opinan X? | Encuesta | Para cuantificar lo ya descubierto cualitativamente |

Regla: lo cualitativo (pocos usuarios, observar) descubre **por qué**; lo cuantitativo (muchos usuarios, medir) dice **cuánto**. Empieza casi siempre por lo cualitativo.

## 2. Entrevistas con usuarios

- Objetivo claro y 5–10 preguntas abiertas preparadas; flexibilidad para seguir lo interesante.
- Pregunta por **comportamientos pasados concretos** («cuéntame la última vez que…»), no por opiniones ni futuros hipotéticos («¿usarías…?»).
- Evita preguntas que sugieren la respuesta y las de sí/no.
- Usa el silencio: tras una respuesta, espera; la persona suele añadir lo importante.
- Escucha más de lo que hablas; no defiendas el diseño.
- Anota citas literales y observaciones; resume a las pocas horas.
- 5–8 entrevistas por perfil suelen bastar para ver patrones.

## 3. Test de usabilidad ligero (estilo Krug)

La idea: hacer pruebas pequeñas, baratas y frecuentes, mejor que grandes y raras.

- **Participantes**: 3 por ronda. Con tres ya aparecen los problemas más graves; es mejor hacer más rondas que más usuarios por ronda.
- **Reclutamiento flexible**: gente razonablemente parecida a los usuarios basta para problemas generales; si el dominio es especializado (p. ej. pacientes o profesionales clínicos), incluye al menos a alguien del perfil real.
- **Cuándo**: desde el primer boceto. Probar con un prototipo en papel ya revela problemas de flujo; esperar a tenerlo «terminado» encarece cada arreglo.
- **Formato**: sesiones de ~1 hora en una mañana; el participante piensa en voz alta mientras hace tareas reales.
- **Observadores**: que el equipo (y quien decide) vea las sesiones en directo o grabadas. Ver a alguien atascarse convence más que cualquier informe y zanja discusiones de gustos.
- **Conclusiones el mismo día**: cada observador apunta los 3 problemas más graves que vio; se juntan, se priorizan y se decide qué arreglar antes de la siguiente ronda.
- **Arreglar lo más grave primero** y con el cambio mínimo que lo resuelva: a menudo un retoque (quitar algo, cambiar una etiqueta) en lugar de rediseñar. Cuidado con añadir explicaciones como solución: suelen ser síntoma de que hay que simplificar.
- Ignora problemas «tipo kayak» (alguien se desvía pero se recupera solo enseguida) y no dejes que una sola sugerencia de un participante se convierta en funcionalidad.

## 4. Guion para el facilitador

1. **Bienvenida**: «Probamos la aplicación, no a ti. No puedes hacerlo mal. Lo que no entiendas nos ayuda a mejorarla».
2. **Pensar en voz alta**: «Ve diciendo lo que miras, lo que intentas hacer y lo que piensas».
3. **Preguntas iniciales** breves sobre su contexto (para romper el hielo).
4. **Primera impresión** de la pantalla inicial: «¿Qué crees que es esto? ¿Qué harías primero?», sin tocar aún.
5. **Tareas** una a una, leídas o entregadas en papel.
6. **Durante la tarea**: no ayudar ni explicar. Si pregunta, devolver: «¿Qué harías si estuvieras solo?». Si se bloquea mucho, pasar a la siguiente.
7. **Cierre**: preguntas de los observadores, agradecimiento.

## 5. Tareas, métricas e informe

**Tareas**: escenarios realistas con un objetivo, sin pistas en la redacción (no uses las palabras de los botones). Ejemplo: en vez de «Pulsa en Historial», «Quieres ver cómo te fue en el ejercicio de ayer».

**Métricas útiles**:
- Éxito en la tarea (completa / con ayuda / no completa).
- Tiempo por tarea.
- Errores y desvíos.
- Satisfacción posterior (p. ej. SUS o una escala simple de facilidad).

**Plan de investigación (documento breve)**: objetivo, preguntas, método, perfil y número de participantes, tareas, métricas, calendario, responsables.

**Informe**: resumen ejecutivo; problemas ordenados por gravedad con evidencia (cita, vídeo, frecuencia) y recomendación; lo que funcionó; siguientes pasos. Corto: que se lea.

## 6. Investigación de guerrilla

Cuando no hay presupuesto ni tiempo:
- Sal a donde están los usuarios (cafetería, sala de espera, asociación) y pide 5–10 minutos.
- Prueba una sola cosa cada vez con un prototipo sencillo.
- Ofrece algo a cambio (café, agradecimiento).
- Anota inmediatamente; repite con varias personas el mismo día.
- Útil para validar si una idea se entiende; no sustituye a la investigación con el perfil exacto cuando el dominio es muy específico.

## 7. Organizar y compartir resultados

- Agrupa observaciones en temas (mapa de afinidad) y separa hechos observados de interpretaciones.
- Vincula cada hallazgo con una decisión de diseño o una pregunta pendiente.
- Comparte vídeos cortos de momentos clave: comunican mejor que tablas.
- Actualiza personas y journeys con lo aprendido.
