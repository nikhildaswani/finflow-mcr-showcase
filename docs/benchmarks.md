# Benchmarks

## Philosophy

FinFlow MCR is developed with benchmark-driven validation rather than only ad hoc manual testing.

The benchmark focus is not just “did the parser return something?” but:

- did it return the correct rows
- are dates correct
- are signs correct
- is statement order preserved
- were rows silently dropped or duplicated

## What Is Evaluated

- native PDF extraction quality
- provider-assisted extraction behavior
- normalization correctness
- warning/readiness behavior when extraction is degraded

## Hard Failure Examples

- row count mismatch
- wrong debit/credit sign
- wrong date
- duplicate row introduced
- transaction silently dropped
- statement order corrupted

## Public Showcase Scope

This repository does not include the full internal benchmark corpus.

What should be added publicly:

- redacted benchmark summaries
- a small number of synthetic or redacted examples
- high-level benchmark criteria

What should stay private:

- real internal fixtures
- sensitive statement PDFs
- proprietary benchmark annotations if they expose private business logic

