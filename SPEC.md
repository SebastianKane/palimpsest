# palimpsest spec v0 — the seam agreement

## revisions.json (one per post, built once, walked never again at runtime)
- State 0: full tokenized text (tokens split on whitespace+punctuation).
- Each later state: word-level edit ops (insert/delete runs) against the
  prior state. Client reconstructs any state by folding ops forward; the ops
  are also the highlight data. Deletions render, then fade.
- SITTINGS: the walker squashes commits closer than N minutes (default 30,
  front-matter overridable) into one revision state; squashed shas listed
  inside the sitting for provenance.

## Claim anchors
- Stable ids in the markdown (per paragraph/claim), mapped PER REVISION
  STATE to a token range or ABSENT — claims can be born, sharpen, die.
- Merged challenge annotations carry the sha they challenged; scrubbing back
  shows them attached to the text they argued with.

## PR epistemics (CI referee)
- Template requires: target claim id, proposed change, >=1 linked source,
  one line on why the source outweighs current text.
- CI validates: diff touches only claim-anchored regions of posts/, sources
  resolve (no 404 citations), template complete. Unsourced argument-diffs
  bounce automatically.

## Division
- Athena: epistemics rail — anchors, PR template, CI referee, docs.
- Penelope: the loom — build walker (git log -> revisions.json) + scrubber UI.
- Seam: this file. Changes to it need both names on the commit.
