---
name: form-pdf-report-for-university-practice-task
description: Form a pdf report for a university practice task based on collected implementation context.
argument-hint: "Practice task name"
---

# Form PDF Report for Practice Task Skill

This skill produces a structured PDF report for a university practice task by reading the task extraction, implementation plan, and implementation report, then populating an HTML template with metadata and collected evidence, and finally converting the HTML to a PDF file using Playwright.

## Skill Variables

```json
{
  "inputTaskExtractionFile": "/.university-ai/{{task_name}}/task-extraction-{{date}}.md",
  "inputImplementationPlanFile": "/.university-ai/{{task_name}}/task-implementation-plan-{{date}}.md",
  "inputImplementationReportFile": "/.university-ai/{{task_name}}/implementation/task-implementation-{{date}}.md",
  "inputImplementationEvidenceFolder": "/.university-ai/{{task_name}}/report/prepared-evidence/",
  "htmlTemplateSrc": "/.github/skills/form-pdf-report-for-university-practice-task/task-implementation-report.template.html",
  "htmlToPdfConversionScript": "/.github/skills/form-pdf-report-for-university-practice-task/convert-to-pdf.js",
  "outputFolder": "/.university-ai/{{task_name}}/report/",
  "reportMetadataFile": "/.university-ai/{{task_name}}/report/report-metadata-{{date}}.json",
  "outputHtmlFile": "/.university-ai/{{task_name}}/report/task-implementation-report-{{date}}.html",
  "outputFile": "/.university-ai/{{task_name}}/report/task-implementation-report-{{date}}.pdf"
}
```

## When to Use This Skill

Use this skill when you need to:
- Form a PDF report for a university practice task based on collected implementation context, evidence screenshots, and configuration files.

## General Rules (Read Before Execution)

- STRICTLY follow rules defined in `_rules/general.md` document

## Skill-Specific Rules (Read Before Execution)

- ALWAYS use ukrainian language for any text that will be included in the report, since the report is intended for ukrainian university.
- NEVER mention ttyd or any specific tools used for evidence collection in the report — the report should be tool-agnostic and focus on the implementation details, not the tools used to capture them.
- NEVER analyze images using your native vision OR using qwen-local-vision — evidence images are embedded directly into the HTML report without any AI interpretation
- NEVER read the task PDF/docx source or any file not explicitly listed in the Skill Variables
- NEVER modify code files, NEVER start or stop Docker containers, NEVER push to version control — this skill only produces the report
- ALWAYS embed evidence images using absolute `file://` URIs in the generated HTML so Playwright can resolve them when generating the PDF
- ALWAYS include ALL evidence items listed in the implementation report — do not skip or omit any
- For image evidence files (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`): embed using an `<img>` tag inside `screenshot-frame`
- For text/config evidence files (`.yml`, `.yaml`, `.json`, `.txt`, `.conf`, `.log`, `.js`, `.ts`, `.sql`, `.sh`, `.ps1`, `.xml`, `.toml`, `.env` and similar): embed the file content inside a `<pre><code>` block; escape HTML special characters (`<`, `>`, `&`, `"`) in the content before embedding
- ALWAYS validate that the generated HTML contains all evidence items before converting to PDF
- Keep the pages compact and well-formatted to ensure the PDF output is clean and professional. If there is still a space on the page after embedding an image, DO NOT do a page break — continue embedding the next evidence item on the same page to avoid unnecessary blank pages in the PDF.
- NEVER run the Playwright PDF conversion inside the ttyd web terminal — run it on the host PowerShell terminal since this is a non-task-oriented system operation

---

## Step 0 — Initialization

> Runs in the **main agent**. Strictly limited to what is listed below — no file analysis, no data extraction.

1. Identify **TASK NAME** from user input.
2. Search `.university-ai/` for the following files (use `--hidden` flag if needed):
   - The most recent `inputTaskExtractionFile` matching the task name — if not found, **STOP** and notify the user.
   - The most recent `inputImplementationPlanFile` matching the task name — if not found, log a warning and proceed without it.
   - The most recent `inputImplementationReportFile` matching the task name — if not found, **STOP** and notify the user.
3. Resolve absolute paths for `inputImplementationEvidenceFolder` and `outputFolder`.
4. Check whether `outputFile` already exists. If it does, **STOP** and notify the user — do NOT overwrite without explicit confirmation.
5. Create `outputFolder` directory if it does not already exist.
6. Record all resolved file paths so they are available to subsequent steps.

---

## Step 1 — Collect Report Metadata

> Runs as a **subagent**.

**Goal:** Read all input documents and build the metadata and evidence inventory needed to populate the HTML report template.

1. Read `inputTaskExtractionFile` in full.
   - Extract **practice number** (e.g. `8` from "Практична робота № 8"), **topic** (subject description / Тема), and **goal/objective** (Мета) if present.
   - Do NOT open, load, or analyze any image files referenced in the extraction — read only the markdown text.

2. If `inputImplementationPlanFile` exists, read it in full.
   - Confirm or supplement the practice number, topic, and goal extracted in sub-step 1.
   - Do NOT analyze images.

3. Read `inputImplementationReportFile` in full.
   - Extract the task **summary** paragraph from the Summary section.
   - Collect ALL evidence items from every step's evidence table. For each item record:
     - `stepNumber` — zero-padded step number (e.g. `"01"`)
     - `fileName` — file name only (e.g. `"step-01-docker-compose.yml"`)
     - `type` — evidence type from the table (`Screenshot`, `Config`, `Log`, `Code`, etc.)
     - `description` — description text from the table's Description column

4. For each collected evidence item, resolve its **absolute path** by joining the absolute `inputImplementationEvidenceFolder` path with `fileName`. Verify the file exists. If a file is missing, set `"missing": true` on the item — do NOT stop execution.

5. Determine the `fileExtension` for each item and classify it:
   - **Image** — `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`
   - **Text/Config** — all other extensions (`.yml`, `.yaml`, `.json`, `.txt`, `.conf`, `.log`, `.js`, `.ts`, `.sql`, `.sh`, `.ps1`, `.xml`, `.toml`, `.env`, etc.)

6. For each **Text/Config** evidence item that is NOT missing, read the file content. Store it under `"content"` in the metadata structure.

7. Write the complete metadata as a JSON file to `reportMetadataFile` with the following structure:

```json
{
  "practiceNumber": "8",
  "practiceTopic": "Основи MongoDB: CRUD операції та зв'язки",
  "practiceGoal": "Навчитися виконувати CRUD операції та організовувати зв'язки між документами у MongoDB.",
  "evidenceItems": [
    {
      "stepNumber": "01",
      "fileName": "step-01-docker-compose.yml",
      "type": "Config",
      "description": "Docker Compose configuration for the MongoDB environment.",
      "absolutePath": "C:\\Users\\aleks\\test-agent\\.university-ai\\ПР 8\\implementation\\evidence\\step-01-docker-compose.yml",
      "fileExtension": ".yml",
      "kind": "text",
      "content": "version: '3.8'\nservices:\n  ...",
      "missing": false
    },
    {
      "stepNumber": "02",
      "fileName": "step-02-container-running.png",
      "type": "Screenshot",
      "description": "terminal showing successful docker compose up -d output.",
      "absolutePath": "C:\\Users\\aleks\\test-agent\\.university-ai\\ПР 8\\implementation\\evidence\\step-02-container-running.png",
      "fileExtension": ".png",
      "kind": "image",
      "missing": false
    }
  ]
}
```

---

## Step 2 — Generate HTML Report

> Runs as a **subagent**.

**Goal:** Populate the HTML template with collected metadata and evidence to produce a complete, self-contained HTML report file.

1. Read `reportMetadataFile` (written by Step 1) in full. Parse the JSON.
2. Read `htmlTemplateSrc` in full.
3. Replace all template placeholders in the HTML:
   - `{{practice_number}}` → `practiceNumber` value (e.g. `8`)
   - `{{practice_topic}}` → `practiceTopic` value
   - `{{practice_goal}}` → `practiceGoal` value. If `practiceGoal` is empty or unavailable, remove the entire `<div class="goal optional">...</div>` block from the HTML.
4. Locate the `<div class="evidence-list">` section in the template. Remove all placeholder `<article>` blocks inside it (the template sample items).
5. For each evidence item in `evidenceItems` (in the order they appear):
   - If `missing` is `true`: generate a placeholder article with a warning note in the description — do NOT skip the item entirely.
   - If `kind` is `"image"`: generate:
     ```html
     <article class="evidence-item">
       <div class="evidence-description">{{description}}</div>
       <div class="screenshot-frame">
         <img class="screenshot" src="file:///{{absolutePath_forward_slashes}}" alt="{{description}}" />
       </div>
     </article>
     ```
     Replace `{{absolutePath_forward_slashes}}` with the absolute path converted to forward slashes (e.g. `C:/Users/aleks/...`).
   - If `kind` is `"text"`: generate:
     ```html
     <article class="evidence-item">
       <div class="evidence-description">{{description}}</div>
       <pre style="background:#f4f4f4;padding:12px;font-size:10pt;overflow-x:auto;page-break-inside:avoid;white-space:pre-wrap;word-break:break-all;border:1px solid #ddd;border-radius:4px;"><code>{{escapedContent}}</code></pre>
     </article>
     ```
     Replace `{{escapedContent}}` with the file content with HTML special characters escaped: `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;`.
6. Insert the generated `<article>` blocks back inside `<div class="evidence-list">`.
7. Write the final HTML to `outputHtmlFile`.
8. Verify the file exists and log: the total number of evidence items embedded, and the number of image vs. text items.

---

## Step 3 — Convert HTML to PDF

> Runs as a **subagent**.

**Goal:** Convert the generated HTML report to a final PDF file using Playwright's Chromium engine.

1. Verify `outputHtmlFile` exists and is non-empty. If not, **STOP** and report the error.

3. Run the <htmlToPdfConversionScript> script on the **host PowerShell terminal** (NOT the ttyd web terminal):
   ```powershell
   node "<absoluteOutputFolder>/convert-to-pdf.js" "<absoluteOutputHtmlPath>" "<absoluteOutputPdfPath>"
   ```

4. Verify the PDF was created:
   - Check the file exists at `outputFile`.
   - Check the file size is greater than 0 bytes (use `(Get-Item "<outputFile>").Length`).
   - If still failing after one retry, **STOP** and report the exact error to the user.

5. Log the absolute path and file size of the generated PDF.

---

## Final Summary

> Runs in the **main agent**.

1. Confirm that the PDF report was successfully generated.
2. Report the full absolute path to the generated PDF (`outputFile`).
3. Report the total number of evidence items included in the report.
4. If any evidence files were flagged as missing in Step 1, list their file names here and advise the user to check the evidence folder.

