# Agent instructions

## Start here

- Read `MEMORY.md` for verified repository lessons and workflow requirements.
- Read `.github\prompts\retirement-enrichment.prompt.md` for catalog work, or
  `.github\prompts\site-build.prompt.md` for website work, plus the relevant README
  sections. Keep these instructions aligned rather than duplicating their details.
- Work in the assigned checkout. Inspect existing changes and preserve work you
  did not create.

## Repository boundaries

- This is a Python/Jinja static site with maintained browser JavaScript and CSS.
  `data\retirements.json` is the website input; `docs` is generated publishing
  output. Never hand-edit generated pages.
- Build with `python site\build.py`. Builds do not discover or enrich retirements.
  Run `python -m unittest discover -s tests -q` for applicable behavior changes.
- Use `scripts.enrichment` and its guarded JSON stages for catalog acquisition,
  synthesis and projection. A real synthesis adapter or callable is required;
  never fabricate summaries, processing state or successful source retrieval.
- Preserve existing IDs, user content and hidden records. Use only permitted
  retirement sources and depth-one references. Report the actual refresh scope,
  unavailable evidence and blocked work; preserved baseline content is not newly
  verified content.
- Keep secrets, credentials and transient page bodies out of committed files.

## Before every push

1. Update `MEMORY.md` with relevant, verified repository lessons and decisions,
   not a raw conversation dump, personal information or unsupported claims.
2. Update the relevant task prompts and `README.md` so they reflect the current
   behavior and instructions. Reconcile stale guidance; keep the documents compact.
3. Review the final diff, perform applicable validation, and include regenerated
   `docs` when the catalog or website source changed. Documentation-only changes
   do not require a website rebuild.
4. Push or create a pull request only when the user has authorized it.

## Merging

- Do not enable auto-merge or merge a branch without explicit user authorization.
- Before an authorized auto-merge, read the current PR reviews, inline threads and
  top-level feedback. Address every actionable item and ensure all feedback has
  been resolved, including resolving addressed review threads.
- Do not merge while feedback is outstanding or a disagreement still needs a
  decision. Passing checks alone is insufficient. Recheck feedback and required
  checks against the final head before merging.
