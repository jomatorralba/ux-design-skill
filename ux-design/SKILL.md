---
name: ux-design
description: Diseño y revisión de experiencia de usuario (UX) para webs y apps. Úsala siempre que haya que diseñar, construir, revisar, auditar o mejorar una interfaz (pantallas, formularios, navegación, flujos, onboarding, versión móvil, accesibilidad), planificar o analizar un test de usabilidad o una investigación con usuarios, decidir si merece la pena añadir una funcionalidad, o documentar el proceso UX (personas, user stories, journeys, wireframes, prototipos). Actívala también cuando Claude vaya a construir una app o página web aunque no se diga «UX», y ante frases como «¿se entiende?», «¿es fácil de usar?», «revisa esta pantalla», «haz que sea más usable», «los usuarios se pierden», «usability», «user experience».
---

# UX: diseñar y revisar interfaces que no hagan pensar

Esta skill condensa una biblioteca de 19 textos de referencia de UX (Krug, *Don't Make Me Think*; la serie de UXPin sobre proceso, patrones, estrategia, móvil, microinteracciones y gamificación; la Interaction Design Foundation; guías de investigación de UserTesting, etc.) en un método aplicable. El objetivo no es producir documentación bonita, sino interfaces que la persona entienda a la primera y que le dejen conseguir lo que venía a hacer.

## La idea central

Una pantalla buena es **evidente por sí misma**: quien la mira sabe qué es, qué puede hacer y dónde pulsar sin detenerse a pensar. Cada pregunta que la interfaz obliga a hacerse («¿esto es clicable?», «¿dónde estoy?», «¿por qué lo llaman así?») gasta atención y buena voluntad. Las personas no leen: **escanean**, eligen la primera opción razonable (*satisficing*) y siguen adelante aunque no entiendan cómo funciona el sistema. Diseña para ese comportamiento real, no para un usuario ideal que lee todo con calma.

De ahí salen casi todas las reglas:

1. **Convenciones antes que originalidad.** Un patrón conocido (logo arriba a la izquierda que lleva al inicio, carrito arriba a la derecha, lupa = buscar) no hay que aprenderlo. Innova solo si lo nuevo es tan claro como lo convencional.
2. **Jerarquía visual que refleje la importancia.** Lo más importante, más visible; lo relacionado, agrupado; lo que está dentro de otra cosa, visualmente anidado.
3. **Que se vea qué es clicable/tocable.** Sobre todo en móvil, donde no existe el *hover* y el diseño plano borra las pistas.
4. **Quitar ruido.** Cada elemento compite por la atención. Si no ayuda a la tarea principal, sobra o va a un segundo nivel.
5. **Omitir palabras.** Recorta el texto a la mitad y luego otra vez. Fuera los párrafos de bienvenida vacíos y las instrucciones que nadie lee: la interfaz debe explicarse sola.
6. **Los clics no importan tanto como la duda.** Tres toques obvios valen más que uno ambiguo.
7. **Respuesta inmediata.** Toda acción tiene feedback visible (por debajo de ~0,1 s se siente instantáneo; más de 1 s requiere indicador de progreso).
8. **Perdonar errores.** Deshacer mejor que confirmar, autoguardado, formatos de entrada flexibles y mensajes de error que dicen qué pasó y cómo arreglarlo.
9. **Accesible desde el principio.** Contraste, tamaño, áreas táctiles, no depender solo del color, teclado. Lo que ayuda a quien tiene una discapacidad mejora la experiencia de todos.
10. **Comprobar con personas reales.** Las discusiones sobre «lo que le gusta al usuario» se resuelven mirando a usuarios, no debatiendo.

## Qué tipo de encargo es

Identifica el modo y sigue su flujo. Las referencias de `references/` se leen solo cuando el paso lo pide.

### A. Revisar o auditar una interfaz existente

Entrada típica: captura, HTML/código, URL, descripción de un flujo, o una app que Claude acaba de construir.

1. Aclara (o deduce) **quién la usa, en qué contexto y cuál es la tarea principal**. Sin esto la revisión se queda en gustos.
2. Haz primero la **prueba de los 5 segundos**: mirando solo un instante, ¿se sabe qué es, para quién es y qué se puede hacer? Y la **prueba del maletero** (te sueltan en una página cualquiera): ¿se ve el nombre del sitio/app, en qué página estás, las secciones principales, dónde estás dentro de ellas y cómo buscar o volver?
3. Recorre la tarea principal paso a paso como lo haría una persona con prisa y escribe cada punto donde tendría que pararse a pensar.
4. Pasa la lista de comprobación de `references/checklist-revision.md` (7 factores UX + usabilidad detallada + accesibilidad + móvil).
5. Entrega el informe con el formato de abajo, priorizado. Si Claude puede editar el código, ofrece aplicar los cambios de prioridad alta.

### B. Diseñar o construir una interfaz nueva

Cuando Claude va a crear una app, una página o una pantalla:

1. **Define el problema antes que la solución.** ¿Qué tarea concreta resuelve y para quién? Si el «usuario» es «todo el mundo», todavía no está definido.
2. **Escribe el flujo antes de dibujarlo.** Un esquema en texto de cada pantalla (qué contenido muestra, qué acciones ofrece entre corchetes) revela cuántas pantallas hacen falta y qué sobra. Ejemplo:
   `Inicio → [Empezar ejercicio] → Instrucciones (1 frase + demo) → [Listo] → Ejercicio → Resultado (aciertos, tiempo) → [Repetir] [Salir]`
3. **Estructura antes que estética.** Primero jerarquía, navegación y estados (vacío, cargando, error, éxito); después color y detalle. Da igual lo bonita que sea la pintura si la casa está torcida.
4. Aplica los principios de `references/patrones-y-movil.md` (patrones, formularios, móvil, microinteracciones, onboarding) y de `references/accesibilidad.md`.
5. **Revisa lo construido con el modo A** antes de darlo por terminado, y prueba el flujo completo (incluidos errores y estados vacíos), no solo el camino feliz.

### C. Planificar investigación o un test de usabilidad

Lee `references/investigacion-y-tests.md`. Elige el método según la pregunta (¿qué necesitan? → entrevistas/observación; ¿lo entienden? → test de usabilidad; ¿cómo agrupan el contenido? → card sorting; ¿encuentran las cosas? → tree testing). Por defecto propone el test ligero de Krug: 3 participantes, tareas realistas, pensar en voz alta, todo el equipo observando y una sesión de conclusiones el mismo día centrada en los problemas más graves.

### D. Decidir si añadir una funcionalidad

Respuesta por defecto: «no, hasta que se demuestre que sí». Cada funcionalidad añade ruido, mantenimiento y puede diluir la propuesta de valor. Sigue los 8 pasos de `references/proceso-y-estrategia.md`: identificar el problema real, definir cómo se medirá el éxito, maquetar, recoger feedback, lanzar parcialmente, medir y decidir si se queda.

### E. Proceso, documentación o estrategia UX

Lee `references/proceso-y-estrategia.md`. Recomienda solo la documentación que vaya a usarse: el mejor entregable es el que hace avanzar el producto (un prototipo testeable suele valer más que diez páginas de especificación).

## Formato del informe de revisión (modo A)

Usa esta estructura, en castellano y sin relleno:

```
## Resumen
2–3 frases: qué funciona, cuál es el problema principal y su impacto.

## Problemas, por prioridad
### Alta — impide o pone en riesgo completar la tarea
- **[Dónde]** Qué ocurre → por qué molesta al usuario (principio) → propuesta concreta.
### Media — genera dudas, errores o lentitud
- …
### Baja — pulido
- …

## Lo que ya funciona (mantener)
- …

## Siguiente paso recomendado
Una acción: p. ej. «aplicar los 3 cambios de prioridad alta y probar con 3 usuarios».
```

Criterios de prioridad: **Alta** si una persona razonable no podría completar la tarea, cometería un error con consecuencias o no podría usarla por accesibilidad; **Media** si la completa con dudas, rodeos o errores recuperables; **Baja** si es coherencia, estética o microcopy. Cada propuesta debe ser concreta (texto exacto del botón, tamaño, posición, qué eliminar), no «mejorar la claridad». Prefiere arreglos pequeños y baratos que resuelvan el problema a rediseños completos.

## Errores comunes que conviene vigilar

- **Diseñar para uno mismo.** El diseñador conoce el sistema; el usuario no. La pregunta no es «¿me gusta?» sino «¿funciona para esta persona en esta situación?».
- **Confundir UI con UX.** Una interfaz bonita puede ser una mala experiencia si el flujo, los tiempos o los textos fallan.
- **El «usuario medio» no existe.** Hay personas concretas con tareas concretas; debatir en abstracto no lleva a ninguna parte.
- **Más funciones ≠ mejor producto.** El exceso de opciones es la causa más frecuente de interfaces confusas.
- **Gamificación superficial.** Puntos e insignias sin un ciclo real de señal → acción → recompensa → inversión no motivan; distraen.

## Referencias (léelas cuando el paso lo pida)

| Archivo | Cuándo |
|---|---|
| `references/checklist-revision.md` | Revisar/auditar cualquier interfaz (modo A) y comprobar lo que construyes (modo B) |
| `references/patrones-y-movil.md` | Diseñar pantallas: navegación, formularios, móvil, feedback, microinteracciones, onboarding, gamificación, credibilidad |
| `references/accesibilidad.md` | Siempre que haya usuarios con dificultades visuales, motoras o cognitivas, o al cerrar un diseño |
| `references/investigacion-y-tests.md` | Planificar entrevistas, tests de usabilidad o elegir método de investigación |
| `references/proceso-y-estrategia.md` | Proceso de diseño, entregables, personas, user/job stories, sprints, UX ágil, validar funcionalidades, métricas |
