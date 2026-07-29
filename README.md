# AI Freelancing Business Automation Platform

An end-to-end n8n automation system that runs a freelancer's business lifecycle — from first client inquiry to final invoice — with AI doing the heavy lifting on scoring, proposals, and case studies.

![Architecture diagram](./Architecture-Diagram.png)

---

## 1. Problem analysis

**Business context.** Freelancers lose hours every week on tasks that aren't billable: sorting leads, writing proposals from scratch, chasing signatures, tracking milestones, generating invoices, and following up on late payments. As client volume grows, this admin overhead eats directly into project time.

**Stakeholders.** The freelancer (primary user), prospective clients submitting inquiries, active project clients, and the payment processor.

**Pain points.**
- Manual lead triage with no consistent scoring
- Slow, generic proposals that don't reflect the actual brief
- Forgotten milestone check-ins and late status updates
- Manually built invoices and no systematic payment follow-up
- No structured record of completed work or client sentiment

**Objectives.**
- Automate lead intake and qualification
- Generate AI-drafted, context-aware proposals
- Track milestones and keep clients updated automatically
- Handle invoicing and payment reminders without manual effort
- Build a self-updating portfolio and business analytics dashboard

---

## 2. Workflow architecture

Six independent n8n workflows, each owning one stage of the lifecycle, sharing a common data layer (Google Sheets + Notion).

![Architecture diagram](./Architecture-Diagram.png)

**Event flow between workflows:**
- **WF1 → WF2** — a qualified lead auto-triggers proposal generation
- **WF2 → WF3** — a signed contract creates a Projects row that WF3 tracks
- **WF3 → WF4** — a milestone marked complete auto-triggers invoicing
- **WF4 → WF5** — a confirmed payment triggers project closure and testimonial request
- **WF6** runs independently on a weekly schedule, monitoring active client relationships in parallel

---

## 3. Implementation

| Workflow | File | Trigger | Nodes |
|---|---|---|---|
| WF1 — Lead Discovery & Management | `WF1_Lead_Discovery_Management.json` | Webhook | ~7 |
| WF2 — AI Proposal, Contract & Communication | `WF2_AI_Proposal_Contract_Communication.json` | Webhook | ~14 |
| WF3 — Milestone Tracking & Updates | `WF3_Milestone_Tracking_Updates.json` | Cron + Webhook | ~9 |
| WF4 — Invoicing & Payment Follow-up | `WF4_Invoicing_Payment_Followup.json` | Webhook + Cron | ~14 |
| WF5 — Closure, Testimonials & Analytics | `WF5_Closure_Testimonials_Analytics.json` | Webhook | ~12 |
| WF6 — Client Health & Risk Monitor | `WF6_Client_Risk_Monitor.json` | Cron | ~6 |

**Total: 6 independent workflows, ~60 nodes.**

---

## 4. Advanced features implemented

- **AI-powered decision making** — Groq (Llama 3.3) scores leads, drafts proposals, writes case studies, and scores client-relationship risk
- **Human approval steps** — Slack approval gates before any AI-drafted proposal or case study goes out
- **Error handling & retry logic** — dedicated error-trigger branch logging failures to a shared audit sheet
- **Logging & audit trail** — every workflow writes to a shared audit log
- **Scheduled (cron) workflows** — daily milestone/payment checks, weekly risk scan
- **Webhook-triggered workflows** — lead intake, contract signing, payment confirmation, testimonial submission
- **Conditional branching & loops** — IF/Switch routing throughout; batch loop over overdue invoices

---

## 5. Setup — getting this running

Full step-by-step instructions are in the accompanying docs:

- **`README_SETUP.md`** — credentials, placeholders, webhook wiring, testing order
- **`CREDENTIAL_NODE_MAPPING.md`** — which node needs which credential
- **`PLACEHOLDER_REPLACEMENT_GUIDE.md`** — creating the required Google Sheets and finding every ID
- **`HOW_TO_RUN_WORKFLOWS.md`** — how to trigger and test each workflow individually

**Quick start:**
1. Import all 6 `WFx_*.json` files into n8n separately (Workflows → Import from File)
2. Create the required credentials (Groq, Google Sheets/Gmail/Calendar, Slack, Notion, PayPal, Dropbox Sign) — see `CREDENTIAL_NODE_MAPPING.md`
3. Create the 5 required Google Sheets with the correct headers — see `PLACEHOLDER_REPLACEMENT_GUIDE.md`
4. Replace every `REPLACE_WITH_...` placeholder with your real IDs
5. Host `contact-form.html` and `testimonial-form.html` publicly, and point their webhook URLs at your live n8n instance
6. Activate each workflow and test using the sample payloads in `HOW_TO_RUN_WORKFLOWS.md`

---

## 6. Repository structure

```
├── WF1_Lead_Discovery_Management.json
├── WF2_AI_Proposal_Contract_Communication.json
├── WF3_Milestone_Tracking_Updates.json
├── WF4_Invoicing_Payment_Followup.json
├── WF5_Closure_Testimonials_Analytics.json
├── WF6_Client_Risk_Monitor.json
├── ALL_WORKFLOWS_MERGED.json          # optional single-file bundle
├── contact-form.html                   # client-facing lead intake form
├── testimonial-form.html               # post-project feedback form
├── architecture_diagram.png            # system architecture (this README)
├── README.md                           # this file
├── README_SETUP.md                     # full credential + setup walkthrough
├── CREDENTIAL_NODE_MAPPING.md          # credential → node reference
├── PLACEHOLDER_REPLACEMENT_GUIDE.md    # Google Sheets creation guide
├── HOW_TO_RUN_WORKFLOWS.md             # per-workflow testing guide
└── AI_Freelancing_Automation_Platform_Plan.pdf   # full written project plan
```

---

## 7. How to publish this to GitHub

1. Create a new repository on GitHub (e.g. `ai-freelancing-automation-platform`) — keep it public if you want to link it in your portfolio/LinkedIn
2. On your machine, in the folder containing all these files:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: AI Freelancing Business Automation Platform"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
   git push -u origin main
   ```
3. Confirm `architecture_diagram.png` renders correctly at the top of the README on GitHub's repo page
4. **Before pushing publicly:** double check none of the JSON files contain a real API key, OAuth token, or personal email you don't want public — credential *references* (names/IDs) are fine, but a pasted raw secret is not. Skim each file for anything that looks like a live key.
5. Add topics/tags to the repo (`n8n`, `automation`, `ai`, `freelance`, `groq`) so it's discoverable
6. Link the repo in your LinkedIn post and portfolio

---

## 8. Deliverables checklist

- [x] Exported n8n workflow JSON files (6 workflows)
- [x] Workflow documentation (this README + setup guides)
- [x] Architecture diagram
- [ ] Demo video (5–10 minutes) — record a walkthrough of a full lead-to-payment cycle
- [x] GitHub repository with README
- [ ] Presentation (10–12 slides) — summarize problem, architecture, build, and results

---

## Credits

Built as a capstone project idea provided by **Institute Incubation and Innovation Council (I3C), IIT Jammu** and **Parmveer Nandal Sir**. Thank you for the opportunity to work through a genuinely end-to-end automation build.
