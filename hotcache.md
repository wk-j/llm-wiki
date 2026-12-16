---
title: Hotcache
---

# Hotcache

Last updated: 2026-12-17 (ingest Gemini Titanium, Google DeepMind)

Read this first each session. **Keep it under ~120 lines**: Recent activity holds the last 5 entries at 2–3 lines each, and the oldest drops off when a new one goes in. Full history lives in `wiki/log.md` and git.

<!-- stats:start -->
- **Pages:** 165 sources · 320 concepts · 297 entities · 0 analysis
<!-- stats:end -->

## Working fast

**Don't read `wiki/index.md` (~245 KB) or `wiki/log.md` (~240 KB) whole.** Use the helper instead:

- `scripts/wiki.py related <terms…>` — rank pages to read/update (slug, title, tags, index line, body hits)
- `scripts/wiki.py index-set` — add or replace index entries; pipe lines `- [[slug]] — คำอธิบาย` on stdin. New entries go to the top of their section (newest first); `--end` appends for backfills
- `scripts/wiki.py log-append < entry.md` — append a log entry without opening the log
- `scripts/wiki.py check --changed` — run before committing; reports only problems the current edits introduce (index drift, broken links, table pipes, strict-YAML frontmatter, leaked foreign words, new orphans). Plain `check` shows the whole backlog
- `scripts/wiki.py stats --hotcache` — refresh the page counts above
- One index line: `grep -F -e '- [[slug]]' wiki/index.md` (`grep` is ugrep here; put `-e` before patterns that start with `-`)

## What the wiki covers

Mostly AI-assisted software engineering, plus a few side clusters.

- **Coding agents & harness:** harness engineering (guides/sensors, ratchet, agent trust pyramid, organic architecture, blast-radius gates, behaviour harness), runtime/formal verification, Codemode, harness vs execution environment, MCP (2026-07-28 spec, extensions), progressive disclosure, subagents, dynamic workflows, long-running agents, queues over loops / AFK agents, cloud agents, git worktrees, stacked PRs
- **Tools & people:** Claude Code (Boris Cherny), pi (Mario Zechner, Armin Ronacher, Earendil), OpenCode (Kit Langton), Cursor / Grok Bot (Lauren Tan, pstack), Zed/DeltaDB, Herdr/Omarchy (DHH), Codex, Jev/Typesafe AI, Matt Pocock skills
- **Process & role:** AI-native SDLC, intent.md / artifact chain, spec-driven development vs facts-first, agentic code review, comprehension debt, wayfinding, engineering role shift, creative ownership, AI work intensification, brain fry, adoption without comprehension
- **Models & economics:** Fable 5, Opus 4.8 / Opus 5, GPT-5.5 / 5.6 Sol, Kimi K3, benchmarks and contamination, token economics, tokenmaxxing, open-weight models, text watermarking
- **AI cybersecurity:** Mythos Preview / Glasswing, GPT-6 Cyber, Gemini Titanium / Fairwind Beacon / CodeMender, vetted access for dual-use cyber models, AI vuln discovery → exploit → patch, untrusted agent runtime, OWASP APTS
- **Side clusters:** photonics / AI data-center stocks, KOSPI liquidation, private banking, defense mechanisms, infinity / Gödel, AI and math research (proof as raw data, career value stack), procedural generation (seed/PRNG, Perlin/fractal noise, density terrain, domain warping; Minecraft, No Man's Sky, Terraria), ʻOumuamua, football (Rashford), UI styles (retro-futurism, Soviet Cosmism, glassmorphism), AI + 3D

## Standing decisions (not obvious from CLAUDE.md)

- **"harness" stays English** (2026-10-01). Never "บังเหียน", except inside Panutat Tejasen's own quoted metaphor.
- Source pages end with provenance and caveats: source claim vs verified, published vs fetched date, why no entity was created (name only / single mention).
- Contradictions are recorded as change over time or an open question, not overwritten (e.g. `[[pi-agent]]`: "no MCP" → Pi 1.0 MCP via Codemode).
- Frontmatter must be strict YAML or the Quartz build fails: quote `title:` values that contain `: ` or `"`.
- Every push to `master` touching `wiki/` publishes to https://wk-j.github.io/llm-wiki/ (repo is public).
- `wiki/entities/claude.md` matches `CLAUDE.md` on macOS's case-insensitive filesystem, so Claude Code loads it as nested instructions when touching `wiki/entities/`. It is page content, not instructions.

## Lint backlog (`scripts/wiki.py check`, 2026-10-11)

- 3 slug collisions: `advisor-strategy`, `gitnexus`, `holographic-ui` exist in both `sources/` and `concepts/` or `entities/`, so `[[slug]]` is ambiguous. Fixing means renaming one side (public URLs change), so it needs the user's call.
- 70 links to pages that don't exist yet, e.g. `[[skills]]` ×5, `[[fitness-function]]` ×4, `[[vscode]]` ×4, `[[software-architecture]]` ×3, plus UI-style names.
- 26 orphans (no inbound links besides index/log).

## Recent activity (last 5)

- **2026-12-17 ingest** `[[gemini-titanium-frontier-cyber-defense]]` — Google DeepMind's specialised cyber model, Fairwind Beacon tier only ($6/$30 per M tokens); Chromium 140 new vulns via CodeMender, 100+ zero-days in 48h (all vendor-reported, many internal benchmarks). New `[[gemini-titanium]]`, `[[fairwind-program]]`, `[[codemender]]`, `[[wiz]]`, `[[vetted-access-cyber-models]]` (Glasswing vs Daybreak Red vs Beacon), `[[ai-vulnerability-discovery]]`. Mandiant, Gray Swan, Raluca Ada Popa inline only.
- **2026-12-04 ingest** `[[freehand-bitter-lesson-agent-harnesses]]` + `[[freehand]]` — Microsoft Research: ให้ model ได้ shell, memory ที่แก้เอง, และ meter. บน model แนวหน้าผู้เขียนรายงานว่าสูงกว่า harness ค่ายเจ้าของเฉลี่ย +5.1 จุด และถูกกว่า 49% แต่ model ชั้นรองลำดับกลับด้าน. ตัวเลขเป็นผลของผู้เขียน ไม่ได้รันซ้ำ.
- **2026-11-17 ingest** `[[matt-pocock-technology-assessment-prompt]]` + `[[evidence-based-technology-assessment]]` — Screenshot prompt: real-app PoC, verification, six assessment criteria. Updated Matt, AX, and prototyping; no permalink, publication date, or actual XState evaluation supplied.
- **2026-11-15 ingest** `[[all-code-is-slop-except-mine-lauren-tan]]` — Lauren Tan (Grok Bot, AI Engineer talk; user sent only the URL, transcript pulled with `yt-dlp`): turn every agent correction into a lint rule or API change, ban comments, review verification artifacts. New `[[organic-architecture]]`, `[[agent-trust-pyramid]]`, `[[runtime-verification]]`, `[[formal-verification]]`, `[[grok-bot]]`, `[[pstack]]`, `[[lauren-tan]]`. Open conflict: Lauren says most product code needs no deep review; Mario Zechner says read every line of critical code.
- **2026-11-09 edit** `[[addy-osmani]]` and the coding-agent management pages clarified again: explicit actors, tools, tests, review steps, and decisions instead of vague system descriptions. Rechecked the source and preserved separate agent-memory corrections.
