
# 🔴 Nintendo Switch Yuzu Emulator Free

<div align="center">

<img src="https://img.shields.io/badge/Nintendo_Switch_Yuzu_Emulator_Free-Play_Switch_Games_on_PC-2B0A0A?style=for-the-badge&logoColor=FFFFFF&labelColor=E60000" width="100%" height="60" />

<br><br>

<a href="#about" style="text-decoration: none;"><img src="https://img.shields.io/badge/ABOUT-E60000?style=for-the-badge&labelColor=2B0A0A" /></a>
<a href="#features" style="text-decoration: none;"><img src="https://img.shields.io/badge/FEATURES-E60000?style=for-the-badge&labelColor=2B0A0A" /></a>
<a href="#architecture" style="text-decoration: none;"><img src="https://img.shields.io/badge/ARCHITECTURE-E60000?style=for-the-badge&labelColor=2B0A0A" /></a>
<a href="#tech-stack" style="text-decoration: none;"><img src="https://img.shields.io/badge/TECH_STACK-E60000?style=for-the-badge&labelColor=2B0A0A" /></a>
<a href="#screenshots" style="text-decoration: none;"><img src="https://img.shields.io/badge/SCREENSHOTS-E60000?style=for-the-badge&labelColor=2B0A0A" /></a>
<a href="#contributing" style="text-decoration: none;"><img src="https://img.shields.io/badge/CONTRIBUTING-E60000?style=for-the-badge&labelColor=2B0A0A" /></a>

<br><br>

<img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Status-Stable-00C853?style=flat-square" />
<img src="https://img.shields.io/badge/License-MIT-2196F3?style=flat-square" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" />

</div>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%" />

<br>

<a id="about"></a>

## 🎧 About

**Nintendo Switch Yuzu Emulator Free** is a high-performance, open-source emulator that lets you play your favorite Nintendo Switch games on Windows and Linux. Built with a focus on accuracy, speed, and compatibility, it brings console-quality gaming to your desktop.

Designed for gamers who want to **enjoy Switch titles at higher resolutions**, with improved frame rates, and custom graphical enhancements — without needing the original hardware. The emulator supports a wide library of games, from indie hits to AAA exclusives.

Everything runs locally on your machine. No telemetry, no hidden data collection, and no bundled adware. Simply load your game files, configure your controller, and start playing in minutes.

<br>

<div align="center">
<a href="https://y.gy/85BF" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/⬇_DOWNLOAD_LATEST_RELEASE-E60000?style=for-the-badge&logo=github&logoColor=white&labelColor=2B0A0A" height="45" />
</a>
</div>

<br>

> **Now Loading:** `FPS: 60` · `Resolution: 1440p` · `Games: 450+` · `Status: ● PLAYING`

<br>

<a id="features"></a>

## ✨ What's Inside

<table>
<tr>
<td align="center" width="25%">

### 🎮
**Game Compatibility**

Supports a massive library of Nintendo Switch titles, with regular updates improving accuracy and performance.

</td>
<td align="center" width="25%">

### 🖥️
**High Resolution**

Play games at 1080p, 1440p, or even 4K with upscaling, anti-aliasing, and custom texture support.

</td>
<td align="center" width="25%">

### ⚡
**High Performance**

Vulkan and OpenGL backends deliver smooth 60 FPS gameplay on a wide range of hardware configurations.

</td>
<td align="center" width="25%">

### 🎨
**Modern UI**

Clean, intuitive interface with a dark mode, game library grid, and easy configuration options.

</td>
</tr>
<tr>
<td align="center" width="25%">

### 🕹️
**Controller Support**

Full support for Joy-Cons, Pro Controllers, Xbox, PlayStation, and generic gamepads via USB or Bluetooth.

</td>
<td align="center" width="25%">

### 📊
**Performance Stats**

Real-time FPS counter, frame time graph, and GPU/CPU usage monitoring while you play.

</td>
<td align="center" width="25%">

### 🔄
**Auto-Updates**

The emulator periodically checks for new builds and updates with your consent to ensure compatibility.

</td>
<td align="center" width="25%">

### 🚀
**Open Source**

MIT licensed. Audit the code, build from source, and contribute features you need.

</td>
</tr>
</table>

<br>

<a id="architecture"></a>

## 📂 Architecture

```bash
yuzu-emulator-free/
│
├── 📱  src/                  → Frontend (C++ · Qt6)
│   ├── components/          → GameGrid, Settings, Controller
│   ├── pages/               → Library, Emulation, Config
│   └── utils/               → Input, Graphics, Audio
│
├── 🦀  core/                 → Backend (C++ · Vulkan · OpenGL)
│   ├── cpu/                 → ARM64 JIT recompiler
│   ├── gpu/                 → Vulkan & OpenGL renderers
│   └── audio/               → Core audio emulation
│
├── 🧪  tests/                → Unit + integration tests
├── 📦  assets/               → Icons, logos, shaders
├── ⚙️  .github/workflows/    → CI/CD (build, test, release)
└── 📖  docs/                 → Wiki, API reference, guides
```

<br>

<a id="tech-stack"></a>

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:-----:|:-----------|
| 🎨 Frontend | C++ · Qt6 · Dark Theme |
| ⚙️ Core | C++ · ARM64 JIT · Vulkan · OpenGL |
| 🗄️ Storage | SQLite · local filesystem |
| 🌐 Networking | `cpr` · Switch online services |
| 🧪 Testing | Catch2 · Google Test |
| 🚀 CI/CD | GitHub Actions · CMake |

</div>

<br>

<a id="screenshots"></a>

## 🖼️ Screenshot

<div align="center">

<img width="1672" height="941" alt="5ff309d4-f2b5-4ff4-8864-6902bf5d4052 (1)" src="https://github.com/user-attachments/assets/dc3af13d-aa24-4912-a2af-050fe525579a" />

</div>

<br>

## ⌨️ Hotkeys

<div align="center">

<table>
<tr>
<td align="center" width="50%" valign="top">

### 🎮 Navigation

| Key | Action |
|:---:|:-------|
| `Ctrl + O` | Open game file |
| `Ctrl + L` | Open game library |
| `Ctrl + ,` | Open settings |
| `F11` | Fullscreen toggle |
| `F12` | Take screenshot |
| `Ctrl + Q` | Quit emulator |

</td>
<td align="center" width="50%" valign="top">

### ⚡ Actions

| Key | Action |
|:---:|:-------|
| `Space` | Pause / Resume |
| `Ctrl + R` | Reset game |
| `Ctrl + S` | Save state |
| `Ctrl + L` | Load state |
| `Ctrl + F` | Toggle FPS counter |
| `Ctrl + H` | Open help |

</td>
</tr>
</table>

</div>

<br>

<a id="contributing"></a>

## 🤝 Contributing

<div align="center">

```mermaid
graph LR
    A[🍴 Fork] --> B[🌿 Branch]
    B --> C[💻 Build]
    C --> D[💾 Commit]
    D --> E[📤 Push]
    E --> F[🔃 Pull Request]
    F --> G[🎉 Merged!]
    
    style A fill:#E60000,color:#fff
    style B fill:#E60000,color:#fff
    style C fill:#E60000,color:#fff
    style D fill:#E60000,color:#fff
    style E fill:#E60000,color:#fff
    style F fill:#E60000,color:#fff
    style G fill:#00C853,color:#fff
```

</div>

Contributions of any kind are welcome — new features, bug fixes, compatibility improvements, or translations. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request. Every submission is reviewed for code quality, test coverage, and compatibility with supported platforms.

<br>

## 📜 License

```
MIT License — use it. remix it. share it.

Nintendo Switch is a trademark of Nintendo.
This project is community-made and unaffiliated with Nintendo.
```

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="100%" />

<br>

<div align="center">
<br>
<a href="https://y.gy/85BF" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/🚀_JOIN_THE_PROJECT-2B0A0A?style=for-the-badge&logo=github&logoColor=white" height="45" />
</a>
</div>

<br>

<div align="center">
<img src="https://img.shields.io/badge/⭐_Star_the_repo-Play_Switch_Games_Free_Forever-2B0A0A?style=for-the-badge&labelColor=E60000" width="100%" height="50" />
</div>