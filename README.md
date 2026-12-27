# Security Questionnaire Answers

37 free, evidence-backed starter answers to the vendor security questionnaire questions enterprise reviewers ask most, as a single CSV you can import into your answer library.

Every answer follows the same three-part shape: **position** (yes / not yet, scoped), **mechanism** (cipher, protocol, cadence, owner), and **evidence artifact** (the export, policy section, report, or register a reviewer can actually attach). That structure is what separates an answer that survives review from a paragraph of reassurance.

## What is in this repo

| File | Rows | Columns |
| --- | --- | --- |
| `answers.csv` | 37 | `id, framework, domain, soc2_tsc, question, answer` |

- 25 rows from the **SIG Lite**-style set (`id` prefix `SL-`)
- 12 rows from the **CORE** set (`id` prefix `SQ-`, mapped to SOC 2 Trust Services Criteria)

Coverage by domain:

| Domain | Answers |
| --- | --- |
| Data Protection | 6 |
| Access Control | 5 |
| Business Continuity | 5 |
| Third Party | 4 |
| Compliance | 3 |
| Vulnerability Management | 3 |
| Incident Response | 3 |
| HR and Physical | 3 |
| Operations | 3 |
| Data Lifecycle | 1 |
| AI and Data Use | 1 |

## Example row

> **Question:** Is customer data encrypted at rest and in transit?
>
> **Answer:** Yes. Customer data is encrypted at rest with AES-256, and keys are managed in a dedicated KMS with annual rotation. All external traffic uses TLS 1.2 or higher, plain HTTP is redirected to HTTPS, and service-to-service traffic inside our network is encrypted as well. Evidence to attach: KMS key policy export, TLS configuration snippet, and an SSL Labs scan report.

## How to use it

1. Download `answers.csv` and filter the rows your buyer's questionnaire asks for.
2. Replace every provider, region, cadence, and owner with your real facts. Delete any control you have not implemented and state the gap with a date and owner instead.
3. Keep the evidence clause and attach the named artifact. An answer that names nothing attachable reads as marketing.
4. Lint the sheet before you send it:

   ```
   git clone https://github.com/dev-tivokit/sq-lint
   node sq-lint/sq-lint.mjs answers.csv
   ```

   `sq-lint` is a zero-dependency Node 20 CLI that flags missing evidence, bare "Yes", undated SOC 2 claims, unspecified encryption, absolute wording, and copy-paste duplicates. Exit code is 1 on any error, so it can gate a pull request.
5. If the buyer sent a full questionnaire, `sq-match` maps their questions to your library and routes the low-confidence rows to review: https://github.com/dev-tivokit/sq-match

## Lint status of this repo

`node sq-lint.mjs answers.csv` reports **37 answers, 0 errors, 19 style warnings**.

The warnings are left visible on purpose:

- `R011` (14 rows) - a detailed answer with no numeric frequency, retention, or duration. Those rows are exactly where your real numbers go.
- `R008` (3 rows) - encryption mentioned without naming the cipher, protocol, or key custodian.
- `R006` (2 rows) - absolute wording ("never") that a reviewer will ask you to prove.

The 12 CORE answers lint with 0 findings.

## Honesty notes

- These are general drafting aids written for a mid-stage B2B SaaS hosted on AWS. They are not legal or compliance advice.
- No certifications, audit reports, or customer references are implied. Row `SL-24` explicitly shows how to answer a SOC 2 / ISO 27001 question while pre-certification, with a readiness date and compensating evidence.
- Replace the facts; keep the structure.

## Related open-source tools

- `sq-lint` - lint questionnaire answers before sending: https://github.com/dev-tivokit/sq-lint
- `sq-match` - match an incoming questionnaire to your answer library: https://github.com/dev-tivokit/sq-match
- `sq-answer-starter` - the 12-answer CORE starter these rows come from: https://github.com/dev-tivokit/sq-answer-starter
- `sig-lite-answers` - the 25-answer SIG Lite set: https://github.com/dev-tivokit/sig-lite-answers
- `vendor-security-audit` - audit a vendor's public security page in 60 seconds: https://github.com/dev-tivokit/vendor-security-audit

## TivoKit resources

- 80-answer answer library mapped to SIG Lite, CAIQ v4, SOC 2, and ISO 27001:2022 ($9 one-time, 14-day refund): https://www.tivokit.com/packs/vendor-security-answer-library
- Questionnaire responder tool (10 free answers per day, no signup): https://www.tivokit.com/tools/security-questionnaire-responder
- Free 45-question template with sample answers: https://www.tivokit.com/sites/security-questionnaire-template
- How to answer a vendor security questionnaire, step by step: https://www.tivokit.com/guides/how-to-answer-a-vendor-security-questionnaire
- SIG Lite answers walkthrough: https://www.tivokit.com/guides/sig-lite-answers

## License

MIT. See `LICENSE`.
