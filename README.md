# AI Lead Qualification & CRM Enrichment Router (n8n)

An automated, production-ready B2B inbound lead pipeline built in **n8n** that captures incoming web leads, scrapes and cleans live company website context, scores buyer intent using **Google Gemini** (swappable with OpenAI or Claude), prevents duplicate records across **Airtable** and **Salesforce**, and pushes instant alerts to **Slack**.

![n8n Workflow Architecture](01-n8n-ai-lead-routing-architecture.png)

---

## System Architecture

The workflow runs in four modular stages:

1. **Intake & Domain Validation**
   * Receives JSON payloads via `POST /webhook/inbound-lead-router`.
   * Normalizes names and email addresses, extracts root company domains, and flags free email providers (`gmail.com`, `yahoo.com`, `outlook.com`, etc.) so the HTTP scraper skips generic domains without dropping genuine SMB leads.
2. **Live Website Enrichment & AI Scoring**
   * Fetches live company homepage HTML with a 5-second timeout and fallback handling so dead or blocked websites never break execution.
   * Strips HTML/scripts down to 3,000 characters of clean context and prompts **Google Gemini (`gemini-3.5-flash-lite`)** to return structured JSON:
     * `lead_score` (`1–10`)
     * `lead_tier` (`Hot`, `Warm`, `Nurture`, `Disqualified`)
     * `company_summary` (1-sentence business overview)
     * `outreach_opener` (2-sentence tailored sales opener)
3. **Airtable Master Log, Salesforce Upsert & Slack Routing**
   * **Airtable (`Lead_Ops_Hub`):** Upserts every lead by `Email` as a permanent audit log before CRM routing.
   * **Tier-Based Routing:** Routes `Hot` (`8–10`) and `Warm` (`5–7`) leads to Salesforce while stopping low-intent/spam submissions (`<= 4`) after Airtable logging.
   * **Salesforce Deduplication:** Queries existing `Lead` records by `Email`—updating existing records instead of creating duplicates—and writes the `00Q...` Salesforce Record ID back to Airtable.
   * **Slack Notifications:** Posts formatted alerts for `Hot` leads (`Score >= 8`) into `#sales-hot-leads`.
4. **Global Error Handling**
   * Includes automatic `Retry On Fail` on LLM API calls plus a standalone `Error Trigger` node that logs execution URLs and error messages into an Airtable `Error_Logs` table.

---

## Live Execution Proof

### 1. Airtable Master Log (`Inbound_Leads`)
Every lead is logged, scored, and tracked with its synced Salesforce Record ID while low-fit Gmail submissions remain isolated from the CRM:

![Airtable Master Log](02-airtable-inbound-leads-master-log.png)

### 2. Salesforce AI-Enriched Lead Record
Qualified leads are created or updated in Salesforce with custom fields (`AI_Lead_Score__c` and `AI_Outreach_Opener__c`) populated automatically:

![Salesforce Lead Detail](03-salesforce-ai-enriched-lead-detail.png)

### 3. Deduplicated Salesforce Lead Pipeline
Repeat submissions update the matching Lead record rather than generating duplicate entries:

![Salesforce Leads List](04-salesforce-deduplicated-leads-list.png)

### 4. Instant Hot Lead Slack Alerts (`#sales-hot-leads`)
High-intent prospects trigger real-time notifications with AI context and direct Salesforce IDs:

![Slack Hot Lead Alerts](05-slack-hot-lead-notifications.png)

---

## Setup & Deployment

1. **Import Workflow:** Download the `.json` workflow file from this repository and import it into your n8n Cloud or self-hosted n8n instance.
2. **Database & CRM Prep:**
   * Create an Airtable base (`Lead_Ops_Hub`) with `Inbound_Leads` and `Error_Logs` tables.
   * Add custom fields `AI_Lead_Score__c` (Number) and `AI_Outreach_Opener__c` (Long Text Area) on the Salesforce `Lead` object.
3. **Connect Credentials:** Add your **Google Gemini** (or OpenAI/Anthropic), **Airtable**, **Salesforce OAuth2**, and **Slack** credentials in n8n.
4. **Activate & Connect Form:** Set the workflow to **Active** and point your Webflow, Typeform, WordPress, or custom webhook form to `POST /webhook/inbound-lead-router`.
