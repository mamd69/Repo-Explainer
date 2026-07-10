# Codex build prompt — template

Run an `explainmyrepo` build end-to-end inside a **Codex** session, using a **local
checkout** as the source and a **ChatGPT subscription** as the authoring/grading brain.

This keeps every "thinking" token on a flat-rate subscription. The only metered spend is
image generation (`gpt-image-2`), which has no subscription path and costs well under $1
per build.

---

## Why Codex (the $0-text-API path)

Each vendor has two doors. One is metered per call; the other is your flat subscription.

| | subscription door (flat) | metered API door (per call) |
|---|---|---|
| Anthropic | `claude` CLI → Claude Max | `api.anthropic.com` + `sk-ant-…` |
| OpenAI | `codex` CLI → ChatGPT Plus/Pro | `api.openai.com` + `sk-…` |

The pipeline's brain (`src/claude.mjs`) knocks on the **metered** Anthropic door. Running
the build *as a Codex session* replaces that brain with Codex itself, so authoring and
grading ride your ChatGPT subscription instead. Same recipe (`skills/explainmyrepo/SKILL.md`),
different door — this is the "one brain, many doors" design (INV-08).

**Codex cannot generate images.** It does not need to: `tools/generate-image.mjs` calls the
OpenAI image API directly. Codex conducts; the tool paints.

---

## Prerequisites

```bash
npm install -g @openai/codex        # install the CLI
codex login                         # choose "Sign in with ChatGPT"
codex login status                  # must print: Logged in using ChatGPT
```

Optional full-auto aliases (zsh; use `~/.bashrc` if you're on bash):

```bash
echo -e "alias cdsp='codex --dangerously-bypass-approvals-and-sandbox'\nalias cdsp-c='codex resume --last --dangerously-bypass-approvals-and-sandbox'" >> ~/.zshrc && source ~/.zshrc
```

`.env` must contain `OPENAI_API_KEY` (images only). No `ANTHROPIC_API_KEY` is required on
this path.

---

## ⚠️ Read this before you set `LOCAL_REPO_PATH`

`git -C <dir>` **walks up** the directory tree until it finds a `.git`. If you point it at a
folder that is not itself a repo, git silently resolves to some *ancestor* repo and
`git archive` will package **the wrong source** — potentially your home directory, including
secrets, into the knowledge base.

Verify before you trust the path:

```bash
git -C "$LOCAL_REPO_PATH" rev-parse --show-toplevel   # must equal $LOCAL_REPO_PATH
git -C "$LOCAL_REPO_PATH" remote get-url origin       # must be the repo you intend
```

A wrapper folder like `~/Projects/Foo/` that merely *contains* `Foo/` is the classic trap.
Point at the inner directory.

You do not have to remember this. `clone-repo.mjs`'s local-source mode enforces both checks in
code and fails loud before writing anything, so a wrong path stops the build instead of quietly
explaining the wrong repository.

---

## Fill these in

| Placeholder | Meaning | Example |
|---|---|---|
| `{{OWNER}}` | GitHub owner of the source repo | `acme` |
| `{{NAME}}` | Repo name, exact case | `WidgetKit` |
| `{{SLUG}}` | lowercase, hyphenated build slug | `widgetkit` |
| `{{LOCAL_REPO_PATH}}` | absolute path to the **real** git root | `/Users/you/Projects/WidgetKit` |
| `{{PRIVATE}}` | `true` or `false` | `true` |

The default branch is read from the local checkout, so you don't supply it.

Then start the session in the explainer repo and paste the prompt:

```bash
cd /path/to/Repo-Explainer
cdsp
```

---

## The prompt

```text
You are the "brain" of the explainmyrepo pipeline in THIS repo. Read
skills/explainmyrepo/SKILL.md fully first (plus tools/CONTRACT.md) — that is the
authoritative recipe. You make ALL judgments (understand, conceive, author, grade);
the pure tools in tools/*.mjs do the mechanics. Follow SKILL.md station by station,
with these THREE overrides:

── OVERRIDE 1: SOURCE IS LOCAL, NEVER CLONE ──────────────────────────────────
The target is a local checkout of {{OWNER}}/{{NAME}} at {{LOCAL_REPO_PATH}}.
Do NOT clone and do NOT touch the network. tools/clone-repo.mjs has a LOCAL-SOURCE
mode that enforces both guards in code (git-root, and INV-21 origin identity) and
exports only git-TRACKED files at HEAD, so no build artefacts and no .git:

  cd "$(git rev-parse --show-toplevel)"
  BUILD="explainer-builds/{{SLUG}}"
  rm -rf "$BUILD" && mkdir -p "$BUILD"
  cat > "$BUILD/build.json" <<JSON
  { "repo": { "url": "https://github.com/{{OWNER}}/{{NAME}}", "private": {{PRIVATE}} } }
  JSON
  EXPLAINER_SOURCE_DIR="{{LOCAL_REPO_PATH}}" node tools/clone-repo.mjs "$BUILD"

It REFUSES to run if {{LOCAL_REPO_PATH}} is not itself a git root (git would walk UP
to an ancestor repo and archive the wrong source) or if its origin is not
{{OWNER}}/{{NAME}}. On success it writes the repo slot and leaves the tree at
"$BUILD/repo". Check the exit code first, then the JSON; non-zero means STOP.

Then resume at SKILL.md Station 1: register a "{{SLUG}}" target in kb/kb.config.mjs
(copy an existing target's shape; set repoDir to the ABS path above and the embed block
to Xenova/bge-small-en-v1.5, 384-dim — SKILL.md explains why the explicit embed block is
required), run node tools/build-kb.mjs "$BUILD", author + index the primer, then proceed
concept → content → visual-brief → images/diagrams → assemble → grade.

── OVERRIDE 2: MODEL ROUTING (subscription first, minimise API) ──────────────
YOU (Codex, on the ChatGPT subscription) do ALL authoring and ALL quality judgment: the
primer, concept, content, visual briefs, and the Gate A/B + six operator questions.
Images are made by tools/generate-image.mjs via OPENAI_API_KEY in .env — expected and
fine (a few cents each). For grading, run node tools/quality-grade.mjs "$BUILD" to RENDER
the 390px + 1440px screenshots; then OPEN those PNGs under "$BUILD/assets/" and grade them
YOURSELF against the verbatim Gate A/B rubric in SKILL.md, writing the quality slot.
Refine-loop until BOTH devices clear: mean ≥ 90, min axis ≥ 85, all six operator YES.

── OVERRIDE 3: SHIP OR HOLD ──────────────────────────────────────────────────
If the source repo is PRIVATE: stop after the quality gate passes. Do NOT run deploy,
publish-repo, repo-seo, or notify (Stations 8/8b/9) — publishing an explainer of private
code exposes it publicly. Leave the finished site + AI pack in explainer-builds/{{SLUG}}/.
If the source repo is PUBLIC and you were told to ship: run Station 8 as SKILL.md defines.
Either way, print the final scorecard and the absolute path to the assembled index.html.

Ground every claim in the KB (INV-06). Fail loud, never fake a station. Begin.
```

---

## What you get

- `explainer-builds/{{SLUG}}/site/` — the assembled, graded explainer page
- `explainer-builds/{{SLUG}}/` — the downloadable AI knowledge pack (RVF vector KB + MCP server)
- A printed scorecard for mobile (390px) and desktop (1440px)

Expect the KB build to dominate wall-clock on large repos; it embeds every tracked source
file locally with `bge-small-en-v1.5`.

---

## Cost

| Step | Engine | Cost |
|---|---|---|
| Understand / author / grade | Codex → ChatGPT subscription | $0 marginal |
| Embeddings (KB) | `bge-small-en-v1.5`, local | $0 |
| Images (hero, problem, use-case) | `gpt-image-2` via OpenAI API | a few cents each |

If you would rather keep grading off the API entirely, Override 2 already routes it through
Codex; `tools/quality-grade.mjs` is used only to *render* the screenshots.
