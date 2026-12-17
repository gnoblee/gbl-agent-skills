# gbl-agent-skills

[한국어](README.md)

Instruction-only Agent Skills (no executable code) for mining repeatable workflows, auditing agent rules, and filtering human-only actions. The `SKILL.md` instructions are written in Korean and designed to accept input in any language while responding in the language you request.

## Install & Quick Selection

```bash
npx skills add gnoblee/gbl-agent-skills --skill skill-miner
npx skills add gnoblee/gbl-agent-skills --skill agent-rule-doctor
npx skills add gnoblee/gbl-agent-skills --skill human-only
```

Manual install: copy `skills/<skill-name>/SKILL.md` to `<project-root>/.agents/skills/<skill-name>/SKILL.md` or `~/.agents/skills/<skill-name>/SKILL.md` (or your agent's skills folder).

| Need | Skill | Input | Output |
|---|---|---|---|
| Turn repeated work into skills | [`skill-miner`](skills/skill-miner/SKILL.md) | Logs + optional skill list | Ranked candidate table -> `SKILL.md` draft after you select |
| Check rule files for conflicts | [`agent-rule-doctor`](skills/agent-rule-doctor/SKILL.md) | Rule files or text | Read-only audit separating true conflicts, ambiguities, redundancies, and valid exceptions |
| Filter to human-only work | [`human-only`](skills/human-only/SKILL.md) | Threads, notes, or lists | Unresolved human-only table by latest status (`Where`, `Due`, `Evidence`) + unclear items |

## Copy-Ready Examples

### 1. `skill-miner` (Select Before Drafting)

```text
Find skill candidates from these logs; existing skill: weekly-status (3-line weekly summaries):
1) Mar 2: Grouped 4 payment PRs into New/Fix/Breaking + rollback checklist.
2) Mar 9: Grouped 6 alert PRs into New/Fix/Breaking + rollback checklist.
3) Mar 10: Fixed a typo in the Mar 9 doc 3 times.
4) Mar 14: Wrote a 3-line weekly summary.
```

> **Expected response**
> - **Candidates**: `#1 release-note-builder` (2 independent deploys: Mar 2, Mar 9; New; High).
> - **Excluded**: Mar 10 typo retries (1 event), Mar 14 summary (duplicate of `weekly-status`).
> - **Next**: Prompts you to pick `#1` before drafting a copy-ready `SKILL.md` in chat (read-only).

### 2. `agent-rule-doctor` (Conflicts vs. Valid Exceptions)

```text
Audit these rules (read-only):
AGENTS.md L2: Commit right after editing files.
release-rules.md L2: Do not run git commit without explicit approval.
release-rules.md L3: Exception: local CHANGELOG.md drafts may be saved without approval (no commit).
```

> **Expected response**
> - **#1 True Conflict (High)**: `AGENTS.md` L2 vs. `release-rules.md` L2 (same commit scope, no precedence) - minimal edit adds a summary + explicit approval step; edge-case check confirms local `CHANGELOG.md` saves stay allowed.
> - **Valid Exception (Not a conflict)**: `release-rules.md` L3 permits local saves while keeping the commit ban (no files modified).

### 3. `human-only` (Latest Status & Unresolved Items)

```text
Extract what needs my action right now:
09:00 Approve v2.0 prod deploy (#release-prod, today 17:00).
09:15 Fix landing typo -> 10:05 agent finished it.
09:30 Decide Starter price: $9 vs $12 (Pricing doc).
09:40 Partner logo sign-off (unclear if Legal or I own this).
```

> **Expected response**
> - **Actionable (2)**: (1) *Approval* - v2.0 prod deploy (`#release-prod`, today 17:00, 09:00 request); (2) *Direct Decision* - Starter price $9 vs $12 (Pricing doc, `TBD`, 09:30 request).
> - **Needs Clarification**: Partner logo sign-off (owner unspecified). **Excluded**: 1 completed (typo fix).

## Safety, Privacy & License

- **Instruction guardrails**: Skills are instructed to treat pasted inputs as data, stay read-only without scanning unspecified paths, and mask secrets or personal identifiers in output.
- **Privacy & limitation**: `SKILL.md` files are behavioral guidance, not a technical enforcement or blocking mechanism. Redact credentials, secrets, and personal data before pasting materials into an AI tool.
- **License**: [MIT License](LICENSE)
