# Chapter 09: Troubleshooting & Optimization — ပြဿနာဖြေရှင်းခြင်းနှင့် Optimization

> **Estimated Time:** 25 minutes | **Prerequisites:** Chapters 01-08

---

## Core Concepts

### Research Finding

March 2026 paper ["Brevity Constraints Reverse Performance Hierarchies in Language Models"](https://arxiv.org/abs/2604.00025) အရ large models များကို brief responses ပေးရန် constrain လုပ်ခြင်းဖြင့် certain benchmarks များတွင် **accuracy 26 points တိုးတက်**ကြောင်း တွေ့ရှိခဲ့ပါသည်။ Verbose ဖြစ်ခြင်းက အမြဲတမ်း ပိုကောင်းတာ မဟုတ်ပါ။

### Benchmark Data

| Task | Normal | Caveman | Saved |
|------|-------:|--------:|------:|
| Explain React re-render bug | 1180 | 159 | 87% |
| Fix auth middleware token expiry | 704 | 121 | 83% |
| Set up PostgreSQL connection pool | 2347 | 380 | 84% |
| Explain git rebase vs merge | 702 | 292 | 58% |
| Refactor callback to async/await | 387 | 301 | 22% |
| Architecture: microservices vs monolith | 446 | 310 | 30% |
| Review PR for security issues | 678 | 398 | 41% |
| Docker multi-stage build | 1042 | 290 | 72% |
| Debug PostgreSQL race condition | 1200 | 232 | 81% |
| Implement React error boundary | 3454 | 456 | 87% |
| **Average** | **1214** | **294** | **65%** |

### caveman-compress Benchmarks

| File | Original | Compressed | Saved |
|---|---:|---:|---:|
| claude-md-preferences.md | 706 | 285 | 59.6% |
| project-notes.md | 1145 | 535 | 53.3% |
| claude-md-project.md | 1122 | 636 | 43.3% |
| todo-list.md | 627 | 388 | 38.1% |
| mixed-with-code.md | 888 | 560 | 36.9% |
| **Average** | **898** | **481** | **46%** |

---

## Hands-on Practice

### Running Your Own Benchmarks

```bash
# Benchmarks directory
cd benchmarks/
# Reproduction script ရှိပါသည်
```

### Evals

```bash
# Three-arm eval harness
cd evals/
# baseline / terse / skill comparison
```

### Memory File Compression Workflow

```bash
# 1. Backup original
cp CLAUDE.md CLAUDE.md.bak

# 2. Compress
/caveman-compress CLAUDE.md

# 3. Review compressed output
cat CLAUDE.md

# 4. Verify code/URLs/paths preserved
```

### Stats Tracking

```bash
# Session stats
/caveman-stats

# Share on social media
/caveman-stats --share
```

---

## Pitfalls & Troubleshooting

**Problem:** Install ပြီးပေမယ့် agent က caveman response မပေးဘူး
**Fix:**
1. Session အသစ်ဖွင့်ပါ
2. `/caveman` type လုပ်ပါ
3. Auto-activate agent (Claude Code, Codex, Gemini) ဟုတ်/မဟုတ် စစ်ပါ
4. Install script ကို `--force` flag ဖြင့် re-run ပါ

**Problem:** Code output quality ကျဆင်းသွားတယ်
**Fix:** Caveman သည် style ကိုသာ compress လုပ်တာပါ။ Code quality ထိခိုက်ပါက:
1. `/caveman lite` သို့ ပြောင်းပါ (ပိုပြီး explanation ထားပေးပါမည်)
2. "normal mode" ဖြင့် caveman ပိတ်ပါ
3. Issue report လုပ်ပါ: [GitHub Issues](https://github.com/JuliusBrussee/caveman/issues)

**Problem:** Token savings က benchmark ထက် နည်းနေတယ်
**Fix:** Savings သည် task type ပေါ် မူတည်ပါသည်။ Refactoring tasks (22%) ထက် explanation tasks (87%) မှာ ပိုချွေတာပါသည်။

---

## Active Recall Quiz

**Q1: Brevity constraints က accuracy ကို ဘယ်လို သက်ရောက်သလဲ?**
A: 2026 paper အရ brief responses ပေးခြင်းဖြင့် certain benchmarks များတွင် accuracy 26 points တိုးတက်ပါသည်။

**Q2: caveman-compress ရဲ့ ပျမ်းမျှ input token savings ဘယ်လောက်လဲ?**
A: ပျမ်းမျှ **46% input token savings** ရပှီး range 36.9%-59.6% ဖြစ်ပါသည်။

**Q3: Code quality ထိခိုက်ပါက ဘယ်လိုလုပ်ရမလဲ?**
A: `/caveman lite` သို့ ပြောင်းပါ သို့မဟုတ် "normal mode" ဖြင့် caveman ပိတ်ပါ။

---

**Previous:** [[Chapter-08-custom-configuration]]
