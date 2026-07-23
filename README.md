# 📋 PasteIt — Cross-Platform Real-Time Clipboard Sync System

> **Private Reference Manual & Technical Documentation**  
> *A high-performance, seamless two-way clipboard synchronization solution connecting Android mobile devices and PC workstations over local Wi-Fi networks.*

---

## 📑 Table of Contents

- [🚀 Project Overview](#-project-overview)
- [🛠️ Tech Stack & Architecture](#️-tech-stack--architecture)
- [⚡ Core Features & Highlights](#-core-features--highlights)
- [📡 How Synchronization Works](#-how-synchronization-works)
- [⚙️ System Requirements & Setup](#️-system-requirements--setup)
- [🧪 Testing & Quality Assurance](#-testing--quality-assurance)
- [🔮 Future Roadmap & Enhancements](#-future-roadmap--enhancements)
- [📄 Project Maintenance](#-project-maintenance)

---

## 🚀 Project Overview

**PasteIt** eliminates friction when sharing text, links, code snippets, and credentials between your PC workstation and Android phone. Designed with privacy, speed, and modern UI aesthetics in mind, PasteIt operates entirely over your private Wi-Fi network without relying on third-party cloud infrastructure.

### 🌟 Key Characteristics
- **⚡ Sub-100ms Latency**: Near-instantaneous text transmission between PC and phone.
- **🔄 True Two-Way Sync**: Send clips from Phone to PC or PC to Phone effortlessly.
- **🔒 Local Network Security**: Data remains strictly within your local Wi-Fi environment.
- **🎨 Premium UI/UX**: Built with Jetpack Compose, Material 3, glassmorphism card layouts, and dynamic status badges.
- **🧠 Intelligent Subnet Auto-Discovery**: Clean URL syntax (`http://pasteit/5000`) automatically resolves PC server IP dynamically across changing Wi-Fi networks.

---

## 🛠️ Tech Stack & Architecture

### 📱 Android Application Stack
- **Language**: Kotlin 1.9+
- **UI Framework**: Jetpack Compose with Material Design 3
- **Architecture**: MVVM (Model-View-ViewModel) + Repository Pattern
- **Dependency Injection**: Dagger Hilt
- **Local Persistence**: Room Database (`ClipboardDatabase`, `ClipboardDao`)
- **Asynchronous Execution**: Kotlin Coroutines & `StateFlow`
- **Network Client**: OkHttp 4
- **Embedded Web Receiver**: NanoHTTPD HTTP Server (`Port 5555`)
- **Logging**: Timber

### 🖥️ PC Server Stack
- **Language**: Python 3.10+
- **Web Framework**: Flask
- **CORS Management**: Flask-CORS
- **Process & System Tray**: Tkinter / PySystray support
- **Web Dashboard**: Vanilla HTML5, CSS3, ES6 JavaScript

---

## ⚡ Core Features & Highlights

### 1. 📱 Modern Android Client Interface
- **Home Screen**:
  - Direct text composition and send card with **Paste** & **Send** buttons.
  - **Target Server Configuration** card with live address switcher, format normalizer, and **Save & Test Ping** status check.
  - Recent Clipboard History feed with Pin, Copy, and Delete actions.
- **History Screen**:
  - Filter clips by **ALL**, **SENT 📤**, or **RECEIVED 📥**.
  - Search history filter.
  - Pin items to top of history feed.
- **Settings Screen**:
  - Embedded Phone Receiver toggle and live status indicator (`http://pasteit/5555/`).
  - Auto-Sync toggle switch.
  - Security token and device pairing preferences.

### 2. 💻 PC Web Dashboard (`http://pasteit/5000`)
- **Categorized Feeds**: Separate **SENT ITEMS 📤** and **RECEIVED ITEMS 📥** panels.
- **Universal Copy Button**: Bulletproof clipboard copying supporting multiline text, special characters, and quotes across all desktop browsers.
- **One-Click Send & Clear**: Instant text submission to Android device and 100-item memory management.
- **Auto-Refresh**: Live updates using polling and direct push triggers.

---

## 📡 How Synchronization Works

```mermaid
sequenceDiagram
    participant PC as 💻 PC Web Browser
    participant PC_Server as 🖥️ Flask PC Server (Port 5000)
    participant Phone_Server as 📱 NanoHTTPD Phone Receiver (Port 5555)
    participant App as 📱 Android App (Room DB)

    rect rgb(240, 245, 255)
        note over PC, App: Direction 1: Phone -> PC
        App->>PC_Server: POST /clipboard {text, direction: "SENT"}
        PC_Server-->>PC: Updates Web Dashboard Feed
    end

    rect rgb(255, 245, 240)
        note over PC, App: Direction 2: PC -> Phone
        PC->>PC_Server: POST /clipboard {text}
        PC_Server->>Phone_Server: POST http://<Phone_IP>:5555/clipboard
        Phone_Server->>App: Insert into Room DB (direction: "RECEIVED")
        App-->>App: UI StateFlow Updates Live
    end
```

### 🧠 Dynamic IP & Subnet Auto-Discovery (`http://pasteit/5000`)
1. When configuring server address as `http://pasteit/5000`, `5000`, or `http://pasteit/5555`:
   - Port `5555` maps directly to local phone receiver `127.0.0.1:5555`.
   - Port `5000` triggers parallel coroutine IP probing across local Wi-Fi subnet (`127.0.0.1`, `192.168.1.13`, `192.168.1.10`, etc.).
2. The active PC IP address is discovered in **~100ms** and cached for subsequent requests.
3. Changing the server address immediately cancels existing background sync tasks, clears discovery cache, and activates the new target live.

---

## ⚙️ System Requirements & Setup

### 📋 Prerequisites
- **Android Device**: Android 8.0 (API Level 26) or higher connected to Wi-Fi.
- **PC Environment**: Windows 10/11, macOS, or Linux connected to the same Wi-Fi network.
- **Python Runtime**: Python 3.8+ installed on PC.
- **Android SDK**: Android Studio Jellyfish or command-line tools with Gradle 8.5+.

---

### 💻 1. Launching PC Server

Run the Python Flask server from the repository root:

```bash
# Install Python dependencies (Flask, Flask-CORS)
pip install flask flask-cors

# Start the PasteIt PC Server
python clipboard_server.py
```

The server binds to port `5000` on all network interfaces (`0.0.0.0:5000`).  
Access the web dashboard in any PC browser at: `http://localhost:5000` or `http://pasteit/5000`.

---

### 📱 2. Building & Deploying Android App

Build and install the Android app using Gradle:

```bash
# Build and install Debug APK on connected device/emulator
./gradlew.bat installdebug

# Alternatively, build Release APK
./gradlew.bat assembleRelease
```

---

### 🌐 3. Connecting App to PC Server
1. Ensure both PC and Phone are connected to the same Wi-Fi network.
2. Open the **PasteIt** app on your Android device.
3. In **Target Server Configuration**, type `http://pasteit/5000` (or `5000`) and tap **Save & Test Ping**.
4. The status badge will turn **Connected** (Green).

---

## 🧪 Testing & Quality Assurance

PasteIt includes an automated 20-point verification test suite (`run_20_tests.py`) covering network latency, CORS security, database persistence, and end-to-end bidirectional synchronization.

### Running Test Suite

```bash
python run_20_tests.py
```

```text
==========================================
RESULTS: 20/20 PASSED, 0/20 FAILED
==========================================
Test #01 [PASS]: PC Server GET /ping
Test #02 [PASS]: PC Server Web Dashboard
Test #03 [PASS]: PC Server POST /clipboard
Test #04 [PASS]: PC Server GET /history
Test #05 [PASS]: 100-Item Memory Limit
Test #06 [PASS]: PC Clear History
Test #07 [PASS]: Phone Embedded Server GET /ping
Test #08 [PASS]: Phone Web Receiver Dashboard
Test #09 [PASS]: Phone GET /history
Test #10 [PASS]: Phone POST /clipboard
Test #11 [PASS]: Room DB Persistence
Test #12 [PASS]: Special Characters & Multiline Text Handling
Test #13 [PASS]: CORS Preflight Handshake
Test #14 [PASS]: PC Server Target Receive Test
Test #15 [PASS]: Phone CORS Headers
Test #16 [PASS]: PC CORS Headers
Test #17 [PASS]: Fast Timeout handling
Test #18 [PASS]: Multiple Rapid Submissions
Test #19 [PASS]: End-to-End Phone -> PC Sync
Test #20 [PASS]: End-to-End PC Browser -> Phone Sync
==========================================
```

---

## 🔮 Future Roadmap & Enhancements

To upgrade PasteIt into an enterprise-grade utility, the following features are planned for future phases:

### 🛡️ 1. Security & Privacy
- **End-to-End Encryption (E2EE)**: AES-256-GCM encryption for all clipboard payloads using a shared secret key/passphrase.
- **TLS/HTTPS Support**: Local self-signed SSL certificate generator for secure HTTPS communication across local subnet.

### ⚡ 2. Real-Time Protocol Upgrades
- **WebSocket / Server-Sent Events (SSE)**: Replace 2-second HTTP background polling with persistent WebSockets or SSE for zero-latency instant push updates.
- **mDNS / NSD (Network Service Discovery)**: Implement Android `NsdManager` and Python `zeroconf` for automatic local network service discovery (`pasteit.local`).

### 📱 3. Advanced Android UX Integration
- **Quick Settings Tile**: One-tap quick tile in Android notification shade to send active clipboard contents instantly.
- **Floating Overlay Bubble**: Optional chat-head style bubble for instant copying/pasting anywhere in system.
- **Native Android System Clipboard Listener**: Automatically push copied text to target server in background without opening app (configurable).

### 📁 4. Media & File Sharing
- **Image & Screenshot Sync**: Support sharing images, screenshots, and files up to 50MB between phone and PC.
- **Rich Text / HTML Formatting**: Preserve rich text styling and hyperlinks when transferring clips.

---
## 📅 Recent Updates (2026-07-22)
- Fixed UI label cutoff for **Target PC Server Address** on Home Screen, ensuring full visibility.
- Updated server configuration handling: changing target port now instantly switches connection and prompts for PIN verification.
- Clipboard history now displays new items at the top and auto‑scrolls to the latest entry.
- Adjusted list rendering for larger readable fonts on new items.
- Minor UI polish for Settings Screen and improved connection status badge.

## 📄 Project Maintenance

- **Author**: Afaan
- **Project Type**: Private Personal Workspace Utility
- **Architecture Standard**: Modern Android Clean Architecture + Lightweight Python Microservice
