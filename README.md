🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote Quick

### Remote help in one minute, without installation.

*Download, start, pass on GLX ID and password, done. GLX Remote Quick is free and leaves nothing behind on the PC.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Free-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-remote-quick/)

---

## 📖 About GLX Remote Quick

### Help in one minute

Sometimes it just has to be quick. GLX Remote Quick is a single file that you start without installing. You see your GLX ID and a password right away. Give both to the person who wants to help, click Allow, and they can see and control your screen.

### A new password for every session

GLX Remote Quick creates a new password at every start and after every session. Once the help is over, the old password is no longer valid. When you close the program, nothing keeps running in the background.

### Everything important included

With GLX Remote Quick too, an info window shows who is connected and for how long. You can chat, talk to your helper via your microphone, send files and screenshots and end the connection at any time.

### Perfect for customers and spontaneous help

Just send the download link. The other person does not have to set anything up and needs no administrator rights to install. For people you help more often, GLX Remote Client is the better choice because it is always ready and keeps its password.

### Connection in the network and over the internet

In the same network, for example at home or in the office, help works directly from PC to PC.

Over the internet, when your helper is somewhere else, the connection runs through the GLX server.

GLX Remote Quick reports new versions itself and then opens the download page.

---

## 📸 Overview & Screenshots

### 1️⃣ Main window

<p align="center"><img src="screenshots/01.png" alt="Main window" width="850"></p>

### 2️⃣ View 2

<p align="center"><img src="screenshots/02.png" alt="View 2" width="850"></p>

### 3️⃣ View 3

<p align="center"><img src="screenshots/03.png" alt="View 3" width="850"></p>

### 4️⃣ View 4

<p align="center"><img src="screenshots/04.png" alt="View 4" width="850"></p>

---

## ✨ Features

- 🚀 **No installation:** One file, start it and go. Works from any folder or USB stick, no admin rights needed.
- 🧩 **Help in one minute:** GLX ID and password appear right away. Pass them on, click Allow, done.
- ⚙️ **New password every session:** A fresh password is created at every start and after every session, so old passwords never work again.
- 🔒 **Leaves nothing behind:** When you close it, nothing keeps running in the background and nothing stays installed.
- 📂 **Info window:** Shows who is connected and for how long, with a disconnect button always at hand.
- ⚡ **Chat and voice:** Write or talk to your helper over your microphone during the session.
- 🎨 **Files and screenshots:** Send files and screenshots to your helper with one click.
- 🌍 **Local network and internet:** Direct in the same network, encrypted through the GLX server over the internet.
- 🛠️ **Perfect for customers:** Just send the download link. For people you help often, GLX Remote Client is the permanent alternative.
- 📊 **Free, 12 designs:** No cost, no ads, German and English, reports new versions by itself.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🔗 Who controls, who receives

Control always comes from **GLX Remote Windows**. All other programs in the group are receivers: they show a GLX ID and a password, ask before every connection and can then be viewed and operated.

```mermaid
flowchart LR
    W["🖥️ GLX Remote Windows<br/>(helper)"]
    W -- controls --> W2["🖥️ GLX Remote Windows<br/>on another PC"]
    W -- controls --> C["💻 GLX Remote Client<br/>(installed)"]
    W -- controls --> Q["⚡ GLX Remote Quick<br/>(no installation)"]
    W -- controls --> A["📱 GLX Remote Android<br/>(phone, tablet)"]
    W -- controls --> T["📺 GLX Remote TV<br/>(Android TV, Google TV, Fire TV)"]
    G(["🌐 GLX server<br/>GLX Remote relay"]) -. relays over the internet .- W
```

| Program | Device | Role |
|---|---|---|
| **GLX Remote Windows** | Windows 10 and 11 | **Controls** other devices and can also receive help |
| **GLX Remote Client** | Windows | **Receives**, installed once, waits in the notification area |
| **GLX Remote Quick** | Windows, a single EXE | **Receives**, no installation, new password for every session |
| **GLX Remote Android** | Android phones and tablets from Android 6 | **Receives**, picture and chat, control via accessibility service |
| **GLX Remote Android TV** (app "GLX Remote TV") | Android TV, Google TV, Fire TV from Android 6 | **Receives**, with a remote control in the helper's session window |
| GLX server (GLX Remote relay) | Server | Brokers connections over the internet and only passes on the end-to-end encrypted data |

- On the same network devices connect **directly**, over the internet through the **GLX server**.
- GLX Remote Windows and GLX Remote Client can also be linked to a **GLX Cloud**. Cloud administrators then control the PC right in the web browser (for example in GLX Browser, Chrome, Edge or Firefox).
- The installed version and Quick share the same GLX ID on a PC. When the installed version starts, it closes a running Quick. When Quick starts while the installed version is running, it brings that window to the front and closes itself.

### ⚡ How help works with Quick

1. Start the EXE, no installation and no admin rights.
2. GLX ID (9 digits) and password for this session (6 characters) are shown large in the window, each with a copy button.
3. The helper enters both in GLX Remote Windows.
4. Connection request with the helper's name and address: Allow or Decline (declined automatically after 60 seconds).
5. After the session Quick creates a new password right away, the old one no longer works.

- The password is also new on **every start**, and "New password" works by hand at any time.
- Switch "Allow remote access to this PC" and status bar (ready, connected to the GLX server or home network only, GLX ID and PC name).
- When you close Quick, nothing keeps running in the background: no service, no autostart, no fixed password.
- Received files go to Downloads\GLX Remote, screenshots to Documents\GLX Remote\Screenshots.

### 🪪 Info window during the help session

While someone is connected, a separate window in the middle of the screen shows:

| Field | Content |
|---|---|
| Helper | Name the helper set in GLX Remote Windows |
| Windows account, PC name, GLX ID, address | who is connecting and from where |
| Since, duration | start time and running clock |
| Access | "Allowed by you" or "Unattended (fixed password)" |

Buttons at the top: **Chat** (with a counter for unread messages), **microphone on/off** (with level meter, glows when the helper is talking), **Send file**, **Send screenshot** (snip with arrows, boxes, highlighter, pen and text) and **Disconnect**. The X only sends the window to the taskbar, the session keeps running.

### 🔐 Connection and security

- **GLX ID** with 9 digits (e.g. 123 456 789), stays the same on the device.
- **Password** with 6 characters from letters and digits without look-alikes (no 0/O, 1/l/i).
- Every connection needs GLX ID and password, then **confirmation** on the device (the request expires after 60 seconds).
- After **5 wrong passwords** further attempts are blocked for **5 minutes**.
- **End-to-end encryption:** ECDH P-256 key exchange, a separate AES-GCM key for each direction. The password proof (HMAC-SHA256) is bound to the key exchange, so nobody can get in between, not even the GLX server.
- The connection to the GLX server additionally uses TLS.
- **Home network:** search for the GLX ID by broadcast (UDP port 47811), direct connection over TCP port 47810. Alternatively enter the IP address.

### ⚙️ Settings

| Page | Content |
|---|---|
| General | 12 designs, language German or English, back up and restore settings as ZIP |
| Updates | Check for updates, check automatically: off, 10 min, 30 min, 1 h, 6 h or daily; for a new version "Download" opens the download page |

**12 designs:** GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silbermuschel, High contrast

### ⚖️ The three Windows programs compared

| | GLX Remote Windows | GLX Remote Client | GLX Remote Quick |
|---|:---:|:---:|:---:|
| Control other devices | ✅ | – | – |
| Receive help (share this PC) | ✅ | ✅ | ✅ |
| Installation | Setup | Setup | none, one EXE |
| Password | stays until you click "New password" | stays until you click "New password" | new on every start and after every session |
| Access without confirmation (fixed password) | ✅ | ✅ | – |
| Start with Windows, wait in the notification area | ✅ | ✅ | – |
| Service for admin prompts and lock screen | ✅ | ✅ | – |
| Link with the GLX Cloud | ✅ | ✅ | – |
| Choose the folder for received files | ✅ | ✅ | – (Downloads\GLX Remote) |
| Info window with chat, microphone, send file and screenshot | ✅ | ✅ | ✅ |
| My devices, session window, snip tool | ✅ | – | – |
| Back up and restore settings (ZIP) | ✅ | ✅ | ✅ |
| Updates | download, verify and start setup | download, verify and start setup | opens the download page |
| Licence | 14-day trial, then GLX token | free | free |
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 (included in current Windows versions)

---

## 🧪 Trial & License

Free of charge. The helper needs GLX Remote Windows.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-quick/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Remote Quick belongs to these GLX program groups:

**GLX Remote** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – remote support for Windows PCs, Android phones and Android TV
- [GLX Remote Client](https://github.com/Dreamdancer100/GLX-Remote-Client) – free receiver for remote help on Windows
- [GLX macOS Remote Basis](https://github.com/Dreamdancer100/GLX-Remote-macOS) – remote support from your Mac
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Remote Android](https://github.com/Dreamdancer100/GLX-Remote-Android) – free remote help for Android phones and tablets
- [GLX Remote Android TV](https://github.com/Dreamdancer100/GLX-Remote-Android-TV) – free remote help for Android TV and Google TV

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
