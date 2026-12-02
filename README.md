Turing PI homelab

# Stack
- Ansible
- K3s
- Zensical

# Documentation

Documentation is built with [Zensical](https://zensical.org) and lives in the `docs/` folder. Site settings are in `zensical.toml`.

## Prerequisites

- [uv](https://docs.astral.sh/uv/getting-started/installation/)

uv installs the right Python version and Zensical for you. Nothing needs to be installed system-wide.

## Install dependencies

From the repository root:

```bash
uv sync
```

## Serve the docs locally

```bash
uv run zensical serve
```

Open <http://localhost:8000> in your browser. The site reloads automatically when you edit files in `docs/`.

Stop the server with `Ctrl+C`.

## Build a static site

```bash
uv run zensical build
```

The generated site is written to `site/`, which you can host with any static web server.

## Adding pages

1. Create a Markdown file in `docs/`, e.g. `docs/k3s.md`.
2. Write your content. The page appears in the site automatically while `zensical serve` is running.