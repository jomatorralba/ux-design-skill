---
name: ux-design
description: User experience (UX) design and review for websites and apps. Use it whenever you need to design, build, review, audit or improve an interface (screens, forms, navigation, flows, onboarding, mobile, accessibility), plan or analyze a usability test or user research, decide whether a feature is worth adding, or document the UX process (personas, user stories, journeys, wireframes, prototypes). Also use it whenever Claude is about to build an app or web page even if "UX" isn't mentioned, and for phrases like "is this clear?", "is it easy to use?", "review this screen", "make it more usable", "users get lost", "usability", "user experience".
---

# UX: design and review interfaces that don't make people think

This skill condenses a library of 19 UX reference texts (Krug's *Don't Make Me Think*; UXPin's series on process, patterns, strategy, mobile, microinteractions and gamification; the Interaction Design Foundation; UserTesting's research guides, among others) into a method you can apply. The goal is not pretty documentation but interfaces people understand at first sight and that let them get done what they came to do.

## The core idea

A good screen is **self-evident**: anyone looking at it knows what it is, what they can do and where to tap without stopping to think. Every question the interface forces ("is this clickable?", "where am I?", "why is it called that?") spends attention and goodwill. People don't read: they **scan**, pick the first reasonable option (*satisficing*) and muddle through even without understanding how the system works. Design for that real behavior, not for an ideal user who reads everything calmly.

Almost every rule follows from this:

1. **Conventions over originality.** A known pattern (logo top-left linking home, cart top-right, magnifier = search) needs no learning. Innovate only if the new thing is as clear as the conventional one.
2. **Visual hierarchy that reflects importance.** Most important, most visible; related things grouped; things that belong to something else, visually nested.
3. **Make it obvious what is clickable/tappable.** Especially on mobile, where there is no *hover* and flat design erases the cues.
4. **Remove noise.** Every element competes for attention. If it doesn't help the main task, cut it or move it to a second level.
5. **Omit words.** Cut the text in half, then cut it again. Drop empty welcome paragraphs and instructions nobody reads: the interface should explain itself.
6. **Clicks matter less than doubt.** Three obvious taps beat one ambiguous one.
7. **Immediate response.** Every action gets visible feedback (under ~0.1 s feels instant; over 1 s needs a progress indicator).
8. **Forgive mistakes.** Undo rather than confirm, autosave, flexible input formats and error messages that say what happened and how to fix it.
9. **Accessible from the start.** Contrast, size, touch targets, never relying on color alone, keyboard support. What helps people with disabilities improves the experience for everyone.
10. **Check with real people.** Arguments about "what users like" are settled by watching users, not by debating.

## What kind of task is this

Identify the mode and follow its flow. Files in `references/` are read only when a step calls for them.

### A. Review or audit an existing interface

Typical input: a screenshot, HTML/code, a URL, a description of a flow, or an app Claude just built.

1. Clarify (or infer) **who uses it, in what context, and what the main task is**. Without this, a review collapses into taste.
2. First run the **5-second test**: at a glance, is it clear what this is, who it's for and what you can do? Then the **trunk test** (dropped onto any page): can you see the site/app name, which page you're on, the main sections, where you are within them, and how to search or go back?
3. Walk through the main task step by step as a hurried person would, and note every point where they would have to stop and think.
4. Go through the checklist in `references/review-checklist.md` (7 UX factors + detailed usability + accessibility + mobile).
5. Deliver the report in the format below, prioritized. If Claude can edit the code, offer to apply the high-priority fixes.

### B. Design or build a new interface

When Claude is about to create an app, a page or a screen:

1. **Define the problem before the solution.** What concrete task does it solve, and for whom? If the "user" is "everyone", it isn't defined yet.
2. **Write the flow before drawing it.** A text outline of each screen (what content it shows, which actions it offers in brackets) reveals how many screens you need and what is superfluous. Example:
   `Home → [Start exercise] → Instructions (1 sentence + demo) → [Ready] → Exercise → Result (hits, time) → [Repeat] [Exit]`
3. **Structure before aesthetics.** First hierarchy, navigation and states (empty, loading, error, success); then color and detail. It doesn't matter how nice the paint is if the house is crooked.
4. Apply the principles in `references/patterns-and-mobile.md` (patterns, forms, mobile, microinteractions, onboarding) and `references/accessibility.md`.
5. **Review what you built using mode A** before calling it done, and test the whole flow (including errors and empty states), not just the happy path.

### C. Plan user research or a usability test

Read `references/research-and-testing.md`. Choose the method by the question (what do they need? → interviews/observation; do they understand it? → usability test; how do they group content? → card sorting; can they find things? → tree testing). By default propose Krug's lightweight test: 3 participants, realistic tasks, thinking aloud, the whole team watching, and a same-day debrief focused on the most serious problems.

### D. Decide whether to add a feature

Default answer: "no, until proven otherwise". Every feature adds noise and maintenance and can dilute the value proposition. Follow the 8 steps in `references/process-and-strategy.md`: identify the real problem, define how success will be measured, mock it up, gather feedback, release partially, measure, and decide whether it stays.

### E. UX process, documentation or strategy

Read `references/process-and-strategy.md`. Recommend only documentation that will actually be used: the best deliverable is the one that moves the product forward (a testable prototype is usually worth more than ten pages of specs).

## Review report format (mode A)

Use this structure, with no filler:

```
## Summary
2–3 sentences: what works, what the main problem is and its impact.

## Problems by priority
### High — prevents or endangers completing the task
- **[Where]** What happens → why it hurts the user (principle) → concrete fix.
### Medium — causes doubt, errors or slowness
- …
### Low — polish
- …

## What already works (keep)
- …

## Recommended next step
One action, e.g. "apply the 3 high-priority fixes and test with 3 users".
```

Priority criteria: **High** if a reasonable person couldn't complete the task, would make a consequential error, or couldn't use it for accessibility reasons; **Medium** if they complete it with doubts, detours or recoverable errors; **Low** for consistency, aesthetics or microcopy. Every fix must be concrete (exact button text, size, position, what to remove), not "improve clarity". Prefer small, cheap fixes that solve the problem over full redesigns.

## Common mistakes to watch for

- **Designing for yourself.** The designer knows the system; the user doesn't. The question isn't "do I like it?" but "does it work for this person in this situation?".
- **Confusing UI with UX.** A beautiful interface can be a bad experience if the flow, timing or text fail.
- **The "average user" doesn't exist.** There are concrete people with concrete tasks; debating in the abstract goes nowhere.
- **More features ≠ better product.** Too many options is the most frequent cause of confusing interfaces.
- **Shallow gamification.** Points and badges without a real cue → action → reward → investment loop don't motivate; they distract.

## References (read them when a step calls for it)

| File | When |
|---|---|
| `references/review-checklist.md` | Reviewing/auditing any interface (mode A) and checking what you build (mode B) |
| `references/patterns-and-mobile.md` | Designing screens: navigation, forms, mobile, feedback, microinteractions, onboarding, gamification, credibility |
| `references/accessibility.md` | Whenever users may have visual, motor or cognitive difficulties, or when finalizing a design |
| `references/research-and-testing.md` | Planning interviews, usability tests or choosing a research method |
| `references/process-and-strategy.md` | Design process, deliverables, personas, user/job stories, sprints, agile UX, feature validation, metrics |
