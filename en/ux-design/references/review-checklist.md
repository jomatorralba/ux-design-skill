# Interface review checklist

Use it as a guide, not a form: check only what applies to the screen and the task. Every failure you find goes into the report with its priority (high/medium/low) and a concrete fix.

## Contents
1. Quick tests
2. The 7 factors of user experience
3. Usability in detail (learnable, efficient, forgiving, satisfying)
4. Home page / first screen
5. Navigation
6. Text and content
7. Forms
8. Mobile
9. User goodwill
10. Accessibility (summary; detail in accessibility.md)

---

## 1. Quick tests

- **5 seconds:** after a glance, is it clear what it is, who it's for, and what the main action is?
- **Trunk test** (any page, no context): can you see the site/app name, this page's title, the main sections, where you are within them, how to go home and how to search?
- **Main task walkthrough:** note every point where a hurried person would stop to think or hesitate between two options.
- **Black-and-white test:** does it still make sense without color?
- **Thumb test (mobile):** can the important things be reached and hit with one hand?

## 2. The 7 factors of user experience

| Factor | Key question |
|---|---|
| Useful | Does it solve a real problem for this person? Is it a "painkiller" (needed) or a "vitamin" (nice to have)? |
| Usable | Can the task be done effectively, efficiently and without serious errors? |
| Findable | Are content and functions where people expect them? |
| Credible | Does it inspire trust (polished look, consistency, transparency, contact details, no mistakes)? |
| Desirable | Do its aesthetics and tone fit the people who use it? |
| Accessible | Can someone with visual, hearing, motor or cognitive limitations use it? |
| Valuable | Does it deliver value to the user and to whoever offers it? |

## 3. Usability in detail

**Learnable**
- Uses known signifiers and patterns (standard icons, with a text label when in doubt).
- Empty states explain what will appear there and how to start.
- Progressive disclosure: advanced options appear when needed, not all at once.
- Short onboarding focused on the 20% of features used 80% of the time; better still if the screen doesn't need it.
- Enough white space to separate groups and let content breathe.

**Efficient**
- Every step moves toward the goal and is obvious; unnecessary steps are removed (write out the task's steps and trim the list).
- Priority items (main button, alerts) stand out with saturated color; menus and secondary panels are more muted.
- Grouping (*chunking*) to reduce cognitive load when content can't be removed.
- Performance: response < 0.1 s feels instant; > 1 s needs an indicator; > 10 s loses attention.

**Forgiving**
- Undo instead of confirmation for reversible actions; confirmation only for irreversible or critical ones.
- Flexible input formats (accept "555 123 4567", "5551234567"…); the system normalizes, not the user.
- Autosave with a discreet indicator.
- Error messages in plain language, next to the field, saying what happened and how to fix it; they never blame the user.

**Satisfying**
- Microinteractions that confirm actions and give a sense of control.
- A human tone consistent with the user.
- Visible progress when the task is long.

## 4. Home page / first screen

- Clear identity and purpose (name + a tagline that says what it does, not an empty slogan).
- Obvious main action; everything else subordinate.
- Shows where to start (search, sections, start button).
- No "welcome text" that says nothing, no intros or animations that delay the task.
- Don't overload: every stakeholder wants space on the home page; prioritize by the user's task.

## 5. Navigation

- Persistent, consistent navigation on every screen (except closed flows like checkout or an exercise, where reducing it helps).
- Clear "you are here" indicator; breadcrumbs in deep hierarchies.
- Page name visible, where expected, and matching the link that led there.
- Labels in the user's words, not internal jargon.
- Visible search if there is a lot of content: one box, one button, no extra options by default.
- Information architecture validated (card sorting / tree testing) when there are many sections.

## 6. Text and content

- Designed for scanning: clear headings, short paragraphs, lists, highlighted keywords.
- No filler text or long instructions; if an instruction is essential, one sentence right where it's needed.
- Links and buttons with concrete verbs and destinations ("Download report", not "Click here" or a bare "Continue").
- Same term for the same concept throughout the interface.

## 7. Forms

- Only essential fields; every extra field lowers completion rates.
- Always a visible label (placeholder is not a substitute for a label).
- Appropriate keyboard on mobile (numeric, email, phone); autocomplete and auto-detection (e.g. city from postal code).
- Turn off autocorrect for names, emails or codes.
- Optional "show password" on mobile.
- Inline validation, when leaving the field, without erasing what was typed.
- Visible progress in multi-step forms.
- Descriptive submit button and a single primary button per screen.

## 8. Mobile

- Prioritize: less fits on a small screen; secondary things go to a second level but remain reachable.
- Touch targets ≥ 44×44 px (minimum 40×40 pt) with enough spacing.
- Tappable things look tappable without relying on *hover*.
- Allow zoom; never lock scaling.
- Performance: slow, intermittent connections are the normal case.
- Equivalent content across devices (responsive, mobile-first): don't hide key functions in the mobile version.

## 9. User goodwill

Users arrive with a reservoir of patience that every bit of friction drains.

What **drains** it: hiding information they want (prices, contact, opening hours); forcing a specific format ("no spaces or dashes"); asking for unnecessary data; marketing or effects that get in the way; a sloppy look.

What **refills** it: putting what most people come to do in plain sight; being upfront about what they want to know; saving steps; anticipating questions; making errors easy to recover from; apologizing when the system fails.

## 10. Accessibility (minimums)

- Text contrast ≥ 4.5:1 (3:1 for large or bold text).
- Base text ≥ 16 px and relative units (rem/em) so it can be enlarged.
- Information never conveyed by color alone (add an icon or text).
- Everything operable by keyboard, with visible focus.
- Images with alt text; fields with an associated label; links understandable out of context.
- Logical HTML order for screen readers; a "skip to content" link.
- See `accessibility.md` for users with cognitive impairments.
