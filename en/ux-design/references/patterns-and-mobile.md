# Patterns, mobile, feedback and motivation

## Contents
1. Interface patterns
2. Information architecture and navigation
3. Forms and data entry
4. Mobile and multi-device design
5. Feedback and microinteractions
6. Sense of control ("placebo" buttons)
7. Onboarding
8. Meaningful gamification
9. Personalization
10. Credibility and trust

---

## 1. Interface patterns

A pattern is a proven solution to a recurring problem (pagination, tabs, search, cart, breadcrumbs, cards, empty states…). They work because users have already learned them elsewhere and don't have to think.

- **Use the expected pattern** for the problem: tabs for parallel views at the same level, an accordion for long content consulted in parts, a step-by-step wizard for long linear tasks, cards for heterogeneous collections.
- **Adapt, don't just copy**: the pattern solves the general problem; tune it to the specific context and test it with users.
- **Stay consistent**: a pattern behaves the same throughout the app (same primary action color, same "back" position, same error style).
- **Recognition and reward** patterns (progress, achievements, confirmations) motivate when they reinforce the task, not when they interrupt it.
- To improve an existing pattern: identify the problem → review how others solve it → prototype variants → test → document the chosen one.

## 2. Information architecture and navigation

- Organize around the user's mental model, not the org chart or the database structure.
- Structure types: hierarchical (most common), sequential (linear flows), matrix (several ways to get somewhere), database/faceted (catalogs), flat (few sections).
- Common menus: top bar, sidebar, hamburger (only if what it hides is secondary; hiding reduces use), bottom tabs on mobile (3–5 main destinations), mega menu for large catalogs.
- Validate with **card sorting** (how people group things) and **tree testing** (whether they find things in the proposed structure).

## 3. Forms and data entry

- Minimize typing: pickers, sensible defaults, autocomplete, auto-detection, address lookup.
- Correct keyboard for the field (`type="email"`, `inputmode="numeric"`, `type="tel"`).
- Real-time error alerts next to the field, without waiting for the whole form to be submitted.
- Descriptive buttons ("Save results" rather than "Next", "OK" or "Submit").
- In multi-step processes: a progress indicator, the ability to go back without losing data, and reduced outside navigation to avoid distraction.
- Ask for sign-up only when it gives the user something; offer to continue without an account if possible.

## 4. Mobile and multi-device design

- **Mobile-first**: designing for the small screen first forces prioritization; then scale up.
- **Consistent experience across devices**: same functions and essential content; the layout changes, not what you can do. Responsive (one fluid base) is usually enough; adaptive when the usage context changes a lot.
- **Continuity**: start on one device and continue on another (saved progress).
- Limited space → every element must justify itself; secondary things one tap away.
- No *hover*: interaction cues must be visible (button shape, contrast, icons with labels).
- Careful with flat design: if everything is flat, nothing looks pressable.
- Speed: optimized images, little blocking JavaScript, reasonable behavior on slow networks.
- Allow zoom and free orientation.
- Touch accessibility: targets ≥ 44 px, spacing between them, destructive actions away from frequent ones.

## 5. Feedback and microinteractions

A microinteraction is a small moment with a single purpose (favoriting, toggling a setting, sending, pull to refresh). It has 4 parts:

1. **Trigger**: what starts it (user action or system condition).
2. **Rules**: what happens and what doesn't.
3. **Feedback**: what the user sees/hears/feels that confirms the result.
4. **Loops and modes**: what happens with repeated use or over time.

Good practices:
- Near-instant response (~0.1 s).
- Keep the user informed: a loading bar or status during waits.
- One unified visual language for all microinteractions.
- Use existing elements before adding new ones.
- Think about the 100th time: what delights the first time can annoy later; keep it short and unobtrusive.
- Human tone in messages.
- Purposeful animations (orient, confirm, show relationships), short, and respectful of `prefers-reduced-motion`.

## 6. Sense of control ("placebo" buttons)

People tolerate waiting or automation better when they feel they influence it (the illusion of control). Honest applications:
- A **refresh** button even if content updates by itself.
- A **save** button even with autosave: it reassures.
- **Progress** indicators and status messages ("Preparing your report…") during automatic processes.
- Letting users adjust personalization (even if the system already decides well).

Use it to reduce anxiety, never to mislead about what the system does.

## 7. Onboarding

- Ideally: an interface that doesn't need it. If it's needed, short and optional.
- Show rather than explain: images, demos, learning by doing with the first real task.
- Focus on core functions; advanced ones are discovered later (progressive disclosure).
- A completeness indicator if there are several steps.
- Useful empty states: what will go here and a button to get started.

## 8. Meaningful gamification

It works when it builds on the **habit loop**: cue → action → reward → investment (the user puts something of themselves in that brings them back).

- Avoid the superficial: points, badges and leaderboards bolted on top don't motivate by themselves and can feel patronizing.
- The mechanic should reinforce the useful task (learning, training, completing), not distract from it.
- Visible progress and achievable goals; difficulty that adjusts to the user's level.
- Variable, meaningful rewards (mastery, progress, unlocking content) over empty accumulation.
- Be careful with public competition if it can demotivate or expose those who do worse; comparing with oneself is usually safer.

## 9. Personalization

- **Personalization** (the system adapts based on user data) vs **customization** (the user adjusts). Combine both and leave control with the user.
- Contextualize (time, location, history) when it helps, without being intrusive: explain why something is shown and ask only for the data you need.

## 10. Credibility and trust

- First impression: within seconds users decide whether to stay; visual appearance is the first trust criterion.
- Visual order, consistency, no mistakes or typos.
- Transparency: who is behind it, contact details, what is done with data, clear prices.
- Social proof when it's real (verifiable testimonials, usage figures).
- Visible security at sensitive moments (personal data, payments).
