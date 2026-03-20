# Architecture Overview

## Product Shape

FinFlow MCR is a desktop statement-parsing workflow, not a single fire-and-forget script.

The product is intentionally organized around four stages:

1. Setup
2. Import
3. Review
4. Export

This structure matters because parsing financial documents requires both extraction quality and controlled review before data leaves the tool.

## High-Level System

### 1. UI Layer

The desktop UI is built with PySide6 and guides the user through:

- provider setup
- document import
- page/session inspection
- row review
- export readiness

### 2. Controller Layer

The controller coordinates:

- session creation
- document loading
- page-level parse jobs
- persistence of review state
- export orchestration

### 3. Extraction Layer

The extraction strategy is hybrid:

- native structured extraction for usable PDFs
- provider-based fallback for pages that need multimodal help

This avoids making an LLM the first and only source of truth for all pages.

### 4. Normalization Layer

After raw rows are extracted, normalization handles:

- date-family detection
- transaction ordering
- row cleanup
- debit/credit cleanup
- balance-aware validation

### 5. Export Layer

The final step produces Excel output and uses export-readiness checks to reduce silent failures.

## Provider Strategy

The product supports provider-based extraction with:

- Groq
- Gemini

Provider setup is part of the product workflow instead of being hidden behind hardcoded credentials.

## Design Principles

- Structure before semantics when native PDF layout is available
- Balance values validate extraction rather than invent rows
- Review is a first-class step, not an afterthought
- Provider use is explicit and configurable
- Output shape stays stable even if extraction strategy evolves

## Why The Review Step Exists

Statement parsing is sensitive to:

- bank-specific layout differences
- scanned vs native PDFs
- ambiguous date formats
- partial extraction failures
- row-order issues

A review step makes the product safer and more credible than a pure black-box parser.

