# Project Rules

Always use the `spice` MCP server for any SPICE/circuit simulation, sweep, or analysis. Do not invoke ngspice or LTspice from the shell, and do not hand-parse `.raw` files or `wrdata` output.

## EDA Agent (`eda-agent`)

`eda-agent` is installed in `d:\projects\ltspicemcp\eda-agent` with a `uv` virtual environment at `d:\projects\ltspicemcp\eda-agent\.venv`.

- **Executable**: Always use `d:\projects\ltspicemcp\eda-agent\.venv\Scripts\eda-agent.exe` (and `.venv\Scripts\python.exe` for any Python invocations), not system Python.
- **MCP vs. CLI**:
  - If an `eda-agent` MCP server is available in the session, use its MCP tools for Altium Designer, KiCad, or EasyEDA Pro schematic/PCB/library automation, audits, and layout tasks.
  - For CLI utilities, invoke `eda-agent.exe` autonomously as needed:
    - `health` / `doctor` — check workspace, scripts, and EDA bridge preconditions.
    - `calc` — run built-in electrical/PCB engineering calculators (`eda-agent.exe calc` to list, `eda-agent.exe calc <name> --help` for arguments).
    - `scripts-path` / `install-scripts` / `relaunch` / `easyeda-extension` — inspect or manage the Altium/EasyEDA bridge scripts.
  - Do not run `eda-agent.exe serve` directly in the shell as an interactive command (it is a stdio MCP server intended for MCP client configuration).
- **Safety**: Before making destructive or large-scale edits to an EDA project, ensure the project is backed up or under version control.
