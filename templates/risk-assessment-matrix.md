# Risk Assessment Matrix

**Use:** Internal working document for DPA readiness and ODPC registration preparation. Complete with entity-specific evidence. This is not an ODPC upload form.

## Scoring Method

Risk Score = Likelihood × Impact. Score each from 1 to 5.

| Score | Indicative level |
|---:|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

| Likelihood | Meaning |
|---:|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost certain |

| Impact | Meaning |
|---:|---|
| 1 | Minor effect on rights, confidentiality, integrity or availability |
| 2 | Moderate effect, limited scope or recoverable disruption |
| 3 | Serious effect, material inconvenience or exposure |
| 4 | Major financial, employment, safety, reputational or discrimination harm |
| 5 | Severe or irreversible harm to individuals or the organization |

## 5×5 Matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 5 Almost certain | 5 | 10 | 15 | 20 | 25 |
| 4 Likely | 4 | 8 | 12 | 16 | 20 |
| 3 Possible | 3 | 6 | 9 | 12 | 15 |
| 2 Unlikely | 2 | 4 | 6 | 8 | 10 |
| 1 Rare | 1 | 2 | 3 | 4 | 5 |

## Assessment Register

| Risk Description | Likelihood (1–5) | Impact (1–5) | Risk Score | Technical Controls | Organizational Controls | Residual Risk |
|---|---:|---:|---:|---|---|---|
| Unauthorized access to employee payroll records | 4 | 4 | 16 | MFA; least privilege; encryption; access logging; quarterly access review | HR confidentiality policy; NDAs; staff training; joiner/mover/leaver procedure; incident response plan | [Score / level / treatment] |
| Data loss affecting customer onboarding records | 3 | 4 | 12 | Backups; restore testing; redundancy; integrity monitoring; secure deletion controls | Retention schedule; backup procedure; business continuity plan; recovery ownership; DSR handling | [Score / level / treatment] |
| Third-party breach at a KYC service provider | 3 | 5 | 15 | Encryption; API authentication; monitoring; token rotation; network restrictions | Written DPA; due diligence; processor SLA; 48-hour processor notification; audit rights; exit plan | [Score / level / treatment] |
| [Additional risk] | [1–5] | [1–5] | [L×I] | [Technical safeguards] | [Organizational safeguards] | [Score / level / treatment] |

## Review and Sign-off

- Processing activity: `[PROCESSING ACTIVITY]`
- DPO: `[DPO NAME]`
- Assessment date: `[DATE]`
- Review date: `[DATE + 12 MONTHS OR EARLIER ON MATERIAL CHANGE]`
- DPO sign-off: `[NAME / SIGNATURE / DATE]`
- Management sign-off: `[NAME / TITLE / SIGNATURE / DATE]`

Where processing is likely to result in high risk to data subjects’ rights and freedoms, escalate for a DPIA under section 31 of the Kenya Data Protection Act, 2019 and the Data Protection (General) Regulations, 2021, regulations 49–53.
