# Accesibilidad

La accesibilidad no es un añadido: una interfaz clara, coherente y legible ya resuelve gran parte. Diseñar para el extremo mejora la experiencia de todos (diseño universal). En la UE además es una obligación legal en muchos contextos.

## Fundamentos
1. **Ejecuta bien lo básico**: pantallas limpias y navegación coherente. El desorden que a una persona sin dificultades le molesta, a otra le bloquea.
2. **Teclado**: todo operable con Tab/Enter/Espacio/Escape, orden de foco lógico y foco siempre visible.
3. **Legibilidad**:
   - Contraste texto/fondo ≥ 4,5:1 (3:1 en texto grande o negrita). También en botones y estados.
   - Texto base ≥ 16 px; interlineado ≥ 1,25 × el tamaño (mejor 1,4–1,6 en lectura).
   - Unidades relativas (rem/em) para que el texto se pueda ampliar.
4. **No depender solo del color**: añade icono, texto o patrón (p. ej. error = borde rojo + icono + mensaje). Mira la pantalla en escala de grises.
5. **Estructura semántica**: encabezados en orden, `<button>` para acciones, `<a>` para navegación, `<label>` asociado a cada campo, `alt` en imágenes con significado (y `alt=""` en las decorativas), ARIA solo cuando el HTML no basta.
6. **Enlaces comprensibles fuera de contexto** (los lectores de pantalla pueden listar todos los enlaces).
7. **Áreas táctiles** ≥ 44×44 px y separadas.
8. **Movimiento**: animaciones breves, sin parpadeos, respetando `prefers-reduced-motion`.
9. **Multimedia**: subtítulos o transcripción en vídeo/audio.
10. **Comprueba**: navega solo con teclado, prueba con un lector de pantalla (VoiceOver/NVDA/TalkBack), usa un comprobador de contraste.

## Usuarios con dificultades cognitivas, de atención o memoria

(Complemento a las fuentes, útil para apps clínicas, de rehabilitación o para personas mayores.)

- **Una cosa por pantalla**: una instrucción, una acción principal. Divide tareas largas en pasos cortos.
- **Lenguaje llano**: frases cortas, verbos concretos, sin dobles negaciones ni jerga. Apoya el texto con iconos o imágenes conocidos.
- **Instrucciones en el momento**, no antes: lo que hay que hacer, junto a donde se hace; con posibilidad de volver a verlas o escucharlas.
- **Reconocer mejor que recordar**: mostrar opciones en lugar de pedir que se escriban o recuerden; mantener visible la información necesaria para el paso actual.
- **Consistencia estricta**: mismos botones, mismos colores y misma posición en todas las pantallas; los cambios desorientan más que en la población general.
- **Sin límites de tiempo** salvo que el tiempo sea lo que se mide; si los hay, que se puedan ajustar o pausar.
- **Feedback claro e inmediato** de acierto/error, sin castigo ni sonidos estridentes; mensajes positivos y orientados a la siguiente acción.
- **Reducir distractores**: nada de animaciones decorativas, anuncios, ventanas emergentes ni elementos en movimiento ajenos a la tarea.
- **Prevenir errores**: botones grandes y separados, confirmación en acciones que no se pueden deshacer, poder corregir fácilmente.
- **Fatiga**: sesiones cortas, pausas sugeridas, progreso guardado automáticamente para retomar.
- **Tamaño y contraste generosos** por defecto (texto ≥ 18 px en apps para este público), con opción de ampliar.
- **Probar con usuarios reales del perfil**, no solo con el equipo: lo que es evidente para quien diseñó rara vez lo es para quien tiene una alteración de la atención o la memoria.
