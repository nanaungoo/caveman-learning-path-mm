# Chapter 02: Installation & Setup — Install လုပ်ခြင်း

> **Estimated Time:** 10 minutes | **Prerequisites:** Node.js ≥18, Chapter 01

---

## Core Concepts

### Installation Methods

Caveman ကို install လုပ်ရန် နည်းလမ်း ၂ ခု ရှိပါသည်:

1. **One-liner install** — agent အားလုံးအတွက် automatic detect နှင့် install
2. **Per-agent install** — agent တစ်ခုချင်းစီအတွက် manual install

### One-liner Install ဘယ်လို အလုပ်လုပ်သလဲ

Install script သည်:
- Machine ပေါ်မှာရှိတဲ့ supported agent အားလုံးကို **auto-detect** လုပ်ပါသည်
- Agent တစ်ခုချင်းစီရဲ့ **native install path** ကို run ပေးပါသည်
- Claude Code hooks နှင့် statusline badge ကို wire လုပ်ပေးပါသည်
- မရှိတဲ့ agents များကို **skip** လုပ်ပေးပါသည်
- **Safe to re-run** — ထပ်ခါထပ်ခါ run လို့ရပါသည်

---

## Hands-on Practice

### Step 1: Prerequisites စစ်ဆေးခြင်း

```bash
node --version
# v18.x.x သို့မဟုတ် အထက် ဖြစ်ရပါမည်
```

### Step 2: One-liner Install

**macOS / Linux / WSL / Git Bash:**
```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash
```

**Windows (PowerShell 5.1+):**
```powershell
irm https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.ps1 | iex
```

### Step 3: Dry Run (Optional)

Install မလုပ်ခင် ဘာတွေ run မလဲ ကြည့်လိုပါက:

```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --dry-run
```

### Step 4: Verify Installation

```bash
# Claude Code ထဲမှာ
claude
/caveman
# "talk like caveman" ဟုလည်း ပြောနိုင်ပါသည်
```

---

## Pitfalls & Troubleshooting

**Problem:** `Node ≥18 required` error တက်တယ်
**Fix:** Node.js 18+ install လုပ်ပါ။ [nodejs.org](https://nodejs.org) မှ download လုပ်ပါ။

**Problem:** Install script က agent ကို ရှာမတွေ့ဘူး
**Fix:** Agent ကို အရင် install လုပ်ပြီးမှ caveman install ပြန်လုပ်ပါ။ `--dry-run` ဖြင့် ဘယ် agents တွေ detect လုပ်တယ် ကြည့်ပါ။

**Problem:** curl | bash ကို မယုံဘူး
**Fix:** Script ကို download လုပ်ပြီး review လုပ်ပါ:
```bash
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh -o install.sh
# Review install.sh
bash install.sh
```

---

## Active Recall Quiz

**Q1: Caveman install လုပ်ရန် Node.js ဘယ် version လိုသလဲ?**
A: Node.js version 18 သို့မဟုတ် အထက် လိုအပ်ပါသည်။

**Q2: Install မလုပ်ခင် ဘာတွေ run မလဲ ကြည့်ချင်ရင် ဘယ် flag သုံးရမလဲ?**
A: `--dry-run` flag ကို သုံးပါ။

**Q3: Caveman ကို uninstall လုပ်ချင်ရင် ဘယ်လိုလုပ်ရမလဲ?**
A: Install script ကို `--uninstall` flag ဖြင့် run ပါ။

---

**Previous:** [[Chapter-01-what-is-caveman]] | **Next:** [[Chapter-03-basic-commands]]
