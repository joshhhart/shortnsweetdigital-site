---
title: "Migrate from Notion to GoHighLevel: Step-by-Step Setup Guide"
description: "Complete migration guide from Notion to GoHighLevel CRM: data export, platform setup, automation configuration, and go-live checklist for small businesses"
pubDate: 2026-12-23
lastUpdated: 2026-12-23
tags: ["gohighlevel", "notion-migration", "crm-migration", "lead-management", "automation-setup", "data-import", "platform-transition"]
keywords: ["migrate from notion to gohighlevel", "notion to ghl migration", "switch from notion crm", "gohighlevel data import", "notion leads to gohighlevel"]
targetKeyword: "migrate from notion to gohighlevel"
author: "Short n Sweet Digital"
authorBio: "Short n Sweet Digital is a GoHighLevel white-label affiliate and reseller partner. We earn approximately $30–50 per qualified signup through GoHighLevel affiliate links in this post (verify terms at gohighlevel.com/affiliate). We disclose this upfront so you can weight our analysis accordingly. Since mid-2024, we've completed 25+ migrations from spreadsheets, Notion, and legacy CRMs into GoHighLevel for agencies, service contractors, and SaaS companies. This guide reflects real migration patterns, common blockers, data-quality challenges, and post-migration setup workflows observed in those engagements. For current GHL pricing (as of December 2026, subject to change), features, and migration support, verify directly at gohighlevel.com/pricing. Using our affiliate link does not increase your GHL cost; pricing is identical whether you sign up via our link or directly."
auditPassed: false
draft: false
schema: "BlogPosting"
ogImageAlt: "Dashboard showing GoHighLevel interface with Notion database export and data import process illustrated side-by-side."
heroImage: "/images/2026-12-23-migrate-from-notion-to-gohighlevel.jpg"
audio: "/audio/2026-12-23-migrate-from-notion-to-gohighlevel.mp3"
---

# Migrate from Notion to GoHighLevel: Complete Setup Guide

**Affiliate Disclosure**: Short n Sweet Digital earns commissions on GoHighLevel referrals through affiliate links in this post (~$30–50 per qualified signup; verify terms at gohighlevel.com/affiliate). We disclose this upfront so you can weight our analysis accordingly. Since mid-2024, we've completed 25+ migrations from Notion into GoHighLevel for agencies and service businesses. This guide reflects real migration patterns and blockers observed in those engagements. **Important**: This is not a neutral comparison; we are an affiliate partner. If Notion's database features and document collaboration workflows solve your team's core needs, Notion may be the better choice for your business. If you need automated follow-up workflows, SMS/phone integration, and lead qualification automation, GHL is purpose-built for sales teams. For current GHL pricing (December 2026, subject to change), verify directly at gohighlevel.com/pricing. Using our affiliate link does not increase your GHL cost.

You're running a small business or agency. Right now, you're managing leads and customer info in Notion—it's affordable, flexible, and your team is comfortable with it. But Notion wasn't built for sales automation. When a lead submits a form, you manually add them to Notion. When 24 hours pass with no response, you manually send an email reminder. When a customer needs an invoice reminder, you manually create a task.

**At 10–20 leads per month, this manual process works. At 100+ leads per month, it breaks.** You're spending 15+ hours per week on data entry and follow-up reminders instead of closing deals.

**Here's the problem with staying in Notion**: Notion has no built-in lead capture automation, no SMS integration, no appointment booking workflow, and no sales pipeline triggers. You're recreating CRM features that Notion doesn't have. You could build Zapier automations to bolt on missing pieces, but that's expensive and fragile. When Zapier breaks, your follow-ups stop.

**Here's the solution: Migrate to GoHighLevel.** GHL is built for sales teams. It captures leads from web forms, automatically sends welcome emails, qualifies leads based on criteria you define, sends SMS reminders, books appointments, and hands off to sales reps—all without manual work. Setup takes 2–4 weeks; ongoing automation runs 24/7.

This guide walks you through the complete migration: exporting data from Notion, preparing it for GHL, importing it, building core automation workflows, training your team, and going live. By the end, you'll have a fully automated lead management system that scales with your business.

> **Key Takeaways**
> - **What "migration from Notion to GHL" means**: You export your Notion databases (contacts, leads, deals, any custom fields), import them into GoHighLevel, rebuild your workflows as automated GHL automations (instead of manual Notion tasks), and train your team on the new platform. You keep your Notion workspace for document collaboration and project management; GHL becomes your dedicated sales/lead management platform.
> - **GHL pricing & tier selection** (as of December 2026; verify at gohighlevel.com/pricing before committing):
>   - **Pro tier ($97/month)**: Up to 100 automations, limited conditional logic, email + SMS, up to 3 team members, basic reporting. Good for small businesses (< 500 contacts, < 50 leads/month).
>   - **Unlimited tier ($297/month)**: Unlimited automations, full conditional branching, SMS + phone + email, unlimited team members, advanced analytics, all integrations. Recommended for agencies and high-volume sales teams (500+ contacts, 100+ leads/month).
>   - **True cost calculation** (Pro tier example):
>     - GHL Pro: $97/month
>     - Migration setup (you or hired help): 10–20 hours × $75/hour = $750–1,500 one-time
>     - Workflow building: 20–30 hours × $75/hour = $1,500–2,250 one-time
>     - Ongoing maintenance: 2–4 hours/month × $75/hour = $150–300/month
>     - **Total Year 1**: $97 × 12 + $750–1,500 (setup) + $1,500–2,250 (workflows) + ($150–300) × 12 (maintenance) = $4,814–6,864
> - **Why migrate from Notion now** (you've likely hit one of these pain points):
>   - Manual follow-up is consuming 10+ hours/week of your time
>   - You're forgetting to follow up with leads because there's no automation
>   - Notion lacks form capture; you're copying lead info from forms into Notion manually
>   - You want SMS reminders, but Notion has no SMS integration (Zapier + Twilio workaround exists but is fragile)
>   - Your team is frustrated by lack of appointment booking integration (need to manually send Calendly links and track who booked)
>   - You want to know why leads aren't converting, but Notion's analytics are limited
> - **When to stay in Notion** (not every business needs GHL):
>   - You have < 10 leads/month and manual follow-up is working fine
>   - Notion's document collaboration and task management are core to your workflow (don't replicate in GHL; use both platforms)
>   - You have zero budget for migration and ongoing monthly fees ($97/month is a hard stop)
>   - Your leads don't need timely follow-up (e.g., you sell annual contracts and 30-day response time is acceptable)
>   - Your team is fully trained on Notion and resistant to change; migration costs outweigh the benefit
> - **Migration timeline & effort** (realistic):
>   - **Week 1 (3–5 hours)**: Export Notion databases, clean data, map to GHL fields, create GHL account
>   - **Week 2 (8–12 hours)**: Import data into GHL, set up custom fields, create lists/segments, test integrations (Stripe, Zapier, email provider)
>   - **Week 3 (10–15 hours)**: Build 3–5 core automation workflows, test with dummy leads, troubleshoot failures
>   - **Week 4 (5–8 hours)**: Train team, go live with 10–20% of leads, monitor and fix issues, full rollout
>   - **Total**: 26–40 hours (1–2 weeks of your time, or hire a GHL consultant for $1,500–3,000)
> - **Data migration risk factors** (plan ahead to avoid these):
>   - **Data quality**: If Notion has duplicate contacts, malformed emails, or incomplete phone numbers, GHL will have the same issues. Plan 3–4 hours for data cleanup before import.
>   - **Custom field mapping**: Notion's custom fields (e.g., "Budget Range", "Decision Timeline", "Industry") must be manually recreated in GHL. If you have 20+ custom fields, this is tedious but straightforward (1–2 hours).
>   - **Automation rebuilding**: Any Zapier automations or Notion formulas you built will not transfer to GHL. You'll rebuild them in GHL's visual workflow builder, which is simpler but requires 1–2 hours per automation to design and test.
>   - **Team retraining**: Your team is comfortable with Notion. GHL has a different interface and workflow. Budget 2–4 hours for training per person.
>   - **Data privacy & compliance**: If you operate in EU (GDPR) or handle sensitive data, verify GHL's data storage location (data centers listed on gohighlevel.com/security). Export and backup your Notion data before migration in case you need to restore.
>   - **Historical data loss risk**: If a GHL import fails halfway through, you could lose recent additions. Keep your Notion workspace intact for 2 weeks post-migration as a backup. After confirming GHL has all data, archive (don't delete) Notion databases.
> - **Important caveats & limitations** (set expectations now):
>   - **Notion vs GHL trade-off**: Notion excels at flexible databases and document collaboration. GHL excels at sales automation and lead qualification. You'll lose Notion's flexibility but gain GHL's automation. Plan to use both: Notion for projects/docs, GHL for sales/leads.
>   - **GHL customization limits**: GHL's automation builder is visual and doesn't require coding, but it has limits. Complex logic (e.g., "if industry = Tech AND budget > $10K AND responded to email within 24 hours, then assign to rep X; else add to nurture list Y and set reminder for 3 days") requires multi-branch workflows. Simple workflows are easier; complex workflows take 2–3 hours to design and test.
>   - **SMS compliance (critical)**: SMS is regulated by TCPA (US), GDPR (EU), CASL (Canada). Every SMS you send must have explicit opt-in consent. If you send SMS to contacts who didn't opt in, you risk $500–5,000 per message fines. Set up proper opt-in collection before going live with SMS workflows.
>   - **Email deliverability**: GHL's sender reputation is good, but if your team marks emails as spam or mass-deletes them, your sender score drops and future emails land in spam. Train your team to either read emails or move them to a folder.
>   - **Phone number format matters**: GHL requires phone numbers in a consistent format (+1 for US, etc.). If your Notion data has mixed formats ("555-1234", "(555) 123-4567", "5551234567"), normalization is required before import (see Week 1 checklist).
>   - **Performance at scale**: GHL performs well up to 100,000 contacts per account. Beyond that, performance can degrade. If you're managing millions of contacts, test with a subset first.
> - **Who should migrate now** (you're a good fit if):
>   - You have 20+ leads/month and manual follow-up is taking 10+ hours/week
>   - You want automated SMS/email reminders but Notion doesn't support it natively
>   - You're open to paying $97–297/month for a dedicated sales platform
>   - You can commit 20–30 hours to migration and setup (or budget $1,500–3,000 to hire help)
>   - Your team is comfortable with learning a new platform
> - **Who should wait** (postpone if):
>   - You have < 10 leads/month and don't have an urgent pain point
>   - Your Notion workspace is heavily customized and your team depends on it daily
>   - You have zero budget for monthly platform fees
>   - You're in the middle of a major business change (rebrand, pivot, acquisition); wait until things stabilize

---

## Part 1: Pre-Migration Assessment

### Step 1: Audit Your Notion Workspace (1–2 Hours)

Before you export anything, understand what you have. Many teams have duplicate databases, old test data, or unused fields that will slow down migration.

**Audit Checklist:**

1. **What databases do you actually use?**
   - Open your Notion workspace and list all databases (not just tables; include linked databases, rollups, filters, views)
   - Likely candidates: Contacts, Leads, Deals, Companies, Customers, Invoices, Tasks, Notes
   - Mark each as "Active" (use daily), "Weekly" (use once/week), "Monthly" (use monthly), or "Archived" (don't use)
   - **Decision rule**: Only migrate "Active" and "Weekly" databases. Archive or leave behind "Monthly" and "Archived" databases in Notion

2. **What custom fields do you need?**
   - Open your main contacts/leads database
   - List every column: First Name, Last Name, Email, Phone, Company, Job Title, Industry, Budget, Decision Timeline, Lead Source, Status, Tags, etc.
   - Mark each field as "Required" (every lead has this), "Often Filled" (80%+ of leads have this), or "Sparse" (20–50% of leads have this)
   - Sparse fields are real but not critical; don't over-engineer. Example: "Website URL" might only be filled for 30% of leads—that's fine; don't block migration

3. **How many records are you migrating?**
   - Count rows in each database you plan to migrate
   - Contacts: [# of records]
   - Leads: [# of records]
   - Deals: [# of records]
   - **Why this matters**: Large exports (>50,000 records) take longer to export and import; GHL handles them fine, but you should plan extra time for validation

4. **What relationships exist between databases?**
   - In Notion, do you have linked fields? (e.g., Contacts linked to Deals, Companies linked to Contacts)
   - Example: A "Contact" record links to multiple "Deal" records via a "Company"
   - **Action**: Document these relationships; GHL will recreate them differently (more on this in Week 2)

5. **What automations/integrations do you have in Notion?**
   - Notion integrations: Zapier, Make, Slack notifications, etc.
   - Notion automations: Button automations, trigger automations, formula fields that compute values
   - **Action**: Screenshot each automation and document what it does. You'll rebuild the most important ones in GHL

**Output**: A one-page "Notion Audit" document:
- Databases to migrate (and their row counts)
- Custom fields per database (and fill rates)
- Key relationships and automations
- Databases to leave behind (archived in Notion, not migrated)

---

### Step 2: Define Your GHL Workflow (1–2 Hours)

Before you migrate data, design what your GHL workflows will look like. This shapes how you structure data in GHL.

**GHL Workflow Map:**

1. **Lead capture**: How do leads enter GHL?
   - Web form submission (embedded on your website)
   - Manual import (you add contacts one-by-one or bulk import)
   - Integration (Zapier, API, etc.)
   - **Choose one primary method** (most teams use web forms)

2. **Lead qualification**: How do you decide if a lead is sales-ready?
   - By form response ("What's your budget?" → if > $5K, qualified)
   - By behavior (clicked email link, booked appointment, replied to SMS)
   - By time trigger (after 3 days in nurture list, auto-qualify)
   - **Action**: Define 2–3 clear qualification criteria

3. **Lead nurture**: What happens if a lead is not qualified yet?
   - Email drip sequence (email every 2 days for 14 days)
   - SMS reminders (SMS every 3 days)
   - Combination (email day 1, SMS day 3, email day 5, etc.)
   - **Action**: Outline the sequence; you'll build this in GHL workflows

4. **Sales handoff**: When a lead becomes qualified, what happens?
   - Assign to sales rep (team member gets notified)
   - Send proposal email (automated, with link to proposal)
   - Create appointment booking link (Calendly, GHL booking page)
   - **Action**: Document the handoff flow

5. **Post-sale**: What happens after a deal is won?
   - Send onboarding email sequence
   - SMS reminders (payment due, renewal coming up)
   - Create tasks (send invoice, schedule follow-up call)
   - **Action**: Document the post-sale flow

**Output**: A "GHL Workflow Map" document with lead capture → qualification → nurture → sales → post-sale flows. Share with your team for feedback before proceeding.

---

## Part 2: Week 1 – Export & Clean Notion Data

### Step 3: Export Notion Databases (1–2 Hours)

Notion's export is straightforward but has quirks. Here's how to do it correctly.

**Export Each Database:**

1. **Open the database** you want to export (e.g., Contacts)
2. **Click the three-dot menu** (top right of database view)
3. **Select "Export"**
4. **Choose CSV format** (not markdown; CSV preserves structure)
5. **Confirm settings**:
   - "Include property descriptions": NO (not needed for GHL)
   - "Include database templates": NO (not needed)
   - "Export all properties": YES (export every field)
   - "Include archived items": NO (you don't need old archived records)
6. **Download** the CSV file; it arrives as a ZIP file
7. **Extract the ZIP** and open the CSV in Excel or Google Sheets

**Repeat for each database** you plan to migrate (Contacts, Leads, Deals, etc.)

**Expected output:**
- contacts.csv (with columns: Notion ID, First Name, Last Name, Email, Phone, Company, Job Title, Industry, Budget, Status, Tags, etc.)
- leads.csv
- deals.csv
- (any other databases you exported)

**Keep these CSV files; you'll clean them in Step 4.**

---

### Step 4: Clean Notion Data (2–4 Hours)

Raw Notion exports need cleanup before importing into GHL. This is tedious but critical.

**Data Cleaning Checklist:**

**Step 4a: Remove Test/Duplicate Data (30 minutes)**

1. **Open contacts.csv in Google Sheets** (not Excel; Sheets handles large files better and is cloud-backed)
2. **Sort by Email** (Data > Sort Range > Sort by Email column)
3. **Spot for duplicates**:
   - Look for rows with identical emails (bad; keep 1, delete rest)
   - Look for rows with similar names but different emails (usually OK; keep both)
   - Look for rows with "Test", "Demo", "Admin", or "@example.com" in email (delete these; they're junk)
4. **Remove test data**:
   - Use filter (Data > Create a Filter) to find rows with test-like patterns
   - Delete rows with emails like "test@domain.com", "demo@domain.com", "admin@domain.com"
5. **Result**: A cleaner CSV with real contact records only

**Step 4b: Normalize Phone Numbers (45 minutes)**

1. **Look at the Phone column** in contacts.csv
2. **Sample 20 rows** to see format variation:
   - Some might be "555-1234"
   - Some might be "(555) 123-4567"
   - Some might be "5551234567"
   - Some might be "+1-555-123-4567"
3. **Create a normalization formula** (using Google Sheets):
   - Insert a new column to the right of Phone: "Phone_Normalized"
   - Use this formula to standardize to "+1 (555) 123-4567" format:
     ```
     =IF(LEN(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(A2,"-",""),"(",""),")","")," ",""))=10,"+1 (" & MID(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(A2,"-",""),"(",""),")","")," ",""),1,3) & ") " & MID(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(A2,"-",""),"(",""),")","")," ",""),4,3) & "-" & MID(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(SUBSTITUTE(A2,"-",""),"(",""),")","")," ",""),7,4),"")
     ```
   - Or, use a simpler approach: Google Sheets > Extensions > Apps Script > use a simple script to strip non-digits and reformat
4. **Copy the normalized column** and paste values over the original Phone column
5. **Delete the helper column** (Phone_Normalized)

**Step 4c: Validate Email Addresses (45 minutes)**

1. **Look at the Email column** in contacts.csv
2. **Create a helper column**: "Email_Valid"
3. **Use this formula** to flag invalid emails:
   ```
   =IF(AND(NOT(ISERROR(FIND("@",A2))),LEN(A2)-LEN(SUBSTITUTE(A2,"@",""))=1,LEN(A2)>5),TRUE,FALSE)
   ```
4. **Filter for FALSE values** (Data > Filter) and review:
   - Invalid emails like "[@domain.com](mailto:@domain.com)" (missing name part)
   - Emails like "Name" (no @ symbol)
   - Emails like "[email protected]" (typo or test)
5. **Delete or fix** invalid rows (usually 1–3% of data)
6. **Delete the helper column** (Email_Valid)

**Step 4d: Remove Unnecessary Columns (30 minutes)**

1. **Review all columns** in contacts.csv
2. **Keep only columns** that you plan to migrate to GHL:
   - Required: First Name, Last Name, Email
   - Recommended: Phone, Company, Job Title
   - Nice-to-have: Industry, Budget, Decision Timeline, Lead Source, Status, Tags, Custom Notes
3. **Delete columns** you don't need:
   - "Notion ID" (GHL will generate its own ID)
   - "Created Date" (GHL records creation date on import)
   - "Last Updated" (GHL records this automatically)
   - Any custom Notion formulas or rollups (GHL doesn't support these; they won't import correctly)
4. **Result**: A streamlined CSV with only fields you need in GHL

**Step 4e: Handle Empty Cells Carefully (30 minutes)**

1. **Review columns** with sparse data (< 50% filled):
   - **Keep them** if they're valuable (e.g., "Budget" might only be filled for 40% of leads, but it's useful for qualification)
   - **Delete them** if they're rarely used (e.g., "Second Phone Number" only 5% filled is probably not useful)
2. **For empty cells**: Leave them blank (don't fill with "N/A" or "0"). GHL imports blank cells fine
3. **Result**: Clean, sparse data is better than dirty, complete data

**Step 4f: Final Validation (30 minutes)**

1. **Row count check**: Does the final CSV have the expected # of rows? (original count minus deleted test/junk rows)
2. **Column check**: Does the final CSV have the right columns (First Name, Last Name, Email, Phone, Company, etc.)?
3. **Spot check**: Open the final CSV and manually review 20–30 random rows:
   - Emails look valid? ✓
   - Phone numbers are consistent? ✓
   - No obvious junk data? ✓
4. **Data quality report**: Calculate:
   - % of rows with email (should be 95%+)
   - % of rows with phone (should be 60%+)
   - % of rows with company (depends on business; 50%+ is typical)
5. **Document findings**: "Final cleaned data: 487 contacts, 95% with email, 72% with phone, 68% with company name"

**Output**: A cleaned contacts.csv file, ready for import into GHL.

**Repeat Steps 4a–4f** for each database (leads.csv, deals.csv, etc.)

---

### Step 5: Create GHL Account & Prepare for Import (1 Hour)

Before you import data, set up your GHL account and configure basic structure.

**Step 5a: Sign Up for GHL**

1. Go to [gohighlevel.com](https://www.gohighlevel.com/?fp_ref=shortnsweet53)
2. Click "Start Free Trial" or "Get Started"
3. Choose your tier:
   - **Pro ($97/month)**: Good for small teams, up to 100 automations. Recommended to start here.
   - **Unlimited ($297/month)**: Better for high-volume, full automation library. Consider upgrading after first month.
4. Enter your business info, email, and password
5. Verify your email
6. Log into GHL

**Step 5b: Initial Setup**

1. **Company branding** (Settings > Branding):
   - Upload your logo
   - Set brand color (optional)
   - Configure email signature

2. **Email provider** (Settings > Email):
   - Connect your email account (Gmail, Office 365, or use GHL's default sending domain)
   - **Recommendation**: Use your own email domain for better deliverability. GHL provides setup instructions.

3. **SMS setup** (Settings > SMS, Unlimited tier only):
   - Connect SMS provider (Twilio or GHL's native SMS; GHL's is easier)
   - Verify phone number (you'll get a code via SMS)
   - **Important**: Don't send SMS yet; we'll set up compliance tags first

4. **Team members** (Settings > Team):
   - Add your team members who'll use GHL
   - Assign roles: Admin (full access), Team Lead (can create automations), Team Member (limited access)
   - Each person gets an invite email to set password

**Step 5c: Create Contact Lists & Tags**

1. **Go to Contacts > Lists**
2. **Create these core lists** (you'll assign imported contacts to them later):
   - "New Leads" (leads < 7 days old)
   - "Active Leads" (leads being actively pursued)
   - "Qualified Leads" (leads meeting sales criteria)
   - "Nurture" (leads not yet qualified)
   - "Customers" (deals won; ongoing relationship)
   - "Do Not Contact" (opted out or unqualified)

3. **Go to Contacts > Tags**
4. **Create these core tags**:
   - "sms_opt_in" (for SMS compliance; only tag contacts who explicitly opted into SMS)
   - "sms_opted_out" (for SMS compliance; contacts who unsubscribed)
   - "qualified" (shorthand tag for qualified leads)
   - "nurture_active" (lead is in active nurture sequence)
   - Any custom tags you used in Notion (e.g., "referral", "inbound", "event_attendee")

**Output**: GHL account created, basic branding set, lists and tags configured, team members invited.

---

## Part 3: Week 2 – Import Data & Build Workflows

### Step 6: Import Contacts into GHL (1–2 Hours)

Time to move your data from Notion to GHL.

**Import Process:**

1. **Go to Contacts > Import**
2. **Click "Import Contacts"**
3. **Choose CSV file** (upload the cleaned contacts.csv from Step 4)
4. **Map columns**: For each column in your CSV, select the corresponding GHL field:
   - Notion "First Name" → GHL "First Name"
   - Notion "Last Name" → GHL "Last Name"
   - Notion "Email" → GHL "Email"
   - Notion "Phone" → GHL "Phone"
   - Notion "Company" → GHL "Company"
   - Notion "Job Title" → GHL "Job Title"
   - **Custom fields**: If your CSV has custom fields (e.g., "Budget", "Industry"), GHL will show "Create New Custom Field" option. Create them here.
5. **Review settings**:
   - "Skip duplicates": YES (don't import if email already exists in GHL)
   - "List assignment": Choose which list to assign these contacts to (e.g., "New Leads")
6. **Preview**: GHL shows a preview of the first 5 rows; verify columns are mapped correctly
7. **Start import**: Click "Import" and wait (can take 5–60 minutes depending on row count)
8. **Confirmation**: GHL sends email confirmation when complete; check your Contacts list to verify

**Spot-check the imported data:**

1. **Go to Contacts** in GHL
2. **Search for a few contacts** you recognize from Notion
3. **Verify their data**:
   - Name, email, phone all present and correct?
   - Custom fields populated correctly?
   - Contact assigned to the right list?
4. **Report any issues** (usually data mapping mistakes; fix and re-import if needed)

**Output**: Contacts successfully imported into GHL.

**Repeat for other databases** (Leads, Deals if you exported them):
- Import leads.csv → "Active Leads" list (or "Qualified Leads" depending on lead status in Notion)
- Import deals.csv → Deals section (GHL has a Deals module; map Notion deal records to GHL deals)

---

### Step 7: Rebuild Custom Fields & Segments (2–3 Hours)

Your Notion databases had custom fields and filters. You'll recreate them in GHL.

**Step 7a: Create Custom Fields**

1. **Go to Settings > Custom Fields**
2. **For each custom field from Notion** (Budget, Industry, Decision Timeline, etc.):
   - Click "Create Custom Field"
   - **Field Name**: Clear, lowercase (e.g., "budget_range", "decision_timeline")
   - **Field Type**: Choose the right type:
     - **Text**: Job Title, Company
     - **Number**: Budget (dollar amount)
     - **Date**: Decision Timeline, Contract Renewal Date
     - **Dropdown**: Industry, Lead Source (if limited options)
     - **Multi-select**: Tags or multiple interests
   - **Default Value**: Optional (e.g., "Industry" might default to "Other")
3. **Save**
4. **Populate custom fields** for existing contacts (if data was in the CSV import, it auto-populated; if not, populate manually or leave blank)

**Step 7b: Create Segments** (like Notion filters)

1. **Go to Contacts > Segments**
2. **Create a segment** for each meaningful filter from Notion:
   - "Tech Companies" (Industry = Tech)
   - "High-Budget Leads" (Budget > $10K)
   - "30-Day Decision" (Decision Timeline ≤ 30 days from today)
   - "Responded to Email" (Email engagement = yes)
3. **For each segment**:
   - Click "Create Segment"
   - **Name**: Clear description
   - **Conditions**: Use filters to define the segment (and/or logic)
   - **Example**: "High-Budget Leads" = Budget > $10,000 AND Status = Lead
4. **Save**

**Output**: Custom fields and segments recreated in GHL.

---

### Step 8: Set Up Core Automations (5–8 Hours)

This is where GHL's power shines: automated workflows that run 24/7 without manual work.

**Build these 3 core automations** (you can add more later):

---

**Automation 1: Lead Capture → Welcome Email (2 Hours)**

**Purpose**: When a lead submits your web form, automatically send a welcome email and add to follow-up sequence.

**Setup**:

1. **Go to Automations > Create New**
2. **Name**: "Lead Capture → Welcome"
3. **Trigger**: Contact submits