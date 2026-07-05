# foot - Industrial Void Configuration

This repository houses the terminal configuration layer for the **Industrial Void** desktop environment, built explicitly for the `foot` terminal emulator on Wayland.

## 🟢 Visual Profile

- **Background**: Absolute deep black (`#000000`) for zero-distraction tiling layouts.
- **Foreground**: Razor-sharp cybernetic green (`#39ff14`) matrix aesthetics.
- **Transparency**: Hard-coded to `alpha=0.85` for high-readability background text transparency overlay.
- **Cursor**: Active blinking terminal block tracking.

## 🚀 Deployment

To implement this terminal configuration profile into your system, symlink this configuration directly into your user's config directory:

```bash
# 1. Clone your configuration layer
git clone [https://github.com/Carnivorus2010/foot.git](https://github.com/Carnivorus2010/foot.git) ~/.config/foot

# 2. Launch your Wayland-native terminal shell
foot
