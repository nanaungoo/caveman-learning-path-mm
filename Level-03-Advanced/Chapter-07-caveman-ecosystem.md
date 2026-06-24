# Chapter 07: Caveman Ecosystem — Caveman ဂေဟစနစ်

> **Estimated Time:** 30 minutes | **Prerequisites:** Chapters 01-06

---

## Core Concepts

### Caveman Ecosystem

Caveman မှာ tools 5 ခု ပါဝင်ပါသည်။ Philosophy တစ်ခုတည်း: **agent do more with less**

#### 1. caveman (you here)
- Output compression — ပြောတာ လျှော့ချပေးပါသည်
- "~75% output token savings"

#### 2. caveman-code
- Full terminal coding agent
- Caveman top to bottom — **~2× fewer tokens than Codex**
- 20+ providers, plan mode, autopilot goal loop
- MIT license

```bash
npm install -g @juliusbrussee/caveman-code
```

#### 3. cavemem
- Cross-agent memory
- Agent ကို remember လုပ်စေပါသည်
- "why agent forget when agent can remember"

#### 4. cavekit
- Spec-driven build loop
- Agent ကို know လုပ်စေပါသည်
- "why agent guess when agent can know"

#### 5. cavegemma
- Gemma 4 31B fine-tuned on caveman pairs
- Weight ထဲမှာ compression baked in
- "why prompt every turn when weight remember"

### Composition

```
cavekit drive build
    → caveman compress what agent say
    → cavemem compress what agent remember
    → cavegemma bake compression into weight
    → caveman-code ship it all as one terminal agent
```

---

## Hands-on Practice

### caveman-code Install

```bash
npm install -g @juliusbrussee/caveman-code

# Run
caveman-code
```

### cavemem Setup

```bash
# cavemem install — cross-agent memory
# Details: https://github.com/JuliusBrussee/cavemem
```

### cavekit Setup

```bash
# cavekit install — spec-driven build loop
# Details: https://github.com/JuliusBrussee/cavekit
```

### Sibling Skills

```bash
# All 5 skills from JuliusBrussee/skills
npx skills@latest add JuliusBrussee/skills
```

Skills included:
- **caveman** — Speak less, say more
- **grill-me** — Agent grill your plan before you build wrong thing
- **interface-kit** — Build UI that look good, load fast
- **junior-to-senior** — Adversarial review pass
- **loop-factory** — Spec-driven task loop

---

## Pitfalls & Troubleshooting

**Problem:** caveman-code ကို install ပြီးပေမယ့် run လို့ မရဘူး
**Fix:** Node.js ≥18 ရှိရပါမည်။ `npm install -g @juliusbrussee/caveman-code` ကို admin/sudo ဖြင့် run ပါ။

**Problem:** Ecosystem tools များကို ဘယ်လို compose လုပ်ရမလဲ မသိဘူး
**Fix:** Each tool ကို separately install လုပ်ပါ။ caveman-code က tools အားလုံးကို integrate လုပ်ပေးပါသည်။

---

## Active Recall Quiz

**Q1: Caveman ecosystem မှာ tools ဘယ်နှစ်ခု ပါဝင်သလဲ?**
A: 5 ခု — caveman, caveman-code, cavemem, cavekit, cavegemma

**Q2: caveman-code က Codex ထက် ဘယ်လောက် token ချွေတာသလဲ?**
A: ~2× fewer tokens on identical tasks

**Q3: cavegemma က ဘာကွဲပြားသလဲ?**
A: Gemma 4 31B ကို caveman pairs ဖြင့် fine-tune ထားပြီး weight ထဲမှာ compression baked in ဖြစ်ပါသည်။

---

**Previous:** [[Chapter-06-multi-agent-setup]] | **Next:** [[Chapter-08-custom-configuration]]
