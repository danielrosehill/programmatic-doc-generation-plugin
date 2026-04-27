---
description: Interactive onboarding for the Programmatic Doc Generation plugin — pick a default rendering engine, fetch its reference docs, and persist the choice so other skills reuse it.
allowed-tools: Bash, Read, Write, Edit, WebFetch
---

# /doc-gen-onboard

Set or change the user's default rendering engine for programmatic document generation. Fetches fresh reference docs for the chosen engine and writes the preference into the plugin's user-data store so every other skill in this plugin can read it.

## Steps

### 1. Resolve the data root

```bash
DATA_ROOT="${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/programmatic-doc-generation"
mkdir -p "$DATA_ROOT/engines"
```

If `$DATA_ROOT/preferences.json` already exists, show the current default and ask whether the user wants to switch.

### 2. Present the supported engines

| # | Engine | Slug | Tier | One-line |
|---|---|---|---|---|
| 1 | Typst CLI | `typst-cli` | Free / self-host | Local code-as-template renderer; great typography |
| 2 | Carbone | `carbone` | Generous free tier (cloud) + OSS core | DOCX/ODT templates with JSON binding |
| 3 | PDFMonkey | `pdfmonkey` | Generous free tier | HTML/Liquid, native n8n node |
| 4 | APITemplate.io | `apitemplate` | Small free tier + cheap paid | HTML + JSON, also generates images |
| 5 | DocRaptor | `docraptor` | Paid, free dev mode | Print-grade HTML/CSS via PrinceXML |
| 6 | Docmosis | `docmosis` | Enterprise | DOCX/ODT templates, on-prem or cloud |
| 7 | Adobe Document Generation API | `adobe-doc-gen` | Enterprise | Word templates, Acrobat Sign integration |
| 8 | Other | `custom` | — | User adds engine details manually (e.g. Gotenberg) |

Brief mention (not in the picker, surfaced if the user asks for brand-governance or e-sign):
- **Templafy** — Office template governance.
- **PandaDoc** — sales contracts + e-signature.

### 3. Capture the choice

Ask the user to pick by number or slug. Confirm before proceeding.

### 4. Fetch fresh reference docs

For the chosen engine, populate:

```
$DATA_ROOT/engines/<slug>/
├── reference.md      # API surface, auth, request/response shape, gotchas, pricing
├── examples/
│   └── minimal-payload.json
└── n8n-snippet.json  # ready-to-paste node config (if engine has an HTTP API)
```

Source `reference.md` content from the engine's official docs at the time of selection — fetch fresh, don't ship stale. For the `custom` slug, prompt the user for the API base URL, auth pattern, and an example payload, and write those into `reference.md` directly.

### 5. Write preferences

```bash
cat > "$DATA_ROOT/preferences.json" <<EOF
{
  "default_engine": "<slug>",
  "set_at": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "version": 1
}
EOF
```

If a previous default existed, do not delete the old engine's reference dir — just switch the pointer. Users may want to compare or revert.

### 6. Confirm

Tell the user:
- Default engine is now `<slug>`.
- Reference docs are at `$DATA_ROOT/engines/<slug>/`.
- Re-run `/doc-gen-onboard` any time to switch.
- Skills like `scaffold-n8n-doc-pipeline` and `recommend-rendering-service` will now skip the engine question by default.

## Storage rule reminders

- Never write to `~/.claude/plugins/programmatic-doc-generation/` — that's the install dir, clobbered on update.
- Never write to `~/.claude/<anything>.md` — that's Anthropic's config surface.
- All persistent state goes under `$DATA_ROOT` resolved as above.
