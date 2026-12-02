# The Facility Is the Context: Building an MCP Platform for Scientific Computing

Slides by Giordon Stark (University of Chicago) for **Knowledge Bases and Agents for CERN**
(CERN, 19–23 October 2026), session "Evaluation for Operations and MCP", 19 October 2026. About
30 minutes including a live demo of the AF MCP Platform at UChicago, in a 45-minute slot.

**▶ View the deck:** https://kratsg.github.io/2026-10-19-cern-kbna/
**▶ Contribution page:** https://indico.cern.ch/event/1716863/contributions/7317471/
**▶ Demo prompt:** https://gist.github.com/kratsg/6956cf796e269c5d13cb2835e72ee664

The big picture: the model and the harness are swappable; what makes an agent useful (and
safe to trust) on a shared facility is reliable, secure access to the software, data,
workflows, and identities it already has. The deck follows the Nikhef
colloquium's layout: the thesis, the vocabulary (agent, MCP server, skill, harness), what runs
today plus a live demo, identity / credentials / permissions on a shared facility, and why that
layer ports beyond one facility. The demo is analysis work; the same platform is configured for
operations work too. The slides are drawn from four earlier talks:

- the Nikhef colloquium, 2026-07-01 ([deck](https://kratsg.github.io/2026-07-01-nikhef-colloquium/))
- PyHEP.dev 2026, 2026-09-07 ([repo](https://github.com/kratsg/2026-09-08-pyhepdev-mcp))
- the UH AI rap session, 2026-09-24 ([repo](https://github.com/kratsg/2026-09-24-uhawaii-colloquium-rap)),
  itself drawing on ATLAS AMG Weekly, 2026-09-04 ("Towards Agentic Analysis")
- the HTCondor Workshop Autumn 2026, 2026-10-01 ([repo](https://github.com/kratsg/2026-10-01-htcondor-eu)),
  the starting point of this repo

The research behind every claim, with commit-level citations, is in
[`mcp-design-talk.md`](mcp-design-talk.md).

## The slides

1. `title` (0.5 min)
2. `prompt`: from prompt to discovery, "what is needed behind this URL?" (AMG Weekly) (1)
3. `arch-swap` (+ `thesis` backup): model / harness / facility context; "where do my job outputs go?" (1)
4. `divider-1` · **01 Vocabulary**
5. `vocab` (+ `vocab-watts` backup): agent, MCP server, skill, harness, plugin/marketplace (Nikhef) (1.5)
6. `what-is-mcp` (+ `what-is-mcp-build` backup) (1.5)
7. `capabilities` (+ `arch-quiet` backup): MCP = arms and hands, skills = expertise (1)
8. `divider-2` · **02 Running today**
9. `proof-tour` (+ `proof-multiexp` backup): managed context, marketplace, data MCPs, condor-mcp, servicex-mcp, Jupyter (Nikhef) (1.5)
10. `facility-native`: convenient, secure, auditable (*flex*, cut first) (1)
11. `demo`: portal walk-through + the gist prompt; demo = analysis, platform = ops-configurable (6)
12. `divider-3` · **03 Identity, access & trust**
13. `naive-vs-real` (+ `gateway-overview`): tutorial vs production chain (1.5)
14. `trace` (+ `topology`, `trace-steps`): animated gateway, infrastructure-as-config (1.5)
15. `p-identity`: identity is ambient, never an argument (1.5)
16. `p-credentials` (+ `p-credentials-custodians`): credentials out of the MCP, secrets in the vault (1.5)
17. `p-rbac` (+ `p-rbac-detail`, `ops`, `agenda-fabric`): the gateway decides what an agent *can* do; skill-vs-gateway hero line (af-mcp-platform v0.4.0) (1.5)
18. `platform-scale` (+ `interface-problem`, `p-errors`, `p-context`, `platform-scale-lessons`): what breaks with many MCPs (1.5)
19. `divider-4` · **04 Beyond one facility**
20. `arch-playbook` (+ `arch-intent` backup): same engine, different playbook (Nikhef) (1)
21. `interop` (+ `interop-spec`, `escape`, `iris-osg`, `appropriate` backups): interfaces that travel (1.5)
22. `close` (+ `agenda-skills-commons`, `considerations` backups): facility-aware collaborator, open questions (evaluation first; inference equity and portable/maintainable environments stay), the sticky-note line, af-mcp-platform link (2)

About 28–29 minutes on the main line including the demo; `facility-native` is the one to cut if short on time.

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
