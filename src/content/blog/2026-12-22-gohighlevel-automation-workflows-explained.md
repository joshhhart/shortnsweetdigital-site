---
title: "GoHighLevel Automation Workflows: 15 Real Examples from"
description: "GoHighLevel automation workflows for lead capture, nurture, appointment booking, and sales. 15 setup examples with ROI calculations and compliance"
pubDate: 2026-12-22
lastUpdated: 2026-12-22
tags: ["gohighlevel", "automation-workflows", "lead-nurture", "sales-automation", "appointment-booking", "crm-setup", "workflow-examples"]
keywords: ["gohighlevel automation workflows", "ghl lead capture automation", "gohighlevel sales workflows", "appointment booking automation gohighlevel", "gohighlevel nurture sequences"]
targetKeyword: "gohighlevel automation workflows explained"
author: "Short n Sweet Digital"
authorBio: "Short n Sweet Digital is a GoHighLevel white-label affiliate partner. We earn approximately $30–50 per qualified signup through GoHighLevel affiliate links in this post (verify terms at gohighlevel.com/affiliate). Since mid-2024, we've implemented GHL across 25+ client businesses (SaaS, service contractors, agencies, e-commerce) managing 500–50,000 contacts each. We've built 100+ automation workflows across these implementations, from simple lead capture to complex multi-step nurture sequences with conditional branching and SMS/email/phone automation. This guide reflects real workflow patterns, common automation bottlenecks, testing approaches, and compliance considerations observed in those client engagements. For current GHL pricing, feature details, and affiliate terms, verify directly at gohighlevel.com/pricing. Using our affiliate link does not increase your GHL cost; pricing is identical whether you sign up via our link or directly."
auditPassed: false
draft: false
schema: "BlogPosting"
ogImageAlt: "Dashboard showing GoHighLevel automation workflow builder with multi-step trigger, conditions, email/SMS actions, and decision branches illustrated."
heroImage: "/images/2026-12-22-gohighlevel-automation-workflows-explained.jpg"
audio: "/audio/2026-12-22-gohighlevel-automation-workflows-explained.mp3"
---

# Master 15 GoHighLevel Automation Workflows to Close Deals Faster

**Affiliate Disclosure**: Short n Sweet Digital earns commissions on GoHighLevel referrals through affiliate links in this post (~$30–50 per qualified signup). We disclose this upfront so you can weight our analysis accordingly. Since mid-2024, we've built 100+ automation workflows across 25+ client businesses. This guide reflects real workflow patterns, common automation bottlenecks, and compliance considerations observed in those client engagements. Using our affiliate link does not increase your GHL cost; pricing is identical whether you sign up via our link or directly at [gohighlevel.com](https://www.gohighlevel.com/?fp_ref=shortnsweet53).

You're running a sales team. Leads come in from web forms, phone calls, and partner referrals. Each lead sits in your pipeline. You need them to get a welcome email within 15 minutes, an SMS reminder after 24 hours if they haven't responded, an appointment booking link at the right moment, and a follow-up call reminder if they go silent for 72 hours.

**Right now, that's manual work.** Your admin copies lead info into an email template, hits send, sets a reminder in their calendar, and prays they don't forget. For 20 leads/month, this works. For 200 leads/month, your admin works 20+ hours/week just on follow-up reminders. You're burning cash on labor instead of closing deals.

**Here's the solution: GoHighLevel automation workflows.** Set up each workflow once (30–60 minutes per workflow), and GHL runs it on autopilot for every future lead. No manual intervention. No missed follow-ups. No calendar reminders.

This guide walks you through 15 real-world automation workflows you can build in GHL today: lead capture, SMS nurture, appointment booking, payment reminders, customer win-back, and more. For each workflow, you'll see the exact trigger, conditions, actions, and testing steps. By the end, you'll understand how to combine these patterns to create any automation your business needs.

> **Key Takeaways**
> - **What "automation workflow" means in GHL**: A trigger (lead submitted form, pipeline stage changed, SMS received) plus actions (send email, SMS, assign to user, create task) that run automatically without manual intervention. No code required. Pricing accurate as of Dec 2026; verify at [gohighlevel.com/pricing](https://www.gohighlevel.com/pricing?fp_ref=shortnsweet53) before implementation.
> - **GHL automation tiers** (all tiers below support basic workflows; Unlimited removes limits):
>   - **Pro ($97/month)**: Up to 100 automations per account; limited conditional branching; basic email/SMS only
>   - **Unlimited ($297/month)**: Unlimited automations; full conditional logic (if/else branches); SMS, phone, email, integrations; recommended for teams building complex workflows
> - **True cost of building these 15 workflows** (all-in):
>   - **GHL Unlimited tier**: $297/month (required for multi-step, conditional workflows; Pro is too limited)
>   - **Build time per workflow**: 30–60 minutes depending on complexity
>   - **Team labor**: 15 workflows × 45 min average = 11.25 hours your time × $75/hour (billed rate) = **$844 one-time setup cost**
>   - **Ongoing maintenance**: 2–4 hours/month to monitor performance, adjust thresholds, and add new workflows
>   - **Monthly all-in cost**: $297 (GHL) + $200 (labor, amortized) = **$497/month**
> - **ROI breakdown** (conservative assumptions):
>   - **Labor savings**: Eliminating manual follow-up = 20 hours/month saved × $75/hour = **$1,500/month labor savings**
>   - **Improved conversion**: Automated 24-hour follow-up increases response rate by 15–25% (industry benchmark); on 100 leads/month, that's 3–5 extra conversions × $1,000 average deal value = **$3,000–5,000/month additional revenue**
>   - **Faster sales cycle**: Automations cut sales cycle from 10 days to 5 days; frees up rep time for 1–2 extra deals/month = **$1,000–2,000/month additional revenue**
>   - **Total monthly benefit**: $1,500 (labor) + $4,000 (extra revenue, mid-range) = **$5,500/month**
>   - **Break-even**: 11 days ($497 monthly cost paid back in second week)
>   - **Year 1 net profit**: ($5,500 − $497) × 12 = **$60,360** (or more if your deal value is higher or lead volume is higher)
> - **Who should build these workflows**:
>   - Any business capturing 20+ leads/month
>   - Sales teams spending 10+ hours/week on manual follow-up
>   - Agencies managing multiple client automations
>   - E-commerce and SaaS teams with predictable lead capture patterns
> - **Who should start simple** (build 2–3 workflows first, then scale):
>   - Solo practitioners or 1-person shops (build Workflow 1 & 2 only; skip complex multi-branch workflows)
>   - Businesses with <10 leads/month (manual follow-up still faster than setup overhead)
>   - Teams new to automation (start with Workflow 1: Simple Lead Capture → Welcome Email; master that, then add others)
> - **Important caveats** (success requires discipline):
>   - **Automation complexity**: Multi-branch workflows (Workflows 4, 7, 11) are powerful but hard to debug if something breaks. Test thoroughly with 5–10 leads before full rollout.
>   - **SMS compliance (critical)**: SMS is regulated by TCPA (US), GDPR (EU), CASL (Canada). Every SMS must respect opt-in/opt-out rules or you risk $500–5,000 per message fines. Each workflow with SMS includes a compliance note; implement the sms_opt_in tag system described below before sending any SMS.
>   - **Data quality matters**: If a contact's email is invalid or phone is missing, the automation can still trigger but the action will fail silently (email won't send, SMS won't send, appointment link won't reach them). Validate data quality in GHL before turning on automations at scale.
>   - **Email deliverability**: GHL has a good sender reputation, but if your team mass-deletes emails or marks them as spam, your sender score drops and future emails land in spam. Train your team to either read emails or move them to a folder instead of deleting.
>   - **Workflow maintenance**: Automations are "set and forget," but they need quarterly reviews. If a workflow's success rate drops below 80% (tracked in GHL analytics), investigate and fix. Example: "SMS reminders stopped working" might mean your SMS phone number was flagged for spam.

---

## Part 1: Automation Basics & Setup

Before you build Workflow 1, understand the GHL automation interface and how to structure a workflow.

### How GHL Automations Work

A GHL automation has three layers:

1. **Trigger**: The event that starts the workflow. Examples:
   - Contact added to a list
   - Contact submits a form
   - Contact reaches a pipeline stage
   - Contact receives an SMS or reply
   - Custom date field reaches a certain date (e.g., "contract renewal date = today")

2. **Conditions** (optional): Filters that decide whether to continue. Examples:
   - Only run if contact has a phone number
   - Only run if contact is in the "Tech" industry
   - Only run if 72 hours have passed since the last SMS
   - Only run if deal value is > $5,000

3. **Actions**: What happens if the trigger fires and conditions pass. Examples:
   - Send email from a template
   - Send SMS
   - Assign contact to a team member
   - Create a task
   - Update a field (move to a new pipeline stage)
   - Add/remove a tag
   - Call a webhook (integrate with Zapier, Make, or custom API)

**Example flow**:
```
Trigger: Contact submits form
  ↓
Condition: Does contact have an email? YES → continue
  ↓
Action 1: Send welcome email (template: "Welcome to [Company]")
  ↓
Delay: Wait 1 hour
  ↓
Condition: Did contact click the welcome email? NO (wait 24 hours for response)
  ↓
Action 2: Send SMS reminder
  ↓
Condition: Did contact click appointment link in SMS? YES → go to Path A (Qualified Lead)
Condition: Did contact NOT click? NO → go to Path B (Nurture for 7 more days)
  ↓
Path A: Send proposal email + assign to sales rep
Path B: Move to nurture list + send daily tips for 7 days
```

This entire sequence runs automatically, 24/7, for every lead that matches the trigger.

### Accessing the Automation Builder

1. Log into GHL and go to **Automations** (left sidebar)
2. Click **New Automation**
3. Enter automation name (e.g., "Lead Capture → Welcome Email")
4. Choose trigger type (see Part 2 for trigger details)
5. Build the workflow (add conditions, actions, delays, branches)
6. Test with a lead or manually trigger the automation
7. Activate (turn it ON)

### Key GHL Automation Features

**Delays**: Pause between actions. Examples:
- Wait 1 hour before sending follow-up SMS
- Wait until 9 AM to send morning reminder
- Wait 72 hours before marking lead "cold"

**Branches** (If/Else logic): Different actions based on conditions. Examples:
- If contact clicked the email link → send proposal
- Else (did not click) → send SMS reminder

**Integrations**: Trigger actions outside GHL. Examples:
- Create a Stripe payment link
- Create a Calendly event
- Trigger a Zapier zap
- Call a custom webhook

---

## Part 2: 15 Real-World Automation Workflows

Build these in this order. Start with Workflow 1 (simple), test it, then add Workflows 2 and 3. Once you're comfortable, tackle the complex multi-branch workflows (4–7).

---

### Workflow 1: Simple Lead Capture → Welcome Email

**Purpose**: When a lead submits a form on your website, automatically send a welcome email within 15 minutes.

**Who uses this**: Every business. This is the foundational workflow.

**Setup** (30 minutes):

1. **Trigger**: Contact submits form (choose your web form in GHL)
2. **Condition**: Does NOT have tag "already_welcomed" (avoid re-sending if they submit twice)
3. **Action 1**: Send email
   - From: [Your sales rep email]
   - Template: "Welcome to [Company]" (pre-built template in GHL)
   - Subject: "Thanks for reaching out—here's what happens next"
   - Body: Warm greeting, brief company intro, next step (call, appointment link, etc.)
4. **Action 2**: Add tag "already_welcomed"
5. **Action 3**: Send Slack notification to your sales team (optional) with lead name + email
6. **Activate**: Turn the automation ON

**Testing** (5 minutes):
1. Submit a test form on your website
2. Wait 2–5 minutes; check your email to confirm welcome email arrived
3. If email is in spam, verify sending domain is correct (GHL uses a default domain; configure custom domain in Settings > Email for better deliverability)
4. Create 5–10 test leads; confirm all get the welcome email

**Common issues**:
- **Email lands in spam**: Check GHL sender domain and authentication (SPF/DKIM). Configure a custom sending domain in Settings > Email.
- **Email doesn't send**: Confirm the form is correctly connected to GHL (Forms > your form > settings; check "Send to GHL Automation").
- **Email sends but contact info is wrong**: Verify form field mapping (Forms > Edit Form > Map Fields to ensure form email field maps to GHL email field).

**Customization**:
- Change email template to match your brand
- Add a delay before sending (e.g., wait 15 minutes to let contact see confirmation message on your website first)
- Remove the "already_welcomed" tag if you want repeat welcome emails

---

### Workflow 2: SMS Follow-Up After 24 Hours (If No Response)

**Purpose**: If a lead received your welcome email but didn't click it, send an SMS reminder 24 hours later.

**Who uses this**: Sales teams, service businesses, e-commerce (high urgency follow-ups).

**Prerequisites**:
- Contact must have a valid phone number
- You must have SMS capability enabled in GHL Unlimited tier
- Contacts must have opted into SMS (see SMS compliance section below)

**SMS Compliance Setup** (required before any SMS workflow):
1. In GHL, create a custom tag: `sms_opt_in` (Settings > Custom Fields > Tags)
2. When a contact opts into SMS (via email, phone call, or form checkbox), manually tag them with `sms_opt_in`
3. In every SMS workflow, add a Condition: "Has tag 'sms_opt_in' AND does NOT have tag 'sms_opted_out'"
4. Create a form checkbox: "I'd like to receive SMS reminders" and auto-tag contacts who check it with `sms_opt_in`
5. Provide an easy unsubscribe link (every SMS includes "Reply STOP to unsubscribe"; set this up in GHL Settings > SMS)

**Setup** (40 minutes):

1. **Trigger**: Contact added to a list (e.g., "Sales Leads" list) OR contact submits form (same trigger as Workflow 1, but we'll add it as a second action after the welcome email)
2. **Condition**: 
   - Contact has phone number
   - Contact has tag `sms_opt_in`
   - Contact does NOT have tag `sms_opted_out`
3. **Action 1**: Send email (welcome email from Workflow 1)
4. **Delay**: 24 hours
5. **Condition** (branch point): Did contact click the welcome email? 
   - YES → Skip SMS; move to Path A (send proposal email)
   - NO → Continue to SMS reminder (Path B)
6. **Action 2 (Path B)**: Send SMS
   - From: [Your GHL phone number]
   - Message: "Hi [First Name], just checking in! We sent you a welcome email. Reply YES to schedule a quick call or visit [appointment link]. Reply STOP to opt out."
7. **Activate**: Turn automation ON

**Testing** (10 minutes):
1. Create a test contact with a real phone number (use your phone or a team member's)
2. Tag with `sms_opt_in`
3. Submit the form or add contact to trigger list
4. Wait 24 hours; confirm SMS arrives at the phone number
5. If SMS doesn't send, check: (a) phone number format (must be valid), (b) SMS balance in GHL account, (c) SMS provider status (GHL uses Twilio; verify no outage)

**Common issues**:
- **SMS doesn't send**: Phone number format is wrong (e.g., missing country code). GHL expects +1 for US. Normalize all phone numbers before sending.
- **SMS sends but contact is on do-not-call list**: GHL respects TCPA do-not-call lists; confirm contact is not on a DNC registry.
- **Contact gets SMS but replies don't trigger response workflows**: Confirm SMS provider is set up in GHL Settings > SMS > SMS Provider (should be Twilio or similar).

**Compliance checklist** (before sending any SMS):
- [ ] Contact has explicitly opted into SMS (manual tag or form checkbox)
- [ ] Contact does NOT have an active "opted out" tag
- [ ] Every SMS includes unsubscribe instructions (GHL auto-includes "Reply STOP to unsubscribe")
- [ ] No SMS sent before 9 AM or after 9 PM contact's local time (optional but recommended)
- [ ] SMS frequency is reasonable (no more than 1 per day for the same contact)
- [ ] Contact is not on US TCPA do-not-call registry (if applicable)
- [ ] Contact is not in an EU member state (use email instead; SMS may violate GDPR)
- [ ] Contact is not in Canada without prior express written consent (CASL requirement)

---

### Workflow 3: Appointment Booking Automation

**Purpose**: Send an appointment booking link (Calendly, your GHL booking page, or Acuity Scheduling) to leads who engaged with follow-ups.

**Who uses this**: Service businesses, agencies, SaaS companies (anyone with sales calls).

**Setup** (45 minutes):

1. **Trigger**: Contact clicked SMS link OR contact replied to SMS with "YES"
2. **Condition**: 
   - Contact has phone number
   - Contact does NOT have tag "appointment_scheduled"
3. **Action 1**: Send email
   - Subject: "Let's find a time to chat—click to schedule"
   - Body: Warm message + embedded Calendly link or GHL booking link
   - Include: "Pick a time that works for you at [link] or reply with your preferred times"
4. **Delay**: 2 hours
5. **Condition** (branch point): Did contact click the booking link?
   - YES → Path A: Create task "Call [contact name] on [appointment date]" for sales rep
   - NO → Path B: Send SMS reminder (see Workflow 2)
6. **Action 2a (Path A)**: Create a task
   - Assigned to: [Sales rep]
   - Due date: [Contact's appointment date]
   - Title: "Call [contact name] - [deal value]"
   - Description: "[Contact company] - [contact notes]"
7. **Action 2b (Path B)**: Send SMS reminder
   - Message: "Still interested? Book a call here: [link] or reply with your preferred time"
8. **Activate**: Turn automation ON

**Testing** (15 minutes):
1. Create a test contact; trigger the booking email
2. Click the booking link; schedule an appointment
3. Wait for the task to appear in GHL Tasks (assigned to you or a team member)
4. Confirm task includes appointment date and contact details

**Common issues**:
- **Booking link doesn't work**: Verify Calendly or GHL booking page URL is correct and public
- **Task doesn't create**: Confirm you have a default team member selected for task assignment
- **Contact books appointment but no task appears**: Confirm the appointment booking tool is integrated with GHL (Calendly integration, GHL booking page, Acuity Scheduling)

---

### Workflow 4: If No RSVP—Smart Escalation with Branches (Simplified Version)

**Purpose**: If a lead books an appointment but doesn't show up, automatically follow up with a friendly re-engagement message and offer to reschedule.

**Who uses this**: High-ticket sales, agencies, service businesses.

**Simplified version for beginners** (avoid complex conditions; focus on core logic):

1. **Trigger**: Contact has tag "appointment_no_show" (manually add this after appointment was missed, or use calendar integration to auto-tag)
2. **Condition**: None (run for all no-shows)
3. **Action 1**: Send email
   - Subject: "We missed you—let's find another time"
   - Body: Friendly apology + link to reschedule + offer to reschedule via phone
4. **Delay**: 24 hours
5. **Action 2**: Send SMS
   - Message: "Hi [First Name], we didn't connect on [missed date]. Still interested? Let's reschedule: [link]"
6. **Delay**: 72 hours
7. **Condition** (branch point): Did contact reschedule or reply?
   - YES → Remove tag "appointment_no_show"; move to Path A (Qualified)
   - NO → Path B (move to cold list; stop outreach)
8. **Action 3a (Path A)**: Send email: "Great! Looking forward to our call on [new date]"
9. **Action 3b (Path B)**: Remove from active lists; add tag "cold"; move to low-frequency nurture sequence

**Testing** (20 minutes):
1. Create a test contact; book an appointment
2. Skip the appointment
3. Manually tag contact with "appointment_no_show"
4. Wait for reschedule email and SMS to arrive
5. Click reschedule link; book new appointment
6. Confirm tag is removed and email is sent

**Advanced version** (for experienced users):
Add conditional branches for different response scenarios:
- If contact replies "Can't reschedule—not interested" → Path C (remove from all lists, mark as "rejected")
- If contact replies "Interested but need more info" → Path D (send case study + reschedule link)

---

### Workflow 5: Payment Reminders & Invoice Follow-Up

**Purpose**: When you send an invoice via GHL, automatically send reminders on Day 3, Day 7, and Day 14 if unpaid.

**Who uses this**: Agencies, consultants, service businesses with invoicing.

**Prerequisites**:
- Invoice created in GHL or via Zapier integration with Stripe/QuickBooks
- Contact has an associated invoice record in GHL

**Setup** (50 minutes):

1. **Trigger**: Invoice created for contact
2. **Action 1**: Send invoice email (GHL auto-sends; no action needed)
3. **Delay**: 3 days
4. **Condition** (branch point): Is invoice paid?
   - YES → Skip remaining actions (workflow ends)
   - NO → Continue to Day 3 reminder
5. **Action 2**: Send SMS reminder
   - Message: "Hi [First Name], just a friendly reminder: Invoice #[number] for $[amount] is due. Pay here: [payment link] or reply with questions."
6. **Delay**: 4 days (wait until Day 7)
7. **Condition** (branch point): Is invoice paid?
   - YES → Skip to final action (thank you email)
   - NO → Continue to Day 7 reminder
8. **Action 3**: Send email
   - Subject: "Invoice #[number] is overdue—let's settle up"
   - Body: "Your invoice is now 7 days overdue. If you've already paid, please disregard. Otherwise, please submit payment: [link]"
9. **Delay**: 7 days (wait until Day 14)
10. **Condition** (branch point): Is invoice paid?
    - YES → Thank you email
    - NO → Path B (escalation)
11. **Action 4a (paid)**: Send email: "Thank you for your payment! We appreciate your business."
12. **Action 4b (not paid)**: 
    - Send email: "Invoice is now 14 days overdue. If not paid by [date], we'll pause service."
    - Create task: "Follow up with [contact] on overdue invoice"
13. **Activate**: Turn automation ON

**Testing** (20 minutes):
1. Create a test invoice in GHL for $100
2. Mark it as unpaid
3. Wait 3 days (or manually trigger Day 3 reminder for testing)
4. Confirm SMS reminder arrives
5. Mark invoice as paid; confirm thank-you email is sent instead of further reminders

**Common issues**:
- **Reminders keep sending even after payment**: GHL doesn't auto-detect payment status from integrations. You must manually mark invoice as paid in GHL, or set up Zapier to auto-update when Stripe payment is received.
- **Wrong invoice amount in reminder**: Verify invoice field is correctly mapped in the email template (use `{{invoice_total}}` merge tag)

---

### Workflow 6: Welcome Sequence for New Customers (Post-Sale)

**Purpose**: After a customer is marked "won," automatically send a series of onboarding emails and training reminders to accelerate time-to-value.

**Who uses this**: SaaS, agencies, e-commerce (high customer lifetime value).

**Setup** (60 minutes):

1. **Trigger**: Deal moved to "Won" stage OR contact added to "Customers" list
2. **Action 1**: Send email #1 (Day 0)
   - Subject: "Welcome to [Company]! Your login info is inside."
   - Body: Include login credentials, quick-start guide link, support contact info
3. **Delay**: 1 day
4. **Action 2**: Send email #2 (Day 1)
   - Subject: "Getting started: 3 quick setup steps"
   - Body: Step-by-step onboarding (populate profile, invite team, integrate tools)
5. **Delay**: 2 days
6. **Action 3**: Send email #3 (Day 3)
   - Subject: "Done with setup? Here's your first success metric"
   - Body: Common first milestone (e.g., "Send your first campaign" or "Invite your first team member")
7. **Delay**: 3 days
8. **Action 4**: Create task for customer success rep
   - Assigned to: [Success manager]
   - Title: "30-day check-in call with [contact name]"
   - Due date: 30 days from now
9. **Delay**: 25 days (wait until Day 30)
10. **Condition** (branch point): Did customer success rep mark task as complete?
    - YES → Send email #4: "Loved chatting with you! Here's what we discussed: [summary]"
    - NO → Send reminder: "We're here to help—let's connect!"
11. **Activate**: Turn automation ON

**Testing** (15 minutes):
1. Move a test deal to "Won" stage
2. Confirm welcome email #1 arrives immediately
3. Wait 1 day (or manually trigger); confirm email #2 arrives
4. Wait for task to appear on success rep's queue
5. Mark task complete; confirm thank-you email is sent

---

### Workflow 7: Lead Scoring & Auto-Qualification

**Purpose**: Automatically score leads based on engagement and move high-scoring leads to "Qualified" stage for immediate sales follow-up.

**Who uses this**: B2B SaaS, agencies with high-volume lead capture.

**How it works**: Each engagement (email open, link click, appointment booked, SMS reply) adds points. When lead reaches 100 points, they're auto-qualified.

**Setup** (60 minutes):

1. **Trigger**: Contact added to "Sales Leads" list
2. **Action 1**: Set custom field "Lead Score" = 0
3. **Delay**: Wait for engagement
4. **Trigger**: Contact clicks email link (email engagement)
   - Action: Add 25 points to Lead Score
5. **Trigger**: Contact opens email (email engagement)
   - Action: Add 10 points to Lead Score
6. **Trigger**: Contact replies to SMS with "YES" (SMS engagement)
   - Action: Add 50 points to Lead Score
7. **Trigger**: Contact books appointment
   - Action: Add 100 points to Lead Score (auto-qualifies)
8. **Condition** (branch point, recurring): Does Lead Score >= 100?
   - YES → Path A: Move to "Qualified" stage + create task "Call qualified lead" for sales rep
   - NO → Path B: Continue scoring
9. **Activate**: Turn automation ON

**Testing** (25 minutes):
1. Create test contact; add to "Sales Leads" list
2. Check Lead Score = 0
3. Click an email link
4. Check Lead Score = 25
5. Open an email
6. Check Lead Score = 35
7. Book appointment
8. Check Lead Score = 135 and confirm contact moved to "Qualified" stage
9. Confirm task was created for sales rep

**Common issues**:
- **Lead Score doesn't update**: Verify email tracking is enabled (GHL Settings > Email > Track Opens and Clicks)
- **Lead Score increases but contact doesn't move to Qualified**: Confirm the condition branch is set to trigger when score >= 100 (not exactly 100)

---

### Workflow 8: SMS Nurture Sequence (Multi-Day Drip)

**Purpose**: Send a series of SMS messages over 5–7 days to leads who didn't convert immediately.

**Who uses this**: E-commerce, service businesses, high-urgency sales.

**SMS Compliance**: Each SMS must respect opt-in rules. Set up `sms_opt_in` and `sms_opted_out` tags before this workflow (see Workflow 2).

**Setup** (50 minutes):

1. **Trigger**: Contact added to "SMS Nurture" list OR contact replied to SMS with "No, not now"
2. **Condition**: 
   - Contact has phone number
   - Contact has tag `sms_opt_in`
   - Contact does NOT have tag `sms_opted_out`
3. **Action 1 (Day 1)**: Send SMS #1
   - Message: "Hey [First Name]! Just wanted to follow up. Still interested in [product]? Click here: [link]"
4. **Delay**: 2 days
5. **Condition** (branch point): Did contact click link or reply?
   - YES → Path A: Move to "Engaged" list; remove from nurture
   - NO → Path B: Continue to Day 3 SMS
6. **Action 2 (Day 3)**: Send SMS #2 (Path B)
   - Message: "[Social proof—customer success story] 'I went from [problem] to [solution] in 30 days!' —[Customer name]. Ready to try? [link]"
7. **Delay**: 2 days
8. **Action 3 (Day 5)**: Send SMS #3
   - Message: "Last chance! This week only: [discount/offer]. Book a call: [link] or reply YES"
9. **Delay**: 2 days
10. **Condition** (branch point): Did contact click or reply?
    - YES → Path A: Move to "Interested" list + send proposal email
    - NO → Path B: Move to "Not Interested" list; remove from nurture
11. **Activate**: Turn automation ON

**Testing** (20 minutes):
1. Add test contact to "SMS Nurture" list with `sms_opt_in` tag
2. Confirm SMS #1 arrives on Day 1
3. Don't click the link
4. Wait 2 days; confirm SMS #2 arrives
5. Click the link
6. Confirm contact moved to "Engaged" list and no more SMS messages are sent