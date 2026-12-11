
# 🧠 AutoAdminHunter v3.1

### **Thinker Edition** — Reasoning-Driven Admin Panel Discovery & Security Assessment

*A fully offline, zero-dependency Python toolkit that **thinks before it acts**.*

[Features](#-features) • [Install](#-installation) • [Usage](#-usage) • [Build EXE](#-build-standalone-exe) • [How It Thinks](#-how-the-thinker-works) • [Legal](#%EF%B8%8F-legal-disclaimer)

</div>

---

## 📖 Overview

**AutoAdminHunter** is a **reasoning-driven** security assessment tool for finding, analyzing, and safely testing admin panels on web applications. Unlike blind fuzzers, it uses a **Thinker** core that:

- 🧠 **Scores** every discovered path instead of blindly accepting HTTP 200
- 👁 **Observes** server fingerprints, latency, WAF signals, and soft-404s
- ✔ **Decides** whether to continue, slow down, or abort — based on evidence
- 🛡 **Adapts** to rate-limits by auto-throttling threads & delays
- 🎯 **Only runs post-exploitation** when bypass confidence ≥ 50%

> ⚠️ **Authorized testing only.** Use on systems you own or have **written permission** to test.

---

## 📥 Installation

### Option 1 — Download the EXE (recommended)

1. Go to the [**Releases**](https://github.com/scitboss/Auto_Admin_Hunter/releases) page
2. Download the latest `Patch_My_PC_Home_Updater.exe`
3. Double-click to run — **no installation required** ✅

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔍 Discovery
- 40+ admin path templates
- **Weighted scoring** (not just 200 = hit)
- Soft-404 detection
- Login-form fingerprinting
- CMS auto-detection (WP / Joomla / Drupal)

### 🎯 Bypass
- Curated SQLi auth-bypass payloads
- Canonical default credentials
- Threaded brute-force with wordlist
- **Adaptive throttling** under WAF

</td>
<td width="50%" valign="top">

### 🧠 Thinker Core
- Reasoning log (`THINK / OBS / DECIDE`)
- Confidence scoring per phase
- Latency + WAF memory
- Auto-slowdown on 403/429/503
- Decision gating for risky steps

### 🎨 UI
- Beautiful ANSI dashboard
- Compact, fits **70–100 col** terminals
- Animated progress bars
- Windows-safe (double-click EXE OK)
- Color-coded log levels

</td>
</tr>
</table>

```
Clone & run
git clone https://github.com/scitboss/Auto_Admin_Hunter.git
cd Auto_Admin_Hunter
python Auto_Admin_Hunter.py
```

---

## 🚀 Installation

### 1️⃣ Requirements
- **Python 3.8+**
- **Windows / Linux / macOS**
- No external services —

### 2️⃣ Install dependencies

```bash
pip install colorama
