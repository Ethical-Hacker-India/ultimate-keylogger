# 🛡️ 403 Bypass

**403 Bypass & Web Reconnaissance Tool**

A Go-based security research tool that automates different techniques to bypass 40X access controls. CLI for Windows, Linux, and macOS, plus a web UI for iPhone and remote use.

## ⚡ Features

| Module | Description |
|---|---|
| 🔓 22 Bypass Techniques | Verbs, path-case, headers, endpaths, midpaths, double-encoding, unicode, HTTP versions, parser tricks, and more |
| 🌐 IP Spoofing Headers | `X-Forwarded-For`, `X-Real-IP`, `X-Originating-IP`, `X-Client-IP` |
| 🧩 Custom Headers | Repeatable `-H` flag for arbitrary headers |
| 🔀 Method Override | `X-HTTP-Method-Override` and raw HTTP techniques |
| 🕵️ Proxy Support | Route requests through Burp or any HTTP proxy |
| ⏱️ Rate-Limit Handling | Automatic halt on 429, retries with backoff |
| 📊 Output Formats | Table, JSON, JSONL, and file output |
| 📱 Web UI | Built-in server for iPhone / remote scanning |
| 🧵 Concurrency Control | Configurable max goroutines |
| 🎯 Auto-Calibration | Smart baseline comparison to filter noise |

## 🧰 Tech Stack

Go 1.24

├── cobra
├── viper
├── fatih/color
├── goccm
└── golang.org/x/term

## 📁 Project Structure
