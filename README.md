# UX Design Skill for Claude

**A Claude skill that designs and reviews interfaces that don't make people think.**

🇬🇧 English · 🇪🇸 [Español](README.es.md)

This skill turns the principles of web usability (Steve Krug's *Don't Make Me Think* plus a library of UX guides on process, patterns, mobile, accessibility and research) into a method Claude applies automatically whenever it designs, builds or reviews a web page or an app.

It comes in **English and Spanish**, and includes a dedicated section on **cognitive accessibility**: how to design for people with attention, memory or fatigue difficulties (acquired brain injury, older adults, rehabilitation). That section comes from clinical neurorehabilitation practice.

---

## What it does

| Task | What Claude does with the skill |
|---|---|
| **Review a screen** (screenshot, HTML, URL) | Runs the 5-second test and the "trunk test", walks through the main task, and returns a report with problems ranked high, medium or low. Every problem comes with a concrete fix. |
| **Design or build an app** | Defines the problem and writes the flow in text before drawing it. Puts structure before aesthetics, covers empty, loading and error states, and reviews its own work before delivering. |
| **Usability test** | Picks the research method and sets up a lightweight Krug-style test: 3 participants, a facilitator script, hint-free tasks and a same-day debrief. |
| **Should we add this feature?** | Starts from "no" and applies 8 validation steps: what problem it solves, how to measure success, a mockup, a partial release, then a decision. |
| **UX process and strategy** | Personas, user and job stories, journey maps, wireframes, prototypes, design sprints, agile UX and metrics. |

### Example

> "Review the usability of this screen from my attention-training app. It's used by brain-injury patients on a tablet."

Claude returns a report like this:

```
## Summary
The patient can't tell what they're supposed to look for or whether they're doing it right...

## Problems by priority
### High
- [Feedback] Right/wrong shown only in green/red → invisible to color-blind users →
  add ✓/✗ inside the cell and an optional soft sound.
- [Grid] 32 px cells with 2 px gaps → mis-taps →
  56 px cells with 8 px gaps.
...
```

---

## Installation

Pick one language and install it. Both versions are named `ux-design`, so don't install the two at once.

**Claude Code**

```bash
git clone https://github.com/jomatorralba/ux-design-skill.git
cp -r ux-design-skill/en/ux-design ~/.claude/skills/     # English
# or
cp -r ux-design-skill/es/ux-design ~/.claude/skills/     # Español
```

You can also copy it into a project's `.claude/skills/` folder.

**Claude.ai / desktop app**

Download [`ux-design-en.skill`](ux-design-en.skill) or [`ux-design-es.skill`](ux-design-es.skill) and upload it in the Skills section of settings. The file is a zip, so you can also zip the folder yourself.

Once installed, Claude uses the skill whenever it's relevant. You don't need to call it.

---

## Structure

```
en/ux-design/                       es/ux-design/
├── SKILL.md                        ├── SKILL.md
├── references/                     ├── references/
│   ├── review-checklist.md         │   ├── checklist-revision.md
│   ├── patterns-and-mobile.md      │   ├── patrones-y-movil.md
│   ├── accessibility.md            │   ├── accesibilidad.md
│   ├── research-and-testing.md     │   ├── investigacion-y-tests.md
│   └── process-and-strategy.md     │   └── proceso-y-estrategia.md
└── evals/                          └── evals/
```

`SKILL.md` holds the core principles and workflows. The reference files load only when a step needs them (*progressive disclosure*), so the skill keeps Claude's context lean.

## Tests

Each version has test cases with verifiable criteria in `evals/` (the `claude plugin eval` format). With Claude Code:

```bash
cd en/ux-design && claude plugin eval . --allow-tools Write,Edit,Bash --scaffold
```

---

## Sources

The skill is an **original synthesis, written from scratch** after reading these works. It doesn't reproduce their text. To go deeper, read the originals:

- Steve Krug, *Don't Make Me Think, Revisited* (New Riders, 2014)
- UXPin: *The Guide to UX Design Process & Documentation*, *UX Design Process Best Practices*, *The Elements of Successful UX Design*, *The Field Guide to UX Strategy*, *UX Design for Startups*, *Designing Better UX with UI Patterns*, *UX Design 2015–2016*, *Timeless UX Design Trends*, *UX Gamification Redefined*, *Agile UX in the Enterprise*, *3 Common UX Mistakes*, *10 Pro Tips to a Smarter UX Design Process*
- Interaction Design Foundation: *The Basics of UX Design*
- UserTesting: *The UX Research Methodology Guidebook*
- Usabilla: *Idiot Buttons – The Placebo in UX Design*
- *Mobile Commerce UX Design Best Practices*
- *Getting Started with UX Design Process & Documentation*
- *8 Steps to Building Features Your Users Actually Want* (based on Ash Maurya's *Running Lean*)

This project isn't affiliated with any of the authors or publishers listed.

---

## Author

**José María Torralba Muñoz** is a clinical neuropsychologist and CEO of **Neuroinn** (Granada, Spain). He builds VR-based rehabilitation, neuropsychological assessment tools and clinical software.
GitHub: [@jomatorralba](https://github.com/jomatorralba)

Built with Claude and its *skill-creator*.

## License

[MIT](LICENSE): free to use, modify and share. If you find it useful, a ⭐ is always appreciated.
