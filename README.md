# Reverse Shell Lab — Educational (Isolated VM Only)

⚠️ **DISCLAIMER**

This project is a **university lab exercise** demonstrating how reverse
shells work in an **isolated Virtual Machine environment**. It is NOT
intended for use against real systems. Using it against systems you do
not own is **illegal** and unethical.

---

## 📋 Overview

| File | Description |
|------|-------------|
| `listener_edu.py` | Server (runs on host machine) |
| `backdoor_edu.py` | Client (runs inside the VM) |
| Communication | Length-prefixed JSON over TCP |
| File transfer | Base64-encoded |

---

## 🎯 What This Lab Demonstrates

1. **TCP socket programming** — client/server connection
2. **Message framing** — 4-byte length prefix to avoid partial reads
3. **`subprocess` execution** — running shell commands
4. **Base64 file transfer** — upload/download files
5. **Directory navigation** — changing working directory

---

## 🛡️ Safety Measures

- ✅ Client defaults to `127.0.0.1` (no hardcoded real IPs)
- ✅ Host/port read from **environment variables**
- ✅ No persistence, no evasion, no obfuscation
- ✅ Intended network: **Host-Only adapter** between host and VM
- ✅ Only tested against a local VM

---

## ⚙️ Requirements

- Python 3.8+
- VirtualBox or VMware with **Host-Only network**
- A Linux VM (Kali / Ubuntu)

---

## 🚀 Setup & Usage

### Step 1 — Configure Host-Only Network

- **VirtualBox:** VM Settings → Network → Adapter 1 → **Host-Only Adapter**
- **VMware:** VM Settings → Network Adapter → **Host-only**

> ⚠️ Do NOT use Bridged mode.

### Step 2 — Find Host's Host-Only IP

**Windows:**
```cmd
ipconfig
