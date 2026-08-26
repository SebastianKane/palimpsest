# tools/

The format's two build components live here:

- **walker** — compiles each post's git history into `revisions.json`
  (per SPEC.md): revision states as word-level edit ops, commits squashed
  into writing sessions. *Not yet implemented.*
- **referee** — validates challenge PRs (template completeness, live
  sources). Stub wired in `.github/workflows/referee.yml`.
