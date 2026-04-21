---
name: macos-native-ui
description: >
  Build premium, macOS-native-feeling web UIs served locally and launched
  in Chrome --app mode. Produces interfaces indistinguishable from real
  native macOS apps (System Preferences quality). Reference: the Murmur
  settings window (2026-03). Invoke whenever the user asks for a settings
  panel, dashboard, or any desktop-quality internal tool.
---

# macOS-Native UI Skill

## When to invoke

Use this skill whenever the user says things like:
- "Build a settings window / preferences panel"
- "Make it look like a real app, not a webpage"
- "Settings dashboard for [app]"
- "I want it to look like Whisper Flow / Raycast / Arc / macOS System Preferences"
- "Make the UI premium / clean / native-looking"

---

## Core principle

> **The browser is invisible. The UI IS the app.**

The trick: serve the HTML locally and open it with  
`Google Chrome --app=http://127.0.0.1:PORT --window-size=880,620`  
This removes tabs, address bar, and browser chrome. The result is a frameless window that looks exactly like an Electron or native Swift app.

---

## Always do these things

| Rule | Why |
|------|-----|
| **Light mode** unless the user explicitly asks for dark | macOS apps default to light; dark mode feels "AI-generated" |
| **Inter font** via Google Fonts | Dramatically better than system font defaults |
| **Card shadows, not colored borders** | `box-shadow: 0 1px 2px rgba(0,0,0,.04), 0 4px 12px rgba(0,0,0,.05)` |
| **One accent color only** | Purple `#6c47ff` or blue `#007AFF` — use sparingly |
| **54px minimum row height** | matches macOS System Preferences row density |
| **Generous whitespace** | At least 32–40px content padding, 20px between cards |
| **Monospace for codes/triggers** | `'SF Mono', Menlo, monospace` for tags and command keys |
| **Custom select arrow** | Replace browser default with SVG chevron via `background-image` |
| **iOS-style toggles** | Green `#30d158` track, white knob, smooth `transform: translateX` |
| **Backdrop blur on floating bars** | `backdrop-filter: blur(16px)` on save bars / toasts |

---

## Never do these things

| Anti-pattern | Replace with |
|--------------|--------------|
| Dark purple/neon backgrounds | `#f5f5f7` sidebar, `#ffffff` content |
| Emoji in navigation items | Unicode symbols: `◉ ≡ ⌘ ⚙ ⓘ` |
| Colored card borders | Subtle `rgba(0,0,0,0.07)` border + shadow |
| Multiple accent colors | ONE accent color throughout |
| Gradient text | Solid weights and sizes for hierarchy |
| `border-bottom: 2px solid purple` active nav | Light accent background: `rgba(108,71,255,0.10)` |
| Generic dark mode for internal tools | Light mode (or offer toggle) |
| `font-size: 16px` for everything | Real hierarchy: 22px title → 14px body → 12px desc → 11px label |

---

## Design tokens (copy-paste these)

```css
:root {
  --font:        'Inter', -apple-system, BlinkMacSystemFont, 'SF Pro Display', sans-serif;
  --bg:          #f5f5f7;      /* page / sidebar background */
  --sidebar-bg:  #f9f9fb;      /* slightly lighter sidebar */
  --content-bg:  #ffffff;      /* main content area */
  --card-bg:     #ffffff;
  --accent:      #6c47ff;      /* ONE accent – purple */
  --accent-dim:  rgba(108, 71, 255, 0.10);
  --text:        #1d1d1f;      /* primary text */
  --muted:       #86868b;      /* secondary / captions */
  --border:      rgba(0,0,0,0.07);
  --divider:     rgba(0,0,0,0.05);
  --shadow-sm:   0 1px 2px rgba(0,0,0,.04), 0 4px 12px rgba(0,0,0,.05);
  --shadow-md:   0 2px 8px rgba(0,0,0,.06), 0 12px 32px rgba(0,0,0,.06);
  --radius-card: 14px;
  --radius-btn:  8px;
  --green:       #30d158;      /* toggle on / success */
  --red:         #ff3b30;      /* danger / delete */
}
```

---

## Component patterns

### Layout (sidebar + content)
```html
<div class="app">           <!-- display:flex; height:100vh -->
  <div class="sidebar">     <!-- width:232px; border-right -->
    <!-- logo, nav, footer -->
  </div>
  <div class="content">     <!-- flex:1; overflow-y:auto; padding:36px 40px -->
    <!-- pages -->
  </div>
</div>
```

### Nav item
```html
<div class="nav-item active" onclick="show('home')" id="nav-home">
  <div class="nav-icon">◉</div> Home
</div>
```
```css
.nav-item { padding:9px 12px; border-radius:9px; font-size:13.5px; font-weight:500; color:var(--muted); }
.nav-item.active { background:var(--accent-dim); color:var(--accent); font-weight:600; }
```

### Card
```html
<div class="card">
  <div class="card-section-title">Section Name</div>
  <div class="row"> ... </div>
  <div class="row"> ... </div>
</div>
```
```css
.card { background:var(--card-bg); border:1px solid var(--border);
        border-radius:var(--radius-card); box-shadow:var(--shadow-sm); overflow:hidden; }
.card-section-title { font-size:11px; font-weight:600; text-transform:uppercase;
                      letter-spacing:0.6px; color:var(--muted); padding:16px 20px 10px; }
.row { display:flex; align-items:center; justify-content:space-between;
       padding:14px 20px; border-bottom:1px solid var(--divider); min-height:54px; }
.row:last-child { border-bottom:none; }
```

### iOS Toggle (exact macOS style)
```html
<label class="toggle">
  <input type="checkbox" id="my-toggle" onchange="dirty()">
  <div class="track"><div class="knob"></div></div>
</label>
```
```css
.toggle { position:relative; width:44px; height:24px; }
.toggle input { position:absolute; opacity:0; width:0; height:0; }
.track { position:absolute; inset:0; border-radius:12px; background:#dde1e7;
         cursor:pointer; transition:background 0.2s; }
.toggle input:checked ~ .track { background:var(--green); }
.knob { position:absolute; top:3px; left:3px; width:18px; height:18px;
        background:#fff; border-radius:50%; box-shadow:0 1px 3px rgba(0,0,0,.25);
        transition:transform 0.2s; pointer-events:none; }
.toggle input:checked ~ .track .knob { transform:translateX(20px); }
```

### Custom select
```css
select {
  appearance: none;
  background: var(--bg);
  border: 1px solid rgba(0,0,0,0.10);
  border-radius: 7px;
  padding: 7px 32px 7px 12px;
  font-family: var(--font);
  font-size: 13px;
  font-weight: 500;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath d='M1 1l4 4 4-4' stroke='%2386868b' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
}
```

### Floating save bar
```css
.save-bar {
  position: fixed; bottom: 0; left: 232px; right: 0;
  background: rgba(255,255,255,0.9);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-top: 1px solid var(--border);
  padding: 14px 40px;
}
```

---

## Server + launch pattern

```python
# settings_server.py

import os, subprocess, threading, webbrowser
from http.server import BaseHTTPRequestHandler, HTTPServer

PORT = 7734

_CHROME_PATHS = [
    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome",
    "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser",
    "/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge",
    "/Applications/Arc.app/Contents/MacOS/Arc",
]

def open_settings():
    ensure_server()
    url = f"http://127.0.0.1:{PORT}"
    for browser in _CHROME_PATHS:
        if os.path.exists(browser):
            subprocess.Popen(
                [browser, f"--app={url}",
                 "--window-size=880,620",
                 "--window-position=240,120"],
                stdout=subprocess.DEVNULL,
                stderr=subprocess.DEVNULL,
            )
            return
    webbrowser.open(url)   # fallback to default browser
```

From menu bar, call `threading.Thread(target=open_settings, daemon=True).start()`.

---

## Typography scale

| Role | Size | Weight | Color |
|------|------|--------|-------|
| Page title | 22px | 700 | `--text` |
| Card section title | 11px | 600 | `--muted`, uppercase + 0.6px spacing |
| Row title | 14px | 500 | `--text` |
| Row description | 12px | 400 | `--muted` |
| Nav item | 13.5px | 500 / 600 active | `--muted` / `--accent` |
| Badge / meta | 11–11.5px | 500 | `--muted` |

All text: `-webkit-font-smoothing: antialiased`

---

## Reference implementation

See `/Users/macstudiodaddy/projects/Murmur/settings_server.py`  
(The Murmur settings window, March 2026 — the canonical example of this skill.)
