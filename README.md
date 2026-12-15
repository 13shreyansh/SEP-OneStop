# OneStop — SEP progress record

> OneStop helps travellers organise evidence, pursue unresolved flight complaints and approve what gets sent on their behalf.

This public repository contains SEP reporting only. It does not contain product source code or consumer case records.

**Reporting cadence.** We add a full progress update every two months and a short pulse in the intervening months. Reporting commits prefixed `SEP:` are logged to the SEP dashboard through the repository’s push webhook. Formal reports are filed separately in the dashboard.

## 1. Snapshot

| Field | Status as of 15 December 2026 |
| --- | --- |
| Stage | Private beta; new admissions paused while the team improves reliability |
| SEP project period began | October 2026 |
| Website | [withonestop.com](https://withonestop.com/) — live; waitlist open |
| Reporting metrics | 123 waitlist sign-ups · 10 beta cases · 0 marketing campaigns run |
| Latest report | [November–December 2026 dashboard filing](https://ilabsep.github.io/progress-dashboard/dashboard/update/kn7cmf0k4b51wh05pbss7gfb3x8m5v8g) |

## 2. Team

| Team member | Role |
| --- | --- |
| Shreyansh Agarwal | Engineering and venture development |
| Krisshnetha Venkatachalapthy | Product and UI/UX, with a focus on intake, evidence requests and user approvals |

## 3. Problem, solution and SEP milestones

When a flight complaint goes unresolved, travellers often have to reassemble the same information for multiple companies and channels. OneStop turns the traveller’s account into a structured case, organises supporting evidence and presents a proposed next action for approval. The Form Genome Engine maps information in the case to the fields that a complaint form asks for.

| Milestone | Status |
| --- | --- |
| Test the initial flight-complaint workflow with a small beta | Initial intake paused; 10 beta cases recorded |
| Improve case intake, approvals and form-mapping reliability | In progress; next demonstration targeted for late January 2027 |
| Decide whether to reopen beta admissions | After reviewing the next round of test evidence |

## 4. Updates (newest first)

### Update 1 — November–December 2026

**Reporting period:** 1 November–15 December 2026  
**Video filed with the update:** [Watch the submitted Vimeo cut](https://vimeo.com/1255537096?share=copy&fl=sv&fe=ci)

| Metric | This update |
| --- | ---: |
| Waitlist sign-ups | 123 |
| Beta cases | 10 |
| Marketing campaigns run | 0 |

**From hackathon build to beta.** The first version of OneStop was built at a hackathon to demonstrate the complaint workflow. We then ran a small beta to see how it held up with real cases. The beta showed that the platform was not yet reliable enough to serve a larger group. We paused new admissions to address those gaps first. The site remains deployed and people can still join the waitlist, but joining does not grant beta access.

**What we’re improving.** We’re strengthening the Form Genome Engine’s handling of missing information, similar field labels and changes in form layout. When a match is uncertain, the workflow should leave the field untouched and flag it for review. The traveller remains in control of any external action. We’ll use the Singapore CASE workflow as our reference and test with synthetic cases.

**By late January.** We aim to demonstrate a clearer intake and approval flow, run repeatable form-mapping tests and track cases from intake through approval, action and outcome. We’ll use those results to decide whether to reopen the beta. We’d welcome SEP’s feedback on what evidence it would want to see before we admit the next cohort.

## 5. Funding, awards and materials

| Date | Type | Description |
| --- | --- | --- |
| November 2026 | SEP purchase approval | One month each of Cursor Ultra and Claude Max 5× for OneStop development. Approval is separate from the reimbursement claim. |
| 15 December 2026 | Progress report | [November–December formal SEP update](https://ilabsep.github.io/progress-dashboard/dashboard/update/kn7cmf0k4b51wh05pbss7gfb3x8m5v8g) |
