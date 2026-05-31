# CustomMCPServer

A tiny example project demonstrating how to build a **FastMCP** server using the [MCP (Claude Code) framework](https://github.com/anthropics/mcp).

## Overview

- **FastMCP** provides a lightweight, stream‑able HTTP server that can expose Python functions as *tools*, *resources*, and *prompts* to Claude.
- The example defines:
  - `add(a, b)` – a simple addition tool.
  - `get_greeting(name)` – a dynamic greeting resource.
  - `greet_user(name, style)` – a prompt generator for different greeting styles.
- Running the script starts the server on a local port (default 8000) and registers the tools with the Claude desktop app via `mcp install`.

## Quick Start

```bash
# Install dependencies (requires Python 3.14+)
uv sync            # installs from pyproject.toml

# Register the server with the Claude desktop app
uv run mcp install main.py

# Run the server (streamable‑http transport)
uv run main.py
```

You should see something like:

```
FastMCP server "Demo" listening on http://127.0.0.1:8000
```

You can now call the tools from Claude or via the CLI:

```bash
claude "Use the add tool to compute 4 + 7" -p
```

## Project Structure

- `main.py` – the FastMCP server definition.
- `pyproject.toml` – project metadata and dependencies.
- `requirements.txt` – plain‑text list of pip‑installable packages (generated below).
- `.gitignore` – excludes typical Python artefacts.

## Development

- **Run tests / lint** – none are bundled, but you can add `pytest` or `ruff` as needed.
- **Add more tools** – simply decorate additional functions with `@mcp.tool()`, `@mcp.resource()`, or `@mcp.prompt()`.

## License

This example is provided under the MIT License. Feel free to copy, modify, and experiment!

---

*Generated with Claude Code*