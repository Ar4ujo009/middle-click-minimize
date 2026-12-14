<div align="center">

# Middle Click Minimize

*Brings Linux/GNOME title-bar ergonomics natively to Windows.*

<p>
  <img src="https://img.shields.io/badge/Language-C%2B%2B-221F22?style=flat-square&labelColor=FF6188&color=221F22" alt="C++" />
  <img src="https://img.shields.io/badge/API-Win32-221F22?style=flat-square&labelColor=78DCE8&color=221F22" alt="Win32 API" />
  <img src="https://img.shields.io/badge/Platform-Windows_10_%2F_11-221F22?style=flat-square&labelColor=A9DC76&color=221F22" alt="Windows 10/11" />
  <a href="https://windhawk.net/mods/middle-click-minimize">
    <img src="https://img.shields.io/badge/Windhawk-Official_Repository-221F22?style=flat-square&labelColor=FFD866&color=221F22" alt="Windhawk Mod" />
  </a>
</p>

</div>

---

### Overview

**Middle Click Minimize** is an open-source customization mod built for [Windhawk](https://windhawk.net/). Inspired by GNOME and modern Linux window managers, it lets you minimize any standard window with a single middle-click (`Mouse3`) anywhere on its title bar—eliminating the need to aim for the small minimize button in the top-right corner.

> Published and merged into the official `ramensoftware/windhawk-mods` repository ([PR #7144](https://github.com/ramensoftware/windhawk-mods/pull/7544#event-36469859088)).

---

### Key Features

* **Instant Title-Bar Minimization:** Middle-click any window's caption area to send it straight to the taskbar.
* **Configurable Modifier Keys:** Optionally require `Ctrl`, `Shift` to be held during the middle-click to prevent accidental triggers in apps that use middle-click on tabs (such as web browsers).
* **Broad Application Support:** Works seamlessly across classic Win32 windows, File Explorer, Chromium-based browsers, and modern Windows 10/11 applications.
* **Native Process Filtering:** Integrates directly with Windhawk's built-in **Advanced** tab for clean per-process inclusion/exclusion rules without extra overhead.

---

### How It Works Under the Hood

Rather than relying on global low-level mouse hooks (`WH_MOUSE_LL`) that intercept every system-wide pointer event, this mod injects cleanly into target processes and operates at the window-message level:

1. **Message Interception:** Hooks `DispatchMessageW` / `DispatchMessageA` to inspect middle-button events (`WM_MBUTTONDOWN` / `WM_NCMBUTTONDOWN`) right before applications process them.
2. **Hit-Test Verification:** Queries `WM_NCHITTEST` at the cursor coordinates to confirm the click landed specifically on the window's title bar (`HTCAPTION`), avoiding interference with browser tabs or client-area controls.
3. **Window State Validation:** Checks the target window's style flags for `WS_MINIMIZEBOX` and resolves the top-level ancestor (`GA_ROOT`), ensuring dialogs, toolbars, and non-minimizable popups are safely ignored.
4. **Native Execution:** Dispatches `WM_SYSCOMMAND` with `SC_MINIMIZE` (or `ShowWindowAsync` fallback) for smooth, native Windows minimization animations.

---

### Installation

1. Download and install **[Windhawk](https://windhawk.net/)** for Windows 10 or Windows 11.
2. Open Windhawk, go to the **Explore** tab, and search for **`Middle Click Minimize`**.
3. Click **Install** (or copy the source from `middle-click-minimize.wh.cpp` in this repository into a new custom mod).
4. Adjust your preferred modifier-key behavior in the mod's **Settings** tab.

---

### Repository Structure

```text
middle-click-minimize/
├── middle-click-minimize.wh.cpp   # Core C++ Windhawk mod source & metadata
├── LICENSE                        # MIT License
└── README.md                      # Documentation
```

---

### Author
Developed by Rafael Araujo (@Ar4ujo009).
