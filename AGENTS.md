# Public PDF package

This is `bilalghalib/versed`, published as `versed-pdf`. The reader, API,
production workers, billing and corpus publication belong to the separate
`bilalghalib/versed-app` repo at `../versed/versed-app/`.

Read README.md and the relevant extraction/alignment/typesetting docs before
editing. Workspace/storage routing is `../versed/versed-app/docs/WHERE_THINGS_LIVE.md`;
current cross-repo work and recovery evidence live in its agentic checkpoint/TODO.
Do not add a second `versed-app/` subtree or apply app migrations from this repo.

Use `uv` for Python and reuse the existing environment/caches. Respect existing
Node lockfiles. Run targeted package tests and the full package checks relevant
to a release; do not confuse app tests with public-package acceptance.
Source text, alignment provenance and stable word IDs must survive extraction,
parser and renderer changes. Preserve uncommitted work before switching states.
