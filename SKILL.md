---
name: k-desk
description: >
  Desktop automation via desk-proxy — screenshots, mouse/keyboard, windows, OCR/find,
  clipboard, HITL chain/raw. Load before ANY local GUI control on <linux-host> (or any
  Linux session with DISPLAY/Wayland). Non-MCP CLI on tick/mail/tg ADN.
license: private
metadata:
  author: KπX
  scope: agent-tooling
  cli: desk-proxy
allowed-tools: "Bash(*), Read(*), Glob(*), *"
---

# KπX — Desktop (`desk-proxy`)

> **Project:** `$HOME/<workspace>/Proxies/desk-proxy/` · **Repos:** `github` `<org>/desk-proxy` · `gitlab` `<org>/proxies/desk-proxy`
> **Related:** `k-tmux` (HITL ops pane) · `k-browser` (web UI when desktop is not the right surface) · `k-clis` (CLI registry) · `rules/proxies-reflex.md`

## Identity

`desk-proxy` is the **local desktop eyes + hands** for agents: screenshot, OCR/find, mouse, keyboard, windows, clipboard. Same family as `tg-proxy` / `mail-proxy` / `tick-proxy` / `browser-proxy`: one binary, `do` / `admin`, `{meta,data}` envelope, `--help` as the ONLY usage source of truth.

```bash
desk-proxy admin doctor|status|setup|purge   # ALWAYS JSON
desk-proxy do <action> [payload|file] [-o file] [-f json|table]
```

**Ancestor:** `$HOME/<archive>/mcp/desk_mcp` (`desk-mcp` MCP, 10 tools) — this CLI is the non-MCP refonte with 24 actions and explicit backend fallbacks.

### Install

```bash
cd $HOME/<workspace>/Proxies/desk-proxy
uv tool install --editable . --force
desk-proxy admin setup
desk-proxy admin doctor
```

### Config (zero secrets)

| Layer | Path / mechanism |
|-------|------------------|
| Defaults | `src/desk_proxy/config.py` |
| Durable | `~/.config/desk-proxy/config.json` (created by `admin setup`) |
| Optional overrides | process env `DESK_SHOT_DIR`, `DESK_INPUT_BACKEND`, `DESK_OCR_LANG`, `DESK_HITL_TIMEOUT`, `DESK_AUTOSAVE_DIR`, `DESK_CONFIG_DIR` |
| Forbidden | **No `.env` / `.env.example`** — desk-proxy has no credentials |

Shots → `/tmp/desk-proxy-shots/` · Autosave → `/tmp/desk-proxy-autosave/` · HITL timeout default **600s**.

---

## Runtime Discipline (mandatory)

1. **`--help` is the sole contract.** Never open `src/` to learn payloads. Always:
   ```bash
   desk-proxy do --help
   desk-proxy do <action> --help
   ```
2. **Display env for agent shells.** Agent terminals often lack GUI env. Before `do`, ensure:
   ```bash
   export DISPLAY=:0
   export WAYLAND_DISPLAY=wayland-0
   export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$UID/bus
   export XDG_RUNTIME_DIR=/run/user/$UID
   ```
   `desk-proxy` also auto-fills sane defaults and discovers Mutter `XAUTHORITY`.
3. **stdout = JSON only** · stderr = logs / HITL URL / autosave path. Pipe with `jq` freely.
4. **No Docker · no MCP · no systemd daemon · never `Wants=graphical-session.target`.**
5. **Read `references/insights.md` before non-trivial desktop work.** Append durable lessons after.

### When to use desk-proxy vs browser-proxy

| Need | Use |
|------|-----|
| Native Linux GUI (GNOME apps, terminals, local tools, non-web windows) | **`desk-proxy`** |
| Web UI in Edge (LinkedIn, portals, any site) | **`browser-proxy`** (`k-browser`) |
| Both possible | Prefer the dedicated surface: browser for web, desk for native desktop |

---

## 24 `do` Actions (HITL ✅)

| Group | Actions | HITL |
|-------|---------|:----:|
| Screen | `screen-info` · `screen-shot` · `screen-ocr` · `screen-find` | — |
| Windows | `window-list` · `window-get` · `window-focus` · `window-activate` · `window-move` · `window-resize` · `window-minimize` · **`window-close`** | close ✅ |
| Mouse | `mouse-get` · `mouse-move` · `mouse-click` · `mouse-drag` · `mouse-scroll` | — |
| Keyboard | `keyboard-type` · `keyboard-key` | — |
| Clipboard | `clipboard-get` · **`clipboard-set`** | set ✅ |
| Control | `wait` · **`chain`** · **`raw`** | chain/raw ✅ |

### HITL rule (CRITICAL)

`window-close`, `clipboard-set`, `chain`, `raw` open a local browser review (OS-assigned free port, 600s fail-closed). Run them from a **tmux ops pane** so KπX can approve:

1. Pick an idle pane via `tmux_list` (never send into a busy operator pane). Prefer an idle pane of the window where the agent was launched (`k-tmux` same-window discipline); split a temporary pane via `tmux_pane({ action: "split" })` if none is free, and kill it with `tmux_pane({ action: "kill", target })` only if you created it.
2. Send via `opencode-tmux`:
   ```json
   tmux_send({ "target": "<pane_id>", "command": "desk-proxy do window-close '{\"name\":\"Calculator\"}'", "timeout_s": 600, "lines": 40 })
   ```
3. **NEVER `sleep`/poll manually, NEVER `tmux_read` in a loop** — wait for automatic `<tmux-notify>` / `<tmux-armed>` (`k-tmux`).
4. CI / no browser: `DESK_PROXY_NO_BROWSER=1` (HITL actions will fail-closed without a reviewer — do not use them in unattended CI).
5. **Use `raw` ONLY if no dedicated `do` action exists.**

---

## Backend chains (beyond desk-mcp)

| Concern | Order |
|---------|-------|
| Screenshot | XDG Desktop Portal → `gnome-screenshot` → `grim` → `ffmpeg` x11grab |
| Input move/click | `xdotool` → `ydotool` (needs `ydotoold`) |
| Typing Unicode | `wtype` → `xdotool` → `ydotool` |
| Windows | `xdotool` + `wmctrl` |
| OCR / find | `tesseract` (TSV word boxes → click centers) |
| Clipboard | `wl-copy`/`wl-paste` → `xclip` |

**Known limits:** Pure Wayland-native windows may be missing from `window-list` (XWayland limit) — compensate with `screen-find` / region shots. Avoid `xdotool mousemove --sync` (hangs on Mutter); the binary already uses non-sync moves + single-argv drag chains.

### Prerequisites (Ubuntu)

```bash
sudo apt install xdotool wmctrl ydotool wtype tesseract-ocr tesseract-ocr-eng tesseract-ocr-fra \
  gnome-screenshot grim wl-clipboard xclip ffmpeg python3-gi python3-dbus
```

---

## Quick recipes

```bash
# Geometry + backends
desk-proxy do screen-info '{}'

# Full screenshot
desk-proxy do screen-shot '{}'

# Find a button label then click its center
desk-proxy do screen-find '{"query":"Save"}'
desk-proxy do mouse-click '{"x":400,"y":300,"button":"left","clicks":1}'

# OCR an existing PNG (no recapture)
desk-proxy do screen-ocr '{"path":"/tmp/desk-proxy-shots/ocr_probe.png"}'

# Type into focused window
desk-proxy do keyboard-type '{"text":"hello from desk-proxy","delay_ms":12}'

# Combo key
desk-proxy do keyboard-key '{"keys":"ctrl+c"}'
```

Envelope shape:
```json
{"meta":{"status":"ok","comment":"","edited":false},"data":{…}}
```
`status`: `ok` · `approved` · `rejected` · `error`.

---

## Admin

| Command | Role |
|---------|------|
| `admin doctor` | Tools + portal + config health (`ok` + `issues[]`) |
| `admin status` | Screen + config + tools + resolved display env |
| `admin setup` | Create `~/.config/desk-proxy/` + default `config.json` |
| `admin purge` | Wipe config dir (shots under `/tmp` kept) |

Admin is **always JSON**. Wrong flags → exit 2.

---

## Insights Discipline (mandatory)

- Read `$HOME/.agents/skills/k-desk/references/insights.md` before non-trivial work in this skill domain.
- Update `$HOME/.agents/skills/k-desk/references/insights.md` at the end of the task with durable lessons (mistakes to avoid, validated fixes, and anti-repeat guidance).
- Keep insights autonomous and evolutionary: add/refine/restructure entries proactively to prevent repeated errors.


