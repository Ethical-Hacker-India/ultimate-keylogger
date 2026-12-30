# 🎓 ULTIMATE KEYLOGGER v4.1

**Advanced Cybersecurity Research & Monitoring Framework**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Version](https://img.shields.io/badge/Version-4.1-green)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/License-Educational%20Use-red)

A Python-based security research toolkit for studying keyboard-event monitoring, endpoint telemetry, and defensive detection techniques in authorized environments.

---

## 📖 Overview

**ULTIMATE KEYLOGGER v4.1** is a modular Python framework built for cybersecurity researchers to understand endpoint activity monitoring and how defenders can detect it.

The framework focuses on transparent, permission-based monitoring and diagnostic testing in controlled environments.

Its architecture supports independent modules, multithreading, exception isolation, structured logging, and diagnostic reporting.

---

## ⚡ Features

| Module | Description |
|---|---|
| ⌨️ Keyboard Simulation | Simulated keyboard events for detection testing |
| 🪟 Window Context | Authorized application window metadata |
| 📸 Screenshots | User-triggered diagnostic screen capture |
| 🎥 Webcam Testing | Camera testing with explicit user permission |
| 📋 Clipboard Testing | Permission-based clipboard diagnostics |
| 💻 System Telemetry | Hostname, CPU, RAM and runtime statistics |
| 📡 Telegram Reporting | Remote diagnostic reporting through Telegram Bot API |
| 🧵 Multithreading | Independent, non-blocking worker threads |
| 🛡️ Error Isolation | Module-level exception handling |
| 📝 Logging | Structured application and diagnostic logging |

---

## 🧰 Tech Stack

```text
Python 3
├── pynput        → Keyboard-event simulation
├── OpenCV        → Webcam testing
├── Pillow        → Image processing
├── PyAutoGUI     → User-triggered screenshots
├── psutil        → System telemetry
├── pyperclip     → Clipboard diagnostics
├── requests      → Telegram Bot API integration
├── pywin32       → Windows application metadata
└── cryptography  → Security utilities
```

---

## 📁 Project Structure

```text
ultimate-keylogger/
│
├── keylogger_v4_1.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── modules/
│   ├── keyboard_simulator.py
│   ├── system_telemetry.py
│   ├── screenshot_test.py
│   ├── webcam_test.py
│   ├── clipboard_test.py
│   └── telegram_reporter.py
│
└── logs/
```

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/vishalparmar73847464-cpu/ultimate-keylogger.git
```

### 2. Enter the project directory

```bash
cd ultimate-keylogger
```

### 3. Create a virtual environment

**Windows PowerShell:**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 5. Start the application

```bash
python keylogger_v4_1.py
```

---

## ⚙️ Configuration

Create a `.env` file in the project directory.

Example:

```env
TELEGRAM_TOKEN=YOUR_BOT_TOKEN
CHAT_ID=YOUR_CHAT_ID
LOG_LEVEL=INFO
```

**Security recommendations:**

- Never publish real Telegram tokens.
- Never commit credentials to GitHub.
- Store secrets in environment variables.
- Restrict diagnostic reports to non-sensitive information.

---

## 📡 Telegram Reporting

The Telegram integration is designed for authorized diagnostic reporting.

Supported report types:

- Application startup status.
- System health information.
- CPU and memory statistics.
- Diagnostic error messages.
- Application shutdown status.

Private messages, passwords, authentication tokens, and personal clipboard contents must not be transmitted.

---

## 🧪 Research Focus

This project supports research into:

- 🖥️ Endpoint monitoring and activity-tracking concepts.
- ⌨️ Keyboard-event processing and detection.
- 📊 Process and system telemetry collection.
- 🎥 Multimedia API testing.
- 🧵 Concurrent programming and Python threading.
- 📡 Telegram Bot API integration.
- 🛡️ IOC extraction and detection engineering.
- 🔍 Keylogger behavior signatures and defensive analysis.

---

## 🛡️ Defensive Security Research

Potential research applications:

1. Endpoint Detection and Response (EDR).
2. Keyboard-hook detection concepts.
3. Suspicious process behavior.
4. Windows and Linux endpoint telemetry.
5. MITRE ATT&CK detection mapping.
6. Python application security.
7. Security event correlation.
8. Incident response.
9. IOC analysis.
10. Malware behavior detection.

---

## 🧪 Testing Environment

| Component | Recommendation |
|---|---|
| Operating System | Windows 10/11 or Linux |
| Python | 3.10–3.13 |
| RAM | 4 GB minimum |
| Network | Internet connection for Telegram reporting |
| Environment | Isolated virtual machine |
| Permissions | Explicit user authorization |

---

## 📌 Version History

### v4.1 — Current

- Improved modular architecture.
- Improved Telegram diagnostic integration.
- Improved keyboard-event simulation.
- Improved exception isolation.
- Improved worker-thread management.
- Improved screenshot testing.
- Improved webcam testing.
- Improved structured logging.
- Improved resource cleanup.

---

## ⚠️ Disclaimer

This project is intended strictly for authorized cybersecurity research, education, and controlled security testing.

Do not use this software to monitor, capture, or collect information from any system or user without explicit written authorization.

Unauthorized monitoring may be illegal under applicable laws.

The author assumes no responsibility for misuse of this project.

---

## 👨‍💻 Author

**Vishal Infosec**

Cybersecurity Research • Ethical Hacking • Security Tools

Website: https://vishalinfosec.in

GitHub: https://github.com/vishalparmar73847464-cpu

---

## ⭐ Support

If this project helps your security research:

- ⭐ Star the repository.
- 🍴 Fork the project.
- 🐛 Report bugs.
- 💡 Suggest improvements.
- 🤝 Contribute to defensive security research.

**Learn. Research. Secure.** 🔐
