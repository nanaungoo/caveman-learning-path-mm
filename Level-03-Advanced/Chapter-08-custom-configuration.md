# Chapter 08: Custom Configuration — စိတ်ကြိုက် Configuration

> **Estimated Time:** 30 minutes | **Prerequisites:** Chapters 01-07

---

## Core Concepts

### Installation Flags

Caveman install script မှာ flags အမျိုးမျိုး ပါဝင်ပါသည်:

| Flag | What |
|---|---|
| `--all` | Plugin + hooks + statusline + per-repo rule files |
| `--minimal` | Plugin/extension only |
| `--only <id>` | One agent only (repeatable) |
| `--dry-run` | Print commands, write nothing |
| `--with-init` | Drop always-on rule files |
| `--with-mcp-shrink="<cmd>"` | Register MCP proxy |
| `--with-hooks` / `--no-hooks` | Force on/off Claude Code hooks |
| `--skip-skills` | Skip npx-skills fallback |
| `--config-dir <path>` | Custom Claude Code config dir |
| `--non-interactive` | Never prompt |
| `--list` | Print agent matrix |
| `--force` | Re-run even if installed |
| `--uninstall` | Remove everything |

### Environment Variables

| Variable | What |
|---|---|
| `CAVEMAN_STATUSLINE_SAVINGS=0` | Silence statusline badge |
| `CLAUDE_CONFIG_DIR` | Claude Code config directory |
| `OPENCLAW_WORKSPACE` | Custom OpenClaw workspace path |

### Statusline Badge

Claude Code မှာ `[CAVEMAN] ⛏ 12.4k` badge ပြပေးပါသည် — lifetime tokens saved။

```
# Badge ပိတ်ရန်
CAVEMAN_STATUSLINE_SAVINGS=0
```

### MCP Shrink Configuration

```bash
# MCP proxy register
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --with-mcp-shrink="npx @modelcontextprotocol/server-filesystem /tmp"
```

---

## Hands-on Practice

### Custom Install

```bash
# Only Claude Code + Cursor
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --only claude --only cursor

# With always-on rules
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --with-init

# Minimal install
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --minimal
```

### OpenClaw Custom Workspace

```bash
OPENCLAW_WORKSPACE=/custom/path curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --only openclaw
```

### Uninstall

```bash
# Full uninstall
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash -s -- --uninstall

# Or from local clone
node bin/install.js --uninstall
```

### Manual Rule File Install

```bash
# Download rule
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/src/rules/caveman-activate.md -o caveman-activate.md

# Copy to agent-specific location
cp caveman-activate.md .cursor/rules/caveman.mdc
cp caveman-activate.md .windsurf/rules/caveman.md
cp caveman-activate.md .clinerules/caveman.md
cp caveman-activate.md .github/copilot-instructions.md
```

---

## Pitfalls & Troubleshooting

**Problem:** `--with-mcp-shrink` ကို path with spaces နဲ့ သုံးချင်တယ်
**Fix:** Install script က whitespace ဖြင့် split လုပ်ပါသည်။ Local clone မှ `node bin/install.js` ဖြင့် run ပါ သို့မဟုတ် `~/.claude.json` ကို manually edit လုပ်ပါ။

**Problem:** OpenClaw workspace က custom path မှာ ရှိတယ်
**Fix:** `OPENCLAW_WORKSPACE=/your/path` environment variable set လုပ်ပြီး install run ပါ။

---

## Active Recall Quiz

**Q1: `--minimal` flag က ဘာလုပ်သလဲ?**
A: Plugin/extension only install လုပ်ပေးပါသည်။ Hooks, MCP shrink, per-repo rules မပါဝင်ပါ။

**Q2: Statusline badge ကို ဘယ်လို ပိတ်ရမလဲ?**
A: `CAVEMAN_STATUSLINE_SAVINGS=0` environment variable set လုပ်ပါ။

**Q3: Uninstall လုပ်ချင်ရင် ဘယ် flag သုံးရမလဲ?**
A: `--uninstall` flag ကို သုံးပါ။

---

**Previous:** [[Chapter-07-caveman-ecosystem]] | **Next:** [[Chapter-09-troubleshooting-optimization]]
