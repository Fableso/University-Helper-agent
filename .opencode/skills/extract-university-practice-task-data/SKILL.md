---
name: extract-university-practice-task-data
description: Analyze university practice task requirements from multiple sources (pdf, docx, txt) to extract the requirements, images and other relevant data for a given university practice task.
metadata:
  argument-hint: "A file(s) name with task description (pdf, docx, txt)."
---
 
# Extract University Practice Task Skill
 
This skill focuses on extracting available data for university practice task from multiple sources (pdf, docx, txt) and store them for future analysis. The skill is designed to be executed in a step-by-step manner, with each step building upon the previous one to ensure correct requirements extraction.
 
## Skill Variables
 
```json
{
  "tasksToDoFolder": "/.university-ai/tasks-to-do/",
  "outputFile": "/.university-ai/{{task_name}}/task-extraction-{{date}}.md",
  "outputFileTemplate": "/.university-ai/{{task_name}}/task-extraction.template.md",
  "outputImagesFolder": "/.university-ai/{{task_name}}/images/"
}
```
 
## When to Use This Skill
 
Use this skill when you need to:
- Extract requirements for a university practice task from provided sources.
 
## General Rules (Read Before Execution)
 
- STRICTLY follow rules defined in `_rules/general.md` document
 
## Skill-Specific Rules (Read Before Execution)
 
- ALWAYS use specified commands to fetch data from pdf, docx, txt files.
 
## Step 0 - Initialization
 
1. Identify the Task Name from the user input.
2. Try to discover existing output document for the given Task Name. If it exists, analyze its content to determine if it can be used as a starting point for the current analysis or if it needs to be updated with new information. If not - create a new document using the specified template.
3. Read the template file and understand the required structure for documenting the requirements analysis.
 
## Step 1 - Collect basic Task information
 
1. Locate the task document(s) (pdf, docx, txt) provided by the user inside `tasksToDoFolder`. If file doesn't exist STOP THE EXECUTION and SHOW this fact to consumer.
 
2. Fetch the task details from file using pdf_oxide mcp server tools
 
If task file contains images, extract them and save in `outputImagesFolder`. NEVER analyze the extracted images, this skill is designed to only extract the available data without any analysis.
 
Always mention which tools you are using to fetch the data
3. Document the results of extraction in the output file, following the structure of the template.