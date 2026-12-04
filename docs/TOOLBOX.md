# Toolbox - autodiscovery, install, autostart

`src/reversing_mcp/toolbox.py`. Contract: **no hand-editing env, no manual
installs.** The backend discovers the toolchain on boot, exports what it finds
into its own environment, installs what is missing, and starts policy services.
Status page Toolbox card (`GET /api/v1/toolbox`) + `toolbox()` MCP tool.
Community Ghidra extensions (SNES loaders, 65816, findcrypt, ...) live one
level over in `ghidra_extensions()` / `GET /api/v1/extensions/*` — see
`docs/GHIDRA_EXTENSIONS.md`.

## Inventory (14 entries)

| Tool | Found how | Install | Note |
|------|-----------|---------|------|
| ghidra | `GHIDRA_INSTALL_DIR` → `D:\Dev\tools\ghidra_*` → `C:\Program Files\ghidra_*` (analyzeHeadless fingerprint) | GitHub NSA release zip → `D:\Dev\tools` (no admin) | 12.1.3 fleet default (REA needs 12.1.x); 12.0 kept as fallback |
| reva | PATH → `D:\Dev\tools\reva\.venv` | codified venv+pip+compat (see `D:\Dev\tools\reva\README.md`) | autostarts headless with backend (policy) |
| capa | `engines.find_capa` + `D:\Dev\tools\capa` | mandiant/capa release exe | |
| die | `engines.find_diec` (+`DIE_DIR`) | horsicq/DIE-engine portable zip | |
| frida | `engines.check_frida` | `pip install frida` | executing target = confirm-gated elsewhere |
| r2 | PATH (`radare2`/`r2`/`rizin`) | winget `RizinOrg.Rizin` | |
| hopper | running process → install paths | none silent (commercial) | Windows: platform_blocked (macOS/Linux builds only) |
| ida | **running process first (glom)** → `IDA_DIR` → standard paths | none silent (commercial) | licensing is never checked |
| java | PATH (`java -version` ≥ 17) | winget Temurin 21 | Ghidra runtime |
| tesseract | fleet path `C:\Program Files\Tesseract-OCR` | winget `UB-Mannheim.TesseractOCR` | ClickerLab B3 OCR |
| node | PATH | winget LTS | REA sidecar needs 22+ |
| rehex | **running process first (glom)** → `REHEX_EXE` → `D:\Dev\tools\rehex\rehex.exe` → PATH | none silent (FOSS GUI) | Companion hex editor for humans after `get_hexdump` / DKI triage. Not driven by MCP. See `mcp-central-docs/integrations/rehex.md`. |
| imhex | **running process first (glom)** → `IMHEX_EXE` → `D:\Dev\tools\ImHex\ImHex.exe` → PATH | none silent (FOSS GUI) | Pattern-language hex workshop; same companion role as rehex. See `mcp-central-docs/integrations/imhex.md`. |
| ollama | `127.0.0.1:11434/api/tags` → `ollama.exe` / LOCALAPPDATA Programs | winget `Ollama.Ollama` | `installed` when binary present but not serving; Chat page models |

States: `ready` | `missing` (with installer ref) | `broken` (found but unusable +
reason) | `platform_blocked` | `installed` (ollama idle) | IDA / rehex / imhex glom rows may carry `pid`.

## FOSS hex companions (rehex, imhex)

Neither tool is headless automation. The MCP server still slices bytes with
`get_hexdump`; the hex GUIs are for interactive scroll, annotate, patch, diff,
and (ImHex) pattern highlighting. Workflow: triage in chat (`analyze_binary`,
`get_hexdump(file, offset, length)`) then open the same path in rehex or ImHex
at that offset. Full fleet writeups: [rehex](../../mcp-central-docs/integrations/rehex.md),
[ImHex](../../mcp-central-docs/integrations/imhex.md).

## IDA glom rule (firm)

If `ida64.exe`/`ida.exe` is running, the toolbox reports `ready` and the
agent attaches — licensing is between the user and Hex-Rays, never the
detector's business. Absent entirely: `missing` + "start IDA or set IDA_DIR".

## Boot sequence (`ensure()`)

1. `probe()` all detectors (fast; only `--version` spawns).
2. Export discoveries into the backend process env (`GHIDRA_INSTALL_DIR`,
   `DIE_DIR`) when unset — this is why nobody edits env by hand.
3. Policy autostart (default: ReVa headless). Declared boot policy, logged;
   toggle via `GET/POST /api/v1/toolbox/policy`. Idempotent: re-runs skip
   running services. Runs on FastAPI startup only (never on stdio spawn).

## Routes / ops

REST: `GET /api/v1/toolbox`, `POST /api/v1/toolbox/{install,rescan,ensure}`,
`GET|POST /api/v1/toolbox/policy`. MCP: `toolbox(operation="probe"|"install"|"ensure"|"policy", name?)`.
