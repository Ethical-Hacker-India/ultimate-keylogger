<div align="center">

# 🎓 ULTIMATE KEYLOGGER v4.1

**Advanced Cybersecurity Research & Monitoring Framework**

A Python-based security research toolkit for studying keyboard-event monitoring,
endpoint telemetry, and defensive detection techniques in **authorized environments**.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Version](https://img.shields.io/badge/Version-4.1-green)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/License-Educational%20Use-red)

</div>

---

## 📖 Overview

**ULTIMATE KEYLOGGER v4.1** is a modular Python framework built for cybersecurity
researchers to understand how endpoint activity monitoring works — and how
defenders can detect it. Each module runs independently in its own thread with
full exception isolation, making it a clean reference implementation for both
offensive research and blue-team analysis.

---

## ⚡ Features

| Module | Description |
|---|---|
| ⌨️ **Keyboard Monitoring** | Real-time keyboard event capture via `pynput` with improved key parsing (v4.1) |
| 🪟 **Window Context** | Associates captured events with the active window title |
| 📸 **Screenshots** | Periodic screen capture using `PyAutoGUI` + `Pillow` |
| 🎥 **Webcam Capture** | Camera capture module powered by OpenCV |
| 📋 **Clipboard Monitor** | Clipboard activity tracking via `pyperclip` |
| 💻 **System Telemetry** | Host, user, CPU, RAM and runtime stats via `psutil` |
| 📡 **Telegram Reporting** | Remote reporting through the Telegram Bot API with multipart media upload (v4.1) |
| 🧵 **Multithreading** | Independent, non-blocking monitoring threads |
| 🛡️ **Error Isolation** | Module-level exception handling — one failure never kills the engine |

---

## 🧰 Tech Stack

```text
```text
Python 3
├── pynput        → keyboard event hooks
├── OpenCV        → webcam capture
├── Pillow        → image processing
├── PyAutoGUI     → screenshot engine
├── Psutil        → system telemetry
├── Pyperclip     → clipboard access
├── Requests      → Telegram Bot API reporting
├── PyWin32       → window context (Windows)
└── Cryptography  → data handling utilities
📁 Project Structure
text



ultimate-keylogger/
│
├── keylogger_v4_1.py   # Main framework — all monitoring modules
├── requirements.txt    # Dependencies
├── .gitignore          # Secrets & artifacts excluded
└── README.md           # You are here
🚀 Installation
bash



# Clone the repository
git clone https://github.com/vishalparmar73847464-cpu/ultimate-keylogger.git
cd ultimate-keylogger

# Install dependencies
pip install -r requirements.txt
⚙️ Configuration
Telegram reporting is configured via placeholder variables in the source:

python



TELEGRAM_TOKEN = "PASTE_YOUR_BOT_TOKEN_HERE"
CHAT_ID        = "PASTE_YOUR_CHAT_ID_HERE"
🔒 Security Note: Never commit real API tokens, credentials, or secrets to a public repository. Use environment variables in production research setups.

🧪 Research Focus
This project is designed for studying:

🖥️ Endpoint monitoring & activity-tracking concepts
⌨️ Low-level keyboard-event handling in Python
📊 Process & system telemetry collection
🎥 Multimedia capture APIs (screen + camera)
🧵 Concurrent programming / Python threading patterns
📡 Telegram Bot API integration & multipart uploads
🛡️ Defensive analysis — IOC extraction, detection engineering & keylogger behavior signatures
📌 Version History
v4.1 (current)
✅ Improved Telegram Bot API integration
✅ Improved pynput key parsing & special-key handling
✅ Multipart media upload handling
✅ Module-level exception isolation
✅ Screenshot & webcam handling improvements
⚠️ Disclaimer
This project is intended strictly for authorized cybersecurity research, education, and controlled security testing.

Do NOT use this software to monitor, capture, or collect information from any system or user without explicit written authorization. Unauthorized monitoring may be illegal under applicable laws.

The author assumes no responsibility for misuse of this project.

👨‍💻 Author
Vishal Infosec Cybersecurity Research • Ethical Hacking • Security Tools

⭐ If this project helps your security research, consider starring the repository! ⭐Python 3
├── pynput        → keyboard event hooks
├── OpenCV        → webcam capture
├── Pillow        → image processing
├── PyAutoGUI     → screenshot engine
├── Psutil        → system telemetry
├── Pyperclip     → clipboard access
├── Requests      → Telegram Bot API reporting
├── PyWin32       → window context (Windows)
└── Cryptography  → data handling utilities
📁 Project Structure
text



ultimate-keylogger/
│
├── keylogger_v4_1.py   # Main framework — all monitoring modules
├── requirements.txt    # Dependencies
├── .gitignore          # Secrets & artifacts excluded
└── README.md           # You are here
🚀 Installation
bash



# Clone the repository
git clone https://github.com/vishalparmar73847464-cpu/ultimate-keylogger.git
cd ultimate-keylogger

# Install dependencies
pip install -r requirements.txt
⚙️ Configuration
Telegram reporting is configured via placeholder variables in the source:

python



TELEGRAM_TOKEN = "PASTE_YOUR_BOT_TOKEN_HERE"
CHAT_ID        = "PASTE_YOUR_CHAT_ID_HERE"
🔒 Security Note: Never commit real API tokens, credentials, or secrets to a public repository. Use environment variables in production research setups.

🧪 Research Focus
This project is designed for studying:

🖥️ Endpoint monitoring & activity-tracking concepts
⌨️ Low-level keyboard-event handling in Python
📊 Process & system telemetry collection
🎥 Multimedia capture APIs (screen + camera)
🧵 Concurrent programming / Python threading patterns
📡 Telegram Bot API integration & multipart uploads
🛡️ Defensive analysis — IOC extraction, detection engineering & keylogger behavior signatures
📌 Version History
v4.1 (current)
✅ Improved Telegram Bot API integration
✅ Improved pynput key parsing & special-key handling
✅ Multipart media upload handling
✅ Module-level exception isolation
✅ Screenshot & webcam handling improvements
⚠️ Disclaimer
This project is intended strictly for authorized cybersecurity research, education, and controlled security testing.

Do NOT use this software to monitor, capture, or collect information from any system or user without explicit written authorization. Unauthorized monitoring may be illegal under applicable laws.

The author assumes no responsibility for misuse of this project.

👨‍💻 Author
Vishal Infosec Cybersecurity Research • Ethical Hacking • Security Tools

⭐ If this project helps your security research, consider starring the repository! ⭐
