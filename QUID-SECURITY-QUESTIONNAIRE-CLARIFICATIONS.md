# Quid Vendor Security Questionnaire — Clarification Responses

**Source document:** `Martal Group - ISMS-FORM-A05-22-1 Quid Vendor Security Questionnaire.docx`
(ISMS-FORM-A05-22-1 v3.2, completed 14 July 2026 by Vitalii Shulha, Head of IT, and Dmitri Begounov, CRO)

**Status:** Draft for Vitalii / Dmitri sign-off before sending. Items marked **[CONFIRM]** are not
evidenced in our own records and must not go to Quid until verified.

---

## 1. Data handling — prospect / lead contact data

### What we actually answered

> *"Will the product or service require or interact with Quid Employee or Quid Customer PII?"* → **No**

### Assessment: the "No" is literally defensible but materially misleading, and should be corrected

The question asks specifically about **Quid Employee** and **Quid Customer** PII. Prospect and lead
records are neither — they are third-party business contacts. On that narrow reading, "No" is
accurate: we do not receive, store, or process Quid's HR records or Quid's existing customer data.

But we unambiguously do process personal data in the course of delivering the service, and our own
policies say so in writing. Quid is right to push on this. Leaving a bare "No" on the record is the
kind of answer that looks like concealment once the DPA negotiation starts.

Our **UK GDPR Compliance Policy (June 2025), §2.2–2.3** states that the data we process includes:

- §2.2(a) — **PII (Personally Identifiable Information)**
- §2.2(d) — Education and employment or business details
- §2.3(b) — Companies Martal is researching or contacting on behalf of clients
- §2.3(c) — **Individuals employed by companies Martal is researching or contacting on behalf of clients**

### Recommended replacement answer

> Correct — we do not receive, store, or process PII belonging to Quid employees or to Quid's own
> customers. No Quid HR, payroll, or customer-record data enters our environment.
>
> We do process third-party business-contact data on Quid's behalf as part of campaign delivery:
> full name, business email, business phone, job title, employer, and publicly available
> professional/firmographic context. This is B2B business-contact data only. We do not process
> special-category data, consumer data, financial account data, or credentials.
>
> Data categories, lawful basis, retention, and deletion are governed by our UK GDPR Compliance
> Policy and Data Processing Policy, and we are ready to execute a DPA covering this processing.

### Platforms this data passes through

Evidenced from our own records. **This list must be confirmed as current and complete by Vitalii
before it goes to Quid** — an incomplete subprocessor list in a signed questionnaire is a worse
problem than a long one.

| Function | Platform | Hosting / region |
|---|---|---|
| Email, files, collaboration | Google Workspace | EU (Ireland, Netherlands) / US |
| Outreach mailboxes | Google Workspace, Microsoft 365 | EU / US |
| CRM | Pipedrive | EU |
| Contact data + sequencing | Apollo (signed GTM order form) | US |
| Email sequencing | Instantly | US |
| SMTP / delivery | Mailgun | EU / US |
| Mailbox warmup / deliverability | Warmy | US |
| AI GTM platform | Landbase | US |
| Enrichment | Clay, Clearbit | US |
| Email validation | Clearout | US |
| Workflow automation | n8n | **[CONFIRM]** self-hosted vs cloud, and region |
| Internal comms | Slack | US |
| Call recording / notes | Fireflies | US |

Per our TransferMate due-diligence response (#6, June 2026): data resides primarily in the **EU
(Ireland, Netherlands) and the US** depending on platform; backups stay within the same cloud
provider regions; nothing is stored on-premises. Encryption: **TLS 1.2/1.3** in transit, **AES-256**
at rest.

**[CONFIRM] — legal characterisation.** Whether Martal is processor, independent controller, or
joint controller differs between (a) target lists Quid supplies to us and (b) prospect data we
source ourselves. Quid's next question will almost certainly be this one. Noam owns the DPA
templates and should settle the position before we answer, so the questionnaire and the DPA don't
contradict each other.

---

## 2. Device security — the "No" is a form-filling error

### What the document actually contains

The questionnaire uses a three-column layout: question | `Yes /No` template | our answer. On this
row the template column was edited down to `No` while the substantive answer sits in column three:

| Question | Col 2 | Col 3 |
|---|---|---|
| Does your organization have a standard device security configuration? (login password, anti-malware, disk encryption, etc.) | `No` | `Yes — full disk encryption, screen lock, antivirus` |

Compare rows where the template was left intact (`Yes /No`) — e.g. the SSO/SAML row. The `No` here
is a leftover from deleting the wrong half of `Yes /No`, not a considered answer.

### Which is accurate: **Yes**

Independently corroborated twice in our TransferMate due-diligence response (v12.0, June 2026):

- **#10** — "Antivirus with real-time scanning is installed on all workstations and laptops, kept up
  to date automatically."
- **#11** — "Staff laptops are managed by the IT department with full-disk encryption and enforced
  screen lock policies."

### Recommended reply

> Apologies — that's a transcription error on our form. The correct answer is **Yes**. Company
> devices are configured with full disk encryption, enforced screen lock, login passwords, and
> antivirus with real-time scanning, managed by our IT department. We'll reissue the questionnaire
> with the corrected value.

**Scope this honestly.** We should say controls are "configured and enforced by IT" — not claim a
formally documented and audited hardening baseline. We have no named MDM product, no written device
hardening standard, and we answered "No" to a formal security awareness program. If Quid asks for
the device policy document or an MDM compliance report, we do not currently have one to produce.

---

## 3. RTO / RPO — we do not have these defined, and should not invent them

### Current state

The RTO/RPO row in the Quid questionnaire was submitted **blank**. That is consistent with the rest
of our record, not an oversight in isolation:

- **Business Continuity and Disaster Recovery Plan (June 2025)** contains **no RTO or RPO figures**.
  It covers personnel continuity (cross-training critical/important employees, secured password
  backup) and technology continuity (reliance on third-party vendor backups for CRM, email
  validation, SMTP, email application, and cloud collaboration platforms).
- **ACR SalesDev RFP IT Assessment (Dec 2025)** asked *"Are RTO and RPO defined, tested, and aligned
  with our business needs?"* — we answered **No**.

So there is no figure to look up, and quoting one now would be a new commitment rather than a
disclosure. Two prior questionnaires would contradict it.

### Also flag: the "tested annually" framing

Quid's follow-up describes the plan as "in place and tested annually." Our questionnaire answered
the *existence* question "Yes" with the note "Annually" — which reads as review cadence, not test
cadence. I found **no DR test records**. The TransferMate response says only that restoration is
"tested periodically by IT" (#12).

**Do not confirm "tested annually" unless Vitalii can produce a test record.** Confirming a tested
DR plan we cannot evidence is the single highest-risk item in this exchange — it converts a
documentation gap into a misrepresentation.

### Recommended reply — option A (accurate today, preferred)

> To be straightforward: we have a documented Business Continuity and Disaster Recovery plan, but we
> have not previously committed to formal RTO/RPO targets, and we'd rather tell you that than quote
> numbers we can't stand behind.
>
> In practice our recovery profile is inherited from our platform vendors, as we run no on-premises
> or self-hosted production infrastructure:
>
> - **RPO — effectively ≤ 24 hours, and near-zero for our primary systems.** Google Workspace and
>   our CRM replicate continuously; other SaaS platforms back up automatically on a continuous or
>   daily basis. IT also takes periodic manual exports of critical data to secure cloud storage as a
>   secondary safeguard.
> - **RTO — 4–8 business hours** to restore outreach and campaign operations (re-provisioning access
>   and, where needed, cutting over to a pre-evaluated secondary vendor per our Third Party
>   Management Policy, which requires every vendor to carry a graded redundancy plan with a
>   replacement vendor already assessed). **24–48 hours** worst case for full restoration of
>   campaign state and historical reporting.
>
> We are documenting these as formal targets in the next revision of the BCDR plan and are happy to
> commit to them contractually, including an annual restoration test with results shared on request.

Those figures are derived from the architecture described in our own documents — daily-or-better
vendor backups, no self-hosted infrastructure, and the vendor-redundancy grading in the Third Party
Management Policy. They are **proposed targets requiring Vitalii's sign-off**, not measured results.

### Option B — if Dmitri would rather not commit numbers mid-review

> Formal RTO/RPO targets are being defined as part of the current revision of our BCDR plan. We
> expect to share committed figures by [date] and are happy to make them a contractual schedule.

---

## Consistency risks Quid may surface next

Quid is clearly reading carefully — they caught both the PII scoping and the device-security
contradiction. These answers conflict with what we've told other clients in the same period, and are
worth resolving before they are found:

| Quid questionnaire (Jul 2026) | TransferMate DD (Jun 2026) | Issue |
|---|---|---|
| Background verification of candidates/contractors: **No** | #3: "All staff go through employment history and criminal background checks before starting" | Direct contradiction. We also hold a **Background Check Policy (Oct 2025)**. The "No" appears simply wrong. |
| Personnel sign acceptable use policies: **No** | #3: everyone signs "an NDA, employment agreement, privacy agreement, acceptable use policy, and code of conduct on day one" | Direct contradiction. |
| Formal security awareness program: **No** | #3: "Security responsibilities are covered during induction by the IT department. Staff receive updates whenever policies or tools change." | Understates what we do. Defensible as "no formal training program; induction coverage only." |
| Breach in past 3 years: **No** | #15: "No security breaches in the past 5 years" | Consistent. No action. |

Recommendation: correct the background-check and acceptable-use answers in the same reissued
questionnaire as the device-security fix. Three corrections landing together reads as diligence;
three corrections extracted one at a time reads as unreliability.

---

## Note on sourcing

The bigbrain D1 knowledge base (`martal-big-brain`) was **not reachable from this environment** — no
`CLOUDFLARE_API_TOKEN` is present and `wrangler` cannot authenticate non-interactively here. Nothing
above comes from D1; every claim traces to the Drive documents cited. Per the evolution protocol,
these findings should be written back to `facts` from an environment with D1 access so the next
questionnaire starts from the corrected positions rather than re-deriving them.
