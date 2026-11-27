---
name: "design-audit"
description: "Score and audit UI screenshots, URLs or screen recordings on a 10-point usability + design-quality rubric with pinned, principle-backed findings. Use for audits, quick reviews, a11y, A/B, flows."
---

# Design Audit

One rubric, six modes. Every score has evidence, every finding names the principle it rests on, and anything that can be measured is measured with code instead of eyeballed.

Reply in the user's language. Principle names (Fitts's law, WCAG 1.4.3) stay in English.

## 1. Pick the mode

| Mode | Trigger | Output |
|---|---|---|
| **Full audit** (default) | "audit", "review", "score this" | 10-pt score, breakdown, all findings pinned on the image |
| **Quick review** | "quick", "top issues", "fast" | Score + the 3 highest-impact fixes only. No breakdown table. |
| **Accessibility** | "a11y", "WCAG", "contrast" | Pass/fail per check at AA (or AAA if asked), measured values |
| **A/B** | two versions of the same screen | Winner, per-criterion comparison, reasons |
| **Flow** | 2+ screens of one task in order | Step-by-step friction, where users stall or drop |
| **Recording** | video of a prototype/product | Unresponsive moments, waits, unnecessary steps, with timestamps |

## 2. Gather input

- **Screenshots:** accept 1–6 images. Note each one's pixel size; if it's a 2x/3x retina export, divide by the scale factor before applying any px rule.
- **URL:** if a browser tool is available, capture desktop (1440 wide) and mobile (390 wide). If the DOM is reachable, run real checks (computed contrast, font sizes, labels, target sizes) instead of estimating from pixels.
- **Recording:** extract frames with `ffmpeg -i in.mp4 -vf fps=4 frames/%04d.png`. Find stretches with no visual change between consecutive frames after a user action; those are waits.
- **Context:** before judging, state in one line what the screen is, who it's for and the user's main goal on it. If you can't tell, ask once or state your assumption. Usefulness and desirability can't be scored without this.

## 3. Measure before judging

Do these with code whenever pixels or DOM are available. They are facts, not opinions.

```python
# WCAG contrast ratio
def _lin(v):
    v /= 255
    return v / 12.92 if v <= 0.04045 else ((v + 0.055) / 1.055) ** 2.4
def lum(rgb):
    r, g, b = rgb[:3]
    return 0.2126 * _lin(r) + 0.7152 * _lin(g) + 0.0722 * _lin(b)
def contrast(a, b):
    hi, lo = sorted([lum(a), lum(b)], reverse=True)
    return (hi + 0.05) / (lo + 0.05)
# Sample text color = darkest/most-saturated pixel cluster inside the text box,
# background = dominant color of the box border. Use PIL Image.getcolors().
```

Measure: text and icon contrast, body text size, line height, characters per line (box width / avg glyph width ≈ 0.5 × font size), tap/click target sizes, number of typefaces and sizes in use, spacing values (do they sit on a 4/8 grid?).

## 4. The score: 10 points

Score each criterion separately with written evidence, then add them up with arithmetic. Never pick a total first and back-fill.

### 4a. Usability: 5 points (Nielsen's 10 heuristics, 0.5 each)

Each heuristic gets **0, 0.25 or 0.5**, or **N/A** if it genuinely can't be judged from what was provided.

| # | Heuristic | Look for on a screen | Often N/A when |
|---|---|---|---|
| H1 | Visibility of system status | Current location, selected states, progress, loading/saving feedback | — |
| H2 | Match with the real world | User's language not internal jargon, familiar icons, logical order | — |
| H3 | User control and freedom | Back, cancel, undo, close, escape from modals | Static marketing page |
| H4 | Consistency and standards | Same thing looks and behaves the same; platform conventions (Jakob's law) | — |
| H5 | Error prevention | Constraints, sensible defaults, confirmations for destructive actions, inline validation | No inputs or actions |
| H6 | Recognition over recall | Visible options, labels on icons, recent items, no remembering across screens | — |
| H7 | Flexibility and efficiency | Shortcuts, search, filters, bulk actions, saved preferences | Single-purpose simple screen |
| H8 | Aesthetic and minimalist design | Every element earns its place; clear hierarchy; no noise | — |
| H9 | Help with errors | Plain-language error messages that say what happened and how to fix it | No error state shown |
| H10 | Help and documentation | Contextual help, tooltips, empty-state guidance where the task is complex | Simple self-evident task |

Anchors: **0.5** = no meaningful violation. **0.25** = minor or major issues that slow users. **0** = a critical violation or several major ones.

**N/A rescaling:** usability = (sum of applicable scores ÷ (0.5 × number applicable)) × 5. If fewer than 6 heuristics are applicable, say the usability score is low-confidence and ask for more screens or states (errors, loading, empty).

### 4b. Design quality: 5 points (1 each, steps of 0.25)

**Good design (Dieter Rams).** Check the screen against: useful, understandable, unobtrusive, honest (no fake urgency, no dark patterns), thorough down to the last detail (alignment, spacing, edge states), as little design as possible, aesthetic, long-lasting (not trend-chasing), innovative where it helps, and efficient (no wasted weight or steps).
- 1 = deliberate, restrained, polished in details. 0.5 = solid but noisy or inconsistent details. 0 = decoration over function, sloppy details, or a dishonest pattern.

**Desirability.** Does it make the target user want to use it? Visual appeal, brand personality, emotional tone (Norman's visceral level), aesthetic-usability effect.
- 1 = distinctive and appealing for its audience. 0.5 = generic/template feel. 0 = off-putting or mismatched with audience.

**Usefulness.** Does the screen solve the user's real job? Is the primary action obvious and the key content present?
- 1 = goal achievable and prioritized. 0.5 = goal achievable but buried or diluted. 0 = the core need isn't served.

**Accessibility (WCAG).** Use the measurements from step 3.
- 1 = all text meets AA contrast, targets ≥ 24 px, inputs labeled, info not by color alone. 0.5 = 1–3 non-critical failures. 0 = body text or primary actions fail contrast, or key controls unlabeled.

**Credibility.** Would a cautious user trust it? (Fogg / Stanford web credibility.) Real company/contact info, consistent professional finish, no typos, up-to-date content, verifiable claims, restrained ads, clear pricing, trust signals near risky actions (payment, sign-up).
- 1 = trustworthy at every risk point. 0.5 = missing trust signals or a few rough edges. 0 = looks unfinished, misleading, or hides costs.

### 4c. Calibration

- 9+ is rare: best-in-class, nothing above Minor. Most shipped products land 6–8. Below 5 means critical problems.
- Same input must give the same score. Judge against the anchors, not against your mood or the last screen.
- For important audits, score twice independently and average; if a criterion differs by more than 0.25, re-examine its evidence.

## 5. Findings

Every finding has: **location** (screen + bounding box `[x, y, w, h]` in image pixels), **severity**, **principle**, **issue**, **why it matters**, **fix**. A finding with no principle is an opinion; drop it or find the principle.

### Severity (Nielsen's scale)

| Level | Nielsen | Meaning | Color |
|---|---|---|---|
| Critical | 4 | Stops users from completing the task | `#D92D20` |
| Major | 3 | Significantly slows or confuses users | `#F79009` |
| Minor | 2 | Small friction, users get past it | `#2E90FA` |
| Cosmetic | 1 | Polish; doesn't affect use | `#98A2B3` |

Rate by impact × frequency × persistence (will users hit it once or every time?).

### Principle library (cite these)

**Gestalt:** Proximity, Similarity, Common region, Closure, Continuity, Figure/ground, Symmetry, Uniform connectedness, Prägnanz (simplicity).

**Laws of UX:**
- *Fitts* — target time depends on size and distance; primary actions big and near.
- *Hick* — more choices, slower decisions; reduce or group options.
- *Miller / chunking* — working memory is small; group into chunks.
- *Jakob* — users expect your product to work like the ones they already use.
- *Von Restorff* — the different thing gets noticed; make only the key item stand out.
- *Serial position* — first and last items are remembered best.
- *Peak-end* — experiences are judged by their peak and ending; polish success states.
- *Doherty threshold* — keep response under 400 ms or show feedback.
- *Tesler* — complexity can't vanish; the system should absorb it, not the user.
- *Pareto* — 80% of use comes from 20% of features; prioritize those.
- *Occam* — among equal solutions, the simplest wins.
- *Postel* — accept flexible input (formats, spaces, case), output consistently.
- *Zeigarnik* — unfinished tasks stick; show progress to pull users to completion.
- *Goal-gradient* — motivation rises near the goal; show how close users are.
- *Aesthetic-usability effect* — attractive designs are perceived as easier.
- *Cognitive load / choice overload* — every extra decision costs.

**Cognitive biases (also flag when exploited dishonestly):** Halo effect (one strong impression colors everything; first screen and hero matter), Decoy effect (a third option shifts choice; check pricing tables), Anchoring, Social proof, Default effect, Loss aversion, Framing.

**Typography:**
- Line length 45–75 characters ideal (acceptable up to 90)
- Body text 16 px web default; 14–25 px acceptable range; ≥ 16 px for mobile inputs (prevents iOS zoom)
- Line height 120–155% (1.4–1.6 for body)
- Type scale ratio between 1.2 and 1.618; limit to a handful of sizes
- Max 2 typefaces; hierarchy through size and weight, not color alone

**WCAG 2.2 key numbers:**
- Text contrast AA 4.5:1, large text (≥ 24 px, or ≥ 18.66 px bold) 3:1. AAA 7:1 / 4.5:1. (1.4.3, 1.4.6)
- UI components and meaningful graphics 3:1 (1.4.11)
- Target size AA ≥ 24×24 CSS px (2.5.8); AAA / platform guidance 44×44 pt iOS, 48×48 dp Android (2.5.5)
- Visible labels on inputs, not placeholder-only (3.3.2); accessible names on icon buttons (4.1.2)
- Don't convey meaning by color alone (1.4.1); visible focus (2.4.7)

**Response time (for recordings):** 0.1 s feels instant, 1 s keeps flow, 10 s loses attention. Anything > 1 s without feedback is a finding.

## 6. Annotate the image

In Full audit mode, draw numbered pins on each screenshot so findings map to exact spots.

```python
from PIL import Image, ImageDraw, ImageFont
COL = {"critical": "#D92D20", "major": "#F79009", "minor": "#2E90FA", "cosmetic": "#98A2B3"}
def annotate(src, findings, out):
    im = Image.open(src).convert("RGB"); d = ImageDraw.Draw(im)
    s = max(1, im.width // 800)
    try: f = ImageFont.truetype("DejaVuSans-Bold.ttf", 14 * s)
    except OSError: f = ImageFont.load_default()
    for i, fd in enumerate(findings, 1):
        x, y, w, h = fd["bbox"]; c = COL[fd["severity"]]
        d.rectangle([x, y, x + w, y + h], outline=c, width=3 * s)
        r = 13 * s; cx, cy = x, y
        d.ellipse([cx - r, cy - r, cx + r, cy + r], fill=c)
        d.text((cx, cy), str(i), fill="white", font=f, anchor="mm")
    im.save(out)
```

Send the annotated images to the user along with the report.

## 7. Report format

**Full audit:**

```
[Screen name] — 7.4 / 10
Context: [one line: what it is, who it's for, main goal]

Usability 3.6 / 5   ·   Design quality 3.8 / 5

| Criterion | Score | Evidence |   ← one row per heuristic and quality criterion; N/A rows say why

What works (2–3 bullets, specific)

Findings (sorted Critical → Cosmetic)
#1 · Critical · Fitts's law
Where: [screen, element]
Issue: ...
Why it matters: ...
Fix: ... (concrete: values, sizes, copy)

Top 3 to fix first
```

**Quick review:** score, one-line context, the 3 highest-impact fixes in the finding format. Nothing else.

**Accessibility:** table of checks → measured value → required → pass/fail, then fixes with exact replacement values (e.g. "#9CA3AF on white is 2.5:1 → use #6B7280, 4.8:1").

**A/B:** score both on the full rubric, a side-by-side criterion table, the winner and the 2–3 reasons that decided it, and what the loser does better (if anything) that the winner should borrow.

**Flow:** one row per step: step, user goal, friction found, severity. Then name the step where drop-off is most likely and why. Count the steps and say which can be removed or merged (Tesler, Occam).

**Recording:** timeline of issues with timestamps (unresponsive tap, wait > 1 s without feedback, extra steps, dead ends), then fixes.

## 8. Rules

- Specific over vague: "Increase the CTA to 48 px tall and use #1D4ED8" not "make it pop".
- Evidence over taste: if you can't name the principle or the measurement, it's not a finding.
- Don't pad. A clean screen gets few findings; don't invent issues to look thorough.
- Say what you couldn't see (states not shown, interactions not testable from a static image) instead of guessing.
- Never claim a WCAG pass from a visual estimate when you could have measured it.