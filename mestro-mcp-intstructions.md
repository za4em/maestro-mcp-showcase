# Maestro MCP Quick Guide (Fresh MacBook)

This is the shortest reliable setup for Codex + Maestro MCP.

## 1) Install prerequisites

```bash
# Java 21 (required by recent Maestro)
brew install --cask temurin@21

# Maestro CLI
curl -Ls "https://get.maestro.mobile.dev" | bash
```

Verify:

```bash
java -version
maestro --version
```

## 2) Add Maestro MCP to Codex

Use absolute path for `maestro` (more reliable than PATH lookup):

```bash
codex mcp remove maestro 2>/dev/null || true

codex mcp add maestro \
  --env MAESTRO_OPTS=-Duser.home=/tmp/maestro-codex-home \
  --env MAESTRO_CLI_NO_ANALYTICS=1 \
  --env MAESTRO_CLI_ANALYSIS_NOTIFICATION_DISABLED=true \
  --env JAVA_HOME="$(/usr/libexec/java_home -v 21)" \
  -- "$HOME/.maestro/bin/maestro" mcp
```

This is the recommended global setup because it is portable across projects.
It does not hardcode any repository path.

Check config:

```bash
codex mcp get maestro
codex mcp list
```

## 3) Restart Codex

Fully restart Codex Desktop after adding/updating MCP env vars.

## 4) Quick manual check (optional)

```bash
JAVA_HOME="$(/usr/libexec/java_home -v 21)" \
MAESTRO_OPTS='-Duser.home=/tmp/maestro-codex-home' \
MAESTRO_CLI_NO_ANALYTICS=1 \
MAESTRO_CLI_ANALYSIS_NOTIFICATION_DISABLED=true \
"$HOME/.maestro/bin/maestro" mcp
```

Expected: `MCP Server: Started. Waiting for messages...`

## 5) Common issues

- `MCP startup failed ... initialize response`
  - Usually means Maestro process exited early. Check Java version first.
- `ERROR: Java 17 or higher is required`
  - Set `JAVA_HOME` to Java 21 in MCP env and restart Codex.
- Sandbox/home permission issues (`~/.maestro/deps/... Operation not permitted`)
  - Keep `MAESTRO_OPTS=-Duser.home=/tmp/maestro-codex-home`.

---

## What I installed in this repo

I configured Codex MCP `maestro` with:

- Command: `$HOME/.maestro/bin/maestro`
- Args: `mcp`
- Env:
  - `JAVA_HOME=$HOME/Applications/Android\ Studio.app/Contents/jbr/Contents/Home`
  - `MAESTRO_OPTS=-Duser.home=/tmp/maestro-codex-home`
  - `MAESTRO_CLI_NO_ANALYTICS=1`
  - `MAESTRO_CLI_ANALYSIS_NOTIFICATION_DISABLED=true`

If you ever want project-locked behavior intentionally:

```bash
codex mcp remove maestro
codex mcp add maestro -- "$HOME/.maestro/bin/maestro" mcp --working-dir "$PWD"
```

You can inspect current state with:

```bash
codex mcp get maestro
```
