# Funding brief for the MVP

## Public funding need

Wissen macht Spaß e.V. is a Berlin-based nonprofit association. Its public appeal describes digital education for children and young people aged 9–16, including programming games and animated stories, recognising misinformation, and navigating the digital world. The association reports that its funding applications for 2025 and 2026–27 were rejected and that EU funding now covers part of its work. It is seeking funders and sponsors to help continue the programme.

This is an independent prototype based on the association’s [public funding appeal](https://wissen-macht-spass.net/foerderstopp/). The appeal does not specify a target amount, a funding deadline for the association, or the activities covered by its EU funding. Confirm those details with the association before preparing an application.

## Discovery prompt for n8n and OpenAI

Find up to five distinct corporate giving or foundation programmes that could fund children’s coding or digital literacy workshops in Berlin for ages 9–16, delivered by a German nonprofit registered association (e.V.). Search German and English sources. Include funders based outside Berlin if their programme covers projects in Berlin. Look for a published application or partnership enquiry route.

Return a JSON array with one object per programme and exactly these fields: `funder`, `programme`, and `official_url`. Use an official programme page or official application guidelines as the URL. Return fewer than five if you cannot find enough candidates with official sources.

## Qualification and handover

Clay checks the official source for Berlin coverage, applicant eligibility, age or activity restrictions, and the application status, deadline, or enquiry route. Record the evidence and mark missing information as **Unknown**.

- **Pursue** when the published eligibility checks pass and an application or enquiry route is available. Give the route and any published deadline.
- **Verify** when eligibility or the funding route is unclear. Name the specific question to resolve.
- **Ineligible** when an official criterion excludes the location, applicant, or activity. Record the exclusion.
- **Fits, but closed** when the eligibility checks pass and the current application round has ended. Check for the next round.

The shortlist contains one row per programme with the funder, programme, decision, evidence, official URL, and recommended next action.
