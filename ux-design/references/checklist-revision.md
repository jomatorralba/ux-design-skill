# Lista de comprobación para revisar una interfaz

Úsala como guía, no como formulario: marca solo lo que aplique a la pantalla y la tarea. Cada fallo que encuentres va al informe con su prioridad (alta/media/baja) y una propuesta concreta.

## Índice
1. Pruebas rápidas
2. Los 7 factores de la experiencia
3. Usabilidad en detalle (aprendible, eficiente, tolerante, satisfactoria)
4. Página de inicio / primera pantalla
5. Navegación
6. Texto y contenido
7. Formularios
8. Móvil
9. Buena voluntad del usuario
10. Accesibilidad (resumen; detalle en accesibilidad.md)

---

## 1. Pruebas rápidas

- **5 segundos:** tras un vistazo, ¿se sabe qué es, para quién, y cuál es la acción principal?
- **Maletero** (página cualquiera, sin contexto): ¿se ve el nombre del sitio/app, el título de esta página, las secciones principales, dónde estoy dentro de ellas, cómo volver al inicio y cómo buscar?
- **Recorrido de la tarea principal:** apunta cada punto en que una persona con prisa se pararía a pensar o dudaría entre dos opciones.
- **Prueba en blanco y negro:** ¿se entiende sin color?
- **Prueba del pulgar (móvil):** ¿se alcanza y acierta lo importante con una mano?

## 2. Los 7 factores de la experiencia

| Factor | Pregunta clave |
|---|---|
| Útil | ¿Resuelve un problema real de esta persona? ¿Es «analgésico» (necesario) o «vitamina» (agradable)? |
| Usable | ¿Se consigue la tarea con eficacia, eficiencia y sin errores graves? |
| Encontrable | ¿Se encuentra el contenido y las funciones donde se esperan? |
| Creíble | ¿Inspira confianza (aspecto cuidado, coherencia, transparencia, datos de contacto, sin errores)? |
| Deseable | ¿Tiene una estética y tono que encajan con quien lo usa? |
| Accesible | ¿Lo puede usar alguien con limitaciones visuales, auditivas, motoras o cognitivas? |
| Valioso | ¿Aporta valor al usuario y a quien lo ofrece? |

## 3. Usabilidad en detalle

**Aprendible**
- Usa signos y patrones conocidos (iconos estándar con etiqueta de texto cuando haya duda).
- Los estados vacíos explican qué aparecerá ahí y cómo empezar.
- Revelación progresiva: lo avanzado aparece cuando hace falta, no todo a la vez.
- Onboarding breve, centrado en el 20 % de funciones que se usan el 80 % del tiempo; mejor aún si la pantalla no lo necesita.
- Espacio en blanco suficiente para separar grupos y dejar respirar el contenido.

**Eficiente**
- Cada paso acerca a la meta y es obvio; los pasos superfluos se eliminan (escribe la lista de pasos de la tarea y recórtala).
- Lo prioritario (botón principal, alertas) destaca con color saturado; menús y paneles secundarios, más apagados.
- Agrupación (*chunking*) para reducir carga cognitiva cuando no se puede quitar contenido.
- Rendimiento: respuesta < 0,1 s se percibe inmediata; > 1 s necesita indicador; > 10 s pierde la atención.

**Tolerante a errores**
- Deshacer en lugar de pedir confirmación para acciones reversibles; confirmación solo para lo irreversible o crítico.
- Formatos de entrada flexibles (acepta «600 123 456», «600123456»…); el sistema normaliza, no el usuario.
- Autoguardado con un indicador discreto.
- Mensajes de error en lenguaje claro, junto al campo, diciendo qué pasó y cómo solucionarlo; nunca culpan al usuario.

**Satisfactoria**
- Microinteracciones que confirman las acciones y dan sensación de control.
- Tono humano y coherente con el usuario.
- Progreso visible cuando la tarea es larga.

## 4. Página de inicio / primera pantalla

- Identidad y propósito claros (nombre + lema que diga qué hace, no un eslogan vacío).
- Acción principal evidente; el resto, subordinado.
- Muestra por dónde empezar (búsqueda, secciones, botón de inicio).
- Nada de «texto de bienvenida» que no informa ni de animaciones/intros que retrasan la tarea.
- No sobrecargar: cada actor interesado quiere su espacio en la portada; priorizar según la tarea del usuario.

## 5. Navegación

- Navegación persistente y coherente en todas las pantallas (salvo flujos cerrados como un formulario de pago o un ejercicio, donde conviene reducirla).
- Indicador «estás aquí» claro; migas de pan en jerarquías profundas.
- Nombre de página visible, en el sitio esperado y coincidente con el enlace que llevó hasta ella.
- Etiquetas con palabras del usuario, no jerga interna.
- Búsqueda visible si hay mucho contenido: una caja, un botón, sin opciones extra por defecto.
- Arquitectura de información validada (card sorting / tree testing) cuando hay muchas secciones.

## 6. Texto y contenido

- Diseñado para escanear: títulos claros, párrafos cortos, listas, palabras clave resaltadas.
- Sin texto de relleno ni instrucciones largas; si una instrucción es imprescindible, una frase en el punto donde se necesita.
- Enlaces y botones con verbos y destinos concretos («Descargar informe», no «Haz clic aquí» ni «Continuar» a secas).
- Mismo término para el mismo concepto en toda la interfaz.

## 7. Formularios

- Solo los campos imprescindibles; cada campo extra reduce la tasa de finalización.
- Etiqueta visible siempre (el placeholder no sustituye a la etiqueta).
- Tipo de teclado adecuado en móvil (numérico, email, teléfono); autocompletado y autodetección (p. ej. ciudad a partir del código postal).
- Desactivar autocorrector en nombres, correos o códigos.
- Mostrar contraseña opcional en móvil.
- Validación en línea, al salir del campo, sin borrar lo escrito.
- Progreso visible en formularios de varios pasos.
- Botón de envío descriptivo y un único botón principal por pantalla.

## 8. Móvil

- Prioriza: en pantalla pequeña cabe menos; lo secundario va a un segundo nivel, pero sigue accesible.
- Áreas táctiles ≥ 44×44 px (mínimo 40×40 pt) con separación suficiente.
- Que se vea qué es tocable sin depender del *hover*.
- Permitir zoom; no bloquear la escala.
- Rendimiento: conexión lenta e intermitente es el caso normal.
- Contenido equivalente entre dispositivos (diseño responsive, mobile-first): no esconder funciones clave en la versión móvil.

## 9. Buena voluntad del usuario

El usuario llega con una reserva de paciencia que cada fricción vacía.

Lo que la **vacía**: esconder información que busca (precios, contacto, horarios); obligar a un formato concreto («sin espacios ni guiones»); pedir datos innecesarios; marketing o efectos que se interponen; aspecto descuidado.

Lo que la **llena**: dejar a la vista lo que la mayoría viene a hacer; decir con franqueza lo que quiere saber; ahorrar pasos; anticipar preguntas; facilitar la recuperación de errores; disculparse cuando el sistema falla.

## 10. Accesibilidad (mínimos)

- Contraste de texto ≥ 4,5:1 (3:1 para texto grande o en negrita).
- Texto base ≥ 16 px y tamaños relativos (rem/em) para permitir ampliar.
- Información nunca transmitida solo por color (añade icono o texto).
- Todo operable con teclado y con foco visible.
- Imágenes con texto alternativo; campos con etiqueta asociada; enlaces comprensibles fuera de contexto.
- Orden del HTML lógico para lectores de pantalla; enlace «saltar al contenido».
- Ver `accesibilidad.md` para usuarios con alteraciones cognitivas.
