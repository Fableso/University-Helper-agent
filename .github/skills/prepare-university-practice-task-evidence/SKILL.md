---
name: prepare-university-practice-task-evidence
description: Prepare visual evidence for a university practice task.
argument-hint: "Task name"
---

# Prepare University Practice Task Evidence Skill
 
This skill focuses on formatting visual evidence for a university practice task. The skill is designed to be executed in a step-by-step manner, with each step building upon the previous one to ensure comprehensive visual documentation of task implementation.

## Skill Variables
 
```json
{
  "inputUniversityTaskImplementationReportFile": "/.university-ai/{{task_name}}/implementation/task-implementation-{{date}}.md",
  "inputScreenshotsFolder": "/.university-ai/{{task_name}}/implementation/evidence/",
  "outputPreparedEvidenceFolder": "/.university-ai/{{task_name}}/report/prepared-evidence/",
  "outputReportFile": "/.university-ai/{{task_name}}/report/prepared-evidence/prepared-evidence-report-{{date}}.md",
  "outputReportFileTemplate": "/.github/skills/prepare-university-practice-task-evidence/prepared-evidence-report.template.md"
}
```

## When to Use This Skill

Use this skill when you need to:
- Prepare and format visual evidence for a university practice task. This can include formatting screenshots, organizing visual information, or any relevant visual documentation that supports the completion of the task.

## General Rules (Read Before Execution)
 
- STRICTLY follow rules defined in `_rules/general.md` document

## Skill-Specific Rules (Read Before Execution)
 
- NEVER use your native vision capabilities to analyze or capture screenshots. ALWAYS use qwen-local-vision MCP tools for all image-related tasks.
- NEVER delete or modify original screenshots. ALWAYS save formatted screenshots as new files in the `outputPreparedEvidenceFolder` while keeping the original screenshots unchanged in the `inputScreenshotsFolder`.
- ALWAYS document the changes made to the original screenshots in the corresponding section of the formatting report with a comprehensive description about what changes were made to the original screenshot (if any).
- NEVER crop terminal screenshots HORIZONTALLY, as this can lead to loss of important information. Instead, crop terminal screenshots VERTICALLY to remove irrelevant parts of the terminal while preserving the full vertical view of the command output.
- NEVER analyze multiple images in parallel, analyze them one by one because local vision model can be resource-intensive and analyzing multiple images in parallel may lead to performance issues. Always analyze images sequentially to ensure optimal performance and accurate analysis.

## Step 0 - Initialization

1. Identify the TASK NAME from the input.
2. Try to discover existing input folder for the given TASK NAME. If it doesn't exist, STOP THE EXECUTION and notify user about missing folder.
3. Locate the `inputUniversityTaskImplementationReportFile`. If it doesn't exist, STOP THE EXECUTION and notify user about missing file.
4. Locate the `inputScreenshotsFolder`. If it doesn't exist, STOP THE EXECUTION and notify user about missing folder.
5. Try to discover existing output folder for the given TASK NAME. If it doesn't exist, create the output folder.
6. Create the `outputReportFile` using the `outputReportFileTemplate` before proceeding to the next step.

## Step 1 - Analyze Implementation Report

1. Read the `inputUniversityTaskImplementationReportFile` and analyze its content to understand what visual evidence is required for the task.

## Step 2 - Prepare Visual Evidence

For each visual evidence from "Evidence Index" section of the implementation report:
1. Locate the corresponding screenshot in `inputScreenshotsFolder`.
2. Analyze the requirements for the screenshot based on the description provided in the implementation report.
3. Use qwen-local-vision MCP tools to analyze the screenshot and ensure it meets the requirements identified in Step 1. Additionally, ensure:
  3.1. The screenshot has no large blank areas (e.g. blank terminal space, irrelevant UI parts)
  3.2. The screenshot contains all necessary elements as specified in the implementation report. There must be no cropped or incomplete information in the screenshot. When capturing terminal output, screenshot MUST contain the initial command, the output, and minimal blank space. When capturing application state, screenshot MUST contain the relevant UI part with clear visibility of necessary information and minimal blank space.
4. If the screenshot does not meet the requirements, format the screenshot by cropping out irrelevant parts, removing large blank areas, and ensuring all necessary information is clearly visible. Then repeat the validation process until the screenshot meets all requirements.
5. Save the validated and formatted screenshot to the `outputPreparedEvidenceFolder`.
6. Document the prepared screenshot in the corresponding section of the formatting report with a comprehensive description about what changes were made to the original screenshot (if any)