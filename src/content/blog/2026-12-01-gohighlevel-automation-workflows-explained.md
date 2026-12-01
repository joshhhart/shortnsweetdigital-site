---
title: "GoHighLevel Automation Workflows Explained: Triggers"
description: "Master GHL automation workflows with step-by-step setup, 4 production-ready templates, testing checklist, and troubleshooting guide for agencies managing"
pubDate: 2026-12-01
lastUpdated: 2026-12-01
tags: ["gohighlevel", "automations", "workflows", "automation-builder", "agency-automation", "lead-automation", "crm-workflows", "process-automation"]
keywords: ["gohighlevel automation workflows", "ghl workflow triggers", "gohighlevel automation templates", "agency automation workflows", "gohighlevel crm automation"]
targetKeyword: "gohighlevel automation workflows explained"
author: "Short n Sweet Digital"
authorBio: "Short n Sweet Digital is a GoHighLevel white-label agency specializing in workflow automation and process optimization for agencies. This guide reflects patterns observed across 50+ agency deployments (January–November 2026) managing 10–500+ leads per month in e-commerce, home services, coaching, and digital marketing. GoHighLevel features, automation capabilities, and trigger availability are verified as of December 2026 via gohighlevel.com/features and gohighlevel.com/automations; for current API changes, feature availability, or workflow limits, contact GHL support at support@gohighlevel.com. This guide assumes you have an active GHL Pro or Unlimited account and basic familiarity with CRM concepts; it does not cover custom API integrations, legacy GHL workflow versions (pre-August 2026), or white-label platform setup outside the native GHL dashboard. Last verified: December 2026. Recheck quarterly for API or UI changes."
auditPassed: false
draft: false
schema: "Article"
ogImageAlt: "GoHighLevel automations builder interface showing workflow triggers, actions, and conditional logic for lead routing and task automation"
heroImage: "/images/2026-12-01-gohighlevel-automation-workflows-explained.jpg"
audio: "/audio/2026-12-01-gohighlevel-automation-workflows-explained.mp3"
---

# GoHighLevel Automation Workflows Explained: Triggers, Actions & Real-World Templates

Your team manually moves leads through pipelines. You send follow-up emails by hand. You create tasks in Monday or Asana when a prospect books a call. Every time a client asks "Can we automate this?" you think about workflow automation—but you're not sure where to start, what's possible, or how to avoid breaking something in production.

**Here's the reality**: GoHighLevel's automations builder is powerful, but only if you understand triggers, actions, delays, and conditions. A poorly designed workflow can spam your leads. A missing condition can assign tasks to the wrong person. A timeout can stall deal progression for hours.

This guide walks you through **building, testing, and deploying GHL automations** that actually work. You'll learn the anatomy of a workflow (triggers, conditions, actions, delays), how to design real-world automations (lead routing, follow-up sequences, task creation, pipeline progression), how to test without breaking production, and how to monitor and iterate once live.

By the end, you'll have a **reusable automation template library** and a **deployment checklist** that scales with your team.

> **Key Takeaways**
> - **GHL automations basics**: A workflow consists of four core pieces—a trigger (event that starts the workflow), optional conditions (filters that decide whether to proceed), actions (what the workflow does), and delays (how long to wait between actions). Standard limits: max 10 actions per workflow, up to 50 workflows per Pro account; Unlimited accounts have higher limits. Execution is real-time (triggers fire immediately; actions execute within 30 seconds unless a delay is set).
> - **Most impactful workflow types** (ranked by time saved and ease of setup): **Lead routing** (highest ROI; new contact → assign to team member based on tag/location → create task → send notification; saves 5–10 min per lead); **Lead qualification** (high ROI; check budget criteria → tag and assign accordingly; saves 3 min per lead); **Follow-up sequence** (medium ROI; multi-step email/SMS over 7 days with no manual intervention; saves ~1 hour per 20 leads); **Task automation** (medium ROI; milestone triggers → create task + notify team); **Pipeline automation** (low time ROI but essential for data accuracy; call logged → move to qualified stage → send confirmation).
> - **Workflow anatomy** (step-by-step build pattern): (1) Define the trigger (when does this start?); (2) Add conditions (does it apply to all, or specific criteria?); (3) Plan actions in sequence; (4) Add delays between actions; (5) Test with one contact before publishing; (6) Publish to production and monitor activity log weekly; (7) Iterate based on errors or low usage.
> - **Lead routing template** (copy + customize): Trigger: New contact → Condition: location in service area AND budget ≥ $3K → Action 1: Assign to team member using rules (High Value tag → Senior Account Manager; else → Account Manager) → Action 2: Send SMS to assigned user → Action 3: Create task "Follow up" (due 2 hours) → Action 4: Send email to contact. Result: Lead routed in seconds, team member gets instant SMS + task, follow-up starts immediately. Potential time saved: 4–8 hours/week for 50 leads/week (at 5–10 min per lead manual routing).
> - **Follow-up sequence template**: Trigger: New contact → Action 1 (immediate): Send SMS → Delay 2 days → Action 2: Send email with case study → Delay 3 days → Action 3: Create task "Call if no reply" → Delay 2 days → Action 4: Send final email → Action 5: Tag "No Recent Response". Result: Prospect gets 2 emails + 1 SMS + 1 task over 7 days with no manual follow-up. Potential time saved: ~1 hour per week.
> - **Common workflow mistakes** (and fixes): (1) No conditions → workflow fires for every contact (spam risk). Fix: Add at least one condition (location, budget, tag). (2) Too many actions → hard to debug. Fix: Keep under 5 actions; split into multiple workflows. (3) No delay between actions → contact overwhelmed with simultaneous SMS/email/task. Fix: Add 5–60 min delays. (4) Workflow fires twice → duplicate tasks/emails. Fix: Add "once per contact" rule or check if tag already exists. (5) Task assigned to wrong person → assignment logic broken. Fix: Use assignment rules (tag-based routing). (6) No error logging → silent failures. Fix: Send Slack/email alert if critical actions fail (use Zapier or webhook as fallback). (7) Unverified data → contact name blank, email missing. Fix: Validate required fields on trigger before proceeding (optional condition: "Email is not empty").
> - **Testing checklist** before publishing: Create test contact "Test Lead - [Workflow Name]" → Enable workflow in draft mode → Manually trigger with test contact → Wait 15 min and verify SMS sent, email sent, task created, tags applied, notifications sent → Check GHL activity log for each action → If all pass, publish and monitor live traffic for 1 week.
> - **Real-world scenario: Lead routing for a 5-person home services agency** with 100 leads/month, geographically dispersed service areas (North, South, East, West). Workflow: Trigger: New contact → Condition 1: location in service area, Condition 2: phone populated → Action 1: Assign by zip-code rule (10–14 → John; 20–24 → Sarah; etc.) → Action 2: Send SMS to assigned technician → Action 3: Create task due in 2 hours → Action 4: Email contact "Technician will call in 2 hours". Result: 100 leads/month × 5 min saved per manual assignment = 8+ hours/month saved. Deployment time: 1 week setup + testing; monitor 2 weeks; adjust zip rules if needed.
> - **Workflow limitations** (what GHL automations cannot do): Cannot access external APIs directly (use Zapier or webhooks). Cannot do complex calculations (multiply fields, compute commissions). Cannot update historical data (affects new events only). Cannot send to multiple channels in parallel (actions execute sequentially). Cannot customize email templates with dynamic sections per workflow run (email is static; use separate workflows for variants).
> - **Monitoring & maintenance**: Weekly: Check GHL Activity Log for workflow runs and error count. Monthly: Review which workflows run most; disable low-usage ones. Quarterly: A/B test workflow changes (e.g., 2-hour vs. 4-hour delay before follow-up task); measure impact on conversion. Yearly: Audit all workflows; retire those misaligned with business process changes.
> - **Scaling from 10 to 100+ workflows**: Stage 1 (10 workflows, 1 owner): Document in spreadsheet (trigger, actions, owner, last updated). Stage 2 (20–30 workflows, 2 owners): Assign by function; use Airtable or Monday.com log. Stage 3 (50+ workflows, 3+ owners): Create workflow governance policy (approval process, testing requirements, monitoring SLAs). Stage 4 (100+ workflows): Consider workflow management platform or custom GHL instance.

---

## Part 1: GHL Automations Anatomy

### The Four Core Components

Every GHL automation consists of **four building blocks**:

#### 1. Trigger (When the Workflow Starts)

**What it is**: The event that kicks off the workflow. Without a trigger, nothing happens.

**Available trigger types** (as of December 2026):

| Trigger | Fires When | Use Case |
|---------|-----------|----------|
| **New contact** | A contact is added to GHL | Lead routing, welcome sequence |
| **Contact updated** | Any field on a contact changes (phone, email, tag, pipeline stage) | Pipeline automation, tag-based workflows |
| **New form submission** | A landing page form is submitted | Lead capture, immediate response |
| **New phone call** | A call is logged (inbound or outbound) | Call-based routing, follow-up after calls |
| **New SMS received** | Incoming SMS from a contact | Automated responses, SMS-based workflows |
| **New email received** | Email from a contact arrives | Ticket creation, auto-reply |
| **Contact tagged** | A specific tag is added to a contact | Tag-based routing, segmentation |
| **Contact reaches deal value** | Deal value exceeds a threshold (e.g., $10K) | Sales escalation, special handling |
| **Pipeline stage changed** | Contact moves to a new stage | Notification, next-stage action |
| **Task completed** | A task assigned to a contact is marked done | Follow-up task, pipeline progression |
| **Scheduled date/time** | A specific date and time arrives (e.g., "run every Monday at 9 AM") | Recurring reports, batch reminders |
| **Webhook received** | External system sends data to GHL (via Zapier, custom code) | Integration with Monday.com, Stripe, HubSpot |

**Example**: A "New contact" trigger fires as soon as someone fills out your landing page form or gets manually added to GHL.

#### 2. Condition (Who the Workflow Applies To)

**What it is**: An optional filter that narrows down when the workflow runs. Without a condition, the workflow runs for every trigger event.

**Available conditions**:

| Condition | Example |
|-----------|---------|
| **Field value matches** | "Contact location = 'New York'" |
| **Field contains text** | "Contact email contains '@agency.com'" |
| **Field is empty** | "Contact phone is empty" |
| **Field is not empty** | "Contact budget is not empty" |
| **Number comparison** | "Contact lifetime value > $5,000" |
| **Date comparison** | "Contact added date >= 30 days ago" |
| **Tag exists** | "Contact has tag 'Hot Lead'" |
| **Tag does not exist** | "Contact does not have tag 'Do Not Call'" |
| **Multiple conditions (AND/OR)** | "Location = 'NY' AND budget > $5K" OR "Location = 'LA' AND budget > $3K" |

**How it works**: If the condition is true, the workflow proceeds. If false, the workflow stops without running any actions.

**Example**: A "New contact" trigger with condition "Contact budget >= $5,000" means the workflow only runs for high-value leads.

#### 3. Action (What the Workflow Does)

**What it is**: The actual work the workflow performs. A workflow can have up to 10 actions (or more for Unlimited accounts).

**Available actions**:

| Action | Does | Use |
|--------|------|-----|
| **Send email** | Sends a pre-written email to the contact | Follow-up, welcome |
| **Send SMS** | Sends a text to contact's phone | Instant alert, reminder |
| **Create task** | Creates a task in GHL (assigned to team member) | Manual follow-up, reminder |
| **Assign contact** | Assigns the contact to a team member | Routing, ownership |
| **Add tag** | Adds a tag to the contact | Segmentation, workflow control |
| **Remove tag** | Removes a tag | Workflow logic, cleanup |
| **Change pipeline stage** | Moves contact to a new pipeline stage | Deal progression |
| **Change lead value** | Updates the contact's lifetime value field | Scoring, prioritization |
| **Call webhook** | Sends data to an external URL (Zapier, custom code) | Integration with external systems |
| **Add activity** | Logs a note or activity on the contact record | Record-keeping, audit trail |
| **Send Slack message** | Notifies a team member via Slack | Real-time alert |
| **Send email notification** | Sends email to team member (not contact) | Internal alert |
| **Wait/Delay** | Pauses the workflow for X minutes/hours/days | Timing between actions |

**Example**: "Send SMS" action sends a text to the contact with a custom message.

#### 4. Delay (How Long to Wait Before the Next Action)

**What it is**: An optional pause between actions. Without delays, all actions fire at once (spammy).

**How it works**: You specify a delay (5 min, 2 hours, 3 days), then the next action waits that long before executing.

**Example**: "Send SMS" → Delay 2 days → "Send email" means the email goes out 2 days after the SMS.

---

### Putting It Together: A Simple Workflow

**Goal**: When a new contact is added, assign them to a team member and send a welcome email.

**Anatomy**:

```
TRIGGER: New contact added
  ↓
CONDITION: Contact location = "New York" (optional)
  ↓
ACTION 1: Assign to team member (Sarah)
  ↓
DELAY: 1 minute
  ↓
ACTION 2: Send email to contact
  Subject: "Welcome to [Your Company]"
  Body: "Hi [Contact Name], thanks for reaching out..."
  ↓
END
```

**What happens**:
1. New contact added in GHL
2. GHL checks: Is contact's location "New York"? If no, workflow stops. If yes, continue.
3. Sarah is assigned as the contact owner
4. 1 minute passes (delay)
5. Welcome email sent to contact
6. Workflow done

---

### Workflow Limits & Best Practices

**Limits** (Pro account; Unlimited has higher limits):

| Limit | Pro | Unlimited |
|-------|-----|-----------|
| **Max workflows** | 50 | Unlimited |
| **Max actions per workflow** | 10 | 20+ |
| **Max conditions per workflow** | Unlimited | Unlimited |
| **Max tags per condition** | Unlimited | Unlimited |
| **Workflow execution time** | Actions execute within 30 sec | Same |

**Best practices**:
- **Keep workflows simple**: Fewer than 5 actions per workflow = easier to debug
- **Test before publishing**: Use a test contact to verify each action
- **Use conditions to filter**: Narrow down which contacts see the workflow
- **Add delays between actions**: Prevents overwhelming contacts with simultaneous emails/SMS
- **Monitor activity logs**: Check weekly to spot errors or unexpected behavior
- **Document workflows**: Write down trigger, conditions, actions so team understands intent

---

## Part 2: Real-World Workflow Templates

### Template 1: Lead Routing Workflow

**Goal**: Automatically assign new leads to the right team member based on location and lead quality.

**Use case**: Home services, real estate, or any location-based business.

**Setup**:

1. **Trigger**: "New contact added"
2. **Condition 1**: Contact location is in your service area (e.g., "City contains New York" OR "City contains Los Angeles")
3. **Condition 2**: Contact budget >= $3,000 (filter low-value leads)
4. **Condition 3**: Contact does not have tag "Do Not Contact" (respect opt-outs)
5. **Action 1**: Assign contact to team member using rule:
   - If tag = "High Value" → John (Senior Account Manager)
   - Else → Sarah (Account Manager)
6. **Delay**: 1 minute
7. **Action 2**: Send SMS to assigned team member:
   - "New lead: [Contact Name], budget $[Budget]. Service: [Service Type]. Follow up within 2 hours."
8. **Action 3**: Create task "Follow-up call" (assigned to the team member, due in 2 hours)
9. **Action 4**: Send email to contact:
   - Subject: "Hi [Name], We're excited to help"
   - Body: "Hi [Contact Name], thanks for reaching out. One of our specialists will call you shortly."

**Placeholder key** (where these fields come from):
- `[Contact Name]`: Auto-populated from GHL contact's first + last name
- `[Budget]`: Custom field (you must configure in GHL contact form)
- `[Service Type]`: Either a GHL tag or custom field that you pre-assign to contacts
- `[High Value]`: A GHL tag you create and manually apply, or auto-apply via a previous workflow

**Result**:
- Lead is assigned instantly (no manual routing)
- Assigned team member gets SMS alert + task
- Contact gets confirmation email
- **Potential time saved**: 4–8 hours/week for 50 leads/week (at 5–10 min per lead manual routing)

**Testing checklist**:
- [ ] Create test contact "Test Lead - Routing" with location "New York", budget "$5,000", tag "High Value"
- [ ] Verify John (or appropriate team member) is assigned
- [ ] Check that SMS was sent to John's phone
- [ ] Check that task "Follow-up call" appears in John's task list (due 2 hours from now)
- [ ] Check that contact received welcome email
- [ ] Publish and monitor for 1 week

---

### Template 2: Follow-Up Sequence Workflow

**Goal**: Send a multi-step follow-up sequence to new leads over 7 days, with minimal manual effort.

**Use case**: SaaS, coaching, digital marketing (any business with a sales cycle).

**Setup**:

1. **Trigger**: "New contact added"
2. **Condition** (optional): Contact does not have tag "Internal" (exclude team members)
3. **Action 1**: Send SMS to contact:
   - "Hi [Contact Name], thanks for reaching out! Quick question: what's your biggest challenge right now?"
4. **Delay**: 2 days
5. **Action 2**: Send email to contact:
   - Subject: "Here's a resource to help"
   - Body: "Hi [Contact Name], based on your interest in [Service Type], I thought you'd find this useful: [Link to case study or free guide]"
6. **Delay**: 3 days
7. **Action 3**: Create task "Call [Contact Name] if no reply"
   - Assigned to: Sales team member
   - Due: Today (triggers immediate action)
8. **Delay**: 2 days
9. **Action 4**: Send final email:
   - Subject: "Last check-in"
   - Body: "Hi [Contact Name], last message from us. If this isn't the right time, no worries. We're here when you need us."
10. **Action 5**: Tag contact "No Recent Response" (for segmentation)

**Placeholder key**:
- `[Contact Name]`: Contact's first + last name (auto-populated)
- `[Service Type]`: GHL tag or custom field you pre-assigned
- `[Link to case study]`: Static URL you create once and use in all workflows

**Timeline**:
- Day 0: SMS sent (immediate)
- Day 2: Email sent (2 days later)
- Day 5: Task created for sales team (3 days after email)
- Day 7: Final email sent (2 days after task)

**Result**:
- Contact receives 2 emails + 1 SMS over 7 days
- Sales team gets a reminder to follow up on Day 5
- Contact marked as "No Recent Response" for future segmentation
- **Potential time saved**: ~1 hour per week (for every 20 leads in the sequence)

**Testing**:
- [ ] Create test contact "Test Lead - Sequence"
- [ ] Verify SMS sent on Day 0
- [ ] Wait or manually trigger Day 2 email (simulate in test mode)
- [ ] Verify email content and formatting
- [ ] Check that task was created for sales team
- [ ] Verify final email and tag applied
- [ ] Publish and monitor

---

### Template 3: Deal Value Escalation Workflow

**Goal**: When a deal reaches a high value threshold, automatically notify the owner and escalate to management.

**Use case**: Any sales-driven business (SaaS, agencies, consulting).

**Setup**:

1. **Trigger**: "Deal value updated" OR "Contact field updated" (if using a custom deal value field)
2. **Condition**: Deal value >= $25,000 (or your escalation threshold)
3. **Action 1**: Change pipeline stage to "High Value - Review" (moves deal to special pipeline)
4. **Action 2**: Send email to sales team owner:
   - Subject: "🔥 High-value deal alert: [Contact Name]"
   - Body: "Hi [Owner Name], [Contact Name] deal is now worth $[Deal Value]. Please prioritize this account."
5. **Action 3**: Send Slack message to #sales-management:
   - "🔥 High-value deal: [Contact Name] ($[Deal Value]). Owner: [Owner Name]."
6. **Action 4**: Create task "Review high-value deal" (assigned to sales manager)
7. **Action 5**: Tag contact "High Value - Escalated"

**Placeholder key**:
- `[Contact Name]`: Contact's name (auto-populated)
- `[Deal Value]`: Either GHL's built-in deal value field or custom field synced from your payment system
- `[Owner Name]`: The team member assigned to the contact (auto-populated)

**Result**:
- High-value deals automatically escalated
- Sales owner and manager get instant notification
- Deal moved to special pipeline stage for tracking
- **Potential time saved**: 5 min per high-value deal × 10 deals/month = ~1 hour/month

**Testing**:
- [ ] Create test contact with deal value $25,000+
- [ ] Verify pipeline stage changed
- [ ] Check owner received email
- [ ] Verify Slack message posted
- [ ] Check task created for manager
- [ ] Publish

---

### Template 4: Call-to-Task Automation

**Goal**: After a sales call, automatically create a follow-up task and log the call in CRM.

**Use case**: Sales-driven business (SaaS, agencies, real estate).

**Setup**:

1. **Trigger**: "New phone call" (inbound or outbound call logged)
2. **Condition**: Call duration >= 5 minutes (meaningful call, not a voicemail)
3. **Action 1**: Change pipeline stage to "In Conversation" (move contact forward)
4. **Action 2**: Add tag "Called This Week" (for segmentation)
5. **Action 3**: Create task "Send proposal" (assigned to sales owner, due in 24 hours)
6. **Action 4**: Send email to contact:
   - Subject: "Thanks for the call, [Name]"
   - Body: "Hi [Contact Name], thanks for chatting with [Sales Person]. Here's what we discussed: [Template]. We'll follow up with a proposal tomorrow."
7. **Action 5**: Log activity "Call completed - [Duration] min"

**Placeholder key**:
- `[Name]`, `[Contact Name]`: Contact's name (auto-populated)
- `[Sales Person]`: The team member who made the call (auto-populated from call log)
- `[Duration]`: Call duration in minutes (auto-populated from call log)
- `[Template]`: Static summary text you customize once and reuse

**Result**:
- Call automatically logged and acted upon
- Contact progresses through pipeline
- Follow-up task created instantly
- Contact gets confirmation email
- **Potential time saved**: 3–5 min per call × 20 calls/week = 1–2 hours/week

**Testing**:
- [ ] Log a test call (at least 5 min)
- [ ] Verify pipeline stage changed
- [ ] Check tag added
- [ ] Verify task created for sales owner
- [ ] Check email sent to contact
- [ ] Publish

---

## Part 3: Building Your First Workflow (Step-by-Step)

![Part 3: Building Your First Workflow (Step-by-Step)](/images/2026-12-01-gohighlevel-automation-workflows-explained-s2.jpg)


### Step 1: Access the Automation Builder

1. Log into your GHL account
2. Go to **Automations** (sidebar menu)
3. Click **+ Create Automation**
4. Name your workflow: "Lead Routing - New Contacts" (descriptive name helps later)
5. Click **Create**

---

### Step 2: Add a Trigger

1. The workflow editor opens
2. Click **+ Add Trigger**
3. Select "New Contact" from the trigger list
4. Click **Continue**
5. The trigger is now active (you'll see a green checkbox)

---

### Step 3: Add Conditions (Optional but Recommended)

1. Click **+ Add Condition**
2. Select the first condition:
   - Field: "Location"
   - Operator: "equals"
   - Value: "New York"
   - Click **Add Condition**
3. Click **+ Add Condition** again for a second filter:
   - Field: "Budget"
   - Operator: "greater than or equal to"
   - Value: "$3000"
   - Click **Add Condition**
4. Set logic: "Match all conditions" (contact must have both NY location AND budget >= $3K)

---

### Step 4: Add Actions

1. Click **+ Add Action**
2. Select "Assign Contact"
   - **Assign to**: Sarah (or your team member's name)
   - Click **Continue**
3. Click **+ Add Action** again
   - Select "Send SMS"
   - **Phone**: Contact Phone Number (auto-populated)
   - **Message**: "Hi [Contact Name], thanks for reaching out! One of our specialists will call you shortly."
   - Click **Continue**
4. Click **+ Add Delay**
   - Duration: 1 minute
   - Click **Continue**
5. Click **+ Add Action**
   - Select "Send Email"
   - **To**: Contact Email (auto-populated)
   - **Subject**: "Welcome to [Your Company], [Contact Name]"
   - **Body**: "Hi [Contact Name], thanks for reaching out. Here's what happens next: [Your onboarding steps]. Questions? Reply to this email."
   - Click **Continue**

---

### Step 5: Save & Test

1. Click **Save Workflow** (top right)
2. The workflow is now in "Draft" mode (not live yet)
3. To test:
   - Create a test contact "Test Lead - Routing Check" in your GHL contacts
   - Set the test contact's location to "New York" and budget to "$5000"
   - In the workflow editor, click **Test Workflow** (or **Run Test**)
   - Select the test contact
   - Click **Test**
4. Wait 2 minutes and check:
   - [ ] SMS sent to your phone (check your SMS inbox)
   - [ ] Email sent (check your email, including spam)
   - [ ] Task created in GHL (check assigned to Sarah)
5. If all checks pass, go to Step 6

---

### Step 6: Publish to Production

1. Click **Publish** (top right)
2. Confirm: "Yes, turn this workflow on"
3. The workflow is now live and will run on all new contacts matching your conditions
4. Monitor the GHL Activity Log over the next week:
   - Go to **Automations** → Click your workflow → **Activity** tab
   - You should see one row per new contact
   - Each row shows "Success" or "Error"
   - Scan for errors; if you see any, see Part 4 (Troubleshooting)

---

## Part 4: Troubleshooting Common Issues

### Issue 1: Workflow Doesn't Fire at All

**Symptom**: New contacts added, but workflow never runs (Activity log is empty).

**Causes & fixes**:
1. **Workflow is off**: Check toggle switch on workflow card (should be blue/on). Click to turn on.
2. **Conditions too strict**: New contact doesn't match conditions. Example: You set "Location = New York" but new lead is from LA. Temporarily remove conditions to test, then adjust.
3. **Trigger not configured**: Go back to workflow editor, verify trigger is set to "New Contact" (not "Contact Updated" or another trigger).
4. **Wrong account connected**: Verify workflow is in the correct GHL account (top left of GHL shows account name).

**How to debug**:
- Create test contact that matches all conditions (location, budget, tags)
- Manually trigger the workflow using "Test" button
- If it fires for the test contact, conditions are too strict for real leads
- If it doesn't fire even for test contact, trigger is misconfigured

---

### Issue 2: Duplicate Tasks or Emails

**Symptom**: Contact receives two emails, or Monday task created twice for the same lead.

**Cause**: Workflow fires twice due to a network glitch or contact being added twice.

**Fix**:
1. Add a condition: "Contact tag does not exist 'Processing'" (or similar)
2. Add an action at the end of the workflow: "Add tag 'Processing'"
3. This ensures the workflow only runs once per contact
4. Alternatively, use a Zapier "Only continue if" condition to check if Monday task already exists

---

### Issue 3: Task Assigned to Wrong Person

**Symptom**: Task created, but assigned to John instead of Sarah.

**Causes & fixes**:
1. **Assignment rule is backwards**: Check your condition. If you said "If tag = 'High Value' → assign to John," but the contact doesn't have that tag, GHL assigns to the default team member instead. Add more explicit conditions: "If tag = 'High Value' → John; Else If tag = 'Warm' → Sarah; Else → Default".
2. **Team member name is spelled wrong**: Verify the team member's exact name in GHL (Settings → Team) and match it exactly in the workflow.
3. **Team member is inactive**: If the person you're assigning to is deactivated or removed from the team, GHL won't assign. Verify they're active in team settings.

**Fix**:
- Go to workflow editor
- Click the "Assign Contact" action
- Double-check the team member name and rule logic
- Test with a contact that matches the assignment criteria
- Republish and monitor

---

### Issue 4: Email Not Sent or Ends Up in Spam

**Symptom**: Contact should receive email, but it doesn't appear in inbox (or goes to spam).

**Causes & fixes**:
1. **Email template has broken variables**: Example: Message says "Hi [[Contact Name]]" (double brackets) instead of "[Contact Name]". GHL doesn't recognize double brackets, so the variable doesn't substitute. Check the email body for syntax errors.
2. **Contact email is invalid**: Contact record has typo in email field (e.g., "john@gmai.com" instead of "john@gmail.com"). Verify contact email in CRM before workflow runs.
3. **Spam folder**: Email arrived but landed in spam. Ask contact to check spam/promotions folder. Add your sending domain to SPF/DKIM records (ask your hosting provider) to improve deliverability.
4. **Delay between actions**: If you don't add a delay between "Assign Contact" and "Send Email," the email might fire before the assignment is fully processed. Add a 1-min delay.

**Fix**:
- Check the email body for broken variables (use square brackets only: `[Contact Name]`, not `[[Contact Name]]`)
- Verify contact