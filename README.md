# Fluid-Zoom

A smooth, system-wide screen magnifier for Windows with touchpad pinch gestures and mouse wheel zoom. It brings macOS zoom capabilities to Windows.

![Fluid Zoom Demo](https://raw.githubusercontent.com/gauravrocks009/Fluid-Zoom/main/images/demo.gif)

## Features
- System-wide zooming across all Windows applications.
- Native touchpad pinch gesture support.
- Mouse wheel zoom support.
- Hardware-accelerated rendering using the Windows Magnification API.
- Cursor-centered zoom that follows your mouse.
- Fully interactive while zoomed (click, type, drag, scroll normally).

## Controls
| Action | Shortcut |
|----------|-----------|
| Zoom In | Hold Modifier Key + Pinch In / Mouse Wheel Up |
| Zoom Out | Hold Modifier Key + Pinch Out / Mouse Wheel Down |
| Reset Zoom | `Esc` |

## Settings Explained
<img width="1920" height="1200" alt="Screenshot (616)" src="https://github.com/user-attachments/assets/bbe4eb57-9e51-4d8c-9d17-f34f684541f5" />

**Modifier Key**
The keyboard key required to activate the zoom controls. Options include Alt or Shift.

**Zoom Speed (%)**
Controls how much the zoom level changes with each pinch gesture or mouse wheel step. Lower values provide finer control, while higher values zoom faster.

**Max Zoom Level**
Limits how far the screen can be magnified.

**Responsiveness**
Controls the animation speed of the zoom transitions. Lower values (e.g., 5) create longer, more cinematic transitions. Higher values (e.g., 100) shorten the animation duration, making zooming feel instantaneous. 
*Note: Values near 100 may cause higher CPU usage spikes.*

**Smooth Edges**
Uses Windows' built-in anti-aliasing to smooth jagged edges while zoomed.
- **0 (Disabled):** Sharper pixels and crisp text. Ideal for coding and reading.
- **1 (Enabled):** Smoother visuals. Better for images, videos, and presentations.

**Integer Zoom Only**
Restricts the zoom to whole-number magnification levels (e.g., 2x, 3x, 4x) for precise pixel scaling.

## Standalone Application
I have also converted this mod into a standalone application for Windows. It is extremely lightweight and uses less than 50MBs of RAM!
Here is the link for it: 
[Fluid-Zoom Standalone](https://github.com/gauravrocks009/Fluid-Zoom/)

![Fluid Zoom Settings](https://raw.githubusercontent.com/gauravrocks009/Fluid-Zoom/main/images/settings.png)

## Support the Project
If you like this mod, please star it on GitHub!

If you experience any issues, please open a ticket here: [GitHub Issues](https://github.com/gauravrocks009/Windhawk-Fluid-Zoom/issues)

Check out other amazing projects: [gauravrocks009 on GitHub](https://github.com/gauravrocks009)
