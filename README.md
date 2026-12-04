# ASTITVA OS (v6.0.0-GOD-MODE)

**The AI agent OS and system Copilot for rooted Android.**

<div align="center">
  <a href="https://starboyffx-byte.github.io/ASTITVA-OS/">
    <img src="https://img.shields.io/badge/Website-Live-58e6ff?style=for-the-badge&logo=githubpages&logoColor=white" alt="ASTITVA OS website" />
  </a>
  <a href="https://github.com/starboyffx-byte/ASTITVA-OS/releases/latest/download/astitva_os_v1.apk">
    <img src="https://img.shields.io/badge/Download-ASTITVA_OS_v1.0.0_APK-brightgreen?style=for-the-badge&logo=android" alt="Download APK" />
  </a>
  <a href="https://github.com/starboyffx-byte/ASTITVA-OS/stargazers">
    <img src="https://img.shields.io/github/stars/starboyffx-byte/ASTITVA-OS?style=for-the-badge&logo=github" alt="GitHub stars" />
  </a>
</div>

<div align="center">
  <a href="#-what-is-astitva-os">About</a> ·
  <a href="#-core-features--subsystem-architecture">Features</a> ·
  <a href="#-complete-installation--provisioning-guide">Install</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="https://starboyffx-byte.github.io/ASTITVA-OS/">Website</a> ·
  <a href="https://github.com/starboyffx-byte/ASTITVA-OS/releases">Releases</a>
</div>

**ASTITVA OS** is a professional-grade, living, self-aware system Copilot and autonomous Agent OS built exclusively for rooted Android devices. Running directly within the Android ecosystem, it coordinates system interaction, perception, and reasoning using a decoupled vision-action loop.

---

### 👑 Project Details & Core Credits
- **Architect & Developer:** Vicky  
- **Co-developer & Maintainer:** [@sitaraladkaa](https://github.com/sitaraladkaa) ([Instagram Profile](https://www.instagram.com/sitaraladkaa?igsh=MWVoOTJtOWV4dTU4dQ==))
- **Website:** [starboyffx-byte.github.io/ASTITVA-OS](https://starboyffx-byte.github.io/ASTITVA-OS/)
- **Precompiled Release:** [🚀 Download astitva_os_v1.apk (v1.0.0)](https://github.com/starboyffx-byte/ASTITVA-OS/releases/latest/download/astitva_os_v1.apk)

---

## 🤖 What is ASTITVA OS?

**ASTITVA OS** (also written **Astitva OS**) is an Android AI agent and system Copilot for rooted phones and tablets. It combines three layers into one continuous loop:

1. **Perception** — screen captures through Android's MediaProjection API plus a structured accessibility node tree.
2. **Reasoning** — cloud LLMs (Gemini, Claude, OpenAI, DeepSeek, Groq, OpenRouter, SambaNova, Cerebras, GitHub Models) or fully offline GGUF vision-language models.
3. **Action** — root-level taps, long presses, swipes and text input through `su`, so the agent can operate apps that expose no automation API.

The project targets **Android 8.0+ (API level 26+)**, is written in **Kotlin**, and builds directly on-device in **Termux** without a desktop IDE. It is intended for developers and power users who want a local-first, inspectable Android automation agent rather than a cloud-only chatbot.

---


## 🌌 System Architecture Overview

ASTITVA operates on a continuous loop coordinating perception, reasoning, and output gesture triggers:

```mermaid
graph TD
    A[Brain State: Plan & Context] -->|"Request UI State"| B(AstitvaAccessibility)
    B -->|"Generates XML Tree"| C[Brain Input Pipeline]
    A -->|"Request Screen Capture"| D(VisionService)
    D -->|"Buffer Output: astitva_live_buffer.jpg"| C
    C -->|"AI Brain Reasoning"| E{Determine Action}
    E -->|"Execute Tap/Swipe/Type"| F(RootMotor su)
    F -->|"Hardware Action"| G[Android UI Update]
    G -->|"Debounced System Event"| B
```


## 🎥 Video Demonstration (Proof of Concept)

Below is a demonstration showing **ASTITVA OS** operating live, reading the Android screen layout, and executing automation flows:

<div align="center">
  <video src="https://github.com/starboyffx-byte/ASTITVA-OS/raw/main/media/video/astitva_ui_recording.mp4" controls="controls" width="100%" style="max-width: 600px;"></video>
</div>

> [!NOTE]
> If your Markdown viewer does not render the video player above, you can directly open or download the recording file from the repository path:  
> 📂 **[astitva_ui_recording.mp4](media/video/astitva_ui_recording.mp4)**


---

## 🛠 Complete Installation & Provisioning Guide

To run ASTITVA OS, your device must be **rooted** (with `su` binary installed and accessible to Termux) and have Android OS 8.0 (API level 26) or higher.

### Step 1: Clone the Repository & Setup Environment
Ensure that you have Git, Python, and the Android compiler toolchain installed in your Termux environment:
```bash
git clone https://github.com/starboyffx-byte/ASTITVA-OS.git
cd astitva
```

### Step 2: Build the APK from Source
We provide a crash-proof shell script `build_v2.sh` to compile ASTITVA directly on your Android device using Termux:
```bash
chmod +x build_v2.sh
./build_v2.sh
```
*This script will compile resources, link assets, invoke `kotlinc` with bundled Kotlin/TFLite libraries, run `d8` to dex the bytecode, zipalign the final file, generate a keystore, and sign the APK.*

### Step 3: Run the Automatic Provisioning Script
Once compiled, run the installation script using root privileges to automate system configuration and bypass permission dialogues:
```bash
chmod +x run_setup.sh
./run_setup.sh
```

**What the setup script does automatically:**
1. Installs the signed APK using `pm install -r -d`.
2. Automatically grants all critical runtime permissions (Camera, GPS Location, Call, SMS, Storage, Notifications).
3. Configures system AppOps to allow Drawing Over Other Apps (`SYSTEM_ALERT_WINDOW`) and `MANAGE_EXTERNAL_STORAGE`.
4. Registers and turns on ASTITVA's debounced Accessibility Service.
5. Configures ASTITVA as your Android device's Default System Voice Assistant.

---

## 🧠 Core Features & Subsystem Architecture

### 1. Perception Loop (Eyes)
- **Vision Pipeline (`VisionService.kt`):** Continually records the device display using Android's foreground MediaProjection API. Downsamples captures to a 16x16 matrix to compare state changes; if the screen state is unchanged by 98.5% or more, it skips disk writing to save battery. Writes stable frames to `/sdcard/astitva_live_buffer.jpg` for AI consumption.
- **Accessibility Parser (`AstitvaAccessibility.kt`):** Debounces UI events to build a clean XML node tree of active window widgets, extracting labels, IDs, coordinates, and action vectors:
  ```xml
  <node class="Button" text="Search" id="com.android:id/btn" bounds="[100,200][300,300]" clickable="true" />
  ```

### 2. Motor Execution (Hands)
- **RootMotor (`RootMotor.kt`):** Interacts directly with the device's hardware screen. Bypasses sandbox constraints by writing gesture sequences to a superuser `su` pipe:
  - `tap(x, y)`: Mimics micro-second hardware click gestures.
  - `longTap(x, y)`: Emulates presses.
  - `typeText(text)`: Formats strings (replacing space delimiters with URL-safe codes to prevent shell parsing crashes) and inputs them into selected inputs.
  - `swipe(x1, y1, x2, y2, duration)`: Implements list scrolling, gesture navigation, and notifications expansion.

### 3. Cognition & Memory (Brain)
- **Memory Database (`MemoryCore.kt`):** Incorporates SQLite FTS5 (Full-Text Search) to index long-term context facts and conversational message chains. Falls back to SQLite `LIKE` matching if compiler indices fail.
- **Brain Engine (`BrainManager.kt`):** Routes user prompts dynamically. Supports cloud LLM providers (Gemini, Claude, OpenAI, DeepSeek, Groq, OpenRouter, SambaNova, Cerebras, GitHub Models) and lists offline local GGUF models stored inside `/sdcard/AstitvaModels`.
- **API Key Security (`SecurityUtils.kt`):** Safeguards private API keys using hardware-backed key generation inside the **Android Keystore System**. Credentials are encrypted using `AES/GCM/NoPadding` with a 12-byte random initialization vector before saving to disk.

---

## 🖼 Screenshots

The following screenshots demonstrate ASTITVA OS's visual overlay HUD, active logs, live assistant configurations, and holographic Orb:

| **Holographic Orb Overlay** | **Main Automation Control Panel** |
|:---:|:---:|
| ![Holographic Orb Overlay](media/screenshots/Screenshot_2026-06-25-21-37-26-51_f948e77bb88eda248236c52d6a454a83.jpg) | ![Main Panel](media/screenshots/Screenshot_2026-06-25-21-37-29-67_f948e77bb88eda248236c52d6a454a83.jpg) |

| **Voice Assistant Session** | **Permission & Services Status** |
|:---:|:---:|
| ![Voice Assistant](media/screenshots/Screenshot_2026-06-25-21-37-37-49_f948e77bb88eda248236c52d6a454a83.jpg) | ![Services Status](media/screenshots/Screenshot_2026-06-25-21-37-41-96_f948e77bb88eda248236c52d6a454a83.jpg) |

| **Autonomous Agent Controls** | **Local GGUF VLM Config** |
|:---:|:---:|
| ![Autonomous Controls](media/screenshots/Screenshot_2026-06-25-21-37-47-46_f948e77bb88eda248236c52d6a454a83.jpg) | ![GGUF Config](media/screenshots/Screenshot_2026-06-25-21-37-52-48_f948e77bb88eda248236c52d6a454a83.jpg) |

| **Memory Database Log Viewer** | **Security & Keys Setup** |
|:---:|:---:|
| ![Memory Database](media/screenshots/Screenshot_2026-06-25-21-38-02-77_f948e77bb88eda248236c52d6a454a83.jpg) | ![Security & Keys](media/screenshots/Screenshot_2026-06-25-21-38-08-90_f948e77bb88eda248236c52d6a454a83.jpg) |

| **IRL Vision Analysis Feed** | **Active System Logs View** |
|:---:|:---:|
| ![IRL Vision](media/screenshots/Screenshot_2026-06-25-21-38-13-48_f948e77bb88eda248236c52d6a454a83.jpg) | ![System Logs](media/screenshots/Screenshot_2026-06-25-21-38-18-19_f948e77bb88eda248236c52d6a454a83.jpg) |

📱 **[View the full screenshot gallery on the ASTITVA OS website →](https://starboyffx-byte.github.io/ASTITVA-OS/#screenshots)**

---

## ❓ FAQ

### What is ASTITVA OS?
ASTITVA OS is an AI agent OS and system Copilot for rooted Android. It perceives the screen through MediaProjection and Android accessibility, reasons with a cloud or local LLM, and executes taps, swipes and text input through root.

### Does ASTITVA OS require root?
Yes. It requires a rooted device with the `su` binary available to Termux. Root is used for gesture injection and for the automated provisioning script.

### Can ASTITVA OS run offline?
Yes. Local GGUF vision-language models can be placed in `/sdcard/AstitvaModels` and run entirely on-device, without a cloud API key.

### Which Android versions are supported?
Android 8.0 (API level 26) and newer.

### How do I install ASTITVA OS?
Download `astitva_os_v1.apk` from [GitHub Releases](https://github.com/starboyffx-byte/ASTITVA-OS/releases/latest), or clone the repository and run `build_v2.sh` in Termux followed by `run_setup.sh` with root.

---

## 🔒 License & Copyright (Confidential & Protected)

Copyright © 2026 Vicky. All Rights Reserved.

This software and its binary packages are **strictly proprietary**. 
- **No copying, cloning, or distribution** of this codebase is permitted without direct written permission from Vicky.
- Any unauthorized commercial usage, public distribution, or modification of the software is subject to legal action under intellectual property law.

---
**Developed by Vicky**  
*Co-engineered by [sitaraladkaa](https://github.com/sitaraladkaa) ([Instagram](https://www.instagram.com/sitaraladkaa?igsh=MWVoOTJtOWV4dTU4dQ==))*

