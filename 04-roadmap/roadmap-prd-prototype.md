# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A frontline fleet dispatcher responsible for assigning and reassigning delivery routes, monitoring driver progress, coordinating daily operations and managing delivery exceptions.
- **Primary success metric (M3), your leading indicator:** Reduce average compliance check completion time by 50%, from 14.6 minutes to 7.3 minutes or less, within a four-week pilot.
- **Moment of misery (M2), the specific friction blocking the goal:** Fleet dispatchers experience delayed route updates and unreliable operational information, forcing them to rely on WhatsApp and manual follow-ups. M3 data additionally revealed that compliance checks take 14.6 minutes against a 3-minute benchmark, making them the largest measured administrative workflow bottleneck.
- **Guardrail metric (M3), what must not drop or break:** Maintain compliance accuracy and completeness at or above the existing baseline, without missing mandatory checks or increasing compliance violations.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B1 – One-Click Compliance Checklist: Directly addresses our primary success metric by simplifying the 14.6-minute compliance workflow through a smart pre-filled form.

B5 – Step Progress Indicator: Could reduce navigation confusion and workflow abandonment with relatively low implementation effort.

B4 – Mobile-First Coordinator Dashboard: Simplifies access to frequently used dispatch, compliance and handoff functions, reducing unnecessary navigation and administrative effort.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** B5 – Step Progress Indicator: Value increased from 3 to 4 because workflow completion drops from 71% at route assignment to 48% at compliance checks, indicating an opportunity to improve workflow guidance.

B6 – Driver Alert Notifications: Value reduced from 4 to 3 because notifications alone do not address underlying synchronization delays or directly improve our primary compliance metric.

B7 – Contextual AI ETA Display: Value reduced from 2 to 1 because coordinator adoption is only 23%, and there is no demonstrated connection to compliance efficiency.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** The AI already assigned a low value to the Sales-driven Fleet Analytics Manager View (B8). I retained this assessment and moved it to the Cut List because our research indicates that managers already value existing reporting capabilities, while frontline coordinators struggle with everyday operational workflows. Additional management analytics would divert capacity from our primary objective.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Introduce training after simplifying the workflow to avoid teaching users unnecessary complexity.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** B1 – One-Click Compliance Checklist: Deliver a focused MVP targeting the reduction of compliance check duration from 14.6 to 7.3 minutes.

B5 – Step Progress Indicator: Introduce clear workflow guidance within the simplified compliance experience to reduce confusion and potential abandonment.

B1 is a strategically essential major project rather than a quick win, so we will limit its scope to fit the four-week pilot.
- **What I cut, and the “no” I’m protecting the scope from:** Cut B7 – Contextual AI ETA Display and B8 – Fleet Analytics Manager View from the Velocity initiative. Neither directly contributes to our primary success metric. We will not invest in additional AI capabilities or management feature expansion at the expense of frontline workflow efficiency and compliance accuracy.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/SKB-Hub06/Ingka-Orientation/blob/main/04-roadmap/roadmap.html
