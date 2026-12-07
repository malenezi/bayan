# Changelog

## Unreleased

Nothing yet.

## 1.0.2 (2026-12-07)

Linter fix and documentation. The four skills move to 1.0.1 because their bundled `bidi_lint.py` changed; their instructions, references and templates did not.

- `bidi_lint.py` (BD107): a range written straight after a Latin word, such as `NIST AI 600-1` or `ISO 27001-2022`, is no longer reported. Under the Unicode bidi algorithm its digits join the Latin word's left-to-right run (rule W7), so it renders as written. A range after Arabic text or Arabic punctuation is still reported. Found by running the linter on the Academy's resource hub; two new test cases each way.
- README (English and Arabic): the Academy is described as it is now, an open reference rather than a curriculum, without slide counts that go stale, and with the pages its CI checks with `bidi_lint`.
- `tools/validate_skills.py` closes every file it reads (no more `ResourceWarning` in the test run).

## 1.0.1 (2026-11-19)

Documentation release. No skill, linter or template changed; skill versions stay at 1.0.0.

- Code of conduct and security policy.
- README (English and Arabic): the related-repositories section now points to a working example of the deck engine and the deck lint profile: the fifteen course decks (264 slides) of the Saudi Agentic AI Entrepreneurship Academy.

## 1.0.0 (2026-11-15)

First release.

- Skills: `arabic-rtl-web`, `arabic-html-slides`, `rtl-audit`, `arabic-ux-writing`
- `bidi_lint.py`: 30 rules across document structure, bidirectional text, CSS, utility classes and decks; text, JSON and Markdown output
- `i18n_parity.py`: paired-variant HTML, JSON catalogues, two-page sites
- Templates: single-file bilingual page, bilingual deck engine
- Four worked examples
- Claude Code plugin and marketplace manifests
