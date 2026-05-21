---
name: plan-university-practice-task-implementation
description: Plan University practise task implementation for a given task based on collected implementation context.
argument-hint: "Practice task name"
---
 
# Plan Task Implementation Skill
 
This skill focuses on planning university task implementation for a given task based on collected implementation context. The skill is designed to be executed in a step-by-step manner, with each step building upon the previous one to ensure a comprehensive plan for Task implementation.
 
## Skill Variables
 
```json
{
  "inputUniversityTaskExtractionFile": "/.university-ai/{{task_name}}/task-extraction-{{date}}.md",
  "outputFile": "/.university-ai/{{task_name}}/task-implementation-plan-{{date}}.md",
  "outputFileTemplate": "/.university-ai/{{task_name}}/task-implementation-plan.template.md"
}
```
 
## When to Use This Skill
 
Use this skill when you need to:
- Plan Task implementation for a Task based on collected implementation context.
 
## General Rules (Read Before Execution)
 
- STRICTLY follow rules defined in `_rules/general.md` document
 
## Skill-Specific Rules (Read Before Execution)
 
- NEVER read any code until corresponding step that requires code analysis
- NEVER read the input files not explicitly mentioned in the steps, unless they are referenced in the `inputUniversityTaskExtractionFile`, or discovered during the steps execution
- ALWAYS keep the implementation plan similar to the examples provided in `inputUniversityTaskExtractionFile`, if there are any. BUT DON'T make the plan identical to the examples, the implementation must be similar but not identical, it must be adapted to the specific requirements of the given Task.
- NEVER modify any code, NEVER start/stop docker containers, NEVER push anything to version control system, this skill is only for planning and documentation purposes
- ALWAYS instruct implementation agent to keep the evidence readable and well-organized, write any JSON data in a pretty-printed format with proper indentation and instruct implementation agent to preserve the formatting where it's possible.
- NEVER instruct implementation agent to create any files or folders outside of .university-ai/{{task_name}}/implementation directory
- NEVER analyze multiple images in parallel, analyze them one by one because local vision model can be resource-intensive and analyzing multiple images in parallel may lead to performance issues. Always analyze images sequentially to ensure optimal performance and accurate analysis.
- ALWAYS instruct implementation agent to capture file content evidence inside editors(e.g. JetBrains Rider, VS Code, Notepad etc.) using windows-mcp server capabilities. NEVER instruct to capture file content evidence using terminal commands (e.g. `cat`, `type`, `more`, etc.).
 
## Step 0 - Initialization
 
1. Identify the TASK NAME from the user input.
2. Try to discover existing output document for the given TASK NAME. If it exists, STOP THE EXECUTION and notify user about existing document.
3. Read the template file and understand the required structure for documenting the Task implementation plan.
4. Create the document using the specified template before proceeding to the next step.
 
## Step 1 - Process Task Analysis input
 
1. Try to discover `inputUniversityTaskExtractionFile`. If document doesn't exist STOP THE EXECUTION and SHOW this fact to consumer.
2. If document exists, analyze its content to extract all files and images paths to be analyzed. Document the short summary with reference to original document in the output file, following the structure of the template.

## Step 2 - Analyze extracted requirements files

1. Try to locate output files discovered on previous step. If files doesn't exist STOP THE EXECUTION and SHOW this fact to consumer.
2. If files exist, analyze their contents to extract the requirements and acceptance criteria. Document the short summary with reference to original document in the output file, following the structure of the template.
 
## Step 3 - Analyze Images
 
1. Try to discover images folder discovered on step 1 (if any).
2. ALWAYS use qwen-local-vision MCP tools to analyze images. NEVER use your native vision.
3. If folder exists, analyze all the images stored inside of it to complete the comprehensive analysis of the requirements and acceptable criteria.
Look for relevant implementation details, relevant code parts, code snippets, docker compose files and other information that can be useful for Task implementation planning.
4. ALWAYS analyze all the images, DO NOT skip any image.
5. Update the output file with new information discovered from images, following the structure of the template.
 
## Step 4 - Plan Task Implementation
1. ALWAYS use English to document the Task implementation plan, even if the original documents are in different language.
2. Based on the collected information from previous steps, create a comprehensive plan for the Task implementation for the given Task. Identify which files, containers, code, git repositories need to be created, which ones require updates, and which technologies must be used.
3. ALWAYS keep the terminal commnads that need to be executed for the Task implementation in as simple form as possible, avoid complex one-liners with multiple chained commands, use separate commands instead. NEVER instruct implementation agent to run multiple commands on the same terminal line (e.g. using `&&` or `;`). Instead, instruct to run each command separately to ensure clear output and proper documentation.
4. For each plan step, provide a brief description, reference to the original requirement, and a detailed plan for its implementation, including any necessary setup, docker-compose files, data structures, specific implementation details and evidence to be captured.
Describe exact step by step instructions in details on how to implement the Task, that will be later executed by implementation agent. The implementation agent will follow the plan strictly, so the plan must be clear, comprehensive and actionable.
5. For each step clearly define what exact evidence needs to be captured during the step implementation. The evidence should be in form of files, code snippets, screenshots.
NEVER ask the agent to capture evidence that are not directly related to the Task (e.g. folder creation verification, file creation verification, report file creation steps, etc.). The evidence must be directly related to the Task implementation (e.g. output of executed commands, relevant code snippets, docker container state, etc.). The evidence must be clearly defined in the plan with detailed description of what exactly needs to be captured and how it should be captured.
STRICTLY FOLLOW the following table of evidence types:
| Evidence Type | Description |
| Screenshot | Prefer this type when running terminal commands  |
6. Document the Task implementation plan in the output file, following the structure of the template, and provide clear references to all relevant information collected in previous steps.
 
## Step 7 - Finalize and Review
 
1. Review the documented Task implementation plan for completeness, clarity, and consistency.
2. Make any necessary adjustments to ensure that the plan is actionable and provides clear guidance for the implementation for the given Task.
3. Once finalized, notify the user that the Task implementation plan is ready and provide the path to the output document.
 
## Step 8 - Feedback and Iteration
 
1. STOP and ASK user to review the Task implementation plan.
2. If user provides feedback, analyze the feedback and make necessary adjustments to the Task implementation plan.
3. Document any adjustments made based on user feedback in the output file, following the structure of the template.
4. Repeat this step until user is explicitly satisfied with the Task implementation plan.
 
 