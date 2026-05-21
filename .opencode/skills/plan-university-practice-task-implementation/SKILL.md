---
name: plan-university-practice-task-implementation
description: Plan University practise task implementation for a given task based on collected implementation context.
metadata:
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
- NEVER modify any code, NEVER start/stop docker containers, NEVER push anything to version control system, this skill is only for planning and documentation purposes
 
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
2. If folder exists, analyze all the images stored inside of it to complete the comprehensive analysis of the requirements and acceptable criteria. Look for relevant implementation details, relevant code parts, code snippets, docker compose files and other information that can be useful for Task implementation planning.
3. Update the output file with new information discovered from images, following the structure of the template.
 
## Step 4 - Plan Task Implementation
 
1. Based on the collected information from previous steps, plan the Task implementation for the given Task. Identify which files, containers, code, git repositories need to be created, which ones require updates, and which technologies must be used.
2. For each plan step, provide a brief description, reference to the original requirement, and a clear plan for its implementation, including any necessary setup, docker-compose files, data structures, specific implementation details and evidence to be captured.
4. Document the Task implementation plan in the output file, following the structure of the template, and provide clear references to all relevant information collected in previous steps.
 
## Step 7 - Finalize and Review
 
1. Review the documented Task implementation plan for completeness, clarity, and consistency.
2. Make any necessary adjustments to ensure that the plan is actionable and provides clear guidance for the implementation for the given Task.
3. Once finalized, notify the user that the Task implementation plan is ready and provide the path to the output document.
 
## Step 8 - Feedback and Iteration
 
1. STOP and ASK user to review the Task implementation plan.
2. If user provides feedback, analyze the feedback and make necessary adjustments to the Task implementation plan.
3. Document any adjustments made based on user feedback in the output file, following the structure of the template.
4. Repeat this step until user is explicitly satisfied with the Task implementation plan.
 
 