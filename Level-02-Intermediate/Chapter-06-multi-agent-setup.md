# Chapter 06: Multi-Agent Setup — Agent အမျိုးမျိုး Setup လုပ်ခြင်း

> **Estimated Time:** 35 minutes | **Prerequisites:** Chapters 01-05

---

## Core Concepts

### Supported Agents

Caveman သည် agent 30+ ကျော်ကို support ပြုလုပ်ပါသည်:

#### Auto-Activate Agents (Session တိုင်း automatic)
- **Claude Code** — Plugin + hooks
- **Codex CLI** — Skills
- **Gemini CLI** — Extensions

#### Per-Session Trigger Agents
- **Cursor** — Skills + rule files
- **Windsurf** — Skills + rule files
- **Cline** — Skills + rule files
- **GitHub Copilot** — Repo-wide instructions

#### Manual Trigger Agents
- Continue, Kilo Code, Roo Code, Augment Code, Aider Desk, Sourcegraph Amp, IBM Bob, Crush, Devin, Droid, ForgeCode, Block Goose, iFlow CLI, Kiro CLI, Mistral Vibe, OpenHands, Qwen Code, Atlassian Rovo Dev, Tabnine CLI, Trae, Warp, Replit Agent, JetBrains Junie, Qoder, Google Antigravity

### Per-Agent Install

| Agent | Command |
|---|---|
| Claude Code | `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman` |
| Gemini CLI | `gemini extensions install https://github.com/JuliusBrussee/caveman` |
| OpenClaw | `npx -y github:JuliusBrussee/caveman -- --only openclaw` |
| Codex CLI | `npx skills add JuliusBrussee/caveman -a codex` |
| Cursor | `npx skills add JuliusBrussee/caveman -a cursor` |

### Always-On Rules

Agents without hook system (Cursor, Windsurf, Cline, Copilot) အတွက် static rule files သုံးပါသည်:

```bash
# Rule files drop လုပ်ခြင်း
node bin/install.js --with-init

# သို့ manually
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/src/rules/caveman-activate.md \
  > .cursor/rules/caveman.mdc
```

---

## Hands-on Practice

### Install for Specific Agent

```bash
# Cursor အတွက်သာ
npx skills add JuliusBrussee/caveman -a cursor

# OpenClaw အတွက်
npx -y github:JuliusBrussee/caveman -- --only openclaw
```

### Install with Always-On Rules

```bash
# Current repo အတွက် rule files drop
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --with-init
```

### Preview Agent Matrix

```bash
# ဘယ် agents တွေ supported ဖြစ်တယ် ကြည့်ရန်
npx -y github:JuliusBrussee/caveman -- --list
```

---

## Pitfalls & Troubleshooting

**Problem:** Agent က caveman ကို auto-activate မလုပ်ဘူး
**Fix:** Auto-activate agents (Claude Code, Codex, Gemini) မဟုတ်ပါက session တိုင်း `/caveman` type လုပ်ပါ။ `--with-init` flag ဖြင့် always-on rule files install လုပ်နိုင်ပါသည်။

**Problem:** Soft probe agents (Copilot, Junie, Qoder) ကို installer က ရှာမတွေ့ဘူး
**Fix:** `--only <id>` flag ဖြင့် explicit specify လုပ်ပါ:
```bash
npx -y github:JuliusBrussee/caveman -- --only copilot --with-init
```

---

## Active Recall Quiz

**Q1: Auto-activate agents ဘယ်နှစ်ခု ရှိသလဲ?**
A: 3 ခု — Claude Code, Codex CLI, Gemini CLI

**Q2: Always-on rules ကို ဘယ်လို install လုပ်ရမလဲ?**
A: `--with-init` flag ဖြင့် install script run ပါ သို့မဟုတ် rule file ကို manually download လုပ်ပါ။

**Q3: "Soft probe" agents ဆိုတာ ဘာလဲ?**
A: Auto-detect မလုပ်နိုင်တဲ့ agents များဖြစ်ပြီး `--only <id>` flag ဖြင့် explicit specify လုပ်ရပါသည်။

---

**Previous:** [[Chapter-05-skills-overview]] | **Next:** [[Chapter-07-caveman-ecosystem]]
