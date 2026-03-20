# FinFlow MCR Screenshot Plan

This is the recommended screenshot sequence for the public showcase repo.

The goal is to make the project easy to understand in under two minutes:

1. what the app is
2. how setup works
3. how import works
4. how review works
5. what gets exported

Use arrows, boxes, and short callouts on the screenshots. Keep each callout short and practical.

## General Rules

- Use the latest real FinFlow MCR UI
- Redact any real statement data
- Hide API keys completely
- Keep annotations consistent across all screenshots
- Use 1 to 3 callouts per screenshot, not too many
- Prefer short labels over long paragraphs

## Suggested Sequence

### 1. Setup Screen

File name:

- `01-setup-provider.png`

What to highlight:

- provider selection
- model selection
- API key input
- save/test actions

Suggested callouts:

- `Choose provider and model here`
- `Enter your API key securely`
- `Save settings before importing statements`

Short caption:

- `FinFlow MCR starts with explicit provider setup for Groq or Gemini before any parsing begins.`

### 2. Import Screen

File name:

- `02-import-document.png`

What to highlight:

- import button
- selected PDF/session area
- source document list

Suggested callouts:

- `Start by importing a statement PDF`
- `Loaded documents appear here`
- `Each import becomes a reviewable session`

Short caption:

- `Users import statements into a session-based workflow rather than running a one-shot parser.`

### 3. Import Controls / Overrides

File name:

- `03-import-options.png`

What to highlight:

- currency override
- add documents / combine documents
- any document-level controls visible in the import step

Suggested callouts:

- `Override currency if the source needs correction`
- `Add more documents into the same workflow`
- `Useful for mixed or multi-part statement sets`

Short caption:

- `Import includes source-level controls so users can correct context before parsing.`

### 4. Start Parse

File name:

- `04-start-parse.png`

What to highlight:

- parse button
- active provider indicator
- readiness to begin

Suggested callouts:

- `Parse once setup and import are complete`
- `The active provider is visible before processing starts`

Short caption:

- `FinFlow MCR makes the extraction step explicit and provider-aware.`

### 5. Review Table

File name:

- `05-review-table.png`

What to highlight:

- extracted rows table
- issue panel or status information
- filter/search controls if visible

Suggested callouts:

- `Review extracted transactions before export`
- `Warnings and extraction issues stay visible`
- `Filtering helps users inspect problem rows quickly`

Short caption:

- `The review step is built into the product so parsing stays inspectable and safe.`

### 6. Review Controls

File name:

- `06-review-controls.png`

What to highlight:

- select/deselect controls
- include/exclude behavior
- any row-level review actions

Suggested callouts:

- `Select or exclude rows before export`
- `Users stay in control of the final dataset`

Short caption:

- `Row-level review controls help prevent silent export mistakes.`

### 7. Export / Excel Output

File name:

- `07-export-ready.png`

What to highlight:

- export button
- export readiness panel
- summary or warnings if visible

Suggested callouts:

- `Export becomes available after review`
- `Readiness checks reduce risky output`

Short caption:

- `Export is gated by review and readiness checks rather than immediate blind output.`

### 8. Final Excel Result

File name:

- `08-excel-output.png`

What to show:

- exported Excel file open
- clean transaction rows
- sheet structure if useful

Suggested callouts:

- `Structured transaction output`
- `Ready for downstream analysis or reconciliation`

Short caption:

- `The final output is an analyst-friendly Excel export generated from the reviewed transaction set.`

## Extra Optional Screenshots

Use only if they add value:

- `09-provider-fallback.png`
- `10-session-restore.png`
- `11-warning-state.png`

These are good if you want to emphasize resilience and workflow depth.

## Annotation Style

Recommended annotation style:

- blue arrows for flow
- orange boxes for editable controls
- green box for successful final output

Keep labels like:

- `Choose provider`
- `Import statement`
- `Adjust currency here`
- `Review extracted rows`
- `Export to Excel`

Avoid long sentences directly on the image.

## Assets To Upload Later

When the screenshots are ready, place them in:

- `docs/screenshots/`

Suggested future assets:

- `sample-output-preview.png`
- `sample-output.json`
