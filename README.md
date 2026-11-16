# Nonprofit GTM Engine

This prototype helps a German registered nonprofit association (e.V.) find funding for children's coding and digital literacy workshops in Berlin. It uses n8n and OpenAI for discovery and Clay for eligibility research and next actions. The use case was inspired by a [public funding appeal from Wissen macht Spaß e.V.](https://wissen-macht-spass.net/foerderstopp/).

## Process

```mermaid
flowchart TD
    A["Funding brief"] --> B["n8n manual run and OpenAI web search"]
    B --> C["Split results and deduplicate official URLs"]
    C --> D["POST one programme at a time to Clay"]
    T["Test payload confirmed in Clay"] --> D
    D --> E["Claygent checks official programme criteria"]
    E --> F["Clay Decision and Next Action"]
    F --> G{"Decision and next action"}
    G -->|Pursue| H["Prepare application or contact funder"]
    G -->|Verify| I["Check missing criterion or route"]
    G -->|Ineligible| J["Record exclusion and skip"]
    G -->|Fits, but closed| K["Check the next funding round"]
    F --> L["Review or export shortlist"]
    H --> M{"Initial outreach and verified evidence?"}
    M -->|Yes, with outreach goal| N["Clay AI draft for human review"]
    M -->|Other action| O["Skip drafting"]
    classDef milestone fill:#d1fae5,stroke:#047857,color:#064e3b
    class T,F milestone
```

The highlighted steps have been confirmed individually. The diagram shows how they connect in the intended end-to-end demo.

## Build and verification status

| Step | What is in place | What to verify next |
|---|---|---|
| Webhook | A manual n8n HTTP request delivered Funder, Programme, and Official URL to Clay. [View the Clay receipt](clay/webhook/screenshots/clay-received-fields.png). | Confirm that a programme found by OpenAI lands in the same table. |
| Discovery | n8n was configured with a Manual Trigger, OpenAI web search, and an HTTP Request. The discovery prompt asks for up to five programmes with official URLs. | Run discovery, confirm the results split into individual records, and check that duplicate URLs are removed within the run. |
| Qualification | Decision and Next Action are working in Clay. | Cross-check the evidence and the outcome against official programme pages. |
| Outreach draft | The prompt and its Clay setup are documented below. | Test one outreach-ready row and one row that requires research. |
| Shortlist | The output fields are defined below. | Export the reviewed rows and rehearse a full run. |

## Discovery and eligibility

Use this brief for a manually triggered demo:

> Find up to five funding programmes for children's coding or digital literacy workshops in Berlin run by a German registered nonprofit association (e.V.). Return the funder, programme name, and official programme URL for each result.

Send each programme to Clay as one record with `funder`, `programme`, and `official_url`. Use official programme materials to check Berlin coverage, applicant eligibility, activity fit, deadline, and the application or enquiry route. Keep the supporting evidence and source URL with the result. Mark an unresolved check as **Unknown**.

| Decision | When it applies | Next action |
|---|---|---|
| **Pursue** | Required checks pass and an application or enquiry route is available. | Prepare the application or contact the funder through its published route. |
| **Verify** | A required criterion or route is unclear. | Identify the exact question and verify it with an official source or the funder. |
| **Ineligible** | Published criteria explicitly exclude the location, applicant, or activity. | Record the reason and skip the programme. |
| **Fits, but closed** | Eligibility checks pass and the current round has ended. | Check when the next round opens. |

Export one row per programme with **Funder**, **Programme**, **Decision**, **Evidence**, **Official URL**, and **Next Action**.

## Partnership introduction draft in Clay

Add a **Use AI** column. In **Configure**, choose **Create or modify content** and paste the prompt below. Insert real table fields with the `/` picker. For the funding demo, map **Organisation Name** to **Funder** and **Source URL** to **Official URL**. Enter the outreach goal directly for the first test or reference a goal column. Add one text output called **Partnership Introduction Draft**.

```text
Draft a short first email from Siyanda.

Organisation name: [Organisation Name]
Decision: [Decision]
Next action: [Next Action]
Verified evidence: [Verified Evidence]
Evidence source: [Source URL]
Outreach goal: [Partnership Goal]

Draft only when the decision supports proceeding, the next action
explicitly calls for initial outreach, and the organisation name,
verified evidence, and outreach goal are present. Otherwise return
an empty string.

Return a subject line and an email body of up to 90 words. Greet the
organisation's team by name. Open with one specific fact from the
verified evidence and explain how it connects to the outreach goal.
Finish with one simple question about exploring the idea by email.
Sign off as Siyanda.

Use a warm, plainspoken tone. Use only the facts provided. Frame the
idea as exploratory and avoid promising resources or commitments.
Return only the subject line and email body.
```

For a funding enquiry, an example goal is to ask whether the funder would welcome an application for children's digital literacy workshops in Berlin. For the workshop's partnership use case, the goal could be to explore co-hosting a practical AI workshop for Berlin nonprofit teams. The draft stays in Clay for review.

## Demo walkthrough

1. Trigger one discovery run and open a programme's official source. If discovery stalls, send one official URL manually. If webhook delivery stalls, import official URLs into Clay by CSV.
2. Show how the evidence leads to **Decision** and **Next Action**. Open an outreach-ready row and check that the draft uses a specific verified fact.
3. Open a **Verify** row. Show the exact missing criterion and check that the draft cell stays blank.
4. Review and export the shortlist. Scheduled discovery and the separate AI visibility check remain follow-up activities.

## Repository structure

| Folder | Purpose |
|---|---|
| `n8n/workflows/` | Discovery and webhook delivery |
| `clay/webhook/` | Webhook setup and receipt evidence |
| `clay/qualification/` | Eligibility criteria and decision rules |
| `data/sample-payloads/` | Example webhook requests |
| `data/shortlist-exports/` | Example funding shortlists |
| `demo/` | Demo materials |
