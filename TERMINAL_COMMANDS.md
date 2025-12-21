# 🖥️ Terminal Commands Cheat Sheet

## Quick Copy-Paste Commands

### Setup & Navigation
```bash
# Go to project directory
cd /home/user/n8n-claude-code-guide

# Start Claude Code
claude

# Exit Claude Code
exit
# or Ctrl+D
```

### View Workflows
```bash
# List all workflows
ls -lah automations/

# Count total workflows
ls automations/*.json 2>/dev/null | wc -l

# View workflow content
cat automations/N8N-claude-command.json

# Pretty print JSON
cat automations/N8N-claude-command.json | jq .

# Search for specific workflow
find automations/ -name "*email*"
```

### Git Operations
```bash
# Check status
git status

# View recent commits
git log --oneline -10

# See what changed in last commit
git show HEAD

# View specific file changes
git diff automations/

# Pull latest
git pull origin claude/n8n-claude-command-prompt-qejye

# Push changes (Claude usually does this automatically)
git push -u origin claude/n8n-claude-command-prompt-qejye

# View commit history for automations
git log --oneline -- automations/

# Create a tag for important version
git tag -a v1.0 -m "Production ready workflows"
```

### File Management
```bash
# Backup automations folder
cp -r automations automations-backup-$(date +%Y%m%d)

# Create archive of workflows
tar -czf workflows-backup-$(date +%Y%m%d).tar.gz automations/

# Extract backup
tar -xzf workflows-backup-YYYYMMDD.tar.gz

# Find workflows modified today
find automations/ -name "*.json" -mtime 0

# Find workflows by size
find automations/ -name "*.json" -size +10k
```

### Search & Filter
```bash
# Find all workflows mentioning Telegram
grep -l "telegram" automations/*.json

# Search for specific node type
grep -h "n8n-nodes-base.telegram" automations/*.json

# Count nodes in a workflow
grep -o "\"type\":" automations/your-workflow.json | wc -l

# Find workflows with HTTP Request nodes
grep -l "httpRequest" automations/*.json

# Search across all workflows for text
grep -r "customer" automations/
```

### Validation & Testing
```bash
# Validate all JSON files
for file in automations/*.json; do jq empty "$file" && echo "$file OK" || echo "$file INVALID"; done

# Check for syntax errors
jq . automations/your-workflow.json > /dev/null && echo "Valid" || echo "Invalid"

# Extract all credential types used
grep -h "\"credentials\":" automations/*.json | sort -u

# List all node types used
grep -oh "\"type\": \"[^\"]*\"" automations/*.json | sort -u

# Find workflows without error handling
grep -L "onError" automations/*.json
```

### Analysis
```bash
# Show workflow names
jq -r '.name' automations/*.json

# Count nodes per workflow
for f in automations/*.json; do echo "$f: $(jq '.nodes | length' $f) nodes"; done

# List all triggers
jq -r '.nodes[] | select(.type | contains("Trigger")) | .type' automations/*.json | sort -u

# Find largest workflows
du -h automations/*.json | sort -rh | head -5

# Get workflow metadata
jq '{name: .name, active: .active, nodes: (.nodes | length)}' automations/your-workflow.json
```

### Quick Edits (Use Carefully)
```bash
# View specific node
jq '.nodes[0]' automations/your-workflow.json

# Extract just node names
jq -r '.nodes[].name' automations/your-workflow.json

# See workflow connections
jq '.connections' automations/your-workflow.json

# Check if workflow is active
jq '.active' automations/your-workflow.json
```

### System Info
```bash
# Check disk space
df -h

# See system resources
top
# or
htop

# Check if jq is installed (for JSON parsing)
which jq || echo "jq not installed"

# Current git branch
git branch --show-current

# Git remote info
git remote -v
```

---

## 💬 Claude Code Commands

### Building Automations
```bash
# Simple build
"Build an automation that sends daily reports"

# Complex build
"Create a workflow that:
- Triggers on webhook
- Validates data
- Stores in database
- Sends confirmation email
- Logs to Slack"

# Template-based
"Use the N8N claude command workflow as template, modify to handle customer data"

# With specific requirements
"Build automation with error handling and retry logic for API calls to Stripe"
```

### Modifications
```bash
# Update existing
"Add Telegram notifications to the database-backup workflow"

# Fix issues
"The email workflow is failing, debug and fix it"

# Enhance
"Improve error handling in all automations"

# Refactor
"Optimize the customer-onboarding workflow for better performance"
```

### Information Requests
```bash
# Explain
"Explain how the N8N claude command workflow works"

# List
"List all workflows that use Telegram"

# Analyze
"Which workflows need database credentials?"

# Compare
"What's the difference between workflow-v1 and workflow-v2?"
```

### File Operations
```bash
# Read
"Show me the contents of customer-welcome.json"

# Create
"Create a new workflow for [purpose]"

# Update
"Update [workflow] to include [feature]"

# Delete (careful!)
"Remove the test workflows from automations/"
```

---

## 🔥 Power User Commands

### Batch Operations
```bash
# Backup everything before major changes
git add -A && git commit -m "Backup before batch updates" && git push

# Add standard error handling to all workflows
"Claude, add the same error handling pattern to all workflows in automations/"

# Update all Telegram nodes to use new bot token
"Update all workflows to use the new Telegram credential ID"
```

### Workflow Development Cycle
```bash
# 1. Request build
"Build automation: [description]"

# 2. Review
cat automations/[new-workflow].json | jq .

# 3. Test import (in n8n)
# Import the file through n8n UI

# 4. Iterate
"Add [feature] to [workflow]"

# 5. Deploy
git push -u origin claude/n8n-claude-command-prompt-qejye
```

### Debugging
```bash
# Check workflow structure
jq '.nodes[] | {name, type}' automations/your-workflow.json

# Verify connections
jq '.connections' automations/your-workflow.json

# Find missing credentials
jq '.nodes[] | select(.credentials) | {name, credentials}' automations/your-workflow.json

# Check for errors in JSON
jq empty automations/your-workflow.json 2>&1

# Validate node IDs are unique
jq '.nodes[].id' automations/your-workflow.json | sort | uniq -d
```

### Performance
```bash
# Find workflows with many nodes (potential performance issues)
for f in automations/*.json; do
  count=$(jq '.nodes | length' "$f")
  if [ "$count" -gt 20 ]; then
    echo "$f: $count nodes"
  fi
done

# Check for circular dependencies
"Claude, analyze [workflow] for circular node dependencies"
```

---

## 📱 Telegram Integration Commands

### Setup
```bash
# Get your Telegram bot token
"Claude, show me how to set up the Telegram integration"

# Test Telegram connection
"Send a test message to my Telegram bot"
```

### Remote Commands (sent via Telegram)
```
/build Create daily sales report automation
/list Show my automations
/status Check workflow status
/help Commands available
```

### Approval Responses (in Telegram)
```
✅  # Approve
📝  # Request changes
❌  # Reject
```

---

## 🎯 Common Workflows

### 1. Daily Development Routine
```bash
cd /home/user/n8n-claude-code-guide
git pull origin claude/n8n-claude-command-prompt-qejye
claude
# Start building...
```

### 2. Check What's New
```bash
git log --oneline --since="yesterday" -- automations/
ls -lt automations/ | head
```

### 3. Backup Before Major Changes
```bash
cp -r automations automations-backup-$(date +%Y%m%d-%H%M)
git add -A && git commit -m "Backup point" && git push
```

### 4. Clean Up Test Workflows
```bash
# List test workflows
ls automations/ | grep -i test

# Ask Claude to review
"Claude, list all test workflows and confirm which can be deleted"
```

### 5. Document Workflows
```bash
# Generate documentation
"Claude, create a README.md documenting all workflows in automations/"

# Add inline documentation
"Add documentation notes to all nodes in [workflow]"
```

---

## 🚨 Safety Commands

### Before Destructive Operations
```bash
# Always backup first!
git add -A && git commit -m "Safety commit"
cp -r automations automations-SAFE

# Then proceed with changes
```

### Recovery
```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Restore specific file
git checkout HEAD -- automations/workflow.json

# Restore from backup
cp automations-backup-YYYYMMDD/workflow.json automations/

# View file history
git log -p -- automations/workflow.json
```

---

## 📊 Monitoring & Maintenance

### Regular Checks
```bash
# Weekly: Review all workflows
ls -lt automations/

# Weekly: Check git status
git status
git log --oneline -7

# Monthly: Backup
tar -czf n8n-workflows-$(date +%Y%m).tar.gz automations/

# Monthly: Clean up
"Claude, review and archive old/unused workflows"
```

### Health Check
```bash
# Validate all workflows
for f in automations/*.json; do
  jq empty "$f" 2>&1 | grep -q error || echo "$f ✓"
done

# Check workflow activity status
jq -r '.name + ": " + (.active|tostring)' automations/*.json
```

---

## 💡 Tips & Tricks

1. **Use tab completion**: Type `auto` then press TAB for `automations/`

2. **History search**: Press Ctrl+R and type to search command history

3. **Aliases** (add to ~/.bashrc):
   ```bash
   alias workflows='cd /home/user/n8n-claude-code-guide && ls -lah automations/'
   alias n8n-backup='tar -czf ~/n8n-backup-$(date +%Y%m%d).tar.gz automations/'
   alias claude-start='cd /home/user/n8n-claude-code-guide && claude'
   ```

4. **Quick validation**:
   ```bash
   alias validate-json='for f in automations/*.json; do jq empty "$f" && echo "$f OK"; done'
   ```

---

## 🎓 Learning Commands

### Explore Workflow Structure
```bash
# See full structure
jq . automations/N8N-claude-command.json | less

# Count different node types
jq -r '.nodes[].type' automations/*.json | sort | uniq -c

# See all webhook URLs
jq -r '.nodes[] | select(.type | contains("Webhook")) | .webhookId' automations/*.json
```

### Understand Connections
```bash
# Visual connection map
"Claude, create a visual diagram showing connections in [workflow]"

# List connection flow
jq '.connections' automations/your-workflow.json | jq -r 'to_entries[] | "\(.key) → \(.value)"'
```

---

**Save this file for quick reference! 📌**

Pro tip: Keep this terminal window open while working with Claude Code for easy copy-paste access to commands.
