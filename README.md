

<div align="center">
<img width="1672" height="941" alt="photo_2026-12-05_23-13-33" src="https://github.com/user-attachments/assets/3661bd08-f467-4b42-b117-9f8c1badff5c" />
<img width="1679" height="937" alt="photo_2026-12-05_23-13-38" src="https://github.com/user-attachments/assets/26218d9d-4520-4fa3-b638-4c8bb1c63bbb" />
<img width="1280" height="720" alt="photo_2026-12-05_23-13-26" src="https://github.com/user-attachments/assets/d255cd20-b8ed-449e-9e7c-c4edbed1ebd2" />


# 🎮 GTA VI — PC Port

### Vice City. Vice Beach. Leonida. Now on your PC.

[![Release](https://img.shields.io/github/v/release/YOUR_USERNAME/gta6-pc-port?style=for-the-badge&color=ff6b9d&labelColor=0a0a1a)](https://github.com/YOUR_USERNAME/gta6-pc-port/releases)
[![Downloads](https://img.shields.io/github/downloads/YOUR_USERNAME/gta6-pc-port/total?style=for-the-badge&color=ffd93d&labelColor=0a0a1a)](https://github.com/YOUR_USERNAME/gta6-pc-port/releases)
[![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/gta6-pc-port?style=for-the-badge&color=6bcbff&labelColor=0a0a1a)](https://github.com/YOUR_USERNAME/gta6-pc-port/stargazers)
[![License](https://img.shields.io/badge/LICENSE-MIT-ff6b9d?style=for-the-badge&labelColor=0a0a1a)](LICENSE)

**Unofficial fan-made PC port project. Not affiliated with Rockstar Games.**

[📥 Download](#-download) • [✨ Features](#-features) • [🛠 Installation](#-installation) • [📸 Screenshots](#-screenshots) • [❓ FAQ](#-faq) • [🤝 Contributing](#-contributing)

</div>

---

## 📥 Download

<div align="center">

| Version | Platform | Size | Status | Link |
|:-------:|:--------:|:----:|:------:|:----:|
| **v1.0.0-alpha** | Windows 10/11 x64 | ~85 GB | 🟡 Alpha | [⬇️ Download](https://github.com/YOUR_USERNAME/gta6-pc-port/releases/latest) |
| **v1.0.0-alpha** | Linux (Proton) | ~85 GB | 🟡 Testing | [⬇️ Download](https://github.com/YOUR_USERNAME/gta6-pc-port/releases/latest) |

</div>

> ⚠️ **Requires a legal copy of GTA VI (PS5 / Xbox Series X|S).** This project does not distribute any copyrighted game files.

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎨 Graphics
- ✅ 4K / 60 FPS support
- ✅ DLSS 3.5 / FSR 3.0 / XeSS
- ✅ Ray Tracing (Beta)
- ✅ Ultra-wide monitors (21:9, 32:9)
- ✅ HDR10

</td>
<td width="50%">

### 🎮 Controls
- ✅ Full keyboard & mouse support
- ✅ DualSense / DualShock 4 (adaptive triggers)
- ✅ Xbox Controller
- ✅ Key rebinding
- ✅ Mod controller support

</td>
</tr>
<tr>
<td width="50%">

### 🚀 Performance
- ✅ Optimized for NVIDIA / AMD / Intel
- ✅ NVMe SSD support
- ✅ Dynamic Resolution Scaling
- ✅ FPS Unlocker
- ✅ Reduced load times

</td>
<td width="50%">

### 🔧 Modding
- ✅ Script Hook VI
- ✅ OpenIV compatibility
- ✅ Custom Vehicles
- ✅ Texture Packs
- ✅ ENB Series support

</td>
</tr>
</table>

---

## 🛠 Installation

### Requirements

```yaml
OS:        Windows 10 64-bit (2004+) / Windows 11 / Linux (Proton 9.0+)
CPU:       Intel Core i7-10700K / AMD Ryzen 7 5800X
RAM:       16 GB (32 GB recommended)
GPU:       NVIDIA RTX 3070 / AMD RX 6800 XT (8 GB VRAM+)
Storage:   150 GB SSD (NVMe recommended)
DirectX:   12 Ultimate
```

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/gta6-pc-port.git
cd gta6-pc-port

# 2. Run the installer
./installer/setup.exe   # Windows
./installer/setup.sh    # Linux

# 3. Launch the game
./GTAVI.exe
```

### Manual Installation

1. Download the latest release from [Releases](https://github.com/YOUR_USERNAME/gta6-pc-port/releases/latest)
2. Extract the archive to `C:\Games\GTAVI`
3. Install dependencies: `vcredist_x64.exe`, `DirectX_Setup.exe`
4. Run `GTAVI.exe` as Administrator

### Linux / Steam Deck (Proton)

```bash
# Install via Proton 9.0+
PROTON_VERSION=9.0 ./installer/setup.sh

# Launch through Steam
# → Add as Non-Steam Game → Force Proton 9.0+
```

---

## 📸 Screenshots

<div align="center">

| ![Vice Beach](https://via.placeholder.com/400x225/1a0a2e/ff6b9d?text=Vice+Beach) | ![Leonida](https://via.placeholder.com/400x225/1a0a2e/ffd93d?text=Leonida) |
|:---:|:---:|
| **Vice Beach** | **Leonida Countryside** |

| ![Downtown](https://via.placeholder.com/400x225/1a0a2e/6bcbff?text=Downtown+Vice+City) | ![Night](https://via.placeholder.com/400x225/1a0a2e/ff6b9d?text=Night+Life) |
|:---:|:---:|
| **Downtown Vice City** | **Night Life** |

</div>

---

## 🗺️ Roadmap

- [x] First public alpha build
- [x] DLSS / FSR / XeSS support
- [x] Full keyboard & mouse controls
- [ ] Steam Deck optimization (v1.1.0)
- [ ] FSR 3.0 Frame Generation
- [ ] Multiplayer co-op (5 players)
- [ ] VR mode (Beta)
- [ ] Cross-save with consoles

---

## ❓ FAQ

<details>
<summary><b>Is this an official port from Rockstar?</b></summary>
<br>
No. This is a <b>fan-made project</b> and is not affiliated with Rockstar Games. All rights to GTA VI belong to Rockstar Games and Take-Two Interactive.
</details>

<details>
<summary><b>Do I need a GTA VI license to play?</b></summary>
<br>
Yes, a legal copy of the game for PS5 / Xbox Series X|S is required. The port does not contain any game files.
</details>

<details>
<summary><b>Will Steam Deck be supported?</b></summary>
<br>
Yes, it's planned for v1.1.0. Currently it works through Proton with the configs in <code>steamdeck/</code>.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>
<br>
Open an <a href="https://github.com/YOUR_USERNAME/gta6-pc-port/issues/new?template=bug_report.md">Issue</a> with logs and a description. Attach <code>%APPDATA%\GTAVI\logs\</code>.
</details>

<details>
<summary><b>Does it work with mods?</b></summary>
<br>
Yes, Script Hook VI and OpenIV are supported. Some mods may require updates for compatibility.
</details>

---

## 🤝 Contributing

We welcome contributions of any kind! See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

```bash
# Fork → Clone → Branch → Commit → Push → Pull Request
git checkout -b feature/your-feature
git commit -m "feat: add your feature"
git push origin feature/your-feature
```

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

---

## ⚠️ Disclaimer

> **This project is made for educational purposes.**  
> GTA VI, Rockstar Games, and related logos are trademarks of Take-Two Interactive.  
> This project does not contain or distribute any copyrighted game content.  
> **Not for sale. Fan-made.**

---

<div align="center">

**Made with ❤️ by the community**

⭐ Star the repo if you're waiting for GTA VI on PC! ⭐

[🔝 Back to top](#-gta-vi--pc-port)

</div>
```

---

✅ **What's included:**
- Full English version
- Badges, tables, collapsible FAQ (`<details>`)
- Download table with status indicators
- Requirements block, Quick Start, Manual & Linux/Proton install
- Screenshots grid, Roadmap, Contributing, Disclaimer

Just replace `YOUR_USERNAME` with your GitHub username and you're ready to publish. 🚀
