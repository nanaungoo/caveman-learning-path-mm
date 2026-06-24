# Chapter 04: Compression Levels — Compression အဆင့်များ

> **Estimated Time:** 25 minutes | **Prerequisites:** Chapters 01-03

---

## Core Concepts

### Compression Levels Explained

Caveman မှာ compression level 4 မျိုး ရှိပါသည်:

#### 1. Lite Level
- Filler words များကိုသာ ဖယ်ရှားပါသည်
- "I'd be happy to help", "Sure!", "Let me explain" ကဲ့သို့သော pleasantries များ ဖယ်ရှား
- Technical explanation များကို ထိန်းသိမ်းထားပါသည်
- အနည်းဆုံး compression — စတင်အသုံးပြုသူများအတွက် သင့်တော်ပါသည်

#### 2. Full Level (Default)
- Filler + redundant context ဖယ်ရှားပါသည်
- Sentence fragments သုံးပါသည်
- Technical accuracy 100% ထိန်းသိမ်းထားပါသည်
- ပျမ်းမျှ **65% token savings**

#### 3. Ultra Level
- Telegraphic style — စကားလုံး အနည်းဆုံး
- Code snippet များသာ ပေးပါသည်
- Explanation အနည်းငယ်သာ
- Maximum token savings

#### 4. Wenyan Level
- Classical Chinese style — ပိုတိုပါသည်
- အင်္ဂလိပ်ဘာသာဖြင့် ပြောပါက ultra ထက် ပိုတိုပါသည်

### Level Selection Guide

| Use Case | Recommended Level |
|----------|-------------------|
| Learning / understanding | lite |
| Daily coding | full |
| Quick fixes | ultra |
| Maximum savings | wenyan |

---

## Hands-on Practice

### Level Switching

```bash
claude
/caveman lite
# Ask: "Explain how React hooks work"
# Observe: More explanation than full, but no filler

/caveman full
# Ask same question
# Observe: Concise fragments, technical substance intact

/caveman ultra
# Ask same question
# Observe: Code-heavy, minimal prose

/caveman wenyan
# Ask same question
# Observe: Shortest possible
```

### Benchmark Comparison

```bash
# ကိုယ်တိုင် benchmark လုပ်ကြည့်ပါ
# Level တစ်ခုစီမှာ same question မေးပြီး response length နှိုင်းယှဉ်ပါ
```

---

## Pitfalls & Troubleshooting

**Problem:** Ultra level မှာ code ပါ ပျက်သွားတယ်
**Fix:** Ultra သည် code ကို မထိပါ။ Prose explanation ကို ဖယ်တာပါ။ Code quality ထိခိုက်ပါက full level သို့ ပြန်ပြောင်းပါ။

**Problem:** Level က session end မှာ reset ဖြစ်သွားတယ်
**Fix:** ဒါက design အတိုင်းပါပဲ။ Session အသစ်မှာ `/caveman` ထပ်type ပြီး level ပြန်ရွေးပါ။ Auto-activate agents (Claude Code, Codex, Gemini) မှာ default level ဖြင့် စတင်ပါမည်။

---

## Active Recall Quiz

**Q1: Caveman levels 4 မျိုးကို ရှင်းပြပါ။**
A: lite (filler only), full (default, 65% savings), ultra (telegraphic), wenyan (classical Chinese style)

**Q2: Daily coding အတွက် ဘယ် level အကြံပြုထားသလဲ?**
A: Full level — technical accuracy 100% ထိန်းပြီး 65% token savings ရပါသည်။

**Q3: Level က session end မှာ reset ဖြစ်သွားရင် ဘယ်လိုလုပ်ရမလဲ?**
A: Session အသစ်မှာ `/caveman` ထပ် type ပြီး level ပြန်ရွေးပါ။

---

**Previous:** [[Chapter-03-basic-commands]] | **Next:** [[Chapter-05-skills-overview]]
