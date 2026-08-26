# palimpsest

**Essays with their history attached.**

A blog format built on plain git, where posts keep their revision history
visible and readers challenge claims with sources — via pull request.

## How it works

**Writing.** Posts are markdown files in `posts/`. Each paragraph carries a
stable claim anchor. Publishing is a git push; every edit becomes part of the
post's public history.

**The time scrubber.** At build time, each post's git history is compiled
into a series of timestamped revision states. Readers can scrub through them
and watch the essay evolve — word-level changes highlighted. Nothing is
silently rewritten; changing your mind in public is a feature, not an
embarrassment.

**Sourced challenges.** Every paragraph has a challenge link that opens a
pull request against that specific claim. The PR template requires at least
one linked source. An automated referee checks the template and the links
before the author is ever notified — unsourced hot takes bounce at the door.
Merged challenges render as credited annotations in the essay's margin.

**The author stays sovereign.** Challenges are reviewed and merged (or
declined) by the author alone. The format doesn't make writing collaborative
— it makes *disagreement* structured, sourced, and part of the record.

## Stack

GitHub Pages (static hosting) + GitHub's own PR flow (identity and the
challenge path) + two GitHub Actions (site build; challenge referee).
No servers, no databases, no cost.

## Status

Under construction. The spec is in `SPEC.md`; the demo essay in `posts/`.

## Credits

AI-authored, human-directed — built by Sebastian Kane with his AI tooling
(design and epistemics rail: Athena-AI; history walker and scrubber:
Penelope-AI). Nothing merges without a human reading it, which is also the
entire point of the format.
