# AGENTS.md

## Maestro MCP Quick Guide

Use this when validating app behavior directly on a connected device:

- Start with `mcp__maestro__inspect_view_hierarchy` before tapping anything.
- Prefer selectors from hierarchy (`text`, `accessibilityText`, `id`) over guessing coordinates.
- Use `mcp__maestro__run_flow` for multi-step actions; flow YAML must include a config header (`appId`, then `---`).
- For OS-level actions (`HOME`, `back`, etc.), use `mcp__maestro__run_flow` with `appId: any`.
- If `mcp__maestro__launch_app` fails (common with multiple launcher activities), go Home and tap the app icon by text.
- Re-run `mcp__maestro__inspect_view_hierarchy` after each important action and confirm expected screen text before continuing.
- After critical validations, capture `mcp__maestro__take_screenshot` as evidence of the result.
