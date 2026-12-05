# Agent workspace

Read the [project rules](../AGENTS.md) before work. This directory holds agent notes, reports and task-specific scripts; it is not an application runtime.

Keep customer facts separate from assumptions. Use relative links to application code and maintained documentation. Put a component-specific skill under `_skills/<name>/SKILL.md` only when its scope is limited to this component, then link it here with its trigger. Project-wide skills stay in `../_skills/`; shared procedures stay at workspace scope.

Do not store credentials, private keys, database dumps, server backups or raw quarantined payloads here. Run application commands only from the component and runtime documented by the project rules. Creating this directory does not authorize production operations.
<!-- dev-workspace-parent:start -->
## Parent workspace and shared skills

This instruction file is inside the `HosonoDE/dev-workspace` workspace. The parent workspace remains the source of truth even when the harness opens this folder directly.

- Company-wide skills live in [`dev-workspace/_skills/`](../../../_skills/), including shared SSH, writing, contribution and workstation procedures. Read the applicable shared skill from that parent path; do not copy or recreate it here.
- Project-specific skills belong in their owning project's `_skills/`; this parent folder owns the shared `_skills/` procedures.
- Read this file together with the nearest project rules. A narrower project or component rule may add constraints, but it must not replace the shared parent skill.

**Skill check before every task:** the [parent workspace rules](../../../AGENTS.md#skill-discovery-before-every-task) are the company-wide skill index. Before starting, check them and this project's local skills. Use a skill without asking when it clearly applies or substantially improves the result; ask the user first when unsure whether it fits.
<!-- dev-workspace-parent:end -->
