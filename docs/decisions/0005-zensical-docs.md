# 0005 Zensical documentation in the repo

Date: 2026-12-02 · Status: accepted

## Context
Want documentation next to the code, readable as a site, without one giant
README and without hosting anything.

## Decision
Write Markdown in `docs/`, structured as guides, runbooks, reference,
architecture and decisions. Render locally with Zensical (`uv run zensical serve`);
`site/` is gitignored. Chosen over Material for MkDocs, which is in maintenance
mode with Zensical as its successor.

## Consequences
+ Plain Markdown, also readable on GitHub
+ Search, navigation and Mermaid diagrams locally
- Not published; docs are only browsable where the repo is cloned
- Zensical is young; some Material features may still be missing
