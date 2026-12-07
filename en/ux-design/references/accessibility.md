# Accessibility

Accessibility is not an add-on: a clear, consistent, legible interface already solves much of it. Designing for the extremes improves the experience for everyone (universal design). In many jurisdictions (e.g. the EU) it is also a legal obligation.

## Fundamentals
1. **Get the basics right**: clean screens and consistent navigation. Clutter that annoys one person blocks another.
2. **Keyboard**: everything operable with Tab/Enter/Space/Escape, logical focus order, focus always visible.
3. **Legibility**:
   - Text/background contrast ≥ 4.5:1 (3:1 for large or bold text). Buttons and states too.
   - Base text ≥ 16 px; line height ≥ 1.25 × font size (better 1.4–1.6 for reading).
   - Relative units (rem/em) so text can be enlarged.
4. **Don't rely on color alone**: add an icon, text or pattern (e.g. error = red border + icon + message). Look at the screen in grayscale.
5. **Semantic structure**: headings in order, `<button>` for actions, `<a>` for navigation, a `<label>` tied to every field, `alt` on meaningful images (and `alt=""` on decorative ones), ARIA only when HTML isn't enough.
6. **Links understandable out of context** (screen readers can list all links).
7. **Touch targets** ≥ 44×44 px and spaced apart.
8. **Motion**: short animations, no flashing, respect `prefers-reduced-motion`.
9. **Media**: captions or transcripts for video/audio.
10. **Check**: navigate with the keyboard only, try a screen reader (VoiceOver/NVDA/TalkBack), use a contrast checker.

## Users with cognitive, attention or memory difficulties

(A complement to the sources, drawn from clinical neurorehabilitation practice; useful for clinical, rehabilitation or older-adult apps.)

- **One thing per screen**: one instruction, one main action. Break long tasks into short steps.
- **Plain language**: short sentences, concrete verbs, no double negatives or jargon. Support text with familiar icons or images.
- **Instructions in the moment**, not beforehand: what to do, right where it's done; with the option to see or hear them again.
- **Recognition over recall**: show options instead of asking people to type or remember them; keep the information needed for the current step visible.
- **Strict consistency**: same buttons, colors and positions on every screen; changes disorient more than in the general population.
- **No time limits** unless time is what's being measured; if there are any, they can be adjusted or paused.
- **Clear, immediate feedback** on right/wrong, with no punishment or harsh sounds; positive messages focused on the next action.
- **Reduce distractors**: no decorative animations, ads, pop-ups or moving elements unrelated to the task.
- **Prevent errors**: large, well-spaced buttons, confirmation for actions that can't be undone, easy correction.
- **Fatigue**: short sessions, suggested breaks, progress saved automatically so people can resume.
- **Generous size and contrast** by default (text ≥ 18 px in apps for this audience), with the option to enlarge.
- **Test with real users of that profile**, not just the team: what is obvious to the designer is rarely obvious to someone with an attention or memory impairment.
