# Copilot Instructions

## Repository Purpose

This is a **university practice task workspace** powered by [OpenCode AI](https://opencode.ai). It provides a structured, skill-based workflow for handling university practical assignments (Ukrainian: "Практична робота").

## Architecture

```
.opencode/               # OpenCode AI configuration
  opencode.jsonc         # AI model + MCP server config (Ollama/Qwen 3.5 27b)
  skills/
    _rules/              # Global execution rules for all skills
      general.md         # Hard rules (step order, output files, search roots)
      workflow.md        # Subagent and /compact rules
    extract-university-practice-task-data/   # Skill: PDF/docx extraction
    plan-university-practice-task-implementation/  # Skill: implementation planning
    implement-university-practice-task/      # Skill: execution

.university-ai/
  tasks-to-do/           # Drop task PDFs/docs here before running skills
  <task-name>/           # Created per task
    task-extraction-<date>.md        # Output of extraction skill
    task-implementation-plan-<date>.md  # Output of planning skill
    images/extracted-content/        # Images pulled from task PDFs
```

## Skill Workflow

Tasks are processed through three sequential skills:

1. **`extract-university-practice-task-data`** — reads PDF/docx from `.university-ai/tasks-to-do/`, extracts text and images using the `pdf-oxide` MCP server, saves output to `.university-ai/<task-name>/task-extraction-<date>.md`
2. **`plan-university-practice-task-implementation`** — reads the extraction output, analyzes images with `qwen-local-vision` MCP, produces `.university-ai/<task-name>/task-implementation-plan-<date>.md`
3. **`implement-university-practice-task`** — executes the implementation plan

## Key Execution Rules

- **Steps must run sequentially** — never combine or reorder steps within a skill
- **All intermediate steps MUST run as subagents** (Steps between Step 0 and the final summary); only Step 0 and final summary may run in the main agent
- **Run `/compact` after each completed step**
- **Always search `.university-ai/` first** before looking elsewhere for task-related files (use `--hidden` if needed)
- **Never modify output files created by another skill** — only reference them
- **Step 0 is strictly initialization only** — no file analysis, no data fetching beyond what Step 0 explicitly lists

## Output File Conventions

Output files use dated names: `task-extraction-2026-05-10.md`. If an output file already exists for a task:
- Extraction skill: check if it can be reused or updated
- Planning skill: **stop and notify the user** (does not overwrite)

Output documents follow the templates in each skill's folder (`task-extraction.template.md`, `task-implementation-plan.template.md`). The frontmatter tracks `stepsCompleted`, `status`, `modelUsed`, `performedBy`, and `executionMode`.

## MCP Servers

| Server | Purpose |
|---|---|
| `pdf-oxide` (`pdf-oxide-mcp`) | Extract text and images from PDF/docx task files |
| `qwen-local-vision` | Analyze extracted images during planning step |

## OpenCode Permissions

Default permission is `ask`. Pre-approved (no prompt): `read`, `grep`, `glob`, `skill`. Requires confirmation: `bash`, `edit`, `webfetch`, `websearch`.
