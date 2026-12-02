# The Facility Is the Context: Agentic Computing Infrastructure for Analysis at Scale

Slides by Giordon Stark (University of Chicago) for the **Python Exchange for Department of
Energy staff** (DOEPy), 2 December 2026. About 30 minutes including a live demo of the AF MCP
Platform at UChicago, then questions.

**▶ View the deck:** https://kratsg.github.io/2026-12-02-doepy/
**▶ Python Exchange:** https://meetup.doepy.org
**▶ Demo prompt:** [`demo-prompt.md`](demo-prompt.md)
**▶ Platform docs:** https://maniaclab.uchicago.edu/af-mcp-platform/

The big picture: the model and the harness are swappable; what makes an agent useful (and
safe to trust) on a shared facility is reliable, secure access to the software, data,
workflows, and identities it already has. It opens with a lab on a
mountain: roads with gates and guards but no sealed perimeter, which is what harness deny rules
are to an agent with an interpreter, so the agent moves off the facility and MCP through a
credential-brokering gateway becomes the one road in. Then the deck follows the Nikhef
colloquium's layout: the thesis, the vocabulary (agent, MCP server, skill, harness), what runs
today plus a live demo, identity / credentials / permissions on a shared facility, and why that
layer ports beyond one facility. The demo is analysis work; the same platform is configured for
operations work too. The talk is recorded and posted publicly, so the demo uses only
public-safe calls. The slides are drawn from earlier talks:

- the Nikhef colloquium, 2026-07-01 ([deck](https://kratsg.github.io/2026-07-01-nikhef-colloquium/))
- PyHEP.dev 2026, 2026-09-07 ([repo](https://github.com/kratsg/2026-09-08-pyhepdev-mcp))
- the UH AI rap session, 2026-09-24 ([repo](https://github.com/kratsg/2026-09-24-uhawaii-colloquium-rap)),
  itself drawing on ATLAS AMG Weekly, 2026-09-04 ("Towards Agentic Analysis")
- the HTCondor Workshop Autumn 2026, 2026-10-01 ([repo](https://github.com/kratsg/2026-10-01-htcondor-eu))
- Knowledge Bases and Agents for CERN, 2026-10-19 ([repo](https://github.com/kratsg/2026-10-19-cern-kbna)),
  the starting point of this repo

The research behind every claim, with commit-level citations, is in
[`mcp-design-talk.md`](mcp-design-talk.md).

## The slides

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

## What's here

| Path | What it is |
|------|------------|
| `presentation.html` | The deck (reveal.js 6.0.1, loaded from CDN — no build step) |
| `styles.css` | UChicago-maroon theme (CSS variables, `pt` font sizing) |
| `title-abstract.md` | Title and short description for this session |
| `mcp-design-talk.md` | The full research dossier the slides are built from |
| `images/` | Committed figures |
| `.agents/skills/` | The `revealjs` build skill used to author the deck |
| `.github/workflows/deploy.yml` | Auto-publishes to GitHub Pages on push to `main` |

## View it

- **Online:** the GitHub Pages link above (always reflects `main`).
- **Locally:** open `presentation.html` in a browser. It pulls reveal.js from a CDN, so you
  need a network connection the first time.
- **Speaker notes:** press **`S`** in the browser (allow the popup) for speaker view —
  current + next slide, notes, and a timer. Every slide has notes.
- **Build stamp:** a small footer reads `dev` locally and `<short-sha> · <date>` on the
  deployed site, so you can tell which version is live.

## Edit it

Edit `presentation.html` directly (one slide / a few slides at a time), or use the
in-browser editor from the reveal.js skill:

```bash
node .agents/skills/revealjs/scripts/edit-html.js presentation.html
```

After editing, check for content overflow and review screenshots (Node deps live under
`.agents/skills/revealjs/node_modules`, gitignored — run `npm install` there if missing):

```bash
# flag any slide whose content exceeds 1280×720
node .agents/skills/revealjs/scripts/check-overflow.js presentation.html

# screenshot every slide (export mode disables animations)
.agents/skills/revealjs/node_modules/.bin/decktape reveal "presentation.html?export" \
  output.pdf --screenshots --screenshots-directory "screenshots/$(date +%Y%m%d_%H%M%S)"
```

> Heads-up: media-heavy slides (video / large images) can render *scaled-down* in the
> decktape export — that's a capture artifact. They render correctly in a real browser;
> trust `check-overflow.js` (it reports no overflow) over the decktape thumbnail.

## Deploy

Pushing to `main` triggers `.github/workflows/deploy.yml`, which publishes
`presentation.html` (as `index.html`) + `styles.css` + `images/` to GitHub Pages, injects
the build stamp, and attaches a best-effort `slides.pdf`. One-time setup: repo **Settings →
Pages → Source: GitHub Actions**.

## Credits

Slides AI-assisted by Claude (Anthropic). All quoted code and commit
references are from the real repositories under github.com/maniaclab and github.com/kratsg.
