# Claude Squarespace Skill

**A [Claude](https://claude.com/claude-code) / Claude Code skill for porting a
designed site into Squarespace 7.1** — and surviving every non-obvious platform
trap along the way. If you searched *"claude squarespace skill"*, this is it.

Squarespace is not a blank canvas: it strips your `<style>` out of Code Blocks,
compiles Custom CSS as old LESS, paints section backgrounds through a hidden
overlay, stamps `opacity:0` on your headings, hides the Custom CSS panel where
you won't look, silently reverts saves, and makes the mobile preview lie. Every
one of those cost real hours on a live site. This skill hands the next
agent (or you) the map instead of the maze.

> **Keywords:** Claude skill · Claude Code skill · Claude Agent Skill ·
> Squarespace · Squarespace 7.1 · Squarespace Custom CSS · Squarespace Code
> Injection · Squarespace Code Block · port a site to Squarespace · make
> Squarespace match a design · Squarespace mobile fixes · Squarespace WebGL hero.

## What it covers

- **Where Custom CSS actually lives** (`Design → Custom CSS` / `/config/design/custom-css` — not Settings, not "Website > Styles").
- **Squarespace strips `<style>` from Code Blocks** — all CSS goes in the Custom CSS panel.
- **The save ritual** — a programmatic `setValue` doesn't persist; you need a real keystroke + a reload to verify.
- **LESS traps** — escaping `saturate()` in filters, `svh` being dropped, a `*/` inside a comment killing your `:root`.
- **Invisible content** — section theme colors, the white `div.section-border` overlay, `.preFade`.
- **The mobile zoom-out cascade** — one over-wide element makes Safari zoom out so your `@media` queries stop applying.
- **The editor preview lies about mobile** — verify on a real device.
- **WebGL/canvas heroes** — cross-origin textures ("same image every slide") and the `crossOrigin` fix.
- **Native Form Blocks, fluid-engine height, rebuilding JS-injected nav/footer, and measure-don't-screenshot verification.**

## Install

Claude Code reads skills from `~/.claude/skills/` (personal) or
`.claude/skills/` (per-project):

```bash
git clone https://github.com/SipMyBeers/claude-squarespace-skill.git \
  ~/.claude/skills/claude-squarespace-skill
```

Or drop the packaged `.skill` bundle into Claude Code. Then it **auto-triggers**
whenever you touch Squarespace Custom CSS / Code Injection, paste HTML/CSS into a
Squarespace Code Block, ask to "make it match the Cloudflare/worker version," or
debug invisible text / a white hero / broken mobile / a stuck carousel / an
empty footer.

## Contents

```
.
├── SKILL.md              # workflow + the highest-value gotchas
└── references/
    └── gotchas.md        # exhaustive checklist, copy-paste CSS/JS, symptom→cause table
```

## The two facts that reframe everything

1. **Custom CSS lives at `Design → Custom CSS`** (`/config/design/custom-css`).
2. **Squarespace strips `<style>` from Code Blocks** (it keeps `<script>`) — so
   all CSS must live in the Custom CSS panel, never alongside your pasted markup.

Read `SKILL.md` for the rest, and `references/gotchas.md` for the full checklist
and copy-paste snippets.

## Contributing

MIT-licensed. **PRs with additional Squarespace gotchas are very welcome** — the
value of this compounds as more of the platform's traps get documented in one
place. Found a new one? Add it to `references/gotchas.md` and the symptom→cause
table, and open a pull request.
