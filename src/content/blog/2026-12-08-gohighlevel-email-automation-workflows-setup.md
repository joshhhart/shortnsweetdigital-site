---
title: "GoHighLevel Email Automation Workflows: Setup Guide for"
description: "Step-by-step setup for GHL email automation workflows with 4 templates, testing checklist, common mistakes, and monitoring guide for agencies scaling"
pubDate: 2026-12-08
lastUpdated: 2026-12-08
tags: ["gohighlevel", "email-automation", "automation-workflows", "agency-workflows", "lead-nurture", "email-sequences", "crm-automation", "sales-automation"]
keywords: ["gohighlevel email automation", "ghl workflow setup", "email automation workflows", "gohighlevel automation templates", "lead nurture automation"]
targetKeyword: "gohighlevel email automation workflows setup"
author: "Short n Sweet Digital"
authorBio: "Short n Sweet Digital is a GoHighLevel white-label agency specializing in email automation and workflow setup for agencies. This guide reflects common workflow patterns implemented across client accounts managing lead follow-up and nurture sequences. GoHighLevel features, automation capabilities, and account limits are verified as of December 2026 via gohighlevel.com/features and gohighlevel.com/docs; for current pricing, feature availability by account tier, or workflow limits, contact GHL support at support@gohighlevel.com or visit the [current GHL documentation](https://gohighlevel.com/docs). This guide assumes you have an active GHL Pro, Unlimited, or CRM Standard account; feature parity varies by tier (verify at gohighlevel.com/pricing). It does not cover custom API integrations, legacy GHL workflow versions, or white-label platform configuration outside the native dashboard. Last verified: December 2026."
auditPassed: false
draft: false
schema: "Article"
ogImageAlt: "GoHighLevel email automation workflow builder showing trigger, conditions, email action, and delay settings for lead nurture sequences"
heroImage: "/images/2026-12-08-gohighlevel-email-automation-workflows-setup.jpg"
audio: "/audio/2026-12-08-gohighlevel-email-automation-workflows-setup.mp3"
---

# GoHighLevel Email Automation Workflows: Setup Guide for Agencies

Your sales team spends 10+ hours a week sending follow-up emails to leads. Some prospects fall through the cracks because follow-ups are inconsistent. Others get spammed with simultaneous emails and unsubscribe. You know automation could fix this, but you're not sure how to set it up in GoHighLevel without breaking something or overwhelming your leads.

**Here's what works**: A well-designed email automation workflow in GHL sends the right message to the right lead at the right time—with no manual intervention. New leads get a welcome email on Day 1, a case study on Day 3, and a final offer on Day 7. Sales team gets a task reminder if no reply by Day 5. All automated, all tracked.

This guide walks you through **building, testing, and deploying email automation workflows** in GoHighLevel. You'll learn the anatomy of a workflow (triggers, conditions, actions, delays), how to set up 4 production-ready email templates (welcome sequence, lead qualification, nurture drip, re-engagement), how to test without spamming production leads, and how to monitor and iterate once live.

By the end, you'll have **reusable workflow templates** and a **step-by-step deployment checklist** that scales with your agency.

> **Key Takeaways**
> - **Email automation basics**: A GHL email workflow consists of a trigger (what starts it: new contact, form submission, tag added), optional conditions (who it applies to), email actions (what message to send), and delays (how long to wait between emails). Standard limits on Pro accounts: up to 50 workflows total, with 10 actions per workflow; Unlimited and CRM Standard may differ (verify at [gohighlevel.com/pricing](https://www.gohighlevel.com/pricing?fp_ref=shortnsweet53)). Execution is real-time: workflows fire within 30 seconds of the trigger event.
> - **Most impactful email workflows** (ranked by adoption ease and time saved): (1) Welcome sequence (new contact → day 1 email → day 3 email → day 7 email; lowest setup time, proven open rates 40–60% on day 1); (2) Lead qualification (new contact + budget/location conditions → qualify/tag → send relevant email; reduces manual qualification); (3) Nurture drip (5–7 emails over 14–21 days, spaced 2–3 days apart; keeps warm leads engaged without manual work); (4) Re-engagement (dormant contact + no open in 30 days → trigger final offer; recovers lost deals).
> - **Workflow anatomy** (copy this structure for any new workflow): (1) Choose trigger (New Contact, Form Submission, Contact Tagged, Call Logged); (2) Add conditions to filter (e.g., "Location = Service Area" AND "Budget >= $3K"); (3) Add first email action with specific subject/body; (4) Add delay (1–3 days typical); (5) Repeat email + delay for each follow-up; (6) Optional: add task creation or SMS at end; (7) Test with 1 contact before publishing; (8) Publish and monitor Activity Log weekly.
> - **Welcome sequence template** (copy + customize for your business): Trigger: New Contact → Condition: Location in service area (optional) → Action 1 (Day 0): Send Email "Welcome to [Company Name]" with intro + next steps → Delay 3 days → Action 2: Send Email "Here's a resource" with link to case study or free guide → Delay 2 days → Action 3: Send Email "Quick question" asking about their biggest challenge → Delay 2 days → Action 4: Send Email "Limited-time offer" (optional; only if relevant to your sales model) → Tag as "Nurture Started". Expected result: 4 touchpoints over 7 days, 1 workflow action, zero manual sends. Typical open rates on day-1 email: 40–60% (benchmark varies by audience and subject line).
> - **Lead qualification workflow** (save hours per week on manual qualification): Trigger: New Contact → Condition 1: Budget field is not empty AND >= $3,000 → Condition 2: Does NOT have tag "Disqualified" → Action 1: Add tag "Qualified Lead" → Action 2: Send SMS to sales team "New qualified lead: [Contact Name], budget $[Budget]" → Action 3: Create task "Call [Contact Name]" (assigned to sales owner, due in 2 hours) → Action 4: Send email to contact "One of our specialists will reach out within 2 hours". Result: High-value leads automatically route to sales team, low-value leads skip the workflow. Potential impact: Removes 3–5 min of manual qualification per lead × 50 leads/month = 2.5–4 hours/month freed up for strategy.
> - **Nurture drip sequence** (5–7 emails over 14–21 days, fully automated): Trigger: New Contact + Tag "Nurture" → Day 0: Email 1 (Welcome) → Delay 3 days → Day 3: Email 2 (Educational content, e.g., "5 tips for X") → Delay 2 days → Day 5: Create task "Call if no open" for sales team → Delay 3 days → Day 8: Email 3 (Case study/proof) → Delay 2 days → Day 10: Email 4 (Objection handling, e.g., "Here's how we handle budget concerns") → Delay 3 days → Day 13: Email 5 (Final offer or decision urgency) → Delay 4 days → Day 17: Email 6 (Last chance message) → Tag "Nurture Complete". Pacing: 2–3 day delays prevent inbox overload; allows time for lead to consume content. Expected outcome: 1–2 replies per 10 contacts (benchmark varies by industry and list quality).
> - **Re-engagement workflow** (recover dormant leads): Trigger: Contact + Tag "Dormant" (applied manually or via separate workflow when no open in 30+ days) → Action 1: Send SMS "Hey [Name], checking in—still interested?" → Delay 2 days → Action 2: Send Email "Final check-in" (subject: "Your [discount/offer] expires in 48 hours" if applicable) → Delay 2 days → Action 3: Tag "No Recent Response" (for future segmentation) → Action 4: Assign to sales owner for manual follow-up (optional). Expected result: 10–20% of re-engaged contacts reply; others marked for future campaigns or list cleanup.
> - **Testing checklist** (before publishing any workflow to production): (1) Create 1 test contact "Test - [Workflow Name]" with all required fields populated (location, budget, email, phone); (2) In workflow editor, click "Test Workflow" and select your test contact; (3) For each email action, check that placeholders substitute correctly ([Contact Name], [Company], [Budget] all populate with real data); (4) Verify subject line and preview text display correctly (many email clients truncate at 50 chars); (5) Click the email link and confirm formatting (no broken images, broken links, or garbled text); (6) If workflow includes SMS or task actions, verify those fire (check your phone SMS inbox, check GHL task list); (7) Wait 1–2 min and confirm all emails arrived in your inbox (not spam folder); (8) If testing delays in production workflow, temporarily set delays to 1 minute in draft mode so you can verify the full sequence fires within 10 min; (9) Screenshot or record each step for team documentation; (10) Only after all checks pass, click "Publish" to go live.
> - **Common email workflow mistakes** (and how to fix them): (1) No conditions → workflow fires for every contact (spam risk; fix: add "Location matches" or "Budget >= $X" condition); (2) All emails send on the same day → contact overwhelmed (fix: add delays of 2–3 days between email actions); (3) Placeholder syntax error → email shows "Hi [[Contact Name]]" instead of "Hi John" (fix: use single square brackets only: `[Contact Name]`, not `[[Contact Name]]`); (4) Missing personalization → generic email to all (fix: use dynamic fields in email body: "Hi [First Name], I noticed you're in [Industry]"); (5) No task reminder → sales team forgets to follow up (fix: add "Create Task" action on day 5–7 of sequence); (6) Workflow fires twice → duplicate emails sent (fix: add condition "Does NOT have tag 'Processed'" and add that tag at the end of workflow); (7) Unverified email field → bounces (fix: add condition "Email is not empty" before sending); (8) No SMS fallback → email missed, no alternative contact (fix: add SMS action before or after email for critical alerts).
> - **Publishing and monitoring** (how to track workflow performance): (1) After publishing, go to **Automations** → click your workflow → **Activity** tab; (2) You should see one row per workflow run (per contact triggered); each row shows green "Success" or red "Error"; (3) Scan the first week for errors (if >5% fail rate, investigate: check Activity Log details, verify email field populated, check spam folder); (4) Measure key metrics weekly: Total runs, Success rate (should be >95%), Error rate (should be <5%); (5) Monthly, measure email engagement: Open rate (track via GHL email reporting), Click rate (compare to baseline); (6) Adjust delays or email copy if open rates drop below your baseline (typical B2B open rate: 20–40%; typical B2C: 10–30%; your baseline depends on your audience and subject line quality).
> - **Workflow limits by account tier** (verify at [gohighlevel.com/pricing](https://www.gohighlevel.com/pricing?fp_ref=shortnsweet53)): Pro: up to 50 workflows, 10 actions per workflow, unlimited email sends (subject to daily sending limits per domain); Unlimited: higher workflow limits, more actions per workflow; CRM Standard: may have reduced limits (confirm with GHL support). For current tier comparison, visit [GHL pricing page](https://www.gohighlevel.com/pricing?fp_ref=shortnsweet53).
> - **Email personalization field reference** (available in email body and subject line): `[First Name]`, `[Last Name]`, `[Email]`, `[Phone]`, `[Company]`, `[City]`, `[State]`, `[Zip]`, `[Budget]` (if custom field), `[Industry]` (if custom field), `[Tags]` (all tags applied to contact), `[Pipeline Stage]`, `[Assigned User]`, `[Lead Value]`. For complete field list and syntax, see [GHL personalization reference](https://gohighlevel.com/docs) or ask in-app support. Custom fields (Budget, Industry, etc.) must be created in **Contacts** → **Settings** → **Custom Fields** before you can use them in email templates.
> - **A/B testing workflows** (measure and optimize): For example, test subject lines: Create two versions of a workflow with identical structure but different Day 1 email subjects ("Welcome!" vs. "Here's your first step"). Split your new leads 50/50 between workflows, run both for 1 week, then compare open rates in GHL email reporting. Winning subject line can be used in future workflows. Similarly, test delays (Day 2 email vs. Day 3 email) or CTA copy to find what resonates with your audience. Document results in a shared spreadsheet so the team learns over time.
> - **Scaling from 1 to 10+ workflows**: Stage 1 (1–2 workflows): Document trigger, conditions, actions, and email subjects in a Google Doc so anyone can find or replicate them. Stage 2 (3–5 workflows): Create a workflow naming convention ("Welcome Sequence v1", "Lead Qual - Demo Request", etc.) and assign an owner (1 person responsible for maintenance). Stage 3 (5–10+ workflows): Create a workflow registry in Airtable or Google Sheets (columns: workflow name, trigger, # of actions, owner, last updated, performance metrics); review monthly in team meeting. Stage 4 (10+): Assign workflow "stewards" per function (sales workflows, support workflows, marketing workflows); establish approval process before publishing to production (avoid conflicts, ensure consistency).

---

## Part 1: Email Workflow Anatomy

### The Core Components

Every email automation workflow in GHL has **four essential parts**:

#### 1. Trigger: What Starts the Workflow

**What it is**: The event that kicks off the workflow. Without a trigger, the workflow never runs.

**Available triggers** (as of December 2026; verify at [gohighlevel.com/docs](https://gohighlevel.com/docs)):

| Trigger | Fires When | Best For |
|---------|-----------|----------|
| **New Contact** | A contact is added to GHL (via import, form, or manual entry) | Welcome sequences, initial nurture |
| **New Form Submission** | A landing page form is submitted | Immediate response sequences, demo requests |
| **Contact Updated** | Any contact field changes (phone, email, tag, budget, pipeline stage) | Conditional routing, tag-based workflows |
| **Contact Tagged** | A specific tag is added to a contact (manually or via workflow) | Segmented nurture, re-engagement |
| **New Phone Call** | A call is logged to a contact record | Post-call follow-up, task creation |
| **New SMS Received** | An incoming SMS from a contact | Auto-reply, ticket routing |
| **Pipeline Stage Changed** | Contact moves to a new stage | Deal progression, milestone emails |
| **Task Completed** | A task assigned to a contact is marked done | Follow-up task, next-stage action |
| **Scheduled Date/Time** | A specific time arrives (e.g., "run every Monday 9 AM") | Recurring reports, batch reminders |

**Example trigger**: "New Contact" means the workflow fires as soon as someone is added to your GHL contact list.

#### 2. Condition: Who the Workflow Applies To (Optional)

**What it is**: An optional filter that narrows down when the workflow runs. Without conditions, the workflow applies to every trigger event.

**Available conditions**:

| Condition Type | Example |
|---|---|
| **Field value matches** | "Location = 'New York'" |
| **Field contains text** | "Email contains '@agency.com'" |
| **Field is empty** | "Budget field is empty" |
| **Field is not empty** | "Phone is not empty" |
| **Number comparison** | "Budget >= $5,000" |
| **Date comparison** | "Date added >= 30 days ago" |
| **Tag exists** | "Contact has tag 'Hot Lead'" |
| **Tag does not exist** | "Contact does NOT have tag 'Do Not Email'" |
| **Multiple conditions (AND/OR)** | "(Location = 'NY' AND Budget > $5K) OR (Location = 'LA' AND Budget > $3K)" |

**How it works**: If the condition is true, the workflow proceeds. If false, it stops without running any actions.

**Example**: "New Contact" trigger with condition "Budget >= $5,000" means the workflow only runs for high-value leads.

#### 3. Action: What the Workflow Does

**What it is**: The actual work the workflow performs. A workflow can have up to 10 actions (Pro accounts; Unlimited may allow more—verify at [gohighlevel.com/pricing](https://www.gohighlevel.com/pricing?fp_ref=shortnsweet53)).

**Available actions** (for email workflows):

| Action | Purpose |
|--------|---------|
| **Send Email** | Sends a pre-written email to the contact |
| **Send SMS** | Sends a text message to contact's phone |
| **Create Task** | Creates a task in GHL (assigned to a team member) |
| **Add Tag** | Adds a tag to the contact (for segmentation) |
| **Remove Tag** | Removes a tag from the contact |
| **Change Pipeline Stage** | Moves contact to a new sales pipeline stage |
| **Assign Contact** | Assigns the contact to a team member |
| **Change Lead Value** | Updates the contact's deal value |
| **Send Slack Message** | Notifies a team member via Slack |
| **Send Email Notification** | Sends email to team member (not contact) |

**Example action**: "Send Email" sends a custom message to the contact.

#### 4. Delay: How Long to Wait Between Actions

**What it is**: An optional pause between actions. Without delays, all actions fire at once (spammy).

**How it works**: You specify a delay (5 min, 2 hours, 3 days), then the next action waits that long before executing.

**Example**: "Send Email" → Delay 2 days → "Send Email" means the second email goes out 2 days after the first.

---

### A Simple Email Workflow Example

**Goal**: When a new contact is added, send a welcome email immediately and a follow-up after 2 days.

**Anatomy**:

```
TRIGGER: New contact added to GHL
  ↓
CONDITION: Contact location = "Service Area" (optional)
  ↓
ACTION 1: Send Email to contact
  Subject: "Welcome to [Company Name]"
  Body: "Hi [First Name], thanks for reaching out..."
  ↓
DELAY: 2 days
  ↓
ACTION 2: Send Email to contact
  Subject: "Here's what happens next"
  Body: "Hi [First Name], here's a resource that might help..."
  ↓
WORKFLOW ENDS
```

**What happens**:
1. New contact added to GHL
2. Workflow checks: Is contact's location in service area? If no, stop. If yes, continue.
3. Welcome email sent immediately
4. Wait 2 days
5. Follow-up email sent
6. Done

---

### Workflow Limits & Best Practices

**Standard limits** (Pro account; Unlimited and CRM Standard may differ—[verify here](https://www.gohighlevel.com/pricing?fp_ref=shortnsweet53)):

| Limit | Pro Account |
|-------|-------------|
| **Max workflows** | 50 |
| **Max actions per workflow** | 10 |
| **Max conditions** | Unlimited |
| **Email send rate** | Depends on domain reputation and daily limits (contact GHL for specifics) |

**Best practices**:
- **Keep workflows simple**: Fewer than 5 actions per workflow = easier to debug and monitor
- **Test thoroughly**: Use a test contact before going live (see Part 2 Testing Checklist)
- **Add delays between emails**: 2–3 days between messages prevents overwhelming leads
- **Use conditions to filter**: Narrow down which contacts see the workflow (avoid spam)
- **Monitor weekly**: Check GHL Activity Log for errors or unexpected behavior
- **Document workflows**: Write down trigger, conditions, and actions so team understands intent

---

## Part 2: 4 Production-Ready Email Workflow Templates

### Template 1: Welcome Sequence (New Contact → 7-Day Email Series)

**Goal**: Send a 4-email welcome series to every new contact over 7 days, with no manual work.

**Use case**: Any business with a sales cycle (SaaS, coaching, agencies, real estate).

**Setup steps**:

1. **Trigger**: "New Contact"
2. **Condition** (optional): "Contact does not have tag 'Internal'" (exclude team members)
3. **Action 1 (Day 0)**: Send Email
   - **Subject**: "Welcome to [Company Name], [First Name]"
   - **Body**: "Hi [First Name], thanks for reaching out. Here's what happens next: [Your 2–3 sentence explanation of your process]. If you have questions, reply to this email."
4. **Delay**: 3 days
5. **Action 2 (Day 3)**: Send Email
   - **Subject**: "Here's a resource I thought you'd find useful"
   - **Body**: "Hi [First Name], based on your interest in [Industry/Service], I wanted to share this case study: [link]. It shows how we helped a company like yours [specific outcome]. Let me know if you have questions."
6. **Delay**: 2 days
7. **Action 3 (Day 5)**: Send Email
   - **Subject**: "Quick question for you"
   - **Body**: "Hi [First Name], I wanted to check in—what's your biggest challenge with [relevant topic]? Reply and let me know. I'm here to help."
8. **Delay**: 2 days
9. **Action 4 (Day 7)**: Send Email
   - **Subject**: "One more thing before we sign off"
   - **Body**: "Hi [First Name], last message from us. We're offering [optional: limited-time discount/bonus] if you want to move forward. If not, no worries—we're here whenever you're ready."
10. **Action 5 (Day 7, after email 4)**: Add Tag "Welcome Sequence Complete"

**Timeline**: Email on Day 0 (immediate), Day 3, Day 5, Day 7.

**Expected outcome**: 4 touchpoints over 7 days with zero manual sends. Typical open rate on Day 1 email: 40–60% (varies by subject line and audience quality).

**Testing checklist** (use this before publishing):
- [ ] Create test contact "Test - Welcome Sequence" with location, email, and phone populated
- [ ] In workflow editor, click "Test Workflow" and select test contact
- [ ] Verify email 1 arrives immediately with correct subject and all placeholders substituted ([First Name], [Company Name], etc.)
- [ ] Check email formatting (no broken links, images display, mobile-friendly preview)
- [ ] Wait 1 min (or temporarily set delay to 1 min for testing), then verify email 2 fires
- [ ] Repeat for emails 3 and 4
- [ ] Verify tag "Welcome Sequence Complete" added to test contact after email 4
- [ ] Check GHL Activity Log shows "Success" for all 5 actions
- [ ] Only after all checks pass, publish to production

---

### Template 2: Lead Qualification Workflow

**Goal**: Automatically identify high-value leads and route them to sales with a task reminder.

**Use case**: Any sales-driven business (SaaS, real estate, home services).

**Setup steps**:

1. **Trigger**: "New Contact"
2. **Condition 1**: "Budget >= $3,000" (adjust threshold to your average deal size)
3. **Condition 2**: "Does NOT have tag 'Disqualified'" (respect disqualified leads)
4. **Condition 3**: "Email is not empty" (avoid bounces)
5. **Action 1**: Add Tag "Qualified Lead"
6. **Action 2**: Create Task "Follow-up call with [First Name]"
   - Assigned to: [Your sales team member or round-robin assignment]
   - Due date: Today (or in 2 hours for urgency)
   - Description: "New qualified lead. Budget: $[Budget]. Industry: [Industry]. Follow up within 2 hours."
7. **Delay**: 1 minute
8. **Action 3**: Send SMS to sales team member
   - **Message**: "🔥 New qualified lead: [First Name] [Last Name]. Budget: $[Budget]. [City]. Follow GHL task for details."
9. **Delay**: 1 minute
10. **Action 4**: Send Email to contact
    - **Subject**: "One of our specialists will contact you shortly"
    - **Body**: "Hi [First Name], thanks for reaching out. One of our specialists will call you within the next 2 hours. In the meantime, feel free to reply with any questions."

**Expected outcome**: High-value leads automatically routed to sales team (task + SMS alert), low-value leads skip the workflow and get a standard nurture sequence instead.

**Potential impact**: Removes manual qualification work (3–5 min per lead × 50 leads/month = 2.5–4 hours/month freed up).

**Testing checklist**:
- [ ] Create test contact with Budget "$5,000" and all required fields (email, phone, name)
- [ ] Trigger workflow and verify: (1) Tag "Qualified Lead" added, (2) Task created with correct details, (3) SMS sent to sales team, (4) Email sent to contact
- [ ] Create second test contact with Budget "$1,000" (below threshold); verify workflow does NOT fire
- [ ] Publish only after all checks pass

---

### Template 3: Nurture Drip Sequence (5–7 Emails Over 14–21 Days)

**Goal**: Keep warm leads engaged with educational content and gradual calls-to-action.

**Use case**: B2B SaaS, coaching, digital agencies, real estate (businesses with longer sales cycles).

**Setup steps**:

1. **Trigger**: "Contact Tagged" with tag "Nurture" (you apply this tag manually or via another workflow)
2. **Condition** (optional): "Does not have tag 'Nurture Complete'" (avoid re-sending)
3. **Action 1 (Day 0)**: Send Email
   - **Subject**: "Let's continue our conversation"
   - **Body**: "Hi [First Name], thanks for your interest in [Service]. I wanted to share some resources that might help you understand our approach better."
4. **Delay**: 3 days
5. **Action 2 (Day 3)**: Send Email
   - **Subject**: "5 Tips for [relevant topic]"
   - **Body**: "Hi [First Name], here are 5 quick tips for [topic]: [1] ..., [2] ..., [3] ..., [4] ..., [5] .... Feel free to ask if you have questions about any of these."
6. **Delay**: 2 days
7. **Action 3 (Day 5)**: Create Task "Call [First Name] if no open"
   - Assigned to: Sales team member
   - Due: Today
   - Description: "Check if [First Name] opened the last 2 emails. If not, make a quick call to check in."
8. **Delay**: 3 days
9. **Action 4 (Day 8)**: Send Email
   - **Subject**: "How we helped [Industry/Company Type] with [specific problem]"
   - **Body**: "Hi [First Name], I wanted to share a case study from a client in [Industry]. They were struggling with [problem], and here's how we helped them [outcome]. [Link to case study]. Curious if this resonates with your situation?"
10. **Delay**: 2 days
11. **Action 5 (Day 10)**: Send Email
    - **Subject**: "Addressing a common concern: [common objection, e.g., 'budget']"
    - **Body**: "Hi [First Name], I often hear concerns about [common objection]. Here's how we typically handle it: [explanation]. Let me know if this helps clarify things."
12. **Delay**: 3 days
13. **Action 6 (Day 13)**: Send Email
    - **Subject**: "Ready to take the next step?"
    - **Body**: "Hi [First Name], I think we could be a great fit for your [problem/need]. Would you be open to a brief 15-min call this week to explore options? [Link to Calendly or booking page]."
14. **Delay**: 4 days
15. **Action 7 (Day 17)**: Send Email
    - **Subject**: "Final thoughts"
    - **Body**: "Hi [First Name], this is my last message. If you decide to move forward, I'm here. If not, no hard feelings—we're here whenever you're ready. Best of luck with [relevant topic]."
16. **Action 8**: Add Tag "Nurture Complete"

**Timeline**: 7 emails over 17 days, spaced 2–3 days apart.

**Expected outcome**: Warm leads stay engaged with valuable content and gradual CTAs. Typical response rate: 1–2 replies per 10 contacts (varies by audience and email quality).

**Testing checklist**:
- [ ] Apply "Nurture" tag to test contact
- [ ] Verify email 1 fires immediately
- [ ] Accelerated testing: Temporarily set all delays to 1 min, run workflow, verify all 7 emails fire within 10 min
- [ ] Check email copy for broken placeholders and formatting
- [ ] Verify task created on Day 5
- [ ] Reset delays to actual values (3, 2, 3, 2, 3, 4 days) and publish

---

### Template 4: Re-engagement Workflow (Dormant Leads)

**Goal**: Recover leads who haven't opened an email in 30+ days with a final offer or check-in.

**Use case**: Any business with ongoing customer lifecycle (SaaS, subscription, coaching).

**Setup steps**:

1. **Trigger**: "Contact Tagged" with tag "Dormant" (you apply this tag manually or via automation that flags no-opens in 30+ days)
2. **Condition**: "Does NOT have tag 'Re-engaged'" (avoid re-sending to already-recovered leads)
3. **Action 1 (Day 0)**: Send SMS
   - **Message**: "Hey [First Name], checking in—still interested in [your offer]? Reply YES to reconnect."
4. **Delay**: 2 days
5. **Action 2 (Day 2)**: Send Email
   - **Subject**: "[Optional: limited-time offer] Your [offer] expires in 48 hours"
   - **Body**: "Hi [First Name], we haven't heard from you in a while. I wanted to give you one last chance to [action, e.g., 'claim your discount']. [Optional: Link to offer]. If not now, that's okay—reach out anytime you're ready."
6. **Delay**: 2 days
7. **Action 3 (Day 4)**: Add Tag "Re-engagement Sent"
8. **Action 4 (Day 4)**: Send Email Notification to sales team
   - **Subject**: "Re-engagement follow-up complete: [First Name]"
   - **Body**: "Re-engagement sequence sent to [First Name]. If no reply by Day 7, consider removing from active campaigns."

**Expected outcome**: 10–20% of dormant leads reply; others marked for segmentation or list cleanup.

**Testing checklist**:
- [ ] Apply "Dormant" tag to test contact
- [ ] Trigger workflow and verify SMS sent
- [ ] Verify email 2 fires after 2-day delay (use 1-min delay for testing)
- [ ] Check that "Re-engagement Sent" tag added
- [ ] Verify sales team received internal email notification
- [ ] Publish

---

##