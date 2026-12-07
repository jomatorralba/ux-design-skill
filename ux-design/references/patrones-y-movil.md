# Patrones, móvil, feedback y motivación

## Índice
1. Patrones de interfaz
2. Arquitectura de información y navegación
3. Formularios y entrada de datos
4. Móvil y diseño multidispositivo
5. Feedback y microinteracciones
6. Sensación de control (botones «placebo»)
7. Onboarding
8. Gamificación con sentido
9. Personalización
10. Credibilidad y confianza

---

## 1. Patrones de interfaz

Un patrón es una solución probada a un problema recurrente (paginación, pestañas, buscador, carrito, migas de pan, tarjetas, estados vacíos…). Funcionan porque el usuario ya los ha aprendido en otros sitios y no tiene que pensar.

- **Usa el patrón esperado** para el problema: pestañas para vistas paralelas del mismo nivel, acordeón para contenido largo que se consulta por partes, asistente por pasos para tareas largas y lineales, tarjetas para colecciones heterogéneas.
- **Adapta, no copies sin más**: el patrón resuelve el problema general; ajústalo al contexto concreto y compruébalo con usuarios.
- **Mantén la coherencia**: un mismo patrón se comporta igual en toda la app (mismo color de acción principal, misma posición de «volver», mismo estilo de error).
- Patrones de **reconocimiento y recompensa** (progreso, logros, confirmaciones) motivan si refuerzan la tarea, no si la interrumpen.
- Para mejorar un patrón existente: identificar el problema → revisar cómo lo resuelven otros → prototipar variantes → probar → documentar el elegido.

## 2. Arquitectura de información y navegación

- Organiza según el modelo mental del usuario, no según el organigrama o la estructura de la base de datos.
- Tipos de estructura: jerárquica (la más común), secuencial (flujos lineales), matricial (varias formas de llegar), por base de datos/facetas (catálogos), plana (pocas secciones).
- Menús habituales: barra superior, lateral, hamburguesa (solo si lo oculto es secundario; esconde y reduce el uso), pestañas inferiores en móvil (3–5 destinos principales), megamenú para catálogos grandes.
- Valida con **card sorting** (cómo agrupa la gente) y **tree testing** (si encuentran cosas en la estructura propuesta).

## 3. Formularios y entrada de datos

- Minimiza lo que hay que escribir: selectores, valores por defecto sensatos, autocompletar, autodetección, búsqueda de direcciones.
- Teclado correcto según el campo (`type="email"`, `inputmode="numeric"`, `type="tel"`).
- Avisos de error en tiempo real, junto al campo, sin esperar a enviar todo.
- Botones descriptivos («Guardar resultados» mejor que «Siguiente», «OK» o «Enviar»).
- En procesos de varios pasos: indicador de progreso, poder volver atrás sin perder datos, y navegación externa reducida para no distraer.
- Pedir registro solo cuando aporta algo al usuario; ofrecer continuar sin cuenta si es posible.

## 4. Móvil y diseño multidispositivo

- **Mobile-first**: diseñar primero para la pantalla pequeña obliga a priorizar; después se amplía.
- **Experiencia coherente entre dispositivos**: mismas funciones y contenido esencial; cambia la disposición, no lo que se puede hacer. Responsive (una sola base fluida) suele bastar; adaptativo cuando el contexto de uso cambia mucho.
- **Continuidad**: poder empezar en un dispositivo y seguir en otro (progreso guardado).
- Espacio limitado → cada elemento debe justificarse; lo secundario un toque más allá.
- Sin *hover*: las pistas de interacción deben ser visibles (forma de botón, contraste, iconos con etiqueta).
- Diseño plano con cuidado: si todo es plano, nada parece pulsable.
- Velocidad: imágenes optimizadas, poco JavaScript bloqueante, funcionamiento razonable con red lenta.
- Permitir zoom y orientación libre.
- Accesibilidad táctil: objetivos ≥ 44 px, separación entre ellos, acciones destructivas lejos de las frecuentes.

## 5. Feedback y microinteracciones

Una microinteracción es un momento pequeño con un único propósito (marcar favorito, activar un ajuste, enviar, deslizar para actualizar). Estructura en 4 partes:

1. **Disparador**: lo que la inicia (acción del usuario o condición del sistema).
2. **Reglas**: qué ocurre y qué no.
3. **Feedback**: lo que el usuario ve/oye/siente que confirma el resultado.
4. **Bucles y modos**: qué pasa con el uso repetido o en el tiempo.

Buenas prácticas:
- Respuesta casi inmediata (~0,1 s).
- Mantener informado: barra de carga o estado durante esperas.
- Un lenguaje visual unificado para todas las microinteracciones.
- Usar elementos existentes antes que añadir nuevos.
- Pensar en la vez número 100: lo que encanta la primera vez puede cansar después; breve y discreto.
- Tono humano en los mensajes.
- Animaciones con propósito (orientar, confirmar, mostrar relación), cortas y desactivables (`prefers-reduced-motion`).

## 6. Sensación de control (botones «placebo»)

Las personas toleran mejor la espera o la automatización cuando sienten que influyen en ella (ilusión de control). Aplicaciones honestas:
- Botón de **actualizar/recargar** aunque el contenido se actualice solo.
- Botón de **guardar** aunque haya autoguardado: tranquiliza.
- Indicadores de **progreso** y mensajes de estado («Preparando tu informe…») durante procesos automáticos.
- Dar opciones de ajuste a la personalización (aunque el sistema ya decida bien).

Úsalo para reducir ansiedad, nunca para engañar sobre lo que hace el sistema.

## 7. Onboarding

- Lo ideal: una interfaz que no lo necesite. Si hace falta, breve y opcional.
- Mostrar en lugar de explicar: imágenes, demostración, aprender haciendo con la primera tarea real.
- Centrarse en las funciones nucleares; lo avanzado se descubre después (revelación progresiva).
- Indicador de completitud si hay varios pasos.
- Estados vacíos útiles: qué irá aquí y un botón para empezar.

## 8. Gamificación con sentido

Funciona cuando se apoya en el **bucle del hábito**: señal → acción → recompensa → inversión (el usuario pone algo de sí que le hace volver).

- Evita lo superficial: puntos, insignias y rankings pegados encima no motivan por sí solos y pueden resultar condescendientes.
- La mecánica debe reforzar la tarea útil (aprender, entrenar, completar), no distraer de ella.
- Progreso visible y metas alcanzables; dificultad que se ajusta al nivel.
- Recompensas variables y significativas (dominio, avance, desbloquear contenido) mejor que acumulación vacía.
- Cuidado con la competición pública si puede desmotivar o exponer a quien va peor; la comparación con uno mismo suele ser más segura.

## 9. Personalización

- **Personalización** (el sistema adapta según datos del usuario) frente a **customización** (el usuario ajusta). Combinar ambas y dejar control al usuario.
- Contextualizar (hora, ubicación, historial) cuando aporte, sin resultar invasivo: explicar por qué se muestra algo y pedir solo los datos necesarios.

## 10. Credibilidad y confianza

- Primera impresión: en pocos segundos el usuario decide si se queda; el aspecto visual es el primer criterio de confianza.
- Orden visual, coherencia, ausencia de errores y faltas.
- Transparencia: quién está detrás, contacto, qué se hace con los datos, precios claros.
- Prueba social cuando sea real (testimonios verificables, cifras de uso).
- Seguridad visible en los momentos sensibles (datos personales, pagos).
