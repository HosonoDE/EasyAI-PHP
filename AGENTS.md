# EasyAI-PHP: agent instructions

<!-- workspace-structure:start -->
## Workspace structure and skill ownership

Follow the shared [workspace structure rules](../../AGENTS.md). This project may contain agent work, application code, or both; those roles are independent.

- [`agent-workspace/`](agent-workspace/AGENTS.md): new agent reports, investigation notes and task-specific working files. Existing maintained documentation stays at its documented paths.
- `_skills/<name>/SKILL.md`: canonical project-specific procedures, when present. Add only real skills and link each one here with its trigger.
- Local runtime data stays outside Git. Existing `var/`, `vendor/`, `node_modules/`, caches, uploads, database and backup paths are not moved by this layout.

The existing application source, dependency manifests, build files and runtime commands remain at their established paths. This is an explicit compatibility layout: do not add an `application/` wrapper around the checkout or move Docker bind mounts as part of routine agent work. This is archived material; structural documentation does not reactivate it or authorize dependency updates or execution.

- [Shared SSH skill](../../_skills/ssh/SKILL.md): read before manual server access; use the project's documented target and environment.
- [Shared text-writing skill](../../_skills/text-writing/SKILL.md): use when drafting or editing prose.

Tool-specific `.cursor/skills`, `.agents/skills` and `.codex/skills` entries are compatibility links to canonical skills. Edit the canonical source, not a second copy. These shared links require the enclosing workspace checkout.
<!-- workspace-structure:end -->
<!-- dev-workspace-parent:start -->
## Parent workspace and shared skills

This instruction file is inside the `HosonoDE/dev-workspace` workspace. The parent workspace remains the source of truth even when the harness opens this folder directly.

- Company-wide skills live in [`dev-workspace/_skills/`](../../_skills/), including shared SSH, writing, contribution and workstation procedures. Read the applicable shared skill from that parent path; do not copy or recreate it here.
- Project-specific skills belong in their owning project's `_skills/`; this parent folder owns the shared `_skills/` procedures.
- Read this file together with the nearest project rules. A narrower project or component rule may add constraints, but it must not replace the shared parent skill.

**Skill check before every task:** the [parent workspace rules](../../AGENTS.md#skill-discovery-before-every-task) are the company-wide skill index. Before starting, check them and this project's local skills. Use a skill without asking when it clearly applies or substantially improves the result; ask the user first when unsure whether it fits.
<!-- dev-workspace-parent:end -->
