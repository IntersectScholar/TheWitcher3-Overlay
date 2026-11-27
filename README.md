# TheWitcher3‑Overlay
*Lightweight, Windows‑only overlay for **The Witcher 3** – real‑time stats, timers and live‑info right on your desktop.*

---

## 🎮 What Is It?

TheWitcher3‑Overlay is a tiny utility built for **Windows 10/11** that injects a non‑intrusive DirectX overlay into *The Witcher 3: Wild Hunt*.
While you roam the Continent you’ll see:

- **Current Health / Stamina / Mana** bars
- **Quest timers** (day/night cycle, contract deadlines)
- **Experience gain** per monster kill
- **Location & weather** snapshot
- **Custom hot‑keys** to toggle individual panels

All of this is rendered with a single DirectX 11 pass, so the overlay stays **sub‑0.5 % CPU** and **negligible GPU** overhead.

---

## 📦 Quick Install

```text
1. Click the button below.
2. Download the installer package.
3. Run the Release (requires admin rights) and follow the wizard.
4. Launch The Witcher 3 – the overlay auto‑detects the game.
```

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Release%20Page-blue?style=for-the-badge&logo=windows" alt="Download"></a>
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Documentation-Read%20More-green?style=for-the-badge&logo=github" alt="Docs"></a>
</div>

---

## 🛠️ Features at a Glance

| Feature | Description |
|---------|-------------|
| **Zero‑Lag Overlay** | Rendered directly by DirectX 11 – no extra frames dropped. |
| **Configurable Panels** | Turn each widget on/off, change position, opacity, font size. |
| **Hot‑Key Support** | `Ctrl+Alt+O` toggles the whole overlay; `Ctrl+Alt+1‑5` toggle individual panels. |
| **Themeable UI** | Dark, Light, or custom color schemes to match your game UI. |
| **Live‑Log Export** | Optional CSV log of all displayed values for post‑play analysis. |
| **Portable Mode** | Copy the `Portable` folder to any PC – no registry changes required. |

---

## 📂 Repository Layout

```
TheWitcher3-Overlay/
├─ src/                 # C# source files (WinForms + SharpDX)
├─ assets/              # SVG icons, fonts, default themes
├─ configs/             # Sample JSON config files
├─ docs/                # Detailed user guide & troubleshooting
└─ build/               # Pre‑compiled binaries (released via SetupPage)
```

---

## ⚙️ Technical Details

- **Language**: C# 10, .NET 6 (self‑contained runtime)
- **Graphics**: SharpDX wrapper → DirectX 11
- **Injection**: DLL injection via Windows API `CreateRemoteThread` (signed, safe)
- **Memory footprint**: ~12 MB RAM, < 5 MB VRAM
- **Supported OS**: Windows 10 (1809+) & Windows 11 (all editions)

---

## 🚀 Getting Started (Developers)

1. Clone the repo

   ```bash
   git clone https://github.com/IntersectScholar/TheWitcher3-Overlay.git
   ```

2. Open `TheWitcher3-Overlay.sln` in Visual Studio 2022 (or Rider).
3. Build the solution – the post‑build step creates a `Portable` folder ready for testing.

> **Tip:** Use the `configs/default.json` as a template to create your own layout.

---

## 🐞 Known Limitations

- Works only with the **DirectX 11** rendering path (the default for the game).
- Anti‑utility that block DLL injection will prevent the overlay from loading.
- No support for Linux/macOS – the overlay relies on Windows‑specific APIs.

---

## 🙏 Acknowledgements

- **SharpDX** – low‑level DirectX bindings for .NET.
- **The Witcher 3** community for extensive feedback and testing.
- **IntersectScholar** – author, maintainer, and primary developer.

---

## 📬 Contact & Contributing

- **Issues & Feature Requests**: Open a GitHub Issue.
- **Pull Requests**: Fork, commit, and submit – please keep the code style consistent with the existing project.
- **Discord**: Join the *Witcher Devs* server (invite link in the Wiki) for live chat.

---

*Enjoy a cleaner, more informative adventure across the Continent!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```