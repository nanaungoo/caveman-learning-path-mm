# Chapter 05: Skills Overview — Skills အကြောင်း ပြည့်ပြည့်စုံစုံ

> **Estimated Time:** 30 minutes | **Prerequisites:** Chapters 01-04

---

## Core Concepts

### Caveman Skills

Caveman မှာ skills အမျိုးမျိုး ပါဝင်ပါသည်:

#### `/caveman-commit`
- Conventional Commit messages ထုတ်ပေးပါသည်
- Subject line ≤50 characters
- "Why over what" — ဘာကြောင့်ပြောင်းတယ်ဆိုတာကို ဦးစားပေးပါသည်
- Commit message format: `type(scope): description`

#### `/caveman-review`
- One-line PR comments ထုတ်ပေးပါသည်
- Format: `L42: 🔴 bug: user null. Add guard.`
- Line number, severity, issue, fix suggestion

#### `/caveman-stats`
- Real session token usage ပြပေးပါသည်
- Lifetime savings (USD)
- `--share` flag ဖြင့် tweetable line ထုတ်ပေးပါသည်

#### `/caveman-compress <file>`
- Memory files (CLAUDE.md, project notes) ကို caveman-speak ဖြင့် rewrite လုပ်ပေးပါသည်
- ပျမ်းမျှ **46% input token savings**
- Code, URLs, paths များကို byte-preserved ထားပေးပါသည်

#### `caveman-shrink`
- MCP middleware — MCP server descriptions ကို compress လုပ်ပေးပါသည်
- Any MCP server ကို wrap လုပ်နိုင်ပါသည်
- [npm package](https://www.npmjs.com/package/caveman-shrink)

#### `cavecrew-*`
- Caveman subagents (investigator/builder/reviewer)
- Vanilla agents ထက် **60% fewer tokens**
- Main context ပိုကြာရှည်စွာ အသုံးပြုနိုင်ပါသည်

---

## Hands-on Practice

### Commit Message Generation

```bash
# Changes များ ပြုပြင်ပြီးနောက်
/caveman-commit
# Output: "fix(auth): token expiry check use < not <="
```

### PR Review

```bash
# PR ဖွင့်ပြီးနောက်
/caveman-review
# Output: "L42: 🔴 bug: user null. Add guard."
```

### Memory File Compression

```bash
/caveman-compress CLAUDE.md
# CLAUDE.md ကို caveman-speak ဖြင့် rewrite လုပ်ပေးပါမည်
# 46% input token savings ရပါမည်
```

### Stats with Share

```bash
/caveman-stats --share
# Tweetable line: "🪨 Saved 12.4k tokens this session. Brain still big."
```

---

## Pitfalls & Troubleshooting

**Problem:** `/caveman-compress` က file ကို overwrite လုပ်တယ်
**Fix:** Run မလုပ်ခင် file ကို backup လုပ်ပါ။ Code/URLs/paths များကို byte-preserved ထားပေမယ့် content structure ပြောင်းသွားပါမည်။

**Problem:** `caveman-shrink` MCP proxy အလုပ်မလုပ်ဘူး
**Fix:** Upstream MCP server command ကို `--with-mcp-shrink` flag ဖြင့် specify လုပ်ပါ။ Command မပါဘဲ run လို့ မရပါ။

---

## Active Recall Quiz

**Q1: `/caveman-compress` က input token ဘယ်လောက် ချွေတာပေးသလဲ?**
A: ပျမ်းမျှ **46% input token savings** ရပါသည်။

**Q2: `/caveman-review` output format ဘယ်လို ဖြစ်သလဲ?**
A: `L{line}: {severity} {category}: {description}. {fix}` format ဖြစ်ပါသည်။

**Q3: `caveman-shrink` က ဘာလုပ်တာလဲ?**
A: MCP middleware အဖြစ် MCP server descriptions များကို compress လုပ်ပေးပါသည်။

---

**Previous:** [[Chapter-04-compression-levels]] | **Next:** [[Chapter-06-multi-agent-setup]]
