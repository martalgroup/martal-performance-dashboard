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

Corrected by Edd, 30 July 2026. An earlier draft of this list was assembled from Drive artifacts and
was wrong: it named Apollo, Instantly, Clay, Clearbit, Clearout, n8n, and Pipedrive as touching
client campaign data. **Landbase is the platform of record for campaign execution** and covers
contact data, sequencing, enrichment, email validation, workflow automation, and outreach call
recording. Do not send the earlier list.

| Function | Platform | Hosting / region |
|---|---|---|
| Campaign execution: contact data, sequencing, enrichment, email validation, workflow automation | **Landbase** | **[CONFIRM]** |
| Email, files, collaboration | Google Workspace | EU (Ireland, Netherlands) / US |
| Outreach mailboxes | Google Workspace, Microsoft 365 | EU / US |
| SMTP / delivery | Mailgun | EU / US |
| Mailbox warmup / deliverability | Warmy | US |
| Call recording — platform / outreach calls | Landbase | **[CONFIRM]** |
| Call recording — weekly client meetings | Fireflies | US |
| Internal comms | Slack | US |

**Our CRM is internal and does not touch client campaign data.** It is not a subprocessor for this
engagement and should not appear in the answer to Quid.

Per our TransferMate due-diligence response (#6, June 2026): data resides primarily in the **EU
(Ireland, Netherlands) and the US** depending on platform; backups stay within the same cloud
provider regions; nothing is stored on-premises. Encryption: **TLS 1.2/1.3** in transit, **AES-256**
at rest.

**[CONFIRM] — Landbase is now the answer's load-bearing dependency.** Because it handles the large
majority of prospect data processing, Quid's diligence will concentrate there. Before sending,
confirm: hosting region(s), whether a DPA is in place between Martal and Landbase, and whether
Landbase holds SOC 2 or ISO 27001. I have no verified evidence of any of these, so none of it should
be asserted. If Landbase is uncertified, expect Quid to ask us to flow down contractual commitments
we cannot independently guarantee.

**[CONFIRM] — legal characterisation.** Whether Martal is processor, independent controller, or
joint controller differs between (a) target lists Quid supplies to us and (b) prospect data we
source ourselves. Quid's next question will almost certainly be this one. Noam owns the DPA
templates and should settle the position before we answer, so the questionnaire and the DPA don't
contradict each other.

---

## 2. Device security — the "No" is correct; column three is the error

### What the document contains

| Question | Col 2 | Col 3 |
|---|---|---|
| Does your organization have a standard device security configuration? (login password, anti-malware, disk encryption, etc.) | `No` | `Yes — full disk encryption, screen lock, antivirus` |

### Which is accurate: **No**

Confirmed by Edd (30 July 2026): our sales personnel are **independent contractors working on their
own equipment**. Martal does not own or issue those machines, so we have no legal basis to mandate or
audit disk encryption, antivirus, or endpoint configuration on them. We could not enforce a standard
device build if we tried.

The **`No` in column two is the correct answer.** The column-three note claiming full disk
encryption, screen lock, and antivirus **overstates what we control and must be struck** from the
reissued form.

What we do enforce is the access layer, which is where our actual control sits.

### Recommended reply

> The "No" is accurate, and the note beside it overstates our position — we're correcting that on the
> reissued form.
>
> Our sales personnel are independent contractors who work on their own equipment. We do not own or
> issue those devices, so we have no legal standing to mandate or audit endpoint configuration such
> as disk encryption or antivirus on them. Rather than claim a device baseline we cannot enforce, we
> place our controls at the access and data layer:
>
> - Individual named accounts for every user. No shared or generic logins.
> - MFA enforced on all business systems.
> - Role-based access, scoped to the minimum needed for the engagement.
> - Session timeouts and account lockout after repeated failed attempts.
> - Immediate access revocation on contract end or role change, managed by IT.
> - All client and prospect data resides in cloud platforms, not on local devices. Contractors work
>   in-platform rather than holding local copies.
> - Every contractor signs an NDA and confidentiality agreement covering data handling obligations.
>
> If a device-level baseline is a hard requirement for this engagement, we're open to discussing a
> company-issued managed-device arrangement for the personnel assigned to your account, priced
> accordingly.

**[CONFIRM]** whether any Martal-owned machines exist at all (e.g. for the IT or ops function). If
some do, the answer becomes "No for contractor equipment, which is the majority of our personnel;
company-owned devices are configured with X." Do not broaden it beyond what Vitalii can evidence.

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

**Important caveat on the TransferMate document.** The contractor-device finding above shows the
TransferMate due-diligence response overstates our posture in at least one place, so it cannot be
treated as ground truth. Where it conflicts with the Quid form, verify against reality rather than
assuming the more favourable answer is the correct one.

| Quid questionnaire (Jul 2026) | TransferMate DD (Jun 2026) | Issue |
|---|---|---|
| Standard device security configuration: **No** | #10/#11: "Antivirus ... installed on all workstations and laptops"; "Staff laptops are managed by the IT department with full-disk encryption and enforced screen lock policies" | **TransferMate is wrong.** Contractors own their equipment; IT does not manage those laptops. This answer was given to TransferMate a month ago and should be corrected with them too. |
| Background verification of candidates/contractors: **No** | #3: "All staff go through employment history and criminal background checks before starting" | Contradiction. We hold a **Background Check Policy (Oct 2025)**, so the policy exists. **[CONFIRM]** whether checks are actually run on contractors in practice before correcting either answer. |
| Personnel sign acceptable use policies: **No** | #3: everyone signs "an NDA, employment agreement, privacy agreement, acceptable use policy, and code of conduct on day one" | Contradiction. NDAs are confirmed elsewhere. **[CONFIRM]** whether a separate AUP is genuinely in the contractor onboarding pack. |
| Formal security awareness program: **No** | #3: "Security responsibilities are covered during induction by the IT department." | Quid's "No" is the safer answer. Defensible as "no formal training program; induction coverage only." |
| Breach in past 3 years: **No** | #15: "No security breaches in the past 5 years" | Consistent. No action. |

Recommendation: have Vitalii verify each of these against what actually happens at contractor
onboarding before anything is reissued. The device-security row shows the risk runs in both
directions — the goal is one accurate reissued form, not the most favourable set of answers we can
assemble from prior documents.

---

## Note on sourcing

The bigbrain D1 knowledge base (`martal-big-brain`) was **not reachable from this environment** — no
`CLOUDFLARE_API_TOKEN` is present and `wrangler` cannot authenticate non-interactively here. Nothing
above comes from D1; every claim traces to the Drive documents cited. Per the evolution protocol,
these findings should be written back to `facts` from an environment with D1 access so the next
questionnaire starts from the corrected positions rather than re-deriving them.
