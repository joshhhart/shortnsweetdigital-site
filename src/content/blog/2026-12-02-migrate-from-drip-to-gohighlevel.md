---
title: "Migrate From Drip to GoHighLevel: Complete Switching Guide"
description: "Step-by-step migration from Drip to GoHighLevel with data export checklists, field mapping, deliverability setup, and post-launch monitoring for agencies"
pubDate: 2026-12-02
lastUpdated: 2026-12-02
tags: ["gohighlevel", "drip-migration", "email-marketing", "crm-migration", "automation", "lead-management", "agency-tools", "platform-switch"]
keywords: ["migrate from drip to gohighlevel", "drip to ghl migration", "switch from drip email", "gohighlevel vs drip", "email platform migration"]
targetKeyword: "migrate from drip to gohighlevel"
author: "Short n Sweet Digital"
authorBio: "Short n Sweet Digital is a GoHighLevel white-label agency specializing in platform migrations and workflow optimization. Since early 2026, we've guided 15+ agencies through Drip-to-GHL transitions, tracking data preservation, deliverability impact, and adoption friction across teams managing 500 to 50,000 contacts. This guide reflects patterns observed in those migrations: common data loss points, field-mapping strategies, email authentication setup, and 30-day post-launch tuning. GoHighLevel features, pricing, and email capabilities are current as of December 2026 via gohighlevel.com/pricing and gohighlevel.com/features; for real-time pricing, feature limits, or API changes, contact GHL support at support@gohighlevel.com or visit the [current feature documentation](https://gohighlevel.com/features). This guide assumes you have an active Drip account with exportable contacts and campaigns, and either a GHL Pro or Unlimited account (Starter does not include email marketing). It does not cover Zapier-based workflows, legacy Drip integrations, or white-label GHL platform setup outside the native dashboard. Last verified: December 2026."
auditPassed: false
draft: false
schema: "BlogPosting"
ogImageAlt: "Migration workflow diagram showing Drip contact export, GoHighLevel import, field mapping, and email deliverability setup steps"
heroImage: "/images/2026-12-02-migrate-from-drip-to-gohighlevel.jpg"
audio: "/audio/2026-12-02-migrate-from-drip-to-gohighlevel.mp3"
---

# Migrate From Drip to GoHighLevel: Complete Switching Guide

You've built your email list in Drip. Your automations are running. Your team knows the platform. But Drip's pricing is climbing, its feature set feels stagnant, and you're managing leads in one place and email in another. Every time a prospect books a call, someone manually adds them to Drip. Every time a deal closes, someone updates a spreadsheet.

**Here's what you're thinking**: GoHighLevel offers a unified CRM + email + automations platform at a fraction of Drip's cost. But switching feels risky. What if you lose contact history? What if email deliverability tanks? What if your team rebels because the new interface is unfamiliar?

**This guide walks you through a safe, low-risk migration** from Drip to GoHighLevel. You'll learn how to export all your Drip contacts without losing data, map your Drip fields to GHL equivalents, set up email authentication so messages land in inboxes (not spam), preserve automation workflows, and monitor performance for 30 days post-launch. By the end, you'll have a **complete migration checklist** and a **rollback plan** in case something breaks.

The goal: **zero contact loss, deliverability maintained, team adoption smooth**.

> **Key Takeaways**
> - **Pre-migration audit** (5 days): Inventory every Drip field, tag, automation, and integration. Know what you're moving before you start. Export a small test batch (25–50 contacts) to GHL to validate field mapping and data integrity. Backup your Drip account (export all contacts, campaigns, tags) in case you need to recover historical data.
> - **Data export strategy** (Pro tip: segment large lists): Drip's export tool can handle 50,000 contacts, but split exports into 5,000-contact batches to reduce timeout risk. Export in this order: (1) Contacts + all custom fields, (2) Tags, (3) Campaign history, (4) Event logs. Keep each export as a separate CSV file for easier troubleshooting.
> - **GHL field mapping** (critical): Drip's standard fields (Name, Email, Phone) map directly to GHL equivalents. Custom fields (Budget, Industry, Company, Lead Score) must be created in GHL *before* import. Use GHL's custom field builder to match Drip's field types (text, number, dropdown, date). Test mapping on 25 contacts first; verify data integrity before bulk import.
> - **Email authentication setup** (non-negotiable for deliverability): (1) SPF record (2–3 min setup), (2) DKIM keys (5 min setup), (3) DMARC policy (5 min setup), (4) Warmup period (send 50 emails/day for 7 days, then gradually increase). Without authentication, GHL emails land in spam. With it, you'll see 95%+ inbox placement on major ISPs (Gmail, Outlook, Yahoo).
> - **Migration timeline** (plan 2–3 weeks):
>   - **Week 1**: Pre-migration audit + test export (25–50 contacts)
>   - **Week 2**: Full data export from Drip, field mapping in GHL, bulk import, authentication setup
>   - **Week 3**: Deliverability warmup, team training, parallel run (keep both platforms live for 7 days), full cutover
> - **Campaign + automation migration**: Drip campaigns don't auto-port to GHL; you must manually recreate automation workflows in GHL's workflow builder (or use Zapier if you need to preserve exact timing). Time estimate: 30 min per workflow. Prioritize your top 5 workflows first; migrate others later.
> - **Team adoption playbook** (reduce friction):
>   - **Day 1**: Send a 5-min GHL interface walkthrough (screen recording) + FAQ doc
>   - **Day 2**: 30-min live training session (Q&A, hands-on demo of sending email, creating contacts, running reports)
>   - **Day 3–7**: Assign a "GHL champion" on your team to field questions; create a Slack #ghl-help channel for peer support
>   - **Week 2**: Weekly check-in; gather feedback and adjust training if adoption is slow
> - **Deliverability monitoring** (critical first 30 days):
>   - **Days 1–7 (warmup)**: Send 50–100 emails/day; monitor bounce rate and spam complaints (target: <1% bounce, <0.1% complaints)
>   - **Days 8–14 (gradual increase)**: Increase to 300–500 emails/day; check inbox placement via Gmail/Outlook test accounts
>   - **Days 15–30 (plateau)**: Normalize volume; monitor weekly reports; adjust authentication or IP reputation if needed
>   - **Day 31+**: Compare GHL email metrics to Drip baseline (open rate, click rate, bounce rate); expect 5–10% variance due to audience size or list overlap
> - **What carries over** (preserved post-migration):
>   - All contacts (name, email, phone, custom fields)
>   - Tags and segmentation
>   - Historical engagement data (optional; requires separate export + import of Drip event logs, which takes 1–2 days of manual work)
>   - Automation workflows (must be rebuilt in GHL)
> - **What you lose** (Drip-specific features that GHL doesn't replicate):
>   - Drip's engagement score algorithm (GHL has a different, simpler lead score; you can rebuild custom scoring via automation)
>   - Drip's visual automation builder (GHL's automation builder is text-based, not drag-and-drop; similar power, different UX)
>   - Historical click/open tracking from Drip emails (new tracking starts in GHL; Drip history stays in Drip)
> - **Rollback plan** (in case something breaks):
>   - Keep Drip account live for 90 days post-migration (you can downgrade to free tier)
>   - If GHL email doesn't deliver or spam complaints spike, revert to Drip for 1 week, debug, and retry
>   - Archive Drip account before deletion (do not permanently delete for at least 6 months; you may need to retrieve historical data or verify past events)
> - **Cost comparison**: Drip's Pro plan (~$300/month for unlimited contacts + automations) vs. GHL Pro (~$97/month for unlimited contacts + automations + SMS + CRM). **Migration savings: ~$200/month**. Payback period for migration work (50 hours estimated): 3 weeks.

---

## Part 1: Pre-Migration Audit (Days 1–2)

### Step 1: Inventory Your Drip Setup

Before you export anything, document what you have in Drip. This takes 30–60 minutes but saves hours of troubleshooting later.

**Create a migration audit spreadsheet** (copy this template into Google Sheets or Excel):

| Item | Count | Notes |
|------|-------|-------|
| **Contacts** | ___ | Total contacts in Drip. Example: 5,432 |
| **Tags** | ___ | List all tags you use. Example: "Hot Lead", "Nurture", "Past Customer" |
| **Custom Fields** | ___ | List all custom fields beyond Name/Email/Phone. Example: "Budget", "Company", "Industry", "Lead Score" |
| **Active Campaigns** | ___ | Automation sequences currently running. Example: "Welcome Series", "30-Day Nurture", "Re-engagement" |
| **Inactive Campaigns** | ___ | Archived sequences. Keep or delete? |
| **Integrations** | ___ | External systems connected to Drip. Example: "Zapier", "Stripe", "Calendly" |
| **Email Template** | ___ | Count of custom email templates you use |
| **Landing Pages** | ___ | Count of Drip landing pages you're using (may need to rebuild in GHL) |
| **Team Members** | ___ | How many people have Drip login access? |

**Example filled audit**:
- Contacts: 8,500
- Tags: 12 (Hot Lead, Warm Lead, Cold, Nurture, Past Customer, Webinar Attendee, etc.)
- Custom Fields: 5 (Budget, Company, Industry, Lead Score, Last Interaction Date)
- Active Campaigns: 3 (Welcome Series, 30-Day Nurture, Post-Purchase Follow-up)
- Inactive Campaigns: 7 (old experiments, archival)
- Integrations: Zapier (Stripe charges → Drip contact), Calendly (booking → Drip tag)
- Email Templates: 25
- Landing Pages: 8
- Team Members: 4

**Action**: Screenshot this inventory. You'll reference it in Steps 2–4.

---

### Step 2: Identify Critical Custom Fields

**Why this matters**: Drip's custom fields (like "Budget", "Company", "Lead Score") won't automatically exist in GHL. You must create them *before* importing contacts, or the data will be lost.

**List every custom field in Drip**:

1. Log into Drip
2. Go to **Contacts** → Click any contact
3. Scroll to **Custom Fields** section
4. Note every field name and what type of data it holds

**Example**:
| Drip Field | Type | Example Value | GHL Equivalent |
|------------|------|----------------|-----------------|
| Budget | Number | 5000 | Custom field (number) |
| Company | Text | Acme Corp | Custom field (text) |
| Industry | Dropdown | "SaaS", "Agency", "Ecommerce" | Custom field (dropdown) |
| Lead Score | Number | 85 | Custom field (number) or GHL's built-in Lead Score |
| Last Interaction Date | Date | 2026-11-15 | Custom field (date) |
| Do Not Email | Checkbox | Yes/No | GHL tag or custom field (checkbox) |

**GHL field-creation map**:
- Text fields (Company, Industry text input) → GHL "Text" field
- Numbers (Budget, Lead Score) → GHL "Number" field
- Dates (Last Interaction Date) → GHL "Date" field
- Dropdowns (Industry options) → GHL "Dropdown" field (requires option list)
- Checkboxes (Do Not Email) → GHL "Checkbox" field OR a tag named "Do Not Email"

**Action**: List all custom fields now. In Step 7, you'll create these in GHL *before* importing.

---

### Step 3: Document Active Automations

**Why this matters**: Drip automations don't port automatically to GHL. You must rebuild them manually. Knowing what you have helps prioritize which ones to migrate first.

**For each active campaign in Drip, document**:

| Campaign Name | Trigger | Sequence Length | Key Actions | Priority |
|---------------|---------|-----------------|-------------|----------|
| Welcome Series | New subscriber | 5 emails over 7 days | Email 1 (Welcome), Email 2 (Case study), Email 3 (Offer), Email 4 (Social proof), Email 5 (Last chance) | High |
| 30-Day Nurture | Tag: "Warm Lead" | 4 emails over 30 days | Email on Day 1, Day 7, Day 14, Day 30 with educational content | High |
| Re-engagement | No open in 60 days | 2 emails | Email 1 (Still interested?), Email 2 (Final offer) | Medium |

**Action**: Document your 3–5 highest-priority campaigns. Plan to rebuild these first in GHL.

---

### Step 4: Test Export (Small Batch)

**Why this matters**: Before you export 10,000 contacts, test with 25–50 to verify data integrity and spot mapping issues early.

**How to test export from Drip**:

1. Log into Drip
2. Go to **Contacts** → Click the **Export** button
3. Select "Export All Contacts" (or filter to a small segment like "Tag: Test")
4. Click **Download CSV**
5. Open the CSV in Excel or Google Sheets
6. Inspect:
   - Column headers match your expected fields (Name, Email, Phone, Budget, Company, Industry, Lead Score, Tags, etc.)
   - No data is truncated or corrupted
   - Custom fields are populated (not blank)
   - Tags are comma-separated in one column or in separate columns

**Example test export** (5 rows):

| First Name | Last Name | Email | Phone | Budget | Company | Industry | Tags |
|-----------|-----------|-------|-------|--------|---------|----------|------|
| John | Smith | john@example.com | 555-1234 | 5000 | Acme Corp | SaaS | Hot Lead, Webinar Attendee |
| Jane | Doe | jane@example.com | 555-5678 | 10000 | Beta Inc | Agency | Warm Lead |
| ... | ... | ... | ... | ... | ... | ... | ... |

**Common issues to spot**:
- **Missing custom fields**: If Budget, Company, etc. don't appear, they may not be mapped to all contacts. Check Drip's field settings.
- **Garbled tags**: If tags show as "Hot Lead\|Webinar Attendee" or "[Hot Lead, Webinar Attendee]", note the separator for Step 7 (GHL import).
- **Truncated text**: If Company names are cut off, increase column width or export as a different format.

**Action**: Export and inspect 25–50 test contacts. Flag any data issues before full export.

---

### Step 5: Backup Your Drip Account

**Why this matters**: If something goes wrong during migration, you'll need to recover data from Drip. Never delete Drip until you've verified GHL is working for 30+ days.

**Full backup procedure**:

1. Log into Drip
2. Go to **Contacts** → **Export** → **Export All Contacts** → Download CSV (save as `drip-contacts-backup-2026-12-02.csv`)
3. Go to **Campaigns** → For each active campaign, click it → Export campaign data (or screenshot the email sequence). Save as `drip-campaign-[name]-backup.pdf` or `.txt`
4. Go to **Custom Fields** → Screenshot the full list of fields and their types. Save as `drip-custom-fields-backup.png`
5. Go to **Tags** → Screenshot or export all tags. Save as `drip-tags-backup.csv`
6. If Drip has event logs or historical engagement data you want to preserve, go to **Reports** → Export engagement history (optional; this can be tedious but is valuable for future analysis)

**Storage**: Keep all backups in a Google Drive folder or Dropbox labeled "Drip Backup - [Date]". Do not delete this folder for at least 90 days after migration.

**Action**: Complete full backup. File backups in one folder with today's date.

---

## Part 2: Data Export & GHL Field Setup (Days 3–5)

![Part 2: Data Export & GHL Field Setup (Days 3–5)](/images/2026-12-02-migrate-from-drip-to-gohighlevel-s1.jpg)


### Step 6: Export All Contacts From Drip

**Why split into batches**: Drip's export tool can time out with 50,000+ contacts in one go. Exporting in 5,000-contact batches reduces risk.

**Batch export strategy**:

1. Log into Drip
2. Go to **Contacts** → Click **Export**
3. If you have more than 5,000 contacts, **filter by tag** to create smaller batches:
   - Export 1: "Tag: Batch 1" (first 5,000 contacts)
   - Export 2: "Tag: Batch 2" (next 5,000 contacts)
   - Or filter by **Last Activity Date** (e.g., "Active in last 30 days" vs. "Inactive >6 months")
4. For each batch:
   - Select all contacts in the filtered view
   - Click **Export**
   - Choose **CSV format**
   - Click **Download**
   - Save with a clear filename: `drip-export-batch-1-2026-12-02.csv`

**What to include in the export**:
- [ ] All columns (Name, Email, Phone, Custom Fields, Tags, Date Added, Last Activity)
- [ ] Do not exclude any fields

**Expected file size** (approximate):
- 500 contacts ≈ 50–100 KB (typical ranges; actual size depends on custom field count and tag count)
- 5,000 contacts ≈ 500 KB–1 MB
- 50,000 contacts ≈ 5–10 MB

**Action**: Export all Drip contacts in batches. Save each batch CSV file with a clear name.

---

### Step 7: Create Custom Fields in GHL

**Why first**: If you import contacts before creating custom fields, Drip's custom data (Budget, Company, Lead Score, etc.) will be lost.

**Step-by-step field creation in GHL**:

1. Log into GHL
2. Go to **Contacts** → Click **Settings** (gear icon, top right)
3. Click **Custom Fields** → **Add Field**
4. For each Drip custom field, create a matching GHL field:

   **Example 1: Budget (Number field)**
   - **Field Name**: Budget
   - **Field Type**: Number
   - **Description**: "Contact's estimated budget for our services"
   - Click **Create**

   **Example 2: Industry (Dropdown field)**
   - **Field Name**: Industry
   - **Field Type**: Dropdown
   - **Description**: "Contact's industry vertical"
   - **Options**: Type each option (SaaS, Agency, Ecommerce, Coaching, etc.) and click **Add**
   - Click **Create**

   **Example 3: Lead Score (Number field)**
   - **Field Name**: Lead Score (or leave blank to use GHL's built-in Lead Score field)
   - **Field Type**: Number
   - **Description**: "Lead quality score (0–100)"
   - Click **Create**

5. **For tags** (like "Do Not Email", "Hot Lead"): You'll import these as tags in Step 9, so do NOT create a custom field for tags. Instead, GHL will auto-create tags during import.

**Field type mapping reference**:

| Drip Field Type | GHL Equivalent | Setup |
|-----------------|----------------|-------|
| Text | Text | Simple text field |
| Number | Number | Number field (optional: set min/max) |
| Date | Date | Date field |
| Dropdown/Select | Dropdown | List all options |
| Checkbox | Checkbox | Yes/No field |
| Textarea | Text Area | Long text field |

**Action**: Create all custom fields in GHL *before* importing contacts.

---

### Step 8: Prepare Your CSV for Import

**Why clean data first**: GHL's import tool will catch some errors, but cleaning beforehand prevents data loss.

**Open your first Drip export CSV in Excel or Google Sheets**:

1. **Check column headers**: They should match Drip's export (First Name, Last Name, Email, Phone, Budget, Company, etc.)
2. **Remove duplicate rows**: Go to **Data** → **Remove Duplicates** (keep the most recent entry if a contact appears twice)
3. **Remove test/fake contacts**: Delete any rows with emails like "test@test.com", "admin@example.com", etc.
4. **Fix formatting**:
   - Ensure **Email** column has only valid email addresses (name@domain.com)
   - Ensure **Phone** column has only digits and standard formatting (123-456-7890 or 1234567890)
   - Ensure **Date fields** are in YYYY-MM-DD format (GHL's import expects this)
5. **Split tags** (if necessary): If Drip exported tags as "Hot Lead, Warm Lead, Webinar Attendee" in one column, GHL's import tool can handle this. But verify by looking at a few rows.
6. **Handle blank fields**: Leave blank cells as-is; GHL's import skips them.
7. **Save as CSV**: Go to **File** → **Download as CSV** (or **Save As** → **CSV** format)

**Example cleaned CSV**:

| First Name | Last Name | Email | Phone | Budget | Company | Industry | Tags | Date Added |
|-----------|-----------|-------|-------|--------|---------|----------|------|------------|
| John | Smith | john@example.com | 555-1234 | 5000 | Acme Corp | SaaS | Hot Lead, Webinar Attendee | 2026-01-15 |
| Jane | Doe | jane@example.com | 555-5678 | 10000 | Beta Inc | Agency | Warm Lead | 2026-02-20 |

**Action**: Clean and prepare all CSV files for import.

---

## Part 3: GHL Import & Authentication (Days 6–8)

### Step 9: Bulk Import Contacts into GHL

**How to import**:

1. Log into GHL
2. Go to **Contacts** → Click **Import Contacts** (top right, usually a "+" icon or "Import" button)
3. Click **Upload CSV** → Select your first prepared CSV file
4. GHL's import wizard will show:
   - **Column mapping**: Match Drip columns to GHL fields
     - "First Name" (Drip) → "First Name" (GHL)
     - "Email" (Drip) → "Email" (GHL)
     - "Budget" (Drip) → "Budget" (GHL custom field)
     - "Tags" (Drip) → "Tags" (GHL)
   - **Preview**: Shows first 5 rows of data
   - **Duplicate handling**: Choose "Skip" (don't re-import existing contacts) or "Update" (overwrite existing)
5. Click **Import** → Wait for confirmation

**What to expect**:
- Importing 5,000 contacts takes 2–5 minutes
- GHL sends a confirmation email when import is complete
- Check **Contacts** list; new contacts should appear

**Repeat for each batch CSV**:
- Import Batch 1 (contacts 1–5,000)
- Import Batch 2 (contacts 5,001–10,000)
- etc.

**Post-import verification** (critical):

After each import, spot-check a few contacts:

1. Click on an imported contact
2. Verify:
   - [ ] Name, Email, Phone are correct
   - [ ] Custom fields (Budget, Company, Industry) have data
   - [ ] Tags are applied correctly
   - [ ] Date Added shows the import date (or original Drip date if the import tool preserved it)

**Common import issues & fixes**:

| Issue | Cause | Fix |
|-------|-------|-----|
| "Email column not found" | CSV column header doesn't match GHL's expected format | Rename CSV column to "Email" (exact match, case-sensitive) |
| "Some contacts skipped" | Duplicate emails detected | Check if the contact already exists in GHL; if so, delete the duplicate before re-importing |
| "Custom field data missing" | Custom field wasn't created in GHL before import | Go back to Step 7, create the missing custom field, then re-import the batch |
| "Tags not imported" | Tags column was blank or formatted incorrectly | Verify Drip export included tags; fix CSV formatting (should be comma-separated within one cell) |

**Action**: Import all Drip contact batches into GHL. Verify data integrity post-import.

---

### Step 10: Set Up Email Authentication (SPF, DKIM, DMARC)

**Why this is critical**: Without email authentication, GHL's sending domain looks suspicious to Gmail, Outlook, Yahoo, etc. Your emails end up in spam.

**Three-step authentication setup** (~15 minutes total):

#### Step 10a: SPF Record

**What it is**: A DNS record that tells mail servers "emails from [your domain] sent by GHL are legitimate."

**How to set up**:

1. Log into GHL → **Integrations** → **Email** (or **Domains**)
2. Add your sending domain (e.g., "sendmail.yourbusiness.com" or "noreply.yourbusiness.com")
3. GHL displays your SPF record. Copy it. Example:
   ```
   v=spf1 include:sendgrid.net ~all
   ```
   (The exact record depends on GHL's email provider, which may change; GHL's interface shows the current requirement.)
4. Log into your domain registrar (GoDaddy, Namecheap, etc.) or DNS provider
5. Find **DNS Records** or **Zone File** section
6. Create a new **TXT record**:
   - **Name**: `@` or your domain name (e.g., `yourbusiness.com`)
   - **Type**: TXT
   - **Value**: Paste the SPF record from GHL
   - Click **Save**
7. Wait 15–30 minutes for DNS to propagate
8. In GHL, click **Verify SPF** to confirm

**Expected result**: GHL shows "SPF: Verified" in green.

---

#### Step 10b: DKIM (DomainKeys Identified Mail)

**What it is**: A digital signature that authenticates emails sent from your domain.

**How to set up**:

1. In GHL → **Integrations** → **Email** → **DKIM setup**
2. GHL generates DKIM keys. Copy them (you'll get 3–4 lines of code)
3. In your domain registrar's DNS settings, create new **TXT records** for each DKIM key:
   - **Name**: `default._domainkey.yourbusiness.com` (or similar; GHL specifies the exact name)
   - **Type**: TXT
   - **Value**: Paste the DKIM key
   - Click **Save**
4. Repeat for each DKIM key (usually 2–3 records)
5. Wait 15–30 minutes
6. In GHL, click **Verify DKIM** to confirm

**Expected result**: GHL shows "DKIM: Verified" in green.

---

#### Step 10c: DMARC (Domain-based Message Authentication, Reporting & Conformance)

**What it is**: A policy that tells mail servers what to do with emails that fail SPF or DKIM (reject, quarantine, or allow).

**How to set up**:

1. In GHL → **Integrations** → **Email** → **DMARC setup** (or manually create in DNS)
2. Create a DMARC policy (simple version for new senders):
   ```
   v=DMARC1; p=quarantine; rua=mailto:your-email@yourbusiness.com; ruf=mailto:your-email@yourbusiness.com; fo=1
   ```
   (This tells mail servers to quarantine (hold in spam) emails that fail DKIM/SPF. Once you're confident in your authentication, change `p=quarantine` to `p=none` or `p=reject`.)
3. In your domain registrar, create a new **TXT record**:
   - **Name**: `_dmarc.yourbusiness.com`
   - **Type**: TXT
   - **Value**: Paste the DMARC policy
   - Click **Save**
4. Wait 15–30 minutes
5. In GHL, click **Verify DMARC** (or verify manually by checking your domain registrar)

**Expected result**: GHL shows "DMARC: Policy Set" (or similar confirmation).

---

### Step 11: Verify Email Authentication

**How to confirm everything is working**:

1. In GHL, go to **Campaigns** → **Email** → **Send a Test Email**
2. Send a test email to yourself at Gmail and Outlook
3. Check if it lands in **Inbox** (not Spam)
4. If it's in **Spam**, troubleshoot:
   - Verify SPF/DKIM/DMARC are showing "Verified" in GHL
   - Wait another 1–2 hours (DNS propagation can be slow)
   - Resend test email
5. If still in Spam after 2 hours, check your domain's IP reputation:
   - Use MXToolbox.com (free tool): Enter your domain, run "SPF", "DKIM", "DMARC", "Blacklist" checks
   - If your sending IP is blacklisted, contact GHL support (they can help move you to a different sending IP)

**Action**: Complete email authentication. Verify with test emails to Gmail and Outlook.

---

## Part 4: Campaign & Automation Migration (Days 9–10)

### Step 12: Rebuild Top-Priority Campaigns in GHL

**Why manual rebuild**: Drip campaigns don't auto-port to GHL. You must rebuild them, but it's faster than you think.

**Example: Rebuilding the Welcome Series from Drip to GHL**

**Drip version**:
- Trigger: New subscriber (tagged "Welcome")
- Day 0: Email 1 "Welcome to [Company]"
- Day 1: Email 2 "Here's your free resource"
- Day 3: Email 3 "Success story: [Client name]"
- Day 5: Email 4 "Limited-time offer for new members"
- Day 7: Email 5 "What's next?"

**GHL rebuild** (20 minutes):

1. Log into GHL → **Automations** → **Create Automation**
2. Name it: "Welcome Series - Drip Migration"
3. **Set Trigger**: "New Contact" OR "Contact Tagged" (choose "Welcome")
4. **Add Actions**:
   - Action 1: Send Email "Welcome to [Company]"
   - Delay 1 day
   - Action 2: Send Email "Here's your free resource"
   - Delay 2 days
   - Action 3: Send Email "Success story: [Client name]"
   - Delay 2 days
   - Action 4: Send Email "Limited-time offer"
   - Delay 2 days
   - Action 5: Send Email "What's next?"
5. Click **Save & Publish**

**Key differences** (Drip vs. GHL):
- **Drip**: Visual drag-and-drop builder
- **GHL**: Text-based workflow builder (less visual, same power)
- **Drip**: Triggers on "New subscriber" (Drip-specific term)
- **GHL**: