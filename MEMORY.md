# Repository memory

Durable, verified repository lessons for contributors and agents. Read `AGENTS.md`
and the task-specific prompts for the complete instructions. Update this file
before every push; keep personal data, credentials, raw conversations and transient
work logs out of it.

## Workflow

- Before every push, update this memory file, the relevant task prompts and
  `README.md` with current lessons and instructions.
- Auto-merge requires explicit authorization. Before merging, address and resolve
  all PR feedback, including review threads and top-level comments; unresolved
  feedback blocks merging even when checks pass.

## Catalog processing

- `scripts.enrichment` owns discovery, bounded acquisition, synthesis, guarded
  JSON stages and canonical projection. It does not include a model adapter.
  A Python `Enrichment(..., summarizer=callable)` is supported as an alternative
  to the CLI's JSON-in/JSON-out synthesis command.
- A complete Azure Updates snapshot establishes feed membership and metadata
  changes, not freshness of every linked reference. Preserve unchanged baseline
  content, and distinguish it from newly acquired and synthesized records in
  refresh reports. Missing stage history is not proof of completed enrichment.
- With the Python API, `download(identifiers=...)`, `enrich(identifiers=...)` and
  `merge(..., identifiers=...)` can process selected IDs while preserving other
  records. Selected merges do not reconcile global feed absence; assess a complete
  discovery snapshot separately.
- The pipeline subprocess cannot automatically call tools in the agent's
  conversation. A Learn MCP bridge must be explicitly supplied; HTTP-acquired
  stage content must not be labelled as MCP retrieval.
- All five synthesized answers need safe rendered HTML. Progress answers must
  include concrete documented verification methods and their limits, or clearly
  state that tracking guidance is unavailable. Team-owned planning is not a
  website-saved checklist.

## Website output

- `python site\build.py` reads the catalog, rebuilds `docs` and verifies the site.
  It does not acquire or synthesize retirement sources.
- Every detail page includes shared navigation. Adding a few retirements can
  legitimately change hundreds of generated pages through counts and links;
  include this generated output with the catalog changes.
- Verify that preserved records are unchanged, newly synthesized records have
  source-backed deadlines and all five answer fragments, and the canonical
  projection matches `data\retirements.json`.
