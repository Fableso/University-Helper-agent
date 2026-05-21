---
name: implement-university-practice-task
description: >
  Execute a university practice task (Практична робота) step-by-step following a plan produced
  by the plan-university-practice-task-implementation skill. Runs all required implementation steps,
  collects evidence (screenshots, terminal output, configuration files, and any other proof specified
  in the plan), and produces a structured implementation report for later use by the report
  generation skill.
argument-hint: "Practice task name"
---

# Implement University Practice Task Skill

This skill executes the implementation of a university practice task following the plan produced
by `plan-university-practice-task-implementation`. It is evidence-first: every meaningful step must
produce at least one piece of proof (screenshot, captured terminal output, saved config file, or
other artifact) stored in a dedicated evidence folder. After all steps complete, the skill assembles
a structured implementation report that links every action to its evidence so the
`form-report-for-university-practice-task` skill can later generate a comprehensive PDF.

## Skill Variables

```json
{
  "inputImplementationPlanFile": "/.university-ai/{{task_name}}/task-implementation-plan-{{date}}.md",
  "evidenceFolder": "/.university-ai/{{task_name}}/implementation/evidence/",
  "outputFile": "/.university-ai/{{task_name}}/implementation/task-implementation-{{date}}.md",
  "outputFileTemplate": "/.university-ai/{{task_name}}/implementation/task-implementation.template.md"
}
```

## When to Use This Skill

- Execute all steps of a university practice task following an implementation plan
- Collect and organise evidence proving that each step was completed
- Produce a structured implementation report with evidence links

## General Rules (Read Before Execution)

- STRICTLY follow rules defined in `_rules/general.md`

## Skill-Specific Rules (Read Before Execution)

- ALWAYS follow the implementation plan exactly — do NOT skip, reorder, or merge plan steps
- ALWAYS collect evidence for every step that requires it; never advance past a step without its required evidence
- NEVER collect evidence speculatively — only capture what the plan explicitly requires OR what is the minimum proof that the step succeeded (command output or screenshot of the end state)
- ALWAYS preserve the original formatting of JSON data where it's possible. DO NOT flatten or minify JSON input/output; use pretty-printed format with proper indentation for all JSON data, including terminal input and output.
- ALWAYS save evidence using the naming convention `step-{NN}-{short-kebab-description}.{ext}` (e.g. `step-03-apache-running.png`, `step-05-config-httpd.conf`)
- ALWAYS use windows-mcp when working with desktop applications.
- ALWAYS save ALL evidence under `evidenceFolder`; never scatter evidence files elsewhere
- NEVER modify files produced by other skills
- ALWAYS document evidence in `outputFile` immediately after collecting it — do NOT batch
- If a step fails, document the failure, attempt to diagnose and fix it, record the resolution, and only then continue; NEVER silently skip a failing step
- NEVER execute destructive system commands (drop databases, wipe volumes, `rm -rf`, force-push, etc.) unless the plan explicitly requires them AND the user has confirmed
- NEVER create any files outside of "/.university-ai/{{task_name}}/implementation/" folder.
- NEVER add any comments when writing code files or configuration files.

---

## Terminal Usage Guidelines
- ALWAYS run clear after each step to ensure terminal output is clean and focused on the current step's commands and results.
- NEVER run multiple commands on the same terminal line (e.g. using `&&` or `;`) as this can complicate evidence capture. Instead, run each command separately to ensure clear output and proper documentation.
- ALWAYS run task-oriented commands inside ttyd web terminal that's running on http://127.0.0.1:7681/. Use Playwright CLI to open the terminal in a browser tab and execute commands there. This allows for autonomous screenshot capture of command outputs and terminal state.
- NEVER run TASK-ORIENTED commands directly on the host terminal or via SSH without using the ttyd web terminal, as this will prevent proper evidence collection and may violate the principle of least privilege. You MUST run non-task-oriented commands (e.g. file management, package installation, evidence organization) on the host terminal if needed, but all task execution must be done in the web terminal.
- If web terminal access fails (e.g. ttyd is not running, Playwright cannot connect, or the task requires a VM/RDP session), STOP THE EXECUTION and notify user immediately. DO NOT proceed with task execution until the issue is resolved, as this will impact evidence collection and may lead to incomplete documentation.
- ALWAYS keep JSON input and output in a pretty-printed format with proper indentation when running commands that accept or produce JSON data.

---

## Evidence Collection Reference

The plan may specify evidence type for each step. When no type is specified, default to terminal
output for command-heavy steps and a screenshot for UI/service-state steps. Use the table below
to decide how to collect each type.

| Evidence Type | How to Collect | File Extension |
|---|---|---|
| **Terminal screenshot** | see **Autonomous Screenshot** section below | `.png` |
| **Browser screenshot** | see **Autonomous Screenshot** section below | `.png` |
| **VM / Remote Desktop screenshot** | Use windows-mcp to capture the screenshot of the current active window | `.png` |
| **Configuration file** | Copy the file as-is: `Copy-Item <source> evidenceFolder/step-NN-<name>.<ext>` | original  text or json |
| **Log file excerpt** | Save the relevant lines: `Get-Content <log> -Tail 50 > evidenceFolder/step-NN-log.txt` | `.txt` |
| **Verification output** | Run verification command and redirect output; prefix filename with `verify-` | `.txt` |
| **Code file / script** | Copy created/modified file to `evidenceFolder` | original file |

---

### Autonomous Screenshot

- ALWAYS attempt autonomous capture first. Only fall back to user-assisted when autonomous capture is not possible (see fallback conditions below).
- Take a full-page screenshot of the relevant terminal or browser window using Playwright CLI. DON'T process the screenshot further. Save it directly to `evidenceFolder`
- Document the screenshot in `outputFile` in the corresponding section with a comprehensive description about must be visible in the screenshot. This description will be later used by data preparation agent to validate the screenshot, crop it if necessary and prepare it for the final report.

#### Fallback conditions — when autonomous capture is NOT possible

Use the **User-Assisted Fallback** only when:
- The subject is inside a **VM, RDP, or remote desktop session** that is not accessible from the host
- Playwright install fails **and** the desktop PowerShell snippet also fails after one retry
- The subject requires **physical hardware** display (e.g. embedded device screen)

---

### User-Assisted Fallback

Use this **only** when autonomous capture is not possible (see fallback conditions above).
**STOP** execution, explain why autonomous capture failed, and deliver the instruction below:

> Please take a screenshot of **[exact subject]** and save it as  
> `<evidenceFolder>/step-{NN}-{description}.png`  
> then confirm when done.

Do NOT continue until the user confirms the file was saved.

---

## Step 0 - Initialization

> Runs in the **main agent**. Strictly limited to what is listed below — no implementation work.

1. Identify **TASK NAME** from user input.
2. Search `.university-ai/` for the most recent `inputImplementationPlanFile` for the given task name. If it does not exist, **STOP** and notify the user.
3. Read the implementation plan in full. Extract:
   - Total number of implementation steps
   - Evidence requirements per step (type, description, naming hints)
   - Technologies, tools, services, and environments involved
   - Any prerequisites or setup requirements
4. Check whether `outputFile` already exists. If it does, notify the user and ask: continue from existing progress, or start fresh (overwrite)?
5. Create `evidenceFolder` directory if it does not already exist.
6. Create `outputFileTemplate` by copying `/.github/skills/implement-university-practice-task/task-implementation.template.md` to `evidenceFolder/../task-implementation.template.md`. The template structure is defined in that file.
7. Create `outputFile` from the template: fill in task name, date, total step count, and plan file reference. Set `status` to `in-progress`.

---

## Step 1 - Prepare Implementation Environment

1. Read all prerequisites and environment setup requirements from the implementation plan.
2. For each prerequisite:
   - Verify it is satisfied (check software versions, service states, directory existence, network access, etc.)
   - If not satisfied, apply the setup as instructed by the plan
   - Capture evidence of the verified or configured state (terminal output or screenshot)
   - Save evidence to `evidenceFolder` following the naming convention
3. Update the **Environment** table in `outputFile` with OS, tool versions, and runtime details.
4. List all services, VMs, containers, or systems that were started or configured.

---

## Step 2 - Execute Implementation Steps

For **each step** defined in the implementation plan, execute the following sequence in order:

### 2a — Announce

Tell the user which step is starting and what it involves (one sentence).

### 2b — Execute

Execute the step exactly as described in the plan:

- **Command execution** — run the command(s) in terminal; capture full stdout and stderr
- **File creation / editing** — create or modify files exactly as specified in the plan
- **Software / service configuration** — apply configuration changes and start/restart services as required
- **Network setup** — apply network configuration and verify connectivity
- **Database operations** — run all queries, scripts, or schema commands as specified
- **Testing / verification within the step** — run any inline checks described in the plan

### 2c — Collect Evidence

After executing, collect evidence according to the plan's requirements for this step.
Apply the **Evidence Collection Reference** table to determine the correct method.

If the plan specifies a screenshot (or a screenshot is the appropriate default evidence):
1. Bring the target subject to the correct visible state
2. Attempt **autonomous capture** first:
   - Browser/web UI → use the Playwright CLI command from the **Autonomous Screenshot** section
   - Desktop window / application → use the PowerShell `CopyFromScreen` snippet
3. Verify the saved file exists and is non-empty (`Test-Path` + file size check)
4. Only if autonomous capture fails or is not applicable (VM/RDP, hardware display), **STOP** and use the **User-Assisted Fallback**
5. NEVER capture the whole desktop when working with desktop applications; ALWAYS capture only the relevant application window.
6. NEVER capture screenshots that contain error messages unless the plan explicitly requires it.

If no evidence type is specified:
- For command-heavy steps: save terminal output as `.txt`
- For UI / service-state steps: attempt an autonomous screenshot (browser → Playwright; desktop → PowerShell)
- Always capture at least one evidence file per plan step

### 2d — Document

Immediately after evidence is collected, append a completed step sub-section to the
**Implementation Steps** section of `outputFile`:
- Status (Completed / Failed / Partial)
- Exact commands / actions taken
- Outcome description
- Evidence table with relative links to each file in `evidenceFolder`

### 2e — Handle Failures

If a step fails or produces unexpected output:
- Do NOT skip it
- Diagnose the root cause using plan guidance or general knowledge
- Apply a fix and re-execute
- If the problem cannot be resolved after one retry, **STOP** and ask the user for guidance
- Document the failure and resolution in both the step sub-section and the **Issues and Resolutions** table

---

## Step 3 - Validate Implementation

1. Review all verification / acceptance criteria listed in the implementation plan.
2. For each criterion:
   - Execute the verification (run command, open URL, check service status, query database, etc.)
   - Capture verification evidence and save to `evidenceFolder` with a `verify-` prefix  
     (e.g. `verify-01-mongo-collections.txt`, `verify-02-docker-running.png`)
   - Record the result (Pass / Fail) and evidence link in the **Verification Results** table of `outputFile`
3. Confirm that every evidence file referenced in `outputFile` physically exists in `evidenceFolder`.
   - If any file is missing, return to Step 2 to collect it before continuing.
4. Update `stepsCompleted` and `evidenceCount` in the `outputFile` frontmatter.

---

## Step 4 - Finalize Implementation Report

1. Count all files in `evidenceFolder` and populate the **Evidence Index** section of `outputFile`  
   with a complete sorted table (file link, type, step number, description).
2. Write the **Summary** section: describe what was implemented, highlight any notable challenges, and state the overall outcome.
3. Update `status` in the frontmatter to `completed` (or `failed` if critical steps could not be completed).
4. Review the report for completeness:
   - All plan steps have a documented sub-section
   - All evidence files exist and are linked correctly
   - **Issues and Resolutions** table is accurate (empty rows removed if no issues occurred)
   - **Verification Results** table is fully populated
5. Notify the user that implementation is complete and provide the path to `outputFile` and `evidenceFolder`.

---

## Step 5 - User Review and Feedback

1. **STOP** and ask the user to:
   - Review the implementation report at `outputFile`
   - Inspect the evidence files in `evidenceFolder`
   - Test or verify the implemented task locally if applicable
   - Provide feedback on any issues, missing steps, or incorrect results

2. If the user provides feedback:
   - Analyse the feedback and determine exactly what needs to be corrected
   - Execute corrections with the same evidence-collection discipline as Step 2
   - Add a row to the **Corrections** section of `outputFile` for each change made, capturing: user feedback text, changes made, and links to new or updated evidence
   - Re-run any affected verification checks from Step 3
   - Update `evidenceCount` and any affected step statuses in `outputFile`

3. Repeat until the user is explicitly satisfied with the implementation.