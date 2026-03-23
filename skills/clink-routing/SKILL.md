---
name: clink-routing
description: Use when invoking clink-mcp from Codex and the task may exceed the stock MCP tool timeout, especially for multi-file review, heavy embedded context, or agentic roles like codereviewer and testgen.
---

# Clink Routing

## Overview

Stock Codex MCP tool calls appear to time out around 120 seconds. `clink-mcp`
itself can wait longer, but the host may terminate the tool call first.

Use this skill to decide between:

- the normal MCP `clink` tool for short bounded work
- the direct terminal wrapper `clink-cli` for heavier work

The wrapper reuses the same `clink-mcp` runtime logic. Do not rebuild prompts or
CLI commands manually in the skill.

## When to Use

Use this skill when:

- calling `clink-mcp` from Codex
- the task is more than a quick consult
- the request includes multiple files or embedded context
- the role is `codereviewer` or `testgen`
- the downstream model may need minutes rather than seconds

Do not use this skill when:

- the task is obviously tiny and bounded
- you are already outside Codex and can directly choose the right path yourself

## Routing Rule

Use MCP `clink` only when all of these are true:

- at most 1-3 files
- short prompt
- expected runtime under about 60-90 seconds
- no heavy multi-file review
- no large embedded context

Use terminal `clink-cli` when any of these are true:

- more than 3 files
- `role="codereviewer"` or `role="testgen"` on non-trivial input
- heavy `context_mode="embed"`
- expected runtime may exceed one minute
- you are unsure whether MCP will finish in time

When in doubt, prefer `clink-cli`.

## MCP Path

For short bounded work, call the normal MCP tool with the existing request
shape.

Example:

```python
clink(
    prompt="Review this small diff for concrete issues only.",
    cli_name="claude",
    role="default",
    file_paths=["/abs/path/file.py:10-60"],
    context_mode="embed",
)
```

## Direct Path

For heavier work, run the installed direct wrapper through the terminal:

Binary: `clink-cli`

```bash
clink-cli \
  --tool-args-json '{"prompt":"Review this docs-only change before merge. Focus on concrete problems only.","cli_name":"claude","role":"codereviewer","model":"sonnet","file_paths":["/abs/path/STATE.md","/abs/path/CLAUDE.md"],"context_mode":"embed","response_format":"text"}' \
  --timeout 900
```

Notes:

- `--tool-args-json` uses the same request shape as the MCP tool
- keep `response_format="text"` unless a caller truly needs JSON
- use a larger `--timeout` only on the terminal path
- assume `clink-cli` is already on `PATH`

## Execution: No Discovery Required

When you have decided to use `clink-cli`:

- Run the exact binary name shown above
- Do not search for alternate binaries, marketplace plugins, MCP resources, or client config files
- Do not read `claude.json`, `clients.yaml`, `cli_clients`, or model catalog files
- The wrapper already handles downstream routing through `clink-mcp`

If `clink-cli` is missing, report the error. Do not attempt to discover a replacement path.

## What Not To Do

- Do not duplicate `clients.yaml` logic in the skill
- Do not manually rebuild downstream CLI command lines
- Do not invent separate prompt templates in the skill
- Do not search for or read MCP resources, plugin directories, or client config files once you chose the direct wrapper
- Do not force large review jobs through stock Codex MCP anyway
- Do not add routing logic into `clink-mcp` itself unless the repo explicitly moves in that direction
