---
name: shared-fixtures
description: Maintain the shared corpus in gridaco/fixtures. Use when adding or updating reusable fixture data, reviewing its provenance, or changing paths or case schemas that downstream projects pin.
---

# Shared fixtures

The shared corpus starts with `fonts/`. The planned additions are `images/`
and `text-editor/`. Group assets by the format or domain
consumers test. Keep a behavioral suite such as `text-editor/` intact with its
case schema and expected results. Within a corpus, use descriptive names and
keep each case self-contained. Prefer an existing specimen if it exercises the
same behavior.

## Decide what belongs here

- Share inputs with a concrete use across projects. Keep the test runner and
  implementation-specific expectations with the repo that owns them.
- Canonical `.grida` format cases stay with the schema and codecs in
  `gridaco/nothing`. Its renderer suites and replay traces also stay there.
  Agent prompts belong with the product workflows that use them.
- Before adding third-party files, record their source, version or revision
  where available, and redistribution terms. Preserve required license and
  attribution files. Optional large suites can be distributed separately as
  versioned archives when their terms allow it.

## Evolve the corpus

Consumer repos retain their own `fixtures/` for local tests and pin this repo
under their external dependencies. In `gridaco/nothing`, the intended mount
point is `third_party/externals/fixtures/`.

Treat a path, case ID, schema, or expected result that consumers use as a
compatibility surface. Check affected consumers before changing it. For a
breaking change, coordinate the downstream path or test update with the
submodule pin bump. Each project can adopt the new revision when ready.

This skill was split from the [engine fixtures skill](https://github.com/gridaco/nothing/blob/main/.agents/skills/fixtures/SKILL.md).
Keep corpus policy here and engine test policy there. When an ownership,
path, or compatibility change affects both, review the counterpart and link
the corresponding change if its guidance also needs updating.
