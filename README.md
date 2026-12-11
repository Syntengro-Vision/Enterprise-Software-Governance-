# Automated Software Lifecycle Management

![SharePoint Online](https://img.shields.io/badge/SharePoint%20Online-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white) ![Microsoft Lists](https://img.shields.io/badge/Microsoft%20Lists-0078D4?style=flat-square) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![Microsoft Forms](https://img.shields.io/badge/Microsoft%20Forms-008272?style=flat-square)

A central **software request and approval** system that stops shadow IT and sets up a CMMC-aligned control framework for software installs.

## Architecture

| Layer | Technology |
|---|---|
| **Front end** | SharePoint Online communication site |
| **Data** | Microsoft Lists, with separate catalog and request-log lists |
| **Automation** | Power Automate multi-stage approval engine |
| **Intake** | Microsoft Forms with validated input |

```mermaid
flowchart LR
    A[Request<br/>Microsoft Forms] --> B{Risk tier}
    B -->|Standard / Pre-approved| C[Auto-approve]
    B -->|Restricted| D[Manager review] --> E[IT security review]
    C --> F[(Request log)]
    E --> F
    E -->|Approved| G[(Software catalog<br/>updated automatically)]
```

## Key features

- **Tiered catalog:** *Standard*, *Pre-approved* and *Restricted* tiers set clear expectations and speed up routine requests
- **Risk-based approvals:** restricted software goes through manager review and then IT security review
- **Closed loop:** a final approval adds the title to the public catalog in real time
- **Compliance first:** every non-standard install has a documented approval and business justification (CMMC access control)

## Business impact

- No manual catalog maintenance for approved software
- One source of truth that links every software asset to its request and manager sign-off
- Unauthorized software is kept out by sending every request through one risk-aware pipeline

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
