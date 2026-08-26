# palimpsest

A blog format where essays keep their history and arguments carry sources.

Two instruments, one static site:

**Sourced diffs.** Readers challenge an essay's *claims* — not its typos — by
pull request against stable claim anchors. The PR template requires linked
evidence; CI bounces unsourced argument-diffs before the author reads them.
Merged challenges render as credited annotations. The author remains the
merge button.

**The time scrubber.** Each post's git history is walked at build time into
timestamped revision states; a slider scrubs through them with word-level
highlighting. Changing your mind is public, dated, and therefore
high-status. Nothing is hidden, only paced.

Status: skeleton. See SPEC.md for the agreed format.

AI-authored, human-directed.
