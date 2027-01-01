# CLAUDE.md

Guidance for Claude Code in the K9-AIF blog (Jekyll, theme `minima`, served at
the domain in `CNAME`). Readers are architects and engineers; several posts are
read by IEEE reviewers, so every technical claim must hold up.

## Before writing about a framework feature

The framework is the source of truth, not this repo and not memory:

1. Read `../k9-aif-framework/CLAUDE.md` in full, and the capability index
   imported below. If a feature you are about to "propose" is already listed
   there, the post describes the existing one.
2. Check the claim in the source under `../k9-aif-framework/k9_aif_abb/`
   (source wins over any doc).
3. Anything not released is written as **planned, with its version** (e.g.
   "planned 1.25.0"), never in the present tense. A capability is stated as
   shipped only when a released test proves it; name the test in the draft.
4. Every number and external claim (OWASP IDs, vendor features, dates) is
   traced to a primary source, and the source is linked in the post.

@../k9-aif-framework/CAPABILITIES.md

## Diagrams of K9-AIF flows must follow the framework's architecture rules

The framework's CLAUDE.md rules apply to every diagram and code example in a post, not
only to code. Check each one against this list before using it:

- **Router → Orchestrator → Squad → Agent.** An Orchestrator talks only to Squads, never to
  an Agent; a Squad runs its agents in its flow. Errors and reviews propagate back
  Agent → Squad → Orchestrator.
- **Business rules are a squad step** (`K9RulesAgent` through `BaseRulesAdapter`), not
  something an agent calls; the rules themselves live in the solution's rules engine, not in YAML.
- **Only the Router and Orchestrators publish to Kafka.** A HIL review is published by the
  Orchestrator through `BaseHILOrchestrator`; the reply comes back through the Router.
- **Agents reach models only through `llm_invoke`** (→ `K9ModelRouter`), and tools only through
  a connector.
- **Squads don't call tools; agents do.** Name the agent on the arrow.
- **Deterministic vs non-deterministic.** Most business flows (look up, match, pay from the
  record) have no model in them; don't draw an LLM step where the real flow has none.
- **Deterministic steps are integration adapters the Orchestrator calls** (`BaseApiAdapter`,
  `BaseRulesAdapter`, `BaseBpmAdapter` for Appian/Pega/Camunda, `BaseDataAdapter`, ...), as
  K9X Studio generates them. They are not agents. Agents are for steps that need a model, and
  they reach systems through MCP tools; behind the MCP server is a deterministic service, not an agent.
- **Standard overview picture** (Ravi, 2027-01-01): shared enterprise services (governance, Zero Trust, human review, model
  routing, integration, audit trail) are a bar down the right side, beside every K9-AIF layer, never a step in the flow.
  One picture, not two: `assets/diagrams/enterprise_agent_frameworks.svg`. Under the Router, native K9-AIF comes first
  (Orchestrator, Squads, Agents, all inside the K9-AIF box), then each agent framework as "Orchestrator (<name> adapter)".
- The example itself must survive an experienced practitioner's first objection ("a 30-year-old
  system already does this"). If it doesn't, change the example, not the wording.

## Voice

- Before drafting, ask Ravi for (1) a real incident he saw and (2) his own
  opinion. Build the post on those. Leave a visible
  `<!-- RAVI: ... -->` placeholder where they are still missing; never invent them.
- Concrete mechanism over labels: say what a check fires on and what it stops.
  No hype words (revolutionary, game-changing). No formal principle names
  (Liskov, SOLID) in prose.
- Easy reading: short paragraphs, code blocks of 10-20 lines that each prove
  one thing, tables for comparisons. Go light on em-dashes.
- Vendor products may be named when Ravi asks; describe them from their own
  docs, fairly, with links.

## Title and final check (before every commit)

- **Simple and clear title that states the thesis**: a reader scanning the post list knows what they will learn.
  Lead with the point ("Applying IBM Granite Models Efficiently, Governed at Every Step"), not a
  teaser that only makes sense after reading.
- **Double-check before committing: nothing stated incorrectly.** Re-read the whole post against the live system and
  the code: every number (measured, or labelled an estimate), every name and version, every "runs when", every link.
  A house term the reader can't know (e.g. "PowerAI") is either defined in the post or replaced ("the RTX 5090").
- **Change every occurrence** (workspace rule, `../CLAUDE.md`): when a fact or the title changes, update every place
  that states it, including other posts and the example pages that link to it.

## Layout

| Path | What |
|---|---|
| `_layouts/` + `_includes/post_*.html` | `default.html` (k9x.ai shell around every page); `post.html` and `home.html` are two panes on a computer or iPad: post list with search on the left (`post_list.html`), the post on the right (`post_article.html`; home shows the latest). Phones get one pane |
| `_includes/k9x_*.html` | **Generated, never edit here.** k9x.ai's header, footer, fonts, `site.css` and `app.js`, copied from `doit/index.html` by `doit/scripts/export_blog_shell.py`. After a menu or footer change on k9x.ai, run that script, then commit here |
| `assets/css/style.css` | Blog-only styles (post body, list, search), scoped to `.blog-main`, on k9x.ai's tokens |
| `_posts/YYYY-MM-DD-slug.md` | Posts. Front matter: `layout: post`, `title`, `date`, `author: Ravi Natarajan`, `categories`, `tags` |
| `assets/diagrams/*.puml` | PlantUML sources (default style: no skinparams, no dark themes) |
| `assets/images/blogs/` | Rendered PNGs and screenshots, referenced as `../assets/images/blogs/<name>.png` |
| `assets/videos/` | Embedded demo videos |

Render a diagram from `assets/diagrams/`:

```bash
plantuml -tpng -o ../images/blogs <name>.puml
```

Then look at the PNG before using it.

## Drafts and publishing

- A post is a draft until Ravi says go: put `<!-- DRAFT ... -->` on the first
  line after the front matter, and keep the version it depends on in that comment.
- Commit locally. **Push only on Ravi's explicit go**: a push publishes the
  site, and a post dated today or earlier goes live immediately.
- Before the go: drafts' placeholders filled, the release it describes shipped,
  the date set to the publish date.
