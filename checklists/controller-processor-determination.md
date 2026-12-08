# Controller / Processor Determination

> **Internal-use decision aid.** Apply the analysis to each processing activity, not only to the entity as a whole. Record the result in the ROPA and registration preparation pack.

```mermaid
flowchart TD
    A[Start: identify one processing activity] --> B{Does the entity decide why and how personal data is processed?}
    B -->|Yes| C[Pure Controller for this activity]
    B -->|No| D{Does the entity process personal data for another entity under documented instructions?}
    D -->|Yes| E[Pure Processor for this activity]
    D -->|No| F[Clarify decision rights, contract and actual practice]
    C --> G{Does the entity also process other data for its own purposes?}
    G -->|Yes| H[Dual Identity across activities]
    G -->|No| I[Controller registration analysis]
    E --> J{Does the entity independently decide purposes or means for another activity?}
    J -->|Yes| H
    J -->|No| K[Processor registration analysis]
    H --> L[Two roles: document each activity separately]
    L --> M[Two registrations and two fees may apply; verify current ODPC requirements and resume portal/form completion using the approved role analysis]
```

## Decision Notes

### Pure Controller

The entity determines the purposes and means of processing. It should document its lawful basis, notices, ROPA, retention, DSR process, risk assessment, DPIA screening, safeguards and registration position.

### Pure Processor

The entity processes personal data on behalf of a controller and does not decide the purposes or lawful basis. It should maintain a written controller–processor agreement, act only on documented instructions, support rights and breaches, control sub-processors and document safeguards. ODPC guidance states that a processor relationship should be established by contract.

### Dual Identity

An entity can be a controller for its own activities, such as HR/payroll or direct customer administration, and a processor for services delivered on another controller’s instructions. Treat the roles separately. Dual identity may require **two registrations and two fees** where the applicable ODPC process requires separate controller and processor registration. Verify current portal/form requirements before submission and resume completion using the approved role analysis.

## Evidence to Retain

- Contract and statement of work.
- Who decides purpose, data categories, retention, recipients and lawful basis.
- Controller instructions and processor restrictions.
- ROPA entry for the activity.
- DPA and sub-processor list where applicable.
- Risk assessment and safeguards.
- Registration determination and approval.

**References:** Kenya Data Protection Act, 2019, sections 2, 25, 30, 41 and 43; ODPC Guidance Note on Registration of Data Controllers and Data Processors, 2024.
