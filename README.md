Project: Automated Software Lifecycle Management (ASLM)
Objective: Architected a centralized Software Request and Approval ecosystem to eliminate "Shadow IT" and establish a CMMC-aligned control framework for software installations.

Tech Stack: * Frontend: SharePoint Online (Communication Site)

Database: Microsoft Lists (Relational schema for Catalog vs. Request Logs)

Automation: Power Automate (Multi-stage Approval Engine)

Ingress: Microsoft Forms (Validated User Input)

Key Features
Tiered Service Catalog: Implemented a three-tier classification system (Standard, Pre-Approved, Restricted) to streamline IT operations and user expectations.

Automated Governance: Engineered a multi-stage Power Automate flow that triggers Managerial and IT Security reviews based on risk-scoring logic.

Closed-Loop Integration: Utilized a SharePoint 'Create Item' mechanism triggered by final approval outcomes to update the public-facing catalog in real-time.

Compliance-First Design: Aligns with CMMC access control standards by ensuring every non-standard installation has a documented approval and business justification.

Business Impact
Zero-Touch Documentation: Reduces manual administrative overhead for approved software by 100% through automated catalog updates.

Audit Readiness: Provides an immutable "Source of Truth" for security auditors, linking every software asset to an approved request and manager sign-off.

Enhanced Security Posture: Explicitly prevents unauthorized software from entering the environment by funneling all requests through a standardized, risk-aware pipeline.
