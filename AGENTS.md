# AGENTS.md - juvare-dashboard

Track hospital Emergency Department (ED) status from Juvare EMResource's daily status-change emails instead of scraping.

Project-specific guidance for coding agents. The global rules in
`~/.config/opencode/AGENTS.md` also apply; this file adds to them.

## Stack

- Python (requirements.txt)
- Default branch: main

## Commands

```bash
pip install -r requirements.txt
```

## Conventions

- Match the existing style and structure; prefer edits over rewrites.
- Keep changes scoped to the request; add tests for behavior changes.
- Never commit secrets; document required variables in `.env.example`.
- Run the checks above locally before pushing.

## Workflow

- Branch from `main`; open a PR; do not commit directly to it.
- Use Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:` ...).

## Do not

- TODO: list files/areas that are off-limits or generated.