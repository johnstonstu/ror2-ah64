# Optional local MCP tools

The mod builds without MCP. `.mcp.example.json` describes the optional Blender and
Unity servers used during development.

Copy it to `.mcp.json`, which is ignored, then set the Blender MCP checkout path.
Install `uv`/`uvx` on PATH or use their absolute paths in your private copy. The
example's Blender port is 9877; it must match the running Blender Lab extension.
Use the official Blender Lab server, not the unrelated third-party implementation.
The Blender bridge needs an open GUI session.

Unity uses the standalone 2021.3.33f1 editor. Pin its project path. Use project-scoped
servers and avoid same-named global registrations that shadow them. Reload the
assistant session after adding or changing servers.

The example permits online resolution for setup. Once cached, `--offline` can be
added to the Unity server arguments; rewarm the cache online if resolution later
fails. Do not commit machine settings, credentials, logs or assistant session state.

## Troubleshooting notes

Moved here from `AGENTS.md`. The commands and file names below are Claude Code's.
Codex keeps its MCP servers in its own config file (`~/.codex/config.toml`); check
there for a same-named entry too.

- **UnityMCP is in the local, ignored `.mcp.json` at project scope**, alongside Blender. Contributors start from `.mcp.example.json`; see `docs/development/TOOLING.md`. Registering
  an MCP server against a single absolute path has bitten before: servers load
  only for the exact path they're registered under, so a session started in a
  differently-named directory comes up with **no Unity tools at all, silently and
  with no error**. Project scope keeps the local registration with the checkout. Machine-specific paths stay in the ignored config.
- **UnityMCP runs `uvx --offline`, which makes it hostage to the shared uv
  cache.** `--offline` can only resolve from cached packages, so unrelated `uv`
  or `uvx` work elsewhere on the machine can evict or shift versions and leave
  UnityMCP failing to connect with a `No solution found ... fastmcp` resolver
  error. It is not broken and does not need reinstalling — run the same command
  once *without* `--offline` to re-warm the cache, then `--offline` works again.
  Observed after installing the Blender MCP server.
- **A same-named server in Claude Code's user config (`~/.claude.json`) silently shadows the one in `.mcp.json`.**
  Project scope does *not* win. This has now cost time three times in one session:
  a user-scope `blender` on 9876 hid the project entry on 9877, and a local-scope
  `UnityMCP` pointing at `http://127.0.0.1:8080/mcp` hid the project stdio entry
  that dials Unity on 6400. Both failed *plausibly* — ✓ Connected, tools present,
  calls returning "cannot connect" or an empty instance list — never "duplicate
  registration". **When an MCP server misbehaves, check for a duplicate name before
  debugging anything else:**

  ```powershell
  $d = Get-Content "$env:USERPROFILE\.claude.json" -Raw | ConvertFrom-Json
  $d.mcpServers.PSObject.Properties.Name                       # user scope
  $d.projects."<full path of this checkout>".mcpServers       # local scope
  ```

  Remove the duplicate with `claude mcp remove <name> -s user` (or `-s local`)
  **with Claude Code closed** — the app rewrites that file on exit and will
  otherwise clobber the change.
- **MCP servers load at session start.** Adding one mid-session does nothing
  until the assistant session is restarted in this directory — the tools simply won't
  exist. Verify on startup that both `mcp__UnityMCP__*` and `mcp__blender__*`
  are present before planning any model work around them.
- **Never hand-edit `~/.claude.json` while Claude Code is running** — the app
  owns that file and rewrites it on exit, so edits get clobbered. Project-scope
  `.mcp.json` has no such problem.
- **Blender MCP is the official Blender Lab one**, not the popular third-party
  `ahujasid/blender-mcp`. Source: [projects.blender.org/lab/blender_mcp](https://projects.blender.org/lab/blender_mcp),
  docs at [blender.org/lab/mcp-server](https://www.blender.org/lab/mcp-server/).
  **The third-party one was tried first and removed** — it dispatches through
  `bpy.app.timers`, which stalls whenever Blender's main loop isn't pumping
  events, so commands hang or the socket closes with no reply. Don't reinstall
  it. Both bind port 9876, so having both installed is a race, not a fallback.
  Three separate pieces, all required:
  - **Add-on** (in Blender): extension `mcp` from the `lab_blender_org`
    repository, at `%AppData%\Blender Foundation\Blender\5.2\extensions\lab_blender_org\mcp`.
    Needs Blender 5.1+. It is only a *bridge* — it opens a TCP socket and
    executes what arrives; it speaks no MCP itself. **This install listens on
    `localhost:9877`, not the 9876 default.**
  - **MCP server** (the middle piece): cloned to
    `C:\Users\stuwj\Documents\Coding\blender_mcp` — deliberately outside this
    repo so it is never committed. Entry point `blmcp:main`, run via
    `uv --directory <repo>\mcp run blender-mcp`. Registered at **project scope
    in `.mcp.json`**, so it travels with the directory and cannot silently go
    missing the way UnityMCP did. Note this is `uv`, not `uvx` — it runs from a
    checkout, not a published package. It reaches the add-on via
    `BLENDER_MCP_PORT`, set to `9877` in `.mcp.json` to match the add-on. **The
    two must agree** — a mismatch fails at call time with "Cannot connect to
    Blender at localhost:NNNN", not at startup.
  - **Blender itself must be open with a GUI**, with the add-on's bridge server
    started (it can autostart; see the add-on preferences).
- **`claude mcp list` reporting ✓ Connected proves only that the stdio server
  process starts** — it says nothing about whether Blender is listening on 9877.
  The real check is calling a tool and seeing live scene data come back, e.g.
  `get_blendfile_summary_path_info` returning the current file's save state.
- **The Blender MCP executes LLM-generated Python in-process with no sandbox.**
  Blender's own docs recommend a VM. `execute_blender_code` has full filesystem
  access as your user — it can reach the game install, the r2modman profile, and
  this repo. Treat it as you would `shell`, not as a modelling tool.
