# ⚡ QUICK REFERENCE - One Page Guide

## 🚀 ACTIVATION PROMPT (Copy & Paste to Claude)

```
Claude, activate automation builder:

1. Find and read: automations/N8N-claude-command.json
2. Memorize the workflow structure completely
3. Use it as template for building any n8n automation I request

DUAL MODE OPERATION:
- TELEGRAM: When I'm remote - send approvals/suggestions to Telegram
- LAPTOP: When I'm local - build directly, no approval needed

BUILD STANDARDS:
✅ Complete importable n8n JSON
✅ Proper node IDs and connections
✅ Error handling included
✅ Save to: automations/[name]-[date].json
✅ Commit and push to git

READY? Read the workflow and confirm.
```

---

## 💻 ESSENTIAL TERMINAL COMMANDS

```bash
# Navigate to project
cd /home/user/n8n-claude-code-guide

# Start Claude
claude

# List workflows
ls -lah automations/

# View workflow
cat automations/N8N-claude-command.json

# Git status
git status

# Git log
git log --oneline -5

# Backup workflows
cp -r automations automations-backup-$(date +%Y%m%d)
```

---

## 🎯 AUTOMATION REQUESTS

```bash
# Simple
"Build automation: send daily email report"

# Complex
"Create workflow:
- Webhook trigger
- Validate data
- Store in DB
- Send Telegram notification
- Log to file"

# Modify existing
"Add error handling to customer-welcome workflow"

# From template
"Use N8N claude command as base, add database sync"
```

---

## 📱 TELEGRAM COMMANDS

```
/build [description]     - Build new automation
/list                    - Show all automations
/status [name]           - Check workflow status
/help                    - Show commands

Approve: ✅
Modify:  📝
Reject:  ❌
```

---

## 🔧 WORKFLOW OPERATIONS

```bash
# Validate JSON
jq . automations/workflow.json

# Count nodes
jq '.nodes | length' automations/workflow.json

# Find workflows with Telegram
grep -l "telegram" automations/*.json

# Check all valid
for f in automations/*.json; do jq empty "$f" && echo "$f ✓"; done
```

---

## 🎛️ GIT WORKFLOW

```bash
# Check changes
git status
git diff

# Pull latest
git pull origin claude/n8n-claude-command-prompt-qejye

# Push (Claude does this automatically)
git push -u origin claude/n8n-claude-command-prompt-qejye

# View history
git log --oneline -- automations/
```

---

## 📊 COMMON WORKFLOWS

### Morning Routine
```bash
cd /home/user/n8n-claude-code-guide
git pull
claude
```

### Build & Deploy
```bash
# 1. Request
"Build: [description]"

# 2. Review (Claude shows you)

# 3. Auto-saved to automations/

# 4. Import to n8n
# Use n8n UI → Import from file

# 5. Test with sample data
```

### Backup Before Changes
```bash
cp -r automations automations-backup
git add -A && git commit -m "Backup" && git push
```

---

## 🎓 PRO TIPS

1. **Be specific**: More detail = better automation
2. **Use templates**: Reference existing workflows
3. **Iterate**: "Add X to the last workflow"
4. **Document**: "Create setup guide for this workflow"
5. **Batch**: "Add error handling to all workflows"

---

## 🔍 QUICK CHECKS

```bash
# How many workflows?
ls automations/*.json | wc -l

# Modified today?
find automations/ -name "*.json" -mtime 0

# Largest workflow?
du -h automations/*.json | sort -rh | head -1

# All workflow names
jq -r '.name' automations/*.json
```

---

## 📁 FILE STRUCTURE

```
n8n-claude-code-guide/
├── automations/
│   ├── N8N-claude-command.json      ← Master template
│   ├── customer-welcome-2025-12-21.json
│   └── database-backup-2025-12-21.json
├── START_HERE.md                    ← Full activation guide
├── TERMINAL_COMMANDS.md             ← Complete command list
├── QUICK_REFERENCE.md               ← This file
└── README.md
```

---

## 🚨 EMERGENCY RECOVERY

```bash
# Undo last commit (keep files)
git reset --soft HEAD~1

# Restore specific file
git checkout HEAD -- automations/workflow.json

# Restore from backup
cp automations-backup/workflow.json automations/

# View file history
git log -p -- automations/workflow.json
```

---

## ✅ SUCCESS CHECKLIST

After activation, Claude should:
- [ ] Read master workflow
- [ ] Build complete n8n automations
- [ ] Handle Telegram approvals
- [ ] Save to automations/ folder
- [ ] Auto-commit and push
- [ ] Provide setup instructions

---

## 🎯 EXAMPLE SESSION

```bash
$ cd /home/user/n8n-claude-code-guide
$ claude

> [Paste activation prompt]

Claude: ✅ Workflow memorized. Ready to build!

> Build automation: Monitor GitHub stars and send weekly summary

Claude:
📋 Built: GitHub Stars Weekly Summary
- Cron trigger: Every Monday 9am
- GitHub API call
- Data aggregation
- Email formatting
- Send via SendGrid

Saved: automations/github-stars-summary-2025-12-21.json
Committed and pushed ✅

Import to n8n:
1. Go to n8n
2. Import → From File
3. Select the workflow
4. Add your GitHub & SendGrid credentials
5. Activate!

> Perfect! Now add Telegram notifications too

Claude:
✅ Updated workflow
Added Telegram node after email
Saved: automations/github-stars-summary-2025-12-21.json
Committed and pushed ✅
```

---

## 🎬 GET STARTED NOW

1. Open terminal
2. `cd /home/user/n8n-claude-code-guide`
3. `claude`
4. Paste activation prompt from top
5. Start building: `"Build automation: [your idea]"`

---

**📌 Pin this file for instant reference!**

**Full docs:** START_HERE.md | TERMINAL_COMMANDS.md
