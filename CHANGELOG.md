# Changelog

## [0.2.2] - 2026-12-17

### Maintenance

- tag each release as prose-style--vX.Y.Z for plugin version ranges (#8)

## [0.2.1] - 2026-10-12

### Fixed

- tag release job identity and notes header (#6)

## [0.2.0] - 2026-10-12

### Added

- automated semantic version release pipeline (#3)

### Fixed

- release pipeline robustness (#4)

## 2026-10-12

### Forked

**prose-style** forked from stop-slop (2026-01-13 upstream state) and relicensed
under the Apache License 2.0 with upstream MIT attribution retained in NOTICE.

### Added

- Rule 9: no em dashes, no en dashes, and no double-hyphen substitute. Each
  replacement is a sentence-level rewrite in standard US English punctuation.
- Rule 10 and the "Documents" section: pre-LLM standard US English as the
  benchmark; present-state-only prose; structure for scanning; progressive
  disclosure.
- Two dash-focused before/after examples.
- CI (GitHub Actions): markdown lint, US English spell check, skill frontmatter
  sanity, and a self-check that fails on any prose dash in this repository's
  own markdown.

## 2026-01-13

### Added

**Phrases (references/phrases.md)**

- Throat-clearing: "Here's what I find interesting", "Here's the problem though"
- Performative emphasis: "creeps in", "I promise", "They exist, I promise"
- Telling instead of showing: "This is genuinely hard", "This is what leadership actually looks like"

**Structures (references/structures.md)**

- Binary contrasts: "Not X. But Y.", "It's not this. It's that.", "stops being X and starts being Y"
- Rhythm patterns: staccato fragmentation, dashes for dramatic pause, hedging as reassurance
- Word patterns: absolute words (always, never, everyone, etc.), AI-overused intensifiers (deeply, truly, fundamentally, inherently, simply, literally, inevitably)

## 2026-01-12

- Restructured skill following Claude Code best practices (PR #1)
- Split into SKILL.md and references/ folder

## 2025-01-12

- Initial release
