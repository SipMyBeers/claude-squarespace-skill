# squarespace-port

A Claude Code / Claude skill that captures the hard-won, non-obvious behaviors
of porting a designed static site (Cloudflare Pages, a static build, a
Figma-to-code export) **into Squarespace 7.1** — pasting markup into Code
Blocks, styling via `Design → Custom CSS`, rebuilding JS-injected chrome via
Code Injection, and surviving the platform's many traps (stripped `<style>`,
LESS quirks, `.section-border` white overlays, `.preFade`, the mobile zoom-out
cascade, WebGL cross-origin textures, native Form Blocks, fluid-engine height,
and a Custom CSS editor that silently reverts saves).

Every item was learned by burning time on a real live-site port. The point of
the skill is that the next agent starts with the map instead of rediscovering it.

## Install

Copy the folder into your skills directory:

```bash
# Claude Code (personal skills)
cp -r squarespace-port ~/.claude/skills/

# or a project's skills
cp -r squarespace-port .claude/skills/
```

It auto-triggers on Squarespace Custom CSS / Code Injection work, "make it match
the worker/Cloudflare version," or debugging invisible text / white hero /
broken mobile / stuck carousel / empty footer / unstyled pasted markup.

## Contents

```
squarespace-port/
├── SKILL.md              # workflow + the highest-value gotchas
└── references/
    └── gotchas.md        # exhaustive checklist, copy-paste CSS/JS, symptom→cause table
```

## The two facts that reframe everything

1. **Custom CSS lives at `Design → Custom CSS`** (`/config/design/custom-css`) —
   not Settings, not "Website > Styles", not `/config/custom-css`.
2. **Squarespace strips `<style>` from Code Blocks** (keeps `<script>`) — so all
   CSS must live in the Custom CSS panel, not alongside your pasted markup.

See `SKILL.md` for the rest.

## License / contributing

MIT. Corrections and additional Squarespace gotchas welcome — the value compounds
as more platform traps get documented in one place.
