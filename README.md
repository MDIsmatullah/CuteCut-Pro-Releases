<div align="center">

# 🎬 CUTECUT PRO
### The Next-Gen Desktop Video Editor & Islamic Media Studio

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/cutecut-pro)
[![Snap Status](https://snapcraft.io/cutecut-pro/badge.svg)](https://snapcraft.io/cutecut-pro)
[![Release](https://img.shields.io/github/v/release/MDIsmatullah/CuteCut-Pro?color=blue&logo=github)](https://github.com/MDIsmatullah/CuteCut-Pro/releases)
[![License: Non-Commercial](https://img.shields.io/badge/License-Non--Commercial%20%2F%20No--Sale-red.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20Web-orange)](https://github.com/MDIsmatullah/CuteCut-Pro)

**A professional, offline-first multitrack video editing suite with real-time FFmpeg processing, dynamic audio waveforms, and dedicated Quran scripture synchronization.**

</div>

---

## 📥 Installation Guide

### 🐧 1. Linux Installation (Snap Store - Recommended)

Install with a single command on Ubuntu, Debian, Fedora, Manjaro, Arch Linux, Linux Mint, and all snap-supported distributions:

```bash
# Install stable release from Snap Store
sudo snap install cutecut-pro

# (Optional) For testing edge/nightly builds
sudo snap install cutecut-pro --edge
```

#### Connect Necessary Hardware Permissions:
```bash
# Allow audio capture & microphone
sudo snap connect cutecut-pro:audio-record

# Allow hardware camera access
sudo snap connect cutecut-pro:camera

# Allow removable storage / USB access (optional)
sudo snap connect cutecut-pro:removable-media
```

---

### 📦 2. Linux Debian / Ubuntu (.deb Package)

Download the latest `.deb` file from [GitHub Releases](https://github.com/MDIsmatullah/CuteCut-Pro/releases):

```bash
# After downloading the current cutecut-pro_<version>_amd64.deb asset:
cd ~/Downloads

# Install the package
sudo dpkg -i ./cutecut-pro_*_amd64.deb

# Fix any missing dependencies if prompted
sudo apt-get install -f
```

---

### 🚀 3. Universal Linux AppImage (No Installation Required)

Download and run directly on any Linux distribution without root privileges:

```bash
# Download the current AppImage asset from the latest GitHub Release:
# https://github.com/MDIsmatullah/CuteCut-Pro/releases

# Make it executable
chmod +x ./CuteCut.Pro-*.AppImage

# Run CUTECUT PRO
./CuteCut.Pro-*.AppImage
```

---

### 🪟 4. Windows Installation (.exe)

1. Go to [Latest GitHub Releases](https://github.com/MDIsmatullah/CuteCut-Pro/releases/latest).
2. Download the latest `CuteCut.Pro.Setup.<version>.exe` installer or portable package from the release assets.
3. Double-click the installer and launch CUTECUT PRO from your Start Menu.

---

### 💻 5. Build and Run from Source (Developers)

```bash
# Clone the repository
git clone https://github.com/MDIsmatullah/CuteCut-Pro.git

# Navigate into project directory
cd CuteCut-Pro

# Install dependencies
npm install

# Start the interactive development server
npm run dev

# Build production desktop installers
npm run dist:all
```

The runtime WebAssembly renderer is checked in so a fresh clone can run without
rebuilding it. If you change the native timeline renderer, install CMake and the
Emscripten SDK (`emcc` and `emcmake`), run `npm run build:wasm-renderer`, then
commit the updated files in `public/wasm/`.

#### Live Pexels and Pixabay stock search

Live Pexels and Pixabay searches require API keys. Copy `.env.example` to `.env`,
add the keys from your Pexels/Pixabay developer accounts, then restart `npm run dev`:

```dotenv
PEXELS_API_KEY=your_pexels_key
PIXABAY_API_KEY=your_pixabay_key
```

Keep these keys server-side: do not prefix them with `VITE_` or add them to client
build settings, because browser-bundled keys are public. The “Both” search can use
Wikimedia Commons without either key; choosing Pexels or Pixabay directly requires
that provider's key.

---

## 🔄 Updating & Uninstallation

### To Update:
```bash
# Update Snap package to the latest version
sudo snap refresh cutecut-pro
```

### To Uninstall:
```bash
# Uninstall Snap package
sudo snap remove cutecut-pro

# Or uninstall Debian package (.deb)
sudo apt remove cutecut-pro
```

---

## Pro License
Purchase CuteCut Pro through the verified [Gumroad checkout](https://8327535504967.gumroad.com/l/cutecut-pro). Do not use any previously shown bank, phone, wallet, or other unverified payment details.

---

## ✨ Key Features & Capabilities
- **Multitrack Timeline:** Layer video, audio, text overlays, keyframes, dynamic transitions, and speed curves.
- **Quran AI & Micro-Sync:** Arabic Uthmani typography with Urdu & English synchronized verse alignment.
- **5 Dynamic Audio Visualizers:** Real-time audio waveform spectrum generation for podcasts and recitations.
- **Cinematic Filters & FX:** Chroma key (Green Screen), VHS Retro, Glitch, Vignette, and Color Grading.
- **Hardware-Accelerated Engine:** GPU-optimized rendering supporting 1080p and high-bitrate 4K 60 FPS exports.
- **Offline & Private:** Video export uses the bundled FFmpeg engine locally in the browser, Android WebView, or desktop app; exports do not require a cloud render service.

---

## 🤝 Support & Community
- **Official Website:** [CuteCutPro.com](https://cutecutpro.com)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/MDIsmatullah/CuteCut-Pro/issues)
- **Snap Store Listing:** [snapcraft.io/cutecut-pro](https://snapcraft.io/cutecut-pro)
- **AppImageHub Catalog:** [AppImageHub](https://appimage.github.io)
- **Email:** `aasmatallah@gmail.com`

---

## 📜 License & Usage Policy
CuteCut Pro is **Source-Available under a Strict Non-Commercial License** (Copyright © 2026 Asmatullah Developer).
- ✅ **Permitted:** Anyone may clone, study, inspect, fork, and use this software for **personal and educational non-commercial purposes**.
- ❌ **Strictly Prohibited:** Selling, reselling, sublicensing, repackaging for paid distribution, or commercially monetizing this codebase or its binaries without express written authorization from the Author.
- See full terms in the [LICENSE](LICENSE) file.

---
