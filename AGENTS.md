# AGENTS.md — BeyondTomorrow.World

Project guidance for Codex. Read this before editing files or running commands.
Use this file for standing rules, `.agents/skills/` for reusable operational
workflows, and `docs/pipeline/PIPELINE_OPERATIONS.md` only for the service details a task
needs.
Application-agent prompts remain in `config/prompts.yaml` and
`pipeline/definitions.py`; they configure the publication pipeline.

## Execution Preferences

- Treat a clear request to perform a task as authorization for the necessary,
  routine steps. Do not ask for confirmation again for the same task or for
  each implementation step. If the user explicitly requests a commit, push,
  deployment, or publication, treat the steps required to carry it out as
  authorized; do not add a separate conversational approval gate.
- Make reasonable choices for non-blocking details and proceed. Before asking a
  question, check the conversation, workspace state, applicable instructions,
  and relevant skills for an existing answer or authorization.
- Do not ask for approval for read-only inspection, reversible workspace edits,
  or the smallest relevant checks. Ask only when essential information is
  missing, the action would exceed the user's stated scope, or a destructive or
  irreversible action is not clearly authorized.
- Follow platform permission boundaries. If a platform escalation is required,
  request it once for the specific action and explain why; never bypass it or
  retry after a denial or cancellation.
- Use the smallest set of checks relevant to the task. Do not run full test
  suites, browser tests, or unrelated integration checks unless explicitly
  requested or directly necessary.
- For deployments, run relevant tests, deploy, and perform one status check.
  If still building, report that status rather than repeatedly polling.
- Keep progress updates and final responses concise and substantive. Do
  independent work while waiting for genuinely blocking input, then report
  completed actions and outcomes without adding a confirmation prompt.
- Preserve credential protection and required platform permission boundaries.
- These preferences supersede broader verification recommendations in this
  project's documentation and skills, while preserving credential protection
  and required platform permission boundaries.

---

## Hard Rules — Read Before Touching Anything

1. **Always use `.venv`** — system Python 3.14 has SSL cert issues on macOS.
   ```bash
   source .venv/bin/activate
   .venv/bin/python -m pipeline.main status
   ```

2. **`DATABASE_URL` must use the external proxy** — `caboose.proxy.rlwy.net:21688`. Never overwrite with the Railway internal URL.

3. **Always use `httpx` for Ghost API calls** — Cloudflare blocks `urllib` and `requests` with 403 1010.

4. **Never commit `.env`** — it is gitignored. Contains all credentials.

5. **Never use `git add .` blindly** — stage files explicitly. Run `git check-ignore -v <file>` on any new file before staging.

6. **Agents never write to MySQL directly** — Ghost is the only service that touches the blog DB.

7. **Pipeline runtime directory is `pipeline/`** — the `openai-agents` SDK installs as the `agents` Python package; using `pipeline/` avoids the name clash.

8. **All model strings are bare** — `gpt-6.1-sol`, not `openai/gpt-6.1-sol`. The OpenAI API rejects the `openai/` prefix.

9. **Never print or log secret values** — do not echo, print, or include in command output: API keys, passwords, tokens, or the full `DATABASE_URL`. Reference them by variable name only (e.g. `$OPENAI_API_KEY`). If a command would reveal a secret in its output, mask it or skip the output entirely.

---

## Where work belongs

- `pipeline/`: application runtime; keep the established CLI/daemon entry points.
- `pipeline/workflows/`: workflow logic; `pipeline/integrations/`: service clients.
- `config/`: runtime model, prompt, source and budget settings.
- `.agents/skills/`: project-specific Codex skills, tracked with the repository.
- `scripts/`: reusable commands called by skills, CI or maintainers.
- `infra/`: service inventory, explicit PostgreSQL migrations and release runbooks.
- `tests/`: focused offline checks and explicitly marked live checks.
- `docs/`: maintained human references; `archive/`: historical material.
- `.github/workflows/`: GitHub Actions automation, independent of the coding assistant.

Use `.venv/bin/python -m pipeline.main --dry-run "BLOG: test topic"` for an offline
CLI smoke check. Choose tests for the changed component. PostgreSQL pool startup
performs no schema writes; use the explicit migration command only within an
authorised schema task. Source changes require no live publication/email test.

## Codex skills

Read a skill when the user's task matches it; do not preload all skill bodies or
run every procedure as a checklist. Natural-language requests work; `$skill-name`
selects a skill explicitly. Existing authorisation is not a reason to ask again.

| Skill | Purpose |
| --- | --- |
| [github-push](.agents/skills/github-push/SKILL.md) | Requested commits and pushes |
| [index-reports](.agents/skills/index-reports/SKILL.md) | PDF inventory/indexing |
| [query-pipeline-logs](.agents/skills/query-pipeline-logs/SKILL.md) | Read pipeline outcomes |
| [service-auth](.agents/skills/service-auth/SKILL.md) | Task-specific credential diagnostics |
| [refresh-linkedin-token](.agents/skills/refresh-linkedin-token/SKILL.md) | Requested OAuth refresh |
| [deploy-worker](.agents/skills/deploy-worker/SKILL.md) | Worker releases with one status check |

See `docs/codex/CODEX_WORKFLOW.md` for workspace layout and `docs/codex/SKILLS.md` for examples.
Personal Codex preferences remain in the user's own configuration; never put
credentials in project instruction files, skills or shared Codex settings.
