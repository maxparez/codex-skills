# codex-skills

Shared Codex skills that are worth reusing across installations.

This repo is the source of truth for skills that should not live only in one
local `~/.codex/skills` directory.

## Included Skills

- `clink-routing`
  Route `clink-mcp` work between the stock Codex MCP tool and the direct
  terminal wrapper `clink-cli` when host-side timeouts are the real bottleneck.

## Install

The recommended setup is:

1. Keep the skill in this repo.
2. Expose `clink-cli` on `PATH`.
3. Symlink the skill into `~/.codex/skills`.

Example:

```bash
mkdir -p ~/.local/bin ~/.codex/skills
ln -sfn /path/to/clink-mcp/venv/bin/clink-cli ~/.local/bin/clink-cli
ln -sfn /path/to/codex-skills/skills/clink-routing ~/.codex/skills/clink-routing
```

## Verify

```bash
command -v clink-cli
~/.codex/superpowers/.codex/superpowers-codex use-skill clink-routing
```

The first command should print the wrapper path. The second command should load
the skill from this repo through the symlink in `~/.codex/skills`.
