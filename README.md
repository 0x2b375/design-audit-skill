# Design Audit — a Claude skill

Give Claude a screenshot, URL or screen recording and get a scored UI/UX audit back: a 10-point score, a per-criterion breakdown, and numbered pins drawn on the screenshot, each tied to a named design principle and a concrete fix.

## What it does

**Six modes:** full audit · quick review (top 3 fixes) · accessibility (WCAG AA/AAA) · A/B comparison · flow (multi-screen) · recording (prototype video)

**The 10-point score**

| Half | Points | Based on |
|---|---|---|
| Usability | 5 | Nielsen's 10 heuristics, 0.5 each (N/A ones are excluded and the score rescaled) |
| Design quality | 5 | Good design (Dieter Rams) · Desirability · Usefulness · Accessibility (WCAG) · Credibility, 1 each |

**Every finding cites a principle** from Gestalt, the Laws of UX (Fitts, Hick, Jakob, Von Restorff, Doherty…), cognitive biases (Halo, Decoy, Anchoring…), typography rules, or WCAG 2.2, and is rated Critical / Major / Minor / Cosmetic on Nielsen's severity scale.

**Measured, not guessed:** contrast ratios, text sizes and target sizes are computed from the pixels (or the DOM for URLs) with code.

## Install

### Claude app (claude.ai, desktop, mobile)

1. Download **[`design-audit.zip`](https://github.com/0x2b375/design-audit-skill/releases/latest/download/design-audit.zip)** from the latest release.
2. In Claude, go to **Customize → Skills** and upload the zip.
3. Make sure **code execution** is turned on in your settings (the skill runs Python to measure and annotate).

### Claude Code

As a plugin:

```
/plugin marketplace add 0x2b375/design-audit-skill
/plugin install design-audit@design-audit
```

Or copy the folder directly:

```bash
git clone https://github.com/0x2b375/design-audit-skill
cp -r design-audit-skill/skills/design-audit ~/.claude/skills/
```

## Use

Attach a screenshot and say:

- `audit this` — full audit with pinned findings
- `quick review` — score + the 3 fixes that matter most
- `check accessibility` — WCAG pass/fail with exact replacement colors
- `compare these two` — A/B with a winner and reasons
- `review this flow` — attach the screens in order

Replies come in your language; principle names stay in English.

## License

MIT
