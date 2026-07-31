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
> We do not access Quid systems, and we do not receive or work with Quid-supplied data. Data
> categories, lawful basis, retention, and deletion are governed by our UK GDPR Compliance Policy and
> Data Processing Policy, and we're glad to reflect those commitments in the MSA.

### Platforms this data passes through

Corrected by Edd, 30 July 2026. An earlier draft of this list was assembled from Drive artifacts and
was wrong: it named Apollo, Instantly, Clay, Clearbit, Clearout, n8n, and Pipedrive as touching
client campaign data. **Landbase is the platform of record for campaign execution** and covers
contact data, sequencing, enrichment, email validation, workflow automation, and outreach call
recording. Do not send the earlier list.

| Function | Platform | Hosting / region |
|---|---|---|
| Campaign execution: contact data, sequencing, enrichment, email validation, workflow automation | **Landbase** | North America |
| Email, files, collaboration | Google Workspace | EU (Ireland, Netherlands) / US |
| Outreach mailboxes | Google Workspace, Microsoft 365 | EU / US |
| SMTP / delivery | Mailgun | EU / US |
| Mailbox warmup / deliverability | Warmy | US |
| Call recording — platform / outreach calls | Landbase | North America |
| Call recording — weekly client meetings | Fireflies | US |
| Internal comms | Slack | US |

**Our CRM is internal and does not touch client campaign data.** It is not a subprocessor for this
engagement and should not appear in the answer to Quid.

Landbase hosting region confirmed by Edd, 31 July 2026: **all Landbase hosting regions are North
America.**

Because Landbase carries the large majority of prospect data, the residency summary should lead with
North America rather than the EU. The earlier "primarily EU (Ireland, Netherlands) and US" phrasing
came from the TransferMate response (#6) and described the collaboration and mail layer, not campaign
execution. Corrected framing: **campaign data is hosted in North America; collaboration and mail
infrastructure spans EU (Ireland, Netherlands) and US regions.** Backups stay within the same cloud
provider regions, nothing is stored on-premises, encryption is **TLS 1.2/1.3** in transit and
**AES-256** at rest.

**Still outstanding from Steven: the backup-posture description.** The hosting region is now resolved;
the backup sentence is not.

**Landbase status, per Steven Steffen, 31 July 2026:**

- **SOC 2 Type II, Security category only**, examination period January to March 2026. Available
  under NDA with a bridge letter for the period since. Availability was not in scope.
- **Hosting region: North America** (all Landbase hosting regions), confirmed by Edd 31 July 2026.
- **No DPA in place between Martal and Landbase.** Being worked in parallel.

### DPA — the position, given Martal has no DPA and touches no Quid data

**Quid asked for this on 13 July** (Harvey Rañola: "Our team is also looking for an MSA, Data
Processing Agreement, and Terms of Service"). It has been open for over two weeks and Vertice is
running procurement, so it is a gating item, not a nice-to-have.

Two facts confirmed by Edd, 31 July 2026:

- **Martal has no DPA at all.** Not with Landbase, and no executed instrument of its own.
- **Martal does not work in Quid's tools and does not use Quid's data.** No access to Quid systems,
  and no Quid-supplied data received. Martal sources the prospect data itself.

That second fact is the load-bearing one, and it changes which instrument is actually correct. A
controller-to-processor DPA describes a client handing its data to a vendor to process on
instructions. That is not what happens here. Nothing of Quid's comes to us. The personal data in play
is third-party business-contact data that **Martal sources and determines the use of**, which points
to Martal as an **independent controller** for that data rather than Quid's processor.

Our own **UK GDPR Compliance Policy §2.0** already supports this framing, referring to "the Martal
Data Controller" as the reference point for case-by-case processing questions.

**Recommended position:** say plainly that we hold no Quid data, explain the controller framing, and
offer data-protection commitments in the MSA rather than asserting a processor relationship that does
not exist. If Quid's legal still requires a DPA, sign one, but on an independent-controller or
controller-to-controller basis rather than controller-to-processor. **Do not offer a
controller-to-processor DPA with subprocessor flow-down**, which is the specific thing Steven warned
about and the thing we cannot currently honour.

**This is a legal position, not a sales one. [OWNER TBD — Noam is out of the workflow on this deal.]**
It needs a named owner before it goes to Quid. The framing above is defensible and grounded in our own
policy, but the controller/processor line in outbound lead generation is genuinely contested: the
counter-argument is that outreach conducted in Quid's name, to an ICP Quid defines, with messaging Quid
approves, gives Quid a controller role. Expect Quid's team to make that argument.

### The Landbase DPA is required regardless of what Quid signs

Worth being explicit, because it is easy to draw the wrong conclusion from the above: **if Martal is
the controller of the prospect data, and Landbase processes that data on Martal's behalf, GDPR Article
28 requires a written contract between them.** The Landbase DPA is not contingent on Quid asking for
one. It is a standing obligation Martal has today, across every client campaign touching EU or UK
personal data, and Steven has independently said it needs doing.

So Steven's "that'll need paper between us" holds whether or not the Quid DPA happens. It just is not
Quid's problem to solve.

Related: the TransferMate due-diligence response (#17, June 2026) states "**DPAs are in place with
every vendor processing personal data.**" With no Landbase DPA and no Martal DPA at all, that
statement was not accurate when made. Add it to the list of items needing correction.

Also still open: whether the **MSA and Terms of Service** Harvey requested on 13 July were ever sent.
That is a separate unanswered ask from the security questionnaire and should be checked before chasing
a signature.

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

### Steven Steffen's position (Landbase, Head Engineer / owns SOC 2 and compliance), 31 July 2026

This supersedes the numeric draft that previously sat here. Steven's three points:

1. **No attested RTO/RPO exists.** The Landbase SOC 2 covers the **Security** category only.
   Availability was **not in scope**, so there is no audited recovery objective to hand over.
   Anything he provides would be an engineering estimate, and an estimate should not live in a signed
   diligence document.
2. **The vendor cutover sentence must be cut.** "Cutting over to a pre-evaluated secondary vendor"
   reads as campaign execution moving off Landbase within 4 to 8 business hours. That is not true,
   and it contradicts the same paragraph's 24 to 48 hours just to restore campaign state. Given the
   corporate relationship between Martal and Landbase, a swap-out claim should not go to Quid at all.
3. **No Landbase DPA yet**, being worked in parallel. See the DPA note below.

**Any RTO/RPO figure is therefore withdrawn.** Do not send 4–8 hours, 24–48 hours, or ≤24 hours.
Those were my inference from architecture, and Steven, who owns the audit, says they are not
supportable.

### Recommended reply

> On business continuity: we want to be precise rather than give you a number that looks firmer than
> it is.
>
> Our campaign execution platform, Landbase, holds a **SOC 2 Type II** report covering the
> **Security** trust services category for the period **January to March 2026**. The Availability
> category was not in scope for that examination, so there is no attested Recovery Time Objective or
> Recovery Point Objective we can provide. We would rather tell you that plainly than hand over an
> engineering estimate in a diligence document.
>
> What we can share:
>
> - The **SOC 2 Type II report**, available under NDA, together with a **bridge letter** covering the
>   period since the examination window.
> - The platform's **hosting region**: all Landbase hosting regions are in **North America**.
> - A factual description of the **backup posture**: [Steven to supply].
>
> If a contractually committed RTO and RPO is a requirement for this engagement, we're glad to scope
> that as a separate conversation with our engineering lead rather than assert figures that aren't yet
> attested.

The hosting region is now confirmed as North America. **The backup-posture sentence is still
outstanding from Steven and should not be filled by inference** — that field is the kind that produced
the last round of corrections.

### Note on the SOC 2 and our own "no certifications" answer

The Quid questionnaire answered **"No"** to industry-specific certifications, which was correct for
**Martal Services & Consulting Ltd.** The SOC 2 belongs to **Landbase**, the platform subprocessor.
Attribute it explicitly to Landbase in the reply. Presenting it loosely as "our SOC 2" hands Quid a
fourth inconsistency to chase after they have already found three.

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
