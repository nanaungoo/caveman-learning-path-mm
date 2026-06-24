# Chapter 01: What Is Caveman — Caveman ဆိုတာ ဘာလဲ

> **Estimated Time:** 15 minutes | **Prerequisites:** Basic understanding of LLM tokenization

---

## Core Concepts

### Caveman ဆိုတာ ဘာလဲ

Caveman သည် [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill/plugin တစ်ခုဖြစ်ပြီး AI agent ရဲ့ response များကို **caveman-speak style** ဖြင့် compress လုပ်ပေးပါသည်။ Filler words, pleasantries, verbose explanations များကို ဖယ်ရှားပြီး **technical substance ကိုသာ ထားရှိ**ပေးပါသည်။

### ဘာကြောင့် လိုအပ်သလဲ

LLM agents များသည် ပုံမှန်အားဖြင့် verbose response များ ထုတ်ပေးပါသည်။ ဥပမာ:

**Normal Claude (69 tokens):**
> "The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle. When you pass an inline object as a prop, React's shallow comparison sees it as a different object every time, which triggers a re-render. I'd recommend using useMemo to memoize the object."

**Caveman Claude (19 tokens):**
> "New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."

**Same fix. 75% less word. Brain still big.**

### Token Economics

LLM API pricing သည် token အရေအတွက်ပေါ် မူတည်ပါသည်:

- Output tokens လျှော့ခြင်း = **cost လျှော့ခြင်း**
- Response length လျှော့ခြင်း = **speed တိုးခြင်း**
- Filler ဖယ်ရှားခြင်း = **clarity တိုးခြင်း**

> [!NOTE]
> Caveman သည် **output tokens ကိုသာ** လျှော့ချပါသည်။ Thinking/reasoning tokens များကို မထိခိုက်ပါ။ Brain ကြီးတုန်း၊ ပါးစပ်သေးသွားတာပါ။

---

## Hands-on Practice

### Quick Demo

```bash
# Install caveman
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash

# Open Claude Code
claude

# Trigger caveman
/caveman

# Ask something verbose
# "Explain how React useEffect cleanup works"
# Compare output length before/after
```

---

## Pitfalls & Troubleshooting

**Problem:** Caveman ကို install ပြီးပေမယ့် agent က caveman style မပြောဘူး
**Fix:** `/caveman` command ကို session တစ်ခုစီမှာ type လုပ်ပါ။ Claude Code, Codex, Gemini မှာ auto-activate ဖြစ်ပေမယ့် အခြား agents များမှာ manual trigger လိုပါသည်။

**Problem:** Code output ပါ ပျက်သွားမလား စိုးရိမ်တယ်
**Fix:** Caveman သည် style ကိုသာ compress လုပ်တာပါ။ Code, commands, error strings များကို **byte-preserved** ထားပေးပါသည်။

---

## Active Recall Quiz

**Q1: Caveman က ဘယ် tokens တွေကို လျှော့ချပေးသလဲ?**
A: Output tokens ကိုသာ လျှော့ချပေးပါသည်။ Thinking/reasoning tokens များကို မထိခိုက်ပါ။

**Q2: Caveman style က code quality ကို ထိခိုက်သလား?**
A: မထိခိုက်ပါ။ Technical accuracy 100% ထိန်းသိမ်းထားပါသည်။ Code, commands, error strings များကို byte-preserved ထားပေးပါသည်။

**Q3: Benchmark အရ ပျမ်းမျှ token savings ဘယ်လောက်လဲ?**
A: 10 prompts တွင် ပျမ်းမျှ **65% output reduction** ရှိပါသည် (range 22-87%)။

---

**Next:** [[Chapter-02-installation-setup]]
