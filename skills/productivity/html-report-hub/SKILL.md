---
name: html-report-hub
description: Use when creating human-facing notes, reports, evidence summaries, status pages, or other user-readable artifacts that should be shared as links through Parnu's HTML Report Hub instead of raw Markdown files.
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [reports, html, publishing, documentation, handoff]
    related_skills: [dogfood, google-workspace, ocr-and-documents]
---

# HTML Report Hub

## Overview

Use the HTML Report Hub for human-facing report and note files. The default rule is simple:

- Human-facing report/note files: write simple standalone `.html` and give the user a live report-hub link.
- Agent-only/internal docs: Markdown is still appropriate for implementation plans, Kanban handoffs, repo docs, machine-readable notes, and private scratch files.

The hub is a static GitHub Pages site backed by a GitHub repo. Agents can add one HTML file under `reports/<project>/<slug>.html`, run the index builder, push, and share a stable URL.

## When to Use

Use this skill when:

- The user asks for a report, evidence summary, audit result, QA report, research memo, status note, or post-task write-up.
- A skill tells you to create a user-facing `report.md`, `notes.md`, `summary.md`, or similar file.
- You need to share a durable artifact with a user from a gateway/chat session where attachments are awkward.
- You want a mobile-friendly, browsable report that can be found later by project/topic.

Do not use this skill for:

- `.hermes/plans/*.md`, architecture plans, task decomposition docs, or internal implementation notes meant primarily for agents.
- Source-code repository docs where Markdown is the native project convention (`README.md`, `CONTRIBUTING.md`, changelogs) unless the user asks for a published report copy.
- Machine-readable data (`.json`, `.csv`, logs, traces) that a report should link to or summarize rather than replace.
- Sensitive/private content that should not be published to GitHub Pages. For those, either keep the file local or use the private mirror only if the user's access model allows it.

## Canonical Hub

- GitHub repo: `https://github.com/parnunu/html-report-hub`
- Local deploy checkout on the Hermes host: `/srv/html-report-hub/repo`
- Public base URL: `https://parnunu.github.io/html-report-hub/`
- Private mirror base URL: `http://10.0.0.116:9120/`
- Sample report URL: `https://parnunu.github.io/html-report-hub/reports/agent-ops/sample-system-health.html`
- Deploy/sync command for the private mirror: `/usr/local/bin/deploy-html-report-hub`

Preferred report path:

```text
reports/<project>/<YYYY-MM-DD-or-topic-slug>.html
```

Examples:

```text
reports/agent-ops/sample-system-health.html
reports/dogfood/2026-05-23-dashboard-qa.html
reports/research/2026-05-23-llm-router-options.html
```

The public URL is the base URL plus the report path:

```text
https://parnunu.github.io/html-report-hub/reports/<project>/<slug>.html
```

## Minimum HTML Report

For `reports/<project>/<slug>.html`, use this minimum structure. The `../../assets/styles.css` path is correct for the normal two-level report path.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Replace with Report Title</title>
  <!-- Adjust ../../ if the project nesting changes. For reports/<project>/<slug>.html this path is correct. -->
  <link rel="stylesheet" href="../../assets/styles.css">
  <script type="application/json" id="report-meta">{
    "title": "Replace with Report Title",
    "project": "replace-project",
    "topics": ["replace-topic"],
    "created_at": "YYYY-MM-DD",
    "author": "agent-or-profile-name",
    "summary": "One sentence summary for the hub card."
  }</script>
</head>
<body class="report-body">
  <main class="reader-shell">
    <nav class="reader-nav" aria-label="Report navigation">
      <a href="../../">← Report hub</a>
    </nav>
    <article class="report-article">
      <p class="eyebrow">replace-project · replace-topic · YYYY-MM-DD</p>
      <h1>Replace with Report Title</h1>
      <p class="callout"><strong>Summary:</strong> Put the user-facing executive summary here.</p>

      <h2>Findings</h2>
      <p>Write normal semantic HTML. Use headings, paragraphs, lists, tables, code blocks, and images as needed.</p>
    </article>
  </main>
</body>
</html>
```

A copy of the same starter template lives at `reports/templates/minimum-report.html` inside the hub repo.

## Metadata and Path Conventions

Keep metadata short because it powers hub browsing cards.

Required or strongly preferred fields in `#report-meta`:

- `title`: human-readable report title.
- `project`: stable project/topic bucket; use lowercase slugs like `agent-ops`, `dogfood`, `research`, `whatsapp-external-outreach`.
- `topics`: one to five short lowercase tags.
- `created_at`: `YYYY-MM-DD` for browsing and sorting.
- `author`: agent/profile name, e.g. `Hermes Agent` or `home-sentinel`.
- `summary`: one sentence for the hub card.

Optional useful fields:

- `source_task`: Kanban task id when relevant.
- `source_repo`: GitHub repo URL if relevant.
- `status`: `complete`, `blocked`, `draft`, or domain-specific status.

Path rules:

- Put reports under `reports/<project>/`.
- Use lowercase kebab-case filenames ending in `.html`.
- Include a date prefix when reports are recurring or evidence-like: `YYYY-MM-DD-short-slug.html`.
- Store non-secret images or static attachments near the report, for example `reports/<project>/assets/<slug>-screenshot.png`, and reference them with relative `<img src="assets/...">` URLs.
- Escape user-provided text before inserting it into HTML or `#report-meta` JSON; do not paste raw tool output that may contain secrets or invalid markup.
- Never commit secrets, raw credentials, private session files, or sensitive PII into the public hub.

## Publish Workflow

Use the local hub checkout when available:

```bash
cd /srv/html-report-hub/repo
git pull --ff-only
cp /path/to/new-report.html reports/<project>/<slug>.html
npm run build:index
npm run check
git status --short
git add reports/<project>/<slug>.html reports/index.json
git commit -m "docs: add <short report title>"
git push
```

If the report has local image assets, copy and add them too. After pushing, GitHub Pages publishes from the repo. For the private nginx mirror on the Hermes host, run:

```bash
/usr/local/bin/deploy-html-report-hub
curl -fsS http://127.0.0.1:9120/healthz
```

Verify the public URL before telling the user it is live:

```bash
curl -fsSI https://parnunu.github.io/html-report-hub/reports/<project>/<slug>.html
```

GitHub Pages may take a short time to update after push. If the first check misses, wait briefly and retry before reporting failure.

## How to Give Users Links

Give the user the stable public URL, not a local path, whenever the report is meant for them to read.

Good final wording:

```text
Report published: https://parnunu.github.io/html-report-hub/reports/dogfood/2026-05-23-dashboard-qa.html
```

If the report is only on the private mirror or only local, say that explicitly and include the private/local path as a limitation. Do not claim a public link exists until `curl -fsSI` succeeds.

For CLI sessions, state the URL/path in plain text. For messaging platforms, use the URL; avoid raw `MEDIA:` tags for HTML reports.

## Adapting Existing Markdown Instructions

When another skill says to create a human-facing Markdown report:

1. Load this skill.
2. Convert the report structure to semantic HTML using the minimum template.
3. Save or publish it as `reports/<project>/<slug>.html`.
4. Run the hub index/check workflow.
5. Give the user the report URL.

Markdown may still be used as an intermediate outline, but the final user-facing artifact should be HTML in the hub. Keep any Markdown draft in scratch space or agent-only workspace, not as the artifact you hand to the user.

## Verification Checklist

- [ ] Report path is `reports/<project>/<slug>.html`.
- [ ] Report has `<title>`, `<h1>`, `viewport`, stylesheet link, and `#report-meta` JSON.
- [ ] Metadata includes title, project, topics, created_at, author, and summary.
- [ ] User-facing content is HTML; Markdown remains only for internal plans/docs or drafts.
- [ ] `npm run build:index` and `npm run check` passed in the hub repo.
- [ ] `reports/index.json` was updated and committed with the report.
- [ ] Public URL was verified with `curl -fsSI` before sharing.
- [ ] Final response gives the live URL, not only a local file path.
