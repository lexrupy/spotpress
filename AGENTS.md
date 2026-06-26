# SpotPress — Project Context for AI Agents

## Project Overview
SpotPress is a Python/PyQt6 desktop presentation tool that provides a
fullscreen overlay (spotlight, laser pointer, pen, magnifier) for live
presentations. Linux X11 only.

## Tech Stack
- Python 3.11, PyQt6 (fallback PyQt5 via `qtcompat.py`)
- `evdev`, `pyudev`, `python-uinput` (hardware access)
- `QLocalServer/QLocalSocket` (IPC)
- `pyqtdarktheme` (optional dark theme)
- PyInstaller (packaging)

## Key Architecture
- **Entry**: `main.py`, `spotpressctl.py`
- **Context**: `spotpress/appcontext.py` — central state via `AppContext` (QObject with signals)
- **Overlay**: `spotpress/spotlight.py` — `SpotlightOverlayWindow` (fullscreen transparent widget with QPainter)
- **Info**: `spotpress/infoverlay.py` — `InfOverlayWindow` (notification popup on secondary monitor)
- **UI**: `spotpress/ui/` — Preferences, Devices, Log tabs
- **Hardware**: `spotpress/hw/lnx/` — Device classes with HID/evdev reading
- **IPC**: `spotpress/ipc.py` — single-instance + CLI control
- **Compat Layer**: `spotpress/qtcompat.py` — PyQt5/PyQt6 API normalization

## Backlog Structure

Tasks are organized under `backlog/`:

```
backlog/
├── pending/     # Tasks yet to be done
│   ├── 001-title.md
│   └── ...
└── completed/   # Tasks that have been resolved
```

### Task file format
Each file is markdown with:
- Title (H1)
- Source file path and severity
- Description of the problem
- Suggested fix

### Workflow
1. Move file from `pending/` to `completed/` after fixing
2. Indicate in the commit message which task was resolved
3. Run `pyright` after changes to check for type errors
4. No tests available yet — test manually with `python main.py`

## Built & Run
```bash
python main.py              # run app
python spotpressctl.py --set-mode=spotlight  # CLI control
```
