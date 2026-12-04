# 0007 Ansible pinned as a uv dev dependency

Date: 2026-12-04 · Status: accepted

## Context
A system-wide Ansible in WSL broke (`No module named 'ansible'`), and versions
can drift between machines.

## Decision
Install Ansible with `uv add --dev ansible`; run it with `uv run`. The uv project
is non-packaged (`tool.uv.package = false`) and only pins tools.

## Consequences
+ Same Ansible version everywhere via `uv.lock`
+ One `uv sync` sets up a new machine
- Commands need `uv run` (or an activated `.venv`)
