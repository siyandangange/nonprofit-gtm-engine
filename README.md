# Nonprofit GTM Engine

Finding funding takes more than finding a list of foundations. A nonprofit still has to check whether each programme funds its location and activities, whether the organisation can apply, and what to do next.

The **Nonprofit GTM Engine** is a prototype that turns a short funding brief into a shortlist of real funding opportunities. Each result includes an eligibility decision, evidence from an official source, and a recommended next action.

## Use case

The first use case is finding funding for **children’s coding and digital literacy workshops in Berlin**. This independent prototype was inspired by a [public funding appeal from Wissen macht Spaß e.V.](https://wissen-macht-spass.net/foerderstopp/).

## How it works

1. **Discover with n8n and OpenAI.** Start with a funding brief. OpenAI searches the web for candidate funding programmes and their official URLs.
2. **Send candidates to Clay.** n8n removes duplicate programme URLs within each run and sends one record per programme to Clay through a webhook.
3. **Check eligibility in Clay.** Claygent extracts the published criteria for location, applicant type, and activities funded. It also captures the deadline and application or enquiry route where available. Clay rules use that evidence to assign a decision.
4. **Export the shortlist.** The nonprofit receives one row per programme with the decision, supporting evidence, official source link, and a specific next action.

| Decision | Example next action |
|---|---|
| **Pursue** | Prepare an application through the funder’s official portal. |
| **Verify** | Confirm whether a registered nonprofit association (e.V.) can apply directly. |
| **Ineligible** | Skip the programme and record the criterion that rules it out. |
| **Fits, but closed** | Check when the next funding round opens. |

## Prototype scope

The first version is designed for a manually triggered demo with up to five candidate programmes. The nonprofit reviews the shortlist and decides which opportunities to pursue. A future version could run the same search on a schedule to surface newly published or reopened programmes.

## Repository structure

| Folder | Contents |
|---|---|
| `n8n/workflows/` | Discovery workflow and webhook delivery |
| `clay/webhook/` | Incoming webhook setup |
| `clay/qualification/` | Eligibility criteria and decision rules |
| `data/sample-payloads/` | Example webhook requests |
| `data/shortlist-exports/` | Example funding shortlists |
| `demo/` | Demo materials |

**Project status:** In development.# nonprofit-gtm-engine
Independent prototype that uses n8n, OpenAI, and Clay to find and qualify funding opportunities for nonprofits.
