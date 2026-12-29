# k-desk Insights

Purpose: durable operational memory for `desk-proxy` desktop automation — reduce repeated hangs, wrong surfaces, and silent GUI failures.

## Tooling Patterns

- **`--help` first, always.** Never open `src/desk_proxy/` for payload schemas — post-beta the tree may not be local. `desk-proxy do <action> --help` is the contract.
- **Agent shells lack DISPLAY.** Export `DISPLAY`, `WAYLAND_DISPLAY`, `DBUS_SESSION_BUS_ADDRESS`, `XDG_RUNTIME_DIR` before `do`, or rely on `display_env()` + Mutter `XAUTHORITY` injection inside the binary.
- **Screenshot portal often denied** for non-interactive callers → expect fallback through `gnome-screenshot` / `grim` / `ffmpeg`. Prefer checking `admin doctor` tools flags when shots fail.
- **`xdotool mousemove --sync` hangs on Mutter/XWayland** (≥15s timeouts). Binary uses non-sync moves and a single-argv drag chain — do not reintroduce `--sync` in wrappers/scripts.
- **OCR find with `path`:** pass an existing PNG to skip recapture (`screen-find` / `screen-ocr`). Useful for probes and CI fixtures under `/var/tmp/desk-proxy-shots/`.
- **Wayland-native windows** may be invisible to `window-list` — fall back to `screen-find` + absolute `mouse-click` / region crops.
- **HITL actions** (`window-close`, `clipboard-set`, `chain`, `raw`) → tmux ops pane + armed `TMUX_TIMEOUT`/`TMUX_LINES`; never manual `capture-pane` / `sleep` poll (`k-tmux`).
- **Config:** defaults in `config.py`, durable `~/.config/desk-proxy/config.json`. **No `.env`** (zero secrets). Optional `DESK_*` process env only.
- **desk vs browser:** native Linux GUI → desk-proxy; Edge web UI → browser-proxy (`k-browser`). Do not drive a website through desk OCR when browser-proxy covers it.

## Anti-repeat

- Never teach agents to register MCP env tables for desk (that was desk-mcp). CLI + bash is the interface.
- Never add `Wants=graphical-session.target` to any desk-related unit (lesson from whats-proxy / `ISS-20260910-001`).
- Never invent a secrets `.env.example` for non-secret prefs.

## Open Rules

- After each non-trivial desk-proxy task, append any new hang, compositor quirk, or OCR false-positive pattern here.
- Correction (2026-12-02): the legacy `TMUX_TIMEOUT`/`TMUX_LINES` env-var form is obsolete. Use first-class `tmux_send({ target, timeout_s, lines })` for HITL/elevation/curls mutations; ordinary shell execution stays native.
- **2026-12-19:** `desk-proxy do screen-shot '{"window_name":"FreeFileSync"}'` can return `Ambiguous window selector` when several FFS windows exist; use full-screen `'{}'` and read the image, or crop from the returned path. `*-proxy do ...` must never be piped (`| jq`, `| head`) — the proxy guard blocks it; call it bare and read the JSON output.
