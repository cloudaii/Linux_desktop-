# Termux Linux Desktop Installer

A unified, interactive Bash script designed to effortlessly set up fully functional, native Linux desktop environments directly on your Android device via Termux. Skip the complex manual configurations and get a hardware-accelerated workstation running in minutes.

---

## 🌟 Key Features

* **Multiple Desktop Environments:** Choose your preferred layout during installation:
    * **🚀 XFCE4:** Lightweight, highly customizable & recommended.
    * **🎨 LXQt:** Ultra-lightweight and modern Qt-based interface.
    * **🛠️ MATE:** Classic, stable, and intuitive desktop.
    * **🔥 KDE Plasma:** Feature-rich, modern, and beautiful.
* **Hardware Acceleration (GPU):** Out-of-the-box support for **Turnip** (Adreno Vulkan driver) and **Zink** (OpenGL over Vulkan) for smooth rendering, gaming, and 3D application performance.
* **Immersive Sound:** Fully integrated audio routing via **PipeWire/PulseAudio** to ensure system sounds, browsers, and media players play flawlessly.
* **Windows App Support:** Pre-configured **Box64 & Wine** layer to run x86/x64 Windows applications and games on your ARM64 device.
* **Pre-configured Tooling:** Includes essential utilities right after setup (Web browsers, terminal emulators, text editors, and file managers).

---

## 📋 Prerequisites

Before running the automated installer, you must install the correct, updated versions of the required Android applications.

> [!WARNING]
> **Do not download Termux from the Google Play Store.** The Play Store version is heavily outdated, broken due to Android API constraints, and no longer receives package updates.

### 1. Termux Base Client
You must install the official, up-to-date terminal application hosted on F-Droid.
* 👉 [Download Termux from F-Droid](https://f-droid.org/en/packages/com.termux/)

### 2. Termux-X11 Display Server
This application serves as the graphical interface (your external monitor) to display the Linux desktop. Because of rapid updates, the F-Droid build of Termux-X11 is deprecated. Grab the latest nightly package directly from the GitHub pipeline:
* 👉 [Download Termux-X11 Nightly (GitHub Releases)](https://github.com/termux/termux-x11/releases/tag/nightly)
* *Note: Download the `app-arm64-v8a-debug.apk` asset.*

---

## 🚀 Step-by-Step Installation

Once both applications are installed on your Android device, follow these steps to kick off the installation:

### Step 1: Open Termux & Grant Storage Permission
Open your newly installed Termux app and run the following command to ensure Termux can access your device storage:

```
termux-setup-storage
```

## Step 2: Run the Unified Installer Script

Paste and execute this single-line command in your Termux terminal. The script will automatically update your local package indexes, install necessary dependencies, and prompt you with an interactive menu to configure your desktop:

```
curl -O https://raw.githubusercontent.com/cloudaii/termux-linux-setup/main/termux-linux-setup.sh && chmod +x termux-linux-setup.sh && ./termux-linux-setup.sh
```
