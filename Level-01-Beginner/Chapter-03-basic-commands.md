# Chapter 03: Basic Commands — အခြေခံ Commands များ

> **Estimated Time:** 20 minutes | **Prerequisites:** Chapters 01-02

---

## Core Concepts

### Command Overview

Caveman မှာ skills အမျိုးမျိုး ပါဝင်ပါသည်:

| Skill | What |
|---|---|
| `/caveman [lite\|full\|ultra\|wenyan]` | Compress every reply. Levels stick until session end. |
| `/caveman-commit` | Conventional Commit messages, ≤50 char subject |
| `/caveman-review` | One-line PR comments |
| `/caveman-stats` | Real session token usage + lifetime savings |
| `/caveman-compress <file>` | Rewrite memory file into caveman-speak |

### Trigger Methods

Caveman ကို activate လုပ်ရန်:
- `/caveman` type လုပ်ပါ
- "talk like caveman" ဟု ပြောပါ
- "normal mode" ဖြင့် ပြန်ပိတ်ပါ

---

## Hands-on Practice

### Step 1: Caveman Activate လုပ်ခြင်း

```bash
claude
/caveman
# "Caveman mode activated" ဟု ပြပေးပါမည်
```

### Step 2: Compression Level ရွေးချယ်ခြင်း

```
/caveman lite    # Drop filler only
/caveman full    # Default caveman (recommended)
/caveman ultra   # Telegraphic style
/caveman wenyan  # Classical Chinese style
```

### Step 3: Stats ကြည့်ခြင်း

```
/caveman-stats
# Session token usage, lifetime savings, USD cost ပြပေးပါမည်
```

### Step 4: Commit Messages

```
/caveman-commit
# Conventional Commit message, ≤50 char subject ထုတ်ပေးပါမည်
```

### Step 5: PR Review

```
/caveman-review
# One-line PR comments: "L42: 🔴 bug: user null. Add guard."
```

---

## Pitfalls & Troubleshooting

**Problem:** `/caveman` type လုပ်ပေမယ့် ဘာမှ မဖြစ်ဘူး
**Fix:** Caveman install ပြီးပြီလား စစ်ပါ။ ပြီးရင် session အသစ်ဖွင့်ပြီး ထပ်ကြိုးစားပါ။

**Problem:** Compression level ပြောင်းပြီးရင် ပြန်ပြောင်းသွားတယ်
**Fix:** Level များသည် **session end အထိ** stick ဖြစ်ပါသည်။ Session အသစ်မှာ default level သို့ ပြန်သွားပါမည်။

**Problem:** `/caveman-compress` က file ကို ပျက်စီးသွားမလား စိုးရိမ်တယ်
**Fix:** Code, URLs, paths များကို **byte-preserved** ထားပေးပါသည်။ Original file ကို backup လုပ်ပြီးမှ run ပါ။

---

## Active Recall Quiz

**Q1: Caveman mode ကို ဘယ်လို activate လုပ်ရမလဲ?**
A: `/caveman` type လုပ်ပါ သို့မဟုတ် "talk like caveman" ဟု ပြောပါ။

**Q2: Compression level ဘယ်နှစ်မျိုး ရှိသလဲ?**
A: 4 မျိုး — lite, full, ultra, wenyan

**Q3: `/caveman-stats` က ဘာတွေ ပြပေးသလဲ?**
A: Session token usage, lifetime savings, USD cost ကို ပြပေးပါသည်။

---

**Previous:** [[Chapter-02-installation-setup]] | **Next:** [[Chapter-04-compression-levels]]
