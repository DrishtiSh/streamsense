# StreamSense
Global, software-only water-health reports for any waterway. See PLAN.md for phases.

Rules
- Work one PLAN.md checkbox at a time; tick it when done and its tests pass.
- Python: pipeline/ (pytest). Node/Express: api/. Next.js: dashboard/.
- Every data source lives in pipeline/sources/, returns the canonical schema in pipeline/common/schema.py,
  and must fail gracefully (no data ≠ crash).
- Tests never hit the live network; use saved fixtures in tests/fixtures/.
- Never show a confident score without data behind it; use the "insufficient evidence" state.
- Summaries may only state facts computed by the pipeline.
- Don't commit .venv, node_modules, .next, data caches, or .env files.
