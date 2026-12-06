# Adaptive Taskbar Color

A [Windhawk](https://windhawk.net/) mod that draws a colored strip directly behind the Windows taskbar to dynamically match the edge color of the currently focused maximized window. Designed to pair with most taskbar themes from **Windows 11 Taskbar Styler** as well as the default Windows 11 taskbar.

## Preview

**Mod disabled** (taskbar stays static):

![Adaptive Taskbar Color disabled](demo-disabled.gif)

**Mod enabled** (taskbar dynamically matches the maximized app):

![Adaptive Taskbar Color enabled](demo-enabled.gif)

## Features
- **Instant 1-frame switching** with zero overshoot flash on every app switch.
- **Automatic tint correction** (~2–3 frames) when a theme applies acrylic blur or tint, while staying 1-frame instant on fully transparent themes.
- **Zero configuration** — works automatically for both transparent and tinted themes with no settings required.
- Automatically hides when no window is maximized on the primary monitor or when showing the desktop.
- Supports both bottom- and top-docked taskbars.

## Performance, RAM & Power Usage
- **RAM**: Negligible (~1–2 MB total, using a single reused ~250–700 KB capture buffer depending on monitor width and DPI).
- **CPU / GPU**: Very lightweight (typically ~0–1% CPU). Screen capture is skipped completely whenever no window is maximized. While a maximized window is active, it samples a narrow strip across the taskbar edge at ~60 Hz (~16 ms) for instant responsiveness.
- **Power / Battery**: Minimal impact on desktop PCs. On laptops running on battery, continuous 60 Hz desktop sampling while using maximized apps may slightly increase idle CPU/GPU wakeups compared to the stock taskbar.

## Installation
1. Install [Windhawk](https://windhawk.net/).
2. Search for **Adaptive Taskbar Color** in Windhawk's **Explore** tab, or click **Create a new mod** and paste the contents of [`adaptive-taskbar-color.wh.cpp`](adaptive-taskbar-color.wh.cpp).
3. Click **Compile mod** and enable it.
