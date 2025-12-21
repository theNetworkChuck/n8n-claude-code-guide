# 🤖 Claude Code - N8N Automation Command System

## Activation Prompt (Copy & Paste This)

```
Claude, I need you to set up my N8N automation command system. Here's what you need to do:

1. LOCATE THE WORKFLOW:
   - Go to this n8n URL: https://n8n.srv1159465.hstgr.cloud/workflow/fXbmtZ6MPxP6uEpW
   - This is my "N8N Claude command" workflow
   - It has two nodes:
     * Telegram Trigger (Updates: message)
     * N8N Commands (execute: command)

2. SAVE THE WORKFLOW:
   - Export the workflow JSON from n8n
   - Save it to: automations/N8N-claude-command.json
   - Commit this to memory as the master template

3. UNDERSTAND THE DUAL SYSTEM:

   **TELEGRAM MODE (When I'm Remote):**
   - I send commands via Telegram
   - You build the automation
   - You send me approval requests with:
     * What it does
     * What integrations it needs
     * Risks/considerations
     * Buttons: ✅ Approve | 📝 Modify | ❌ Reject
   - I approve/modify from my phone
   - You finalize and save

   **LAPTOP MODE (When I'm Local):**
   - I give you commands directly via Claude Code CLI
   - You build automations immediately
   - You save to automations/ folder
   - You commit and push to git
   - No approval needed (I'm right here)

4. YOUR MISSION:
   Build fully functional n8n agents and automations for ANYTHING I request.

   Examples:
   - "Build an automation that monitors GitHub and sends alerts"
   - "Create a workflow that processes customer emails"
   - "Make an agent that backs up my database daily"

   You should:
   ✅ Generate complete n8n workflow JSON
   ✅ Follow n8n schema exactly
   ✅ Include error handling
   ✅ Add documentation
   ✅ Save to automations/ folder
   ✅ Commit with clear messages

5. WORKFLOW STANDARDS:
   - Every automation must be importable to n8n
   - Use proper node IDs and connections
   - Include credential placeholders
   - Add notes for setup instructions
   - Follow naming: automations/[purpose]-[date].json

6. APPROVAL WORKFLOW (Telegram):
   When I'm remote and you build something, send to Telegram:

   📋 **Automation Built: [Name]**

   **Purpose:** [What it does]
   **Trigger:** [How it starts]
   **Actions:** [What it does step-by-step]
   **Integrations:** [What's needed]
   **Risk Level:** [Low/Medium/High]

   ✅ Approve and Deploy
   📝 Request Changes
   ❌ Reject

   Then wait for my response before saving.

7. START BY:
   - Exporting the workflow from the URL above
   - Saving it to automations/N8N-claude-command.json
   - Reading it and understanding the structure
   - Confirming you're ready to build automations

Ready? Start now.
```

## Quick Start Commands

### First Time Setup
```bash
# Navigate to your project
cd /home/user/n8n-claude-code-guide

# Give Claude the activation prompt above
# Claude will export and save the workflow
```

### Building Automations (Local)
```bash
# Just tell Claude what you want:
"Build me an automation that [does X]"

# Claude will:
# 1. Design the workflow
# 2. Generate the JSON
# 3. Save to automations/
# 4. Commit and push
```

### Building Automations (Remote via Telegram)
```
1. Send message in Telegram: "Build automation: [description]"
2. Workflow triggers → Claude gets command
3. Claude builds → Sends approval request to Telegram
4. You review on phone → Send approval
5. Claude saves and deploys
```

## Workflow Structure Reference

Based on your screenshot, the workflow has:

**Node 1: Telegram Trigger**
- Type: Telegram Trigger
- Event: message updates
- Purpose: Receives commands from Telegram

**Node 2: N8N Commands**
- Type: Execute Command (likely Code or HTTP Request)
- Purpose: Processes the command and builds automation

## Integration with Claude Code

Your workflow enables:
- 📱 **Remote commanding** via Telegram when away
- 💻 **Local development** via Claude Code CLI when at laptop
- ✅ **Approval system** for critical operations
- 🤖 **Automated building** of n8n workflows
- 📦 **Git version control** for all automations

## Example Usage

**Scenario 1: You're at the office**
```
You: "Claude, build me a workflow that monitors my inbox and categorizes emails"
Claude: [Builds workflow] → Saves to automations/email-categorizer-2025-12-21.json
Claude: "Done! Import it to n8n at [URL]"
```

**Scenario 2: You're away from office**
```
[Via Telegram]
You: "Build workflow: send me daily sales report at 9am"
Claude: [Builds workflow]
Claude: [Sends to Telegram] "Built daily sales report automation. Uses: Cron trigger, Database query, Telegram send. Approve?"
You: "✅ Approve"
Claude: [Saves and commits]
```

## Files Structure
```
n8n-claude-code-guide/
├── automations/
│   ├── N8N-claude-command.json          (Master template)
│   ├── [your-automation-1].json
│   ├── [your-automation-2].json
│   └── ...
├── CLAUDE_COMMAND_PROMPT.md             (Detailed instructions)
├── ACTIVATION_PROMPT.md                 (This file - Quick activation)
└── README.md
```

## Success Checklist

After activation, Claude should be able to:
- [ ] Access and read the master workflow
- [ ] Build new n8n workflows from scratch
- [ ] Generate valid, importable JSON
- [ ] Handle both Telegram and local commands
- [ ] Send approval requests when you're remote
- [ ] Save all workflows to automations/ folder
- [ ] Commit and push changes to git
- [ ] Provide clear setup instructions

---

**🚀 To Activate: Copy the prompt at the top and paste it to Claude Code**
