# CLAUDE.md — working on this repo

This repo is a **reveal.js deck**: "The Facility Is the Context: Agentic Computing
Infrastructure for Analysis at Scale", Giordon Stark's ~30-minute talk (including a 5–6 minute
live demo and a walk-through of mcp-portal.af.uchicago.edu) at the **Python Exchange for
Department of Energy staff** (DOEPy, 2026-12-02, https://meetup.doepy.org). It is **public** and
auto-deploys to GitHub Pages (https://kratsg.github.io/2026-12-02-doepy/).
Read `README.md` for the audience-facing overview and `title-abstract.md` for the blurb;
this file is for whoever edits it next.

The audience is **broad and mostly not HEP** (Python users across DOE labs), so HEP jargon is
spelled out or generalized ("where every file lives" for Rucio, "batch system" for the schedd),
and the main line is the big picture: prompt → the lab-on-a-mountain motivation (harness deny
rules are road guards an interpreter walks around, so move the agent off the facility and make
MCP through the gateway the one road in) → vocabulary + a FastMCP slide → running today + demo →
identity / access / trust (with callbacks to the mountain) → beyond one facility. Platform
internals sit in vertical backup stacks. The demo shows analysis work; the deck says plainly
that the same platform is configured for operations work.

**The talk is recorded and posted publicly.** Nothing ATLAS/CERN-internal on the main line or
in the demo: no internal dataset names, DSIDs, internal meeting references, or internal
document-search results. `demo-prompt.md` is the public-safe demo prompt.

**Keep it venue-neutral** so it can be reused: slides and notes never reference other talks,
"this session", or "this room". Only `title`, `close`, and the README carry venue details.

Started from the Knowledge Bases and Agents for CERN deck (`kratsg/2026-10-19-cern-kbna`,
imported unchanged in the first commit), which started from the HTCondor Workshop deck
(`kratsg/2026-10-01-htcondor-eu`) with big-picture slides ported from the Nikhef colloquium
(`~/2026-07-01-nikhef-colloquium`), which itself drew on the PyHEP.dev 2026 MCP deck
(`~/2026-09-08-pyhepdev-mcp`) and the UH rap-session slides
(`~/2026-09-24-uhawaii-colloquium-rap`). The citation-grade source for every claim is
**`mcp-design-talk.md`** (committed); the security/RBAC slide, the live tool counts, and the
platform facts are sourced directly from `~/af-mcp-platform` (v0.12.2, its `docs/`) and the
live gateway (`af_list_mcp_servers`, 2026-12-01).

The slides:

1. `title` (0.5 min)
2. `prompt`: from prompt to discovery, "what is needed behind this URL?" (1)
3. `mountain`: a lab on a mountain, gated roads but no sealed perimeter; an agent is a determined hiker (1)
4. `guardrails`: harness deny rules are the road guards; an allowed interpreter walks around them (1.5)
5. `off-mountain`: move the agent off the facility; MCP through the gateway is the one road in (1)
6. `arch-swap` (+ `thesis` backup): model / harness / facility context; "where do my job outputs go?" (1)
7. `divider-1` · **01 Vocabulary**
8. `vocab` (+ `vocab-watts` backup): agent, MCP server, skill, harness, plugin/marketplace (1)
9. `what-is-mcp` (1)
10. `what-is-mcp-build` (+ `capabilities`, `arch-quiet` backups): an MCP server is a Python function (FastMCP) (1.5)
11. `divider-2` · **02 Running today**
12. `proof-tour` (+ `proof-multiexp` backup): managed context, marketplace, data, batch, columnar, Jupyter (1)
13. `facility-native`: convenient, secure, auditable (1)
14. `demo`: portal walk-through + `demo-prompt.md`; demo = analysis, platform = ops-configurable (6)
15. `divider-3` · **03 Identity, access & trust**
16. `naive-vs-real` (+ `gateway-overview`): tutorial vs production chain; live snapshot 2026-12-01 (1.5)
17. `trace` (+ `topology`, `trace-steps`): animated gateway, infrastructure-as-config (1)
18. `p-identity`: identity is ambient, never an argument (1)
19. `p-credentials` (+ `p-credentials-custodians`): credentials out of the MCP, secrets in the vault (1.5)
20. `p-rbac` (+ `p-rbac-detail`, `ops`, `agenda-fabric`, and the `platform-scale` lessons: `interface-problem`, `p-errors`, `p-context`, `platform-scale-lessons`): the gateway decides what an agent *can* do (af-mcp-platform v0.12.2) (1.5)
21. `divider-4` · **04 Beyond one facility**
22. `arch-playbook` (+ `arch-intent` backup): same engine, different playbook (1)
23. `interop` (+ `interop-spec`, `escape`, `iris-osg`, `appropriate` backups): interfaces that travel (1.5)
24. `close` (+ `agenda-skills-commons`, `considerations` backups): facility-aware collaborator, open questions (evaluation first; where enforcement lives; inference equity and portable environments stay), the sticky-note line, platform + docs links (2)

About 29–30 minutes on the main line including the demo; `facility-native` is the one to cut if short on time.

## How to work on it

- Authored with the **project-local skill** in `.agents/skills/revealjs/` — build
  mechanics (scaffold, overflow check, screenshots, in-browser editor) and design
  conventions. Read `.agents/skills/revealjs/SKILL.md` before structural changes.
- It's already scaffolded. **Don't re-scaffold.** Edit `presentation.html` incrementally
  (one or a few slides at a time) — never rewrite the whole file at once.

## The edit → verify loop (do this every change)

1. Edit `presentation.html` / `styles.css`.
2. `node .agents/skills/revealjs/scripts/check-overflow.js presentation.html` — must report
   **no overflow** (slides are fixed 1280×720; content must fit).
3. Screenshot with decktape and **look at every changed slide** (see README for the command).
4. Watch for code blocks wrapping mid-line in the screenshots — the overflow checker does
   not flag ragged `<pre>` wraps; shorten the code lines instead of shrinking fonts.

## Content rules (match these)

- **Keep it short.** Aim for **40–50 words of visible text per slide**; depth goes
  into speaker notes.
- **Voice:** Giordon's — plain, direct, first person, honest about failures. Don't
  reintroduce hype.
- **Evidence-backed only.** Every technical claim traces to `mcp-design-talk.md` or the
  Nikhef deck (or, for `p-rbac`, `~/af-mcp-platform`). Don't invent numbers.
- **Em-dash policy (humanized):** prose uses commas/colons/periods. Em-dashes only in
  real quotations and "Name — role" lists.
- **Speaker notes:** every slide has an `<aside class="notes">`, conversational, first
  person, spoken cadence, straight apostrophes. Don't name the session chair in notes
  unless Giordon supplies the name.
- Never put a literal `<!-- ... -->` inside another HTML comment (it closes the outer one).
- **No filler kickers.** Only put a kicker above a title when it carries information the
  title doesn't (e.g. "Running today at the UChicago AF", "live · the UChicago AF"). Rhetorical
  labels like "The argument in one slide", "The big picture", "Where the work is", or "Portability,
  concretely" read as AI-written: drop them. Vertical slides keep a plain "Backup" or "Deep-dive"
  label, nothing clever after it. Section dividers are just the number and the title.
- **No rhetorical counting.** Don't announce how many things are coming ("Four words…", "Why
  three services, not one", "four more", "One organizing principle", "What breaks at ten MCPs").
  Say "Some vocabulary", "Why separate services", "What breaks with many MCPs". Real figures
  are fine (45 tools, 10-minute tokens, 90-day expiry, the four VOs by name).
- **Plain, short card text.** Prefer terse statements ("Unknown tools are disabled, disallowed
  tools are not listed.") over explanatory or floral phrasing ("not a whole stack", "a
  cooperative agent…"). If one sentence is the point of a slide, make it the hero line, not a
  sentence inside a box.

## Theme & mechanics

- **Theme:** UChicago Maroon (`#800000`) on warm off-white, teal (`#1F6F78`) / slate
  accents. All in `styles.css` CSS variables. **Font sizes in `pt`**, never px/em/rem.
- **reveal 6.0.1** from CDN. Plugins: **Notes only**. `slideNumber: 'c/t'`, fixed
  `width: 1280, height: 720`. No chart library; diagrams are `.node`/`.flow-arrow`
  HTML+CSS. Reusable components in `styles.css`: `.card`, `.callout`, `.tag`, `.stat`,
  `.node`, `.kicker`, `.shot`.
- **The trace slide's animated gateway diagram** (`.pdiag` CSS + the GSAP "gateway
  pulse" script at the bottom of `presentation.html`) is the mcp-portal landing
  animation, ported via R. Gardner's WLCG OTF12 deck (robrwg/2026-08-25-WLCG-OTF12; the
  original is af-mcp-platform `portal/src/lib/gatewayPulse.ts`). It plays only while
  the slide is on screen, is skipped under `?export` (decktape shows the static
  diagram, correctly) and under prefers-reduced-motion, and needs the GSAP CDN script
  tag that precedes reveal.js.
- **Build stamp:** fixed top-right element `id="buildstamp"` reads `dev` locally;
  `deploy.yml` rewrites it to `<short-sha> · <date>` at publish time. Keep the `id` and
  the `dev` default so the sed anchor keeps working.
- Node deps for the skill scripts live in `.agents/skills/revealjs/node_modules`
  (gitignored); run `npm install` there if the overflow checker can't find puppeteer,
  then `npx puppeteer browsers install chrome` once.

## Sources (what feeds the slides)

- `mcp-design-talk.md` — committed research dossier: per-project analysis, cross-project
  patterns, ~40 negative lessons with commits, spec comparison, principles, checklist.
- `research/` — **gitignored** intermediate reports (one per repo + synthesis + spec
  baseline + live-gateway snapshot). Regenerate rather than commit.
- The Nikhef deck (`~/2026-07-01-nikhef-colloquium/presentation.html`) — more big-picture
  slides to borrow from (thesis, arch-intent, proof-*).
- The analyzed repos live locally under `~` (rucio-mcp, ami-mcp, af-jupyterlab-mcp,
  af-filesystem-mcp, atlas-search-mcp-bridge, af-credentials, {krb5,voms,condor}-token-service,
  af-mcp-platform, flux_apps) — link, don't commit. Known defects found during the
  research are filed as issues on the maniaclab repos, not tracked here.

## Commits & deploy

- Commit/push to **`main`** (no feature branches needed). Conventional Commits.
- End commit messages with `Assisted-by: Claude (Anthropic)` (Giordon's convention — not
  Co-Authored-By).
- Pushing `main` auto-deploys via `.github/workflows/deploy.yml`. Verify the run is green
  and the live site updated. Pages source: **Settings → Pages → GitHub Actions** (one-time).
