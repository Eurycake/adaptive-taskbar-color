# Adaptive Taskbar Color

A [Windhawk](https://windhawk.net/) mod that draws a colored strip directly behind the Windows taskbar to dynamically match the edge color of the currently focused maximized window. Designed to pair with most taskbar themes from **Windows 11 Taskbar Styler**.

## Preview

**Mod disabled** (taskbar stays static):

![Adaptive Taskbar Color disabled](demo-disabled.gif)

**Mod enabled** (taskbar dynamically matches the maximized app):

![Adaptive Taskbar Color enabled](demo-enabled.gif)

## Features
- **Runs outside Explorer**: Runs as a dedicated Windhawk tool process with no `explorer.exe` injection or XAML hooks, and survives Explorer restarts.
- **Instant 1-frame switching** with zero overshoot flash on every app switch.
- **Automatic tint correction** (~2–3 frames) when a theme applies acrylic blur or tint, while staying 1-frame instant on fully transparent themes.
- **Zero configuration** — works automatically for both transparent and tinted themes with no settings required.
- Automatically hides when no window is maximized on the primary monitor or when showing the desktop.
- Supports both bottom- and top-docked taskbars.

## Comparison with similar mods
- **[Top Taskbar Bleed](https://windhawk.net/mods/top-taskbar-bleed)**: Injects into `explorer.exe` to insert a XAML panel inside the taskbar and samples the window's **title bar** (designed around top-docked taskbars, with extensive per-app settings and multi-monitor support). **Adaptive Taskbar Color** takes a fundamentally different approach: it runs in Windhawk's isolated tool process with **no `explorer.exe` injection or XAML hooks**, samples the actual **app edge touching the taskbar** (so bottom-docked taskbars blend seamlessly with scrolling content and pages whose bottom differs from their title bar), and uses closed-loop tint compensation to work cleanly underneath translucent **Windows 11 Taskbar Styler** themes with zero configuration.
- **[Taskbar Background Helper](https://windhawk.net/mods/taskbar-background-helper)**: Applies a fixed color or blur when maximized rather than dynamically sampling the active window's color.

## Performance, RAM & Power Usage
- **RAM**: Negligible (~1–2 MB total, using a single reused ~100–250 KB capture buffer depending on monitor width and DPI).
- **CPU / GPU**: Event-driven and adaptive. When no window is maximized, the poll timer is **completely off** (no periodic polling or screen capture). While a maximized window is active, it polls at 16 ms only during active transitions or color changes (e.g., scrolling) and automatically drops to a low 200 ms steady poll once the color settles.
- **Power / Battery**: Minimal impact on both desktop and battery-powered laptops thanks to zero idle polling when unmaximized and low steady polling on static maximized windows.

## Installation
1. Install [Windhawk](https://windhawk.net/).
2. Search for **Adaptive Taskbar Color** in Windhawk's **Explore** tab, or click **Create a new mod** and paste the contents of [`adaptive-taskbar-color.wh.cpp`](adaptive-taskbar-color.wh.cpp).
3. Click **Compile mod** and enable it.
