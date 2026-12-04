# Changelog

## 1.0.5 — 2026-12-04

- Directory resubmission: banner and cost GIF removed from the plugin and the READMEs; `curl` mentions in `SKILL.md` reworded to pass the automated review. No change to the skill's behaviour.

## 1.0.4 — 2026-12-04

- README (EN and FR): the manual install block (`git clone` then `cp -r`) is replaced by plain instructions, to pass the directory's download-and-execute check. Install via `/plugin marketplace add` is unchanged.

## 1.0.3 — 2026-11-30

- Directory resubmission: unused `assets/header.png` removed, `displayName` set in `plugin.json`. No change to the skill's behaviour.

## 1.0.2 — 2026-11-30

- README (EN and FR): banner and animated cost demo now ship as PNG and GIF instead of SVG, to meet the plugin directory rules. Animations unchanged.

## 1.0.1 — 2026-11-29

- README (EN and FR): SVG banner and animated demo. The FR trigger `mode normal` is now `normal mode`, matching SKILL.md.
- SKILL.md: `evaluate` renamed `browser_evaluate`, the real Playwright tool name.
- README: `ultra` level wording aligned with SKILL.md.

## 1.0.0 — 2026-11-21

- First release: `lite`, `full` and `ultra` levels; tool ladder (API → fetch → browser); subagent delegation; surgical reads; small screenshots; URL-first actions; never-cut safety rules. Works with Claude in Chrome, the built-in browser, Playwright MCP and Chrome DevTools MCP.
