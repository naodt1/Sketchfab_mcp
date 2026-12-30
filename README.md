# Sketchfab MCP server

A small MCP server that lets Claude search [Sketchfab](https://sketchfab.com) and download 3D models as `.glb`, each with its credit. It is one file and needs no packages.

## Tools

- `search_models`: find downloadable models, filtered by license, triangle count and sort order.
- `model_details`: license terms, size, tags and description of one model.
- `download_model`: save a model as `.glb` in `archive/sketchfab/`, with a `credit.json` beside it. Files over 150 MB are refused unless you raise `max_megabytes`.

## Set up

You need [Node.js](https://nodejs.org) 20 or newer.

1. Copy `tools/sketchfab_mcp.mjs` and `.mcp.json` into your project, keeping the same folders.
2. Start Claude Code in that project and allow the `sketchfab` server.

Searching works without an account. Downloading needs your own API token from your [Sketchfab settings](https://sketchfab.com/settings/password).

On a Mac, save it in the Keychain. The command asks for the token, so it does not end up in your shell history:

```bash
security add-generic-password -U -a sketchfab -s sketchfab-mcp -w
```

On other systems, set `SKETCHFAB_API_TOKEN` in the environment. Never put the token in a file you commit.

## Credit the authors

Every model has its own license. Check it before you use a model, and use `credit.json` to name the author.

This project is not made by or connected with Sketchfab.
