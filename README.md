# FinFlow MCR

FinFlow MCR is a desktop application for parsing bank statements into structured transaction data, reviewing extracted rows, and exporting the result to Excel.

This repository is a public showcase for the project. It documents the product, architecture, workflow, and benchmark approach without exposing the full commercial implementation.

## What It Does

- Imports PDF bank statements into a guided desktop workflow
- Detects statement mode and routes pages through the appropriate extraction path
- Supports provider-based AI extraction with Groq and Gemini
- Preserves a review step before export so users can catch issues safely
- Exports cleaned transaction data to Excel with statement-aware formatting

## Current Product Workflow

The latest app uses a four-stage desktop workflow:

1. Setup
2. Import
3. Review
4. Export

The product is built as a PySide6 desktop app with a structured review experience rather than a one-click black box.

## Why This Exists

Bank statements are messy:

- some PDFs have strong native text structure
- some are text-based but poorly ordered
- some are effectively scanned/image pages
- different banks use different date conventions, row order, and amount layouts

FinFlow MCR is designed to handle those cases with a mix of structural parsing, provider-based extraction, normalization, validation, and human review.

## Highlights

- Modern desktop UI built with PySide6
- Provider setup for Groq and Gemini
- Native-PDF-first extraction strategy
- Scanned-page fallback path
- Statement-aware normalization and balance validation
- Review table with export readiness checks
- Session persistence and resumable review flow

## Architecture At A Glance

- UI layer: PySide6 desktop workflow
- Controller layer: session orchestration, persistence, job handling
- Extraction layer: native structured extraction plus provider adapters
- Normalization layer: date parsing, row cleanup, ordering, validation
- Export layer: Excel generation and export readiness checks

More detail:

- [Architecture](./docs/architecture.md)
- [Benchmarks](./docs/benchmarks.md)

## Screenshots

Screenshot placeholders live under:

- [docs/screenshots](./docs/screenshots/README.md)

Recommended screenshots to add:

- provider setup screen
- import workflow
- review table
- export readiness summary

## Benchmarks And Validation

The project is benchmark-driven. Native-PDF parsing quality is evaluated against curated statement fixtures and ground-truth expectations, with a focus on:

- row count correctness
- sign correctness
- date correctness
- statement-order preservation
- duplicate/drop prevention

See:

- [Benchmarks](./docs/benchmarks.md)

## Privacy And Product Positioning

FinFlow MCR is designed around controlled extraction and review, not blind automation. The production app supports provider-based extraction, explicit setup, and user review before export.

This showcase repo intentionally does not contain:

- the full implementation
- shipping binaries
- private prompts/config
- real customer data
- proprietary UI source files

## Tech Stack

- Python
- PySide6
- PDF/document parsing utilities
- Provider-based AI extraction (Groq, Gemini)
- Excel export pipeline

## Repository Scope

This repository is a showcase, not the full source release.

What is public here:

- product overview
- workflow documentation
- architecture notes
- benchmark philosophy
- redacted assets and screenshots

What remains private:

- full application code
- full UI implementation details
- release engineering
- internal prompts/configuration
