# UX Design Skill para Claude

**Una skill de Claude que diseña y revisa interfaces que no hacen pensar.**

Esta skill convierte los principios de la usabilidad web (*Don't Make Me Think*, de Steve Krug, y una biblioteca de guías de UX sobre proceso, patrones, móvil, accesibilidad e investigación) en un método que Claude aplica solo cada vez que diseña, construye o revisa una web o una app.

Está escrita en **castellano** y tiene un apartado propio de **accesibilidad cognitiva**: cómo diseñar para personas con dificultades de atención, memoria o fatiga (daño cerebral adquirido, personas mayores, rehabilitación).

> 🇬🇧 *English summary below.*

---

## Qué hace

| Encargo | Qué hace Claude con la skill |
|---|---|
| **Revisar una pantalla** (captura, HTML, URL) | Aplica las pruebas de los 5 segundos y del «maletero», recorre la tarea principal y entrega un informe con los problemas ordenados por prioridad alta, media o baja. Cada problema lleva una propuesta concreta. |
| **Diseñar o construir una app** | Define el problema y escribe el flujo en texto antes de dibujarlo. Se ocupa primero de la estructura y después de la estética, contempla los estados vacíos, de carga y de error, y se autorrevisa antes de entregar. |
| **Test de usabilidad** | Elige el método de investigación y monta un test ligero al estilo Krug: 3 participantes, guion para el facilitador, tareas sin pistas y conclusiones el mismo día. |
| **¿Añadimos esta funcionalidad?** | Parte de que la respuesta es «no» y aplica 8 pasos de validación: qué problema resuelve, cómo medir el éxito, maqueta, lanzamiento parcial y decisión. |
| **Proceso y estrategia UX** | Personas, user stories y job stories, journey maps, wireframes, prototipos, sprints de diseño, UX ágil y métricas. |

### Ejemplo

> «Revisa la usabilidad de esta pantalla de mi app de entrenamiento de atención. La usan pacientes con daño cerebral desde una tablet.»

Claude devuelve un informe de este tipo:

```
## Resumen
El paciente no puede saber qué tiene que buscar ni si lo está haciendo bien...

## Problemas, por prioridad
### Alta
- [Feedback] Acierto/error solo con verde/rojo → invisible con daltonismo →
  añadir ✓/✗ dentro de la celda y sonido suave desactivable.
- [Cuadrícula] Celdas de 32 px con 2 px de separación → errores de pulsación →
  celdas de 56 px con 8 px de separación.
...
```

---

## Instalación

**Claude Code**

```bash
git clone https://github.com/jomatorralba/ux-design-skill.git
cp -r ux-design-skill/ux-design ~/.claude/skills/
```

(o dentro de `.claude/skills/` de un proyecto concreto).

**Claude.ai / app de escritorio**

Descarga [`ux-design.skill`](ux-design.skill) de este repositorio (o comprime la carpeta `ux-design/` en un `.zip`) y súbelo en la sección de Skills de los ajustes.

Una vez instalada, Claude la activa solo cuando hace falta. No hay que invocarla.

---

## Estructura

```
ux-design/
├── SKILL.md                         # Principios centrales y flujos de trabajo
├── references/
│   ├── checklist-revision.md        # Lista de comprobación para auditar interfaces
│   ├── patrones-y-movil.md          # Patrones, formularios, móvil, microinteracciones, onboarding, gamificación
│   ├── accesibilidad.md             # WCAG básico + accesibilidad cognitiva
│   ├── investigacion-y-tests.md     # Métodos, entrevistas, test de usabilidad, guion
│   └── proceso-y-estrategia.md      # Proceso, entregables, validar funcionalidades, métricas
└── evals/                           # Casos de prueba (formato de `claude plugin eval`)
```

Los documentos de referencia se cargan solo cuando el paso lo requiere (*progressive disclosure*), para que la skill no ocupe contexto innecesario.

## Pruebas

En `ux-design/evals/` hay casos de prueba reales con criterios verificables. Con Claude Code se pueden ejecutar así:

```bash
cd ux-design && claude plugin eval . --allow-tools Write,Edit,Bash --scaffold
```

---

## Fuentes

La skill es una **síntesis propia, redactada desde cero**, a partir de la lectura de estas obras. No contiene reproducciones de sus textos. Para profundizar, recomiendo leer los originales:

- Steve Krug, *Don't Make Me Think, Revisited* (New Riders, 2014)
- UXPin: *The Guide to UX Design Process & Documentation*, *UX Design Process Best Practices*, *The Elements of Successful UX Design*, *The Field Guide to UX Strategy*, *UX Design for Startups*, *Designing Better UX with UI Patterns*, *UX Design 2015–2016*, *Timeless UX Design Trends*, *UX Gamification Redefined*, *Agile UX in the Enterprise*, *3 Common UX Mistakes*, *10 Pro Tips to a Smarter UX Design Process*
- Interaction Design Foundation: *The Basics of UX Design*
- UserTesting: *The UX Research Methodology Guidebook*
- Usabilla: *Idiot Buttons – The Placebo in UX Design*
- *Mobile Commerce UX Design Best Practices*
- *Getting Started with UX Design Process & Documentation*
- *8 Steps to Building Features Your Users Actually Want* (basado en *Running Lean*, de Ash Maurya)

Este proyecto no está afiliado a ninguno de los autores ni editoriales mencionados.

---

## Autor

**José María Torralba Muñoz**: neuropsicólogo clínico y CEO de **Neuroinn** (Granada), donde desarrolla rehabilitación con realidad virtual, evaluación neuropsicológica y software clínico.
GitHub: [@jomatorralba](https://github.com/jomatorralba)

Creada con la ayuda de Claude y su *skill-creator*.

## Licencia

[MIT](LICENSE): úsala, modifícala y compártela libremente. Si te resulta útil, una ⭐ siempre se agradece.

---

## 🇬🇧 English summary

**UX Design Skill for Claude**: a Claude skill (written in Spanish) that applies Steve Krug's *Don't Make Me Think* principles and a library of UX guides whenever Claude designs, builds or reviews a web page or app. It produces prioritized usability reviews with concrete fixes, plans lightweight usability tests, validates feature requests and covers UX process and strategy. It includes a dedicated section on **cognitive accessibility** (attention, memory and fatigue), drawn from clinical neurorehabilitation practice.

Install: copy `ux-design/` to `~/.claude/skills/` (Claude Code), or upload `ux-design.skill` in the Skills section of Claude.ai settings. MIT licensed.
