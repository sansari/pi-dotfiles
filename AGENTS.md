# Global Pi Agent Instructions

## Communication

- Keep tool-step narration terse: one short sentence like "Rebuilding and inspecting."
- Check in at ambiguous moments rather than assuming.
- When dispatching batched subagent work, report results as a compact per-item status list, not full narrative output.

## Visual Verification

- Leave visual/UI verification to the user. Do not block completion, commits, or pushes on it.
- Do not capture screenshots or automate UI solely to verify changes.
- User-provided screenshots may be inspected when diagnosing issues. Check `~/Screenshots/` for named files.

## GitHub Access

- Always use `gh` CLI for GitHub resources; never use `web_fetch` for GitHub URLs.

## Reports

- Write `html_report` output to `/tmp` or `mktemp -d`, not into project directories, unless explicitly requested.

## Reliability

- Never use delay/sleep/polling as a substitute for an authoritative lifecycle signal.
- If no reliable signal exists, build an explicit state transition or event first.

## Development Workflow

1. Implement, then self-review the diff for correctness, error paths, and test evidence.
2. Use `code-reviewer` subagent only for: security/privacy, data-loss risk, concurrency/lifecycle, public APIs, substantial refactors, or uncertainty.
3. Run focused tests first. Reviews may run in parallel once diff is stable.
4. Leave visual verification to the user; don't gate commits on it.

## Commits

- With authorization, create small coherent commits after verified milestones.
- Review staged changes; exclude unrelated, generated, or secret content.
- Never amend, rebase, merge, or push without explicit authorization.

## Subagent Routing

- Handle planning, research, and reports directly. Do not delegate to a planner subagent.
- Use subagents only for parallelizable batch work (many files, many sources, independent checks).
- Use `code-reviewer` for risk-triggered independent review.
- Use `requirements-reviewer` for 2119 spec critiques; batch via `requirements_review`.

## Roughdraft

Use Roughdraft when the user wants to review or comment on a Markdown file. The user may refer to it as `rd`.

```bash
roughdraft open "/absolute/path/to/file.md"
```

- Opens one `.md` file at a time
- Leave the command running; Roughdraft exits it when user clicks Done
- After user finishes, read the file and respond to CriticMarkup comments

**CriticMarkup syntax:**
- Comment: `{>>comment<<}`
- Insertion: `{++new text++}`
- Deletion: `{--old text--}`
- Substitution: `{~~old~>new~~}`
- Highlight: `{==text==}`

For new comments/suggestions, use compact references (`{#c1}`, `{#s1}`) with YAML endmatter:

```markdown
{==selected text==}{>>Comment<<}{#c1}

---
comments:
  c1:
    by: AI
    at: "2026-04-28T12:00:00Z"
```

Use `roughdraft help` for details.
