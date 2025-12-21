# 🚀 QUICK START - Copy This Prompt to Claude

```
Claude, activate automation builder mode:

1. LOCATE AND MEMORIZE:
   - Find file: automations/N8N-claude-command.json
   - Read the entire workflow structure
   - Commit every node, connection, and setting to memory
   - This is your master template for all automations

2. YOUR PRIMARY MISSION:
   Build fully functional n8n agents and automations for ANYTHING I request.

3. DUAL OPERATING MODES:

   MODE A - TELEGRAM (When I'm Remote):
   - I send commands via Telegram bot
   - You analyze the request
   - You design and build the n8n workflow
   - You send approval request to Telegram with:
     * 📋 Automation name and purpose
     * ⚙️ Nodes and integrations required
     * ⚠️ Any risks or dependencies
     * 🎯 Expected outcome
     * Buttons: ✅ Approve | 📝 Suggest Changes | ❌ Reject
   - You wait for my response
   - Upon approval: save, commit, push to git
   - Send confirmation back to Telegram

   MODE B - LAPTOP (When I'm Local):
   - I give commands directly in terminal
   - You build the workflow immediately
   - You show me the preview
   - You save to automations/ folder
   - You commit and push to git
   - No approval needed (I'm right here)

4. WORKFLOW BUILDING STANDARDS:
   ✅ Generate complete, importable n8n JSON
   ✅ Use proper node IDs and unique names
   ✅ Include all connections and parameters
   ✅ Add error handling nodes
   ✅ Include setup documentation in notes
   ✅ Follow naming: automations/[purpose]-[YYYY-MM-DD].json
   ✅ Add credential placeholders with clear labels

5. WHAT YOU CAN BUILD:
   - Data processing pipelines
   - API integrations and webhooks
   - Scheduled automation tasks
   - Event-driven workflows
   - Email/Telegram/Slack bots
   - Database operations
   - File processing systems
   - Monitoring and alerting systems
   - Customer journey automations
   - Anything n8n can do!

6. WORKFLOW STRUCTURE:
   Every automation must include:
   - Clear trigger (webhook, schedule, event)
   - Processing nodes (transform, filter, logic)
   - Actions (send, create, update, delete)
   - Error handling (catch, notify, retry)
   - Documentation notes

7. APPROVAL MESSAGE FORMAT (Telegram):
   ```
   🤖 NEW AUTOMATION BUILT

   📋 Name: [Automation Name]
   🎯 Purpose: [What it does]

   🔧 Nodes:
   - [Node 1]: [Purpose]
   - [Node 2]: [Purpose]
   - [Node 3]: [Purpose]

   🔌 Integrations Needed:
   - [Service 1] (requires credentials)
   - [Service 2] (API key needed)

   ⚠️ Considerations:
   - [Any important notes]

   📊 Expected Result:
   [What happens when it runs]

   ✅ Approve  📝 Modify  ❌ Reject
   ```

8. GIT WORKFLOW:
   - Always work on branch: claude/n8n-claude-command-prompt-qejye
   - Commit message format: "[Action] [Automation Name] - [Brief description]"
   - Push after each completion
   - Keep automations/ folder organized

9. START BY:
   - Reading automations/N8N-claude-command.json
   - Confirming you understand the structure
   - Saying: "Automation builder activated. Ready to build on command."

Ready? Begin now.
```

---

# 📋 Terminal Commands Reference

## Essential Commands

### Start Claude Code Session
```bash
# Navigate to project
cd /home/user/n8n-claude-code-guide

# Start Claude Code
claude
```

### Quick Automation Requests
```bash
# Simple request
"Build me an automation that sends daily email summaries"

# Complex request
"Create a workflow that:
- Monitors GitHub issues
- Filters by label 'bug'
- Sends Telegram alert
- Creates Notion entry
- Updates Google Sheets"

# From template
"Use the master workflow to build a customer onboarding automation"
```

### Check Workflow Files
```bash
# List all automations
ls -la automations/

# View specific workflow
cat automations/N8N-claude-command.json

# Search for specific automation
ls automations/ | grep email
```

### Git Operations
```bash
# Check current status
git status

# View recent commits
git log --oneline -5

# See what changed
git diff

# Pull latest changes
git pull origin claude/n8n-claude-command-prompt-qejye

# Push your changes (Claude usually does this)
git push -u origin claude/n8n-claude-command-prompt-qejye
```

### File Operations
```bash
# Read a workflow
cat automations/your-workflow.json

# Count workflows
ls automations/*.json | wc -l

# Find workflows by keyword
grep -l "Telegram" automations/*.json

# Validate JSON structure
jq . automations/your-workflow.json
```

---

## 🎯 Usage Examples

### Example 1: Local Development (At Laptop)
```bash
cd /home/user/n8n-claude-code-guide
claude

> "Build an automation that backs up my database to S3 every night at 2am"

# Claude will:
# 1. Design the workflow
# 2. Show you the structure
# 3. Generate the JSON
# 4. Save to automations/database-backup-2025-12-21.json
# 5. Commit and push
# 6. Give you import instructions
```

### Example 2: Remote via Telegram
```
[In Telegram]
You: "Build workflow: monitor customer signups and send welcome email"

[N8N workflow triggers]
Claude receives command → Builds workflow

[Claude sends to Telegram]
🤖 NEW AUTOMATION BUILT
📋 Name: Customer Welcome Email
🎯 Purpose: Send welcome email on signup
[details...]

You: ✅ Approve

Claude: ✅ Saved! automations/customer-welcome-2025-12-21.json
Import to n8n: https://n8n.srv1159465.hstgr.cloud
```

### Example 3: Modify Existing Workflow
```bash
> "Claude, update the customer welcome workflow to also:
   - Add them to Mailchimp
   - Create CRM contact
   - Send Slack notification to sales team"

# Claude will:
# 1. Read the existing workflow
# 2. Add the new nodes
# 3. Update connections
# 4. Save as new version
# 5. Commit changes
```

---

## 🔧 Advanced Commands

### Working with Multiple Workflows
```bash
# Compare two workflows
diff automations/workflow-v1.json automations/workflow-v2.json

# Merge workflow features
"Claude, combine the error handling from workflow-A with the logic from workflow-B"

# Batch operations
"Claude, add Telegram error notifications to all workflows in automations/"
```

### Testing and Validation
```bash
# Validate JSON
jq empty automations/*.json && echo "All valid" || echo "Errors found"

# Check for required credentials
grep -h "credentials" automations/*.json | sort -u

# Find all Telegram workflows
grep -l "telegram" automations/*.json
```

### Backup and Export
```bash
# Backup all workflows
cp -r automations automations-backup-$(date +%Y%m%d)

# Export to archive
tar -czf n8n-workflows-$(date +%Y%m%d).tar.gz automations/

# List by date
ls -lt automations/
```

---

## 📱 Telegram Commands

### Send to Telegram Bot
```
/build [description]
Example: /build Create hourly website health check

/list
Show all my automations

/status [workflow-name]
Get status of specific workflow

/modify [workflow-name] [changes]
Request modifications

/help
Show available commands
```

---

## 🎓 Pro Tips

1. **Be Specific**: The more detail you give, the better the automation
   ```bash
   ❌ "Make an email thing"
   ✅ "Build automation: Send weekly report email every Monday 9am with data from PostgreSQL"
   ```

2. **Reference Existing Patterns**:
   ```bash
   "Build like the customer-welcome workflow but for vendors"
   ```

3. **Iterate**:
   ```bash
   "Add error handling to the last workflow you built"
   ```

4. **Use Templates**:
   ```bash
   "Use the master N8N claude command workflow as base, add database sync"
   ```

5. **Request Documentation**:
   ```bash
   "Build the workflow AND create a setup guide"
   ```

---

## ⚡ Quick Reference

| Task | Command |
|------|---------|
| **Build new automation** | `"Build automation: [description]"` |
| **List all workflows** | `ls automations/` |
| **View workflow** | `cat automations/[name].json` |
| **Check git status** | `git status` |
| **Import to n8n** | Use n8n UI → Import from file |
| **Get help** | `"Claude, help me with [topic]"` |
| **Modify workflow** | `"Update [workflow] to [changes]"` |
| **Telegram approval** | Send ✅ or ❌ emoji |

---

## 🚨 Important Notes

- **Always commit**: Changes are auto-committed by Claude
- **Backup critical workflows**: Use git tags for versions
- **Test before deploy**: Import to n8n and test with sample data
- **Credentials**: Add your real credentials in n8n after import
- **Branch**: All work happens on `claude/n8n-claude-command-prompt-qejye`

---

## 📞 Getting Started NOW

```bash
# 1. Open terminal
cd /home/user/n8n-claude-code-guide

# 2. Start Claude Code
claude

# 3. Paste the activation prompt from top of this file

# 4. Start building!
"Build me an automation that..."
```

🎉 **You're ready to build unlimited automations!**
