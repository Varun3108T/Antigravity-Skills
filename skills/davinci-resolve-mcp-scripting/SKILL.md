---
name: davinci-resolve-mcp-scripting
description: >-
  Connect to DaVinci Resolve via the davinci-resolve MCP server and enable
  in-app or external Python scripting (DaVinciResolveScript & script_plugin).
  Use whenever setting up, troubleshooting, or reconnecting the DaVinci Resolve
  MCP bridge, configuring RESOLVE_SCRIPT_API / RESOLVE_SCRIPT_LIB / PYTHONPATH,
  authoring or installing Resolve Python scripts via script_plugin, or writing
  standalone Python automation scripts for DaVinci Resolve.
---

# DaVinci Resolve MCP Connection & Python Scripting Skill

Use this skill to establish a reliable connection between Antigravity and **DaVinci Resolve**, and to author, validate, install, or run **Python scripts** against DaVinci Resolve.

---

## 1. Prerequisites & Version Compatibility

- **DaVinci Resolve Free (`21.0.x`):** Supported via the in-app `resolve_bridge` script. **Do not upgrade Free to `21.1+`**, as Blackmagic removed Python scripting from Resolve `21.1+` Free.
- **DaVinci Resolve Studio:** Supports both the in-app bridge and direct external scripting (**Preferences → System → General → External scripting using → `Local`**).
- **Local MCP Server Repo & Venv:**
  - Repo: `c:\Users\ASHWATHAMA\Documents\Personal\davinci-resolve-mcp`
  - Python Venv: `c:\Users\ASHWATHAMA\Documents\Personal\davinci-resolve-mcp\venv\Scripts\python.exe`
  - Entrypoint: `c:\Users\ASHWATHAMA\Documents\Personal\davinci-resolve-mcp\src\server.py`

---

## 2. MCP Server Registration (`mcp_config.json`)

Ensure the `davinci-resolve` server is registered in `C:\Users\ASHWATHAMA\.gemini\config\mcp_config.json` with the required Windows scripting environment variables:

```json
{
  "mcpServers": {
    "davinci-resolve": {
      "command": "c:\\Users\\ASHWATHAMA\\Documents\\Personal\\davinci-resolve-mcp\\venv\\Scripts\\python.exe",
      "args": [
        "c:\\Users\\ASHWATHAMA\\Documents\\Personal\\davinci-resolve-mcp\\src\\server.py"
      ],
      "env": {
        "RESOLVE_SCRIPT_API": "C:\\ProgramData\\Blackmagic Design\\DaVinci Resolve\\Support\\Developer\\Scripting",
        "RESOLVE_SCRIPT_LIB": "C:\\Program Files\\Blackmagic Design\\DaVinci Resolve\\fusionscript.dll",
        "PYTHONPATH": "c:\\Users\\ASHWATHAMA\\Documents\\Personal\\davinci-resolve-mcp;C:\\ProgramData\\Blackmagic Design\\DaVinci Resolve\\Support\\Developer\\Scripting\\Modules"
      }
    }
  }
}
```

### In-App Bridge Configuration (`bridge.json`)

Bridge settings live at `C:\Users\ASHWATHAMA\.config\davinci-resolve-mcp\bridge.json`:
- **Host / Port:** `127.0.0.1:49632`
- **Allowed Media Roots:** e.g. `["C:\\Users\\ASHWATHAMA"]` (imports outside these roots are blocked)
- **Allowed Output Roots:** e.g. `["C:\\Users\\ASHWATHAMA\\Movies"]` (renders outside these roots require updating `allowed_output_roots` or passing `require_temp_target: false` inside an allowed root)
- **Auth Token:** Managed automatically inside `bridge.json` (never commit or hardcode this token in scripts or docs).

---

## 3. Connection & Reconnect Workflow

Follow this exact sequence before calling project, timeline, or scripting tools:

1. **Check Runtime State (no connection needed):**
   - Call `resolve_control` with `{"action": "runtime_mode"}`.
   - If `running` is `false`, launch Resolve via `resolve_control` with `{"action": "launch"}` (or `{"action": "launch", "params": {"headless": true}}` on Studio for UI-free automation).
2. **Start the In-App Bridge (Required After Every Resolve Restart on Free):**
   - Open a saved project in DaVinci Resolve.
   - Click **Workspace → Scripts → `resolve_bridge`** once to bind `127.0.0.1:49632`.
3. **Verify Live Connection:**
   - Call `resolve_control` with `{"action": "get_version"}` and `project_manager` with `{"action": "get_current"}`.
   - A healthy bridge responds in `< 50 ms` with the active Resolve build and current project name.

### MCP Argument Rule

All `davinci-resolve` compound tools take:
```json
{
  "action": "<action_name>",
  "params": { ... }
}
```
Always check the exact schema in `C:\Users\ASHWATHAMA\.gemini\antigravity\mcp\davinci-resolve\<tool>.json` before calling an unfamiliar action.

---

## 4. Python Scripting Mode A — In-App Scripts via MCP (`script_plugin`)

Use the `script_plugin` MCP tool to generate, validate, and install Python scripts directly into Resolve's **Workspace → Scripts** menu. Resolve discovers newly installed scripts immediately without a restart.

> **Security Note:** Inline execution (`execute` / `run_inline`) was removed in `v3.0.0`. Always install the script via `script_plugin.install` and run it from **Workspace → Scripts → `<category>`**.

### Available Categories
- `Utility` — appears on **every** Resolve page (recommended default).
- `Edit`, `Color`, `Deliver`, `Comp`, `Tool`, `Views` — appears only on the matching page.

### Standard Authoring Flow
1. **Inspect Scripts Folder & Existing Scripts:**
   - `script_plugin(action="path", params={"category": "Utility"})`
   - `script_plugin(action="list", params={"all": true, "language": "py"})`
2. **Generate a Starter Template (Optional):**
   - Minimal Python handle stub:
     `script_plugin(action="template", params={"kind": "scaffold", "name": "my_tool", "options": {"language": "py"}})`
   - Declarative media-sorting/rules engine:
     `script_plugin(action="template", params={"kind": "media_rules", "name": "auto_bin", "options": {"language": "py"}})`
3. **Validate Before Installing:**
   - `script_plugin(action="validate", params={"source": "<python_code>", "language": "py"})`
4. **Install into Resolve:**
   - `script_plugin(action="install", params={"name": "my_tool", "source": "<python_code>", "category": "Utility", "language": "py", "overwrite": true})`
5. **Run Inside Resolve:**
   - In DaVinci Resolve, open **Workspace → Scripts → Utility → `my_tool`**.

---

## 5. Python Scripting Mode B — Standalone External Python (`DaVinciResolveScript`)

For external scripts run from PowerShell (Resolve Studio with **External scripting using = Local**, or environments with `fusionscript.dll` enabled):

### Windows PowerShell Environment Setup
```powershell
$env:RESOLVE_SCRIPT_API = "C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting"
$env:RESOLVE_SCRIPT_LIB = "C:\Program Files\Blackmagic Design\DaVinci Resolve\fusionscript.dll"
$env:PYTHONPATH = "$env:RESOLVE_SCRIPT_API\Modules;$env:PYTHONPATH"
```

### Minimal Python Connection Boilerplate
```python
import os
import sys

SCRIPT_API = os.environ.get(
    "RESOLVE_SCRIPT_API",
    r"C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting",
)
MODULES_DIR = os.path.join(SCRIPT_API, "Modules")
if MODULES_DIR not in sys.path:
    sys.path.insert(0, MODULES_DIR)

import DaVinciResolveScript as dvr_script

resolve = dvr_script.scriptapp("Resolve")
if resolve is None:
    raise RuntimeError(
        "Could not connect to DaVinci Resolve. Ensure Resolve is running and "
        "External Scripting (Local) is enabled (Studio) or run via Workspace > Scripts."
    )

pm = resolve.GetProjectManager()
project = pm.GetCurrentProject()
media_pool = project.GetMediaPool()
timeline = project.GetCurrentTimeline()
fusion = resolve.Fusion()

print(f"Connected to {resolve.GetProductName()} {resolve.GetVersionString()}")
print(f"Project: {project.GetName()} | Timeline: {timeline.GetName() if timeline else 'None'}")
```

---

## 6. Discovering & Verifying Resolve API Methods Before Scripting

The Resolve scripting API changes between patch releases. Before writing script code, query the MCP server's built-in API oracle (no live Resolve connection required):

- **Search methods/types:** `resolve_control(action="search_api", params={"pattern": "AddTrack|SetClipProperty"})`
- **Inspect exact signature:** `resolve_control(action="describe_api", params={"symbol": "Timeline.InsertFusionTitleIntoTimeline"})`
- **Check version-gated quirks:** `resolve_control(action="api_truth", params={"query": "fusion"})`
- **Verify build support:** `resolve_control(action="check_version_support", params={"symbol": "Resolve.SetHighPriority"})`

---

## 7. Troubleshooting & Known Quirks

| Symptom | Cause | Fix |
|---|---|---|
| `Not connected` on any MCP call | Resolve is closed or `resolve_bridge` hasn't been clicked after restart | Launch Resolve, open a project, click **Workspace → Scripts → `resolve_bridge`**, then retry `project_manager.get_current`. |
| `DaVinciResolveScript` returns `None` externally | Running Resolve Free (`External Scripting` is Studio-only) or missing `RESOLVE_SCRIPT_LIB` | On Free, install and run the script inside Resolve via `script_plugin.install` (or control Resolve through MCP tools). On Studio, enable **External scripting using → Local**. |
| `'BridgeProxy' object is not subscriptable` on Fusion calls | Known bridge limitation on `21.0.3` Free for `add_keyframe` / `add_modifier` | Use `timeline_item_fusion.export_comp` → edit Lua expressions/splines in the `.comp` text → `timeline_item_fusion.import_comp`. |
| `PLAYBACK_ACTIVE` error | Switching to Color page or calling `restore_state` while playing | Stop playback first before calling `open_page("color")` or `restore_state`. |
| `Provide clip_ids (simple) or clip_infos` on `create_timeline_from_clips` | Passed `clip_names` instead of clip UUIDs | Call `folder(action="get_clips")` first and pass `clip_ids: ["<uuid>"]` inside `params`. |
| Render fails with `Error decoding full resolution media` | Source clip uses VP9 or AV1 inside MP4 on Resolve Free | Transcode or download as H.264 (`avc1`, `yuv420p`) or ProRes before importing. |
