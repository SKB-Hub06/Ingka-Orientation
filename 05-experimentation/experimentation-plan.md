# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on user research highlighting manual workarounds and quantitative evidence showing 31 minutes of daily time lost and compliance checks taking 14.6 minutes against a 3-minute benchmark, I believe that simplifying compliance workflows for frontline fleet dispatchers will reduce administrative effort and improve product adoption, contributing to enterprise customer retention.

Success will be measured by a minimum 50% reduction in average compliance check completion time, from 14.6 to 7.3 minutes or less, while maintaining compliance accuracy and completeness.

We will make a go/no-go decision after a four-week pilot based on these success criteria.
- **From M3, your primary success metric & guardrail metric:** Primary success metric: Reduce average compliance check completion time by at least 50%, from 14.6 minutes to 7.3 minutes or less.

Guardrail metric: Maintain compliance accuracy and completeness at or above the existing baseline, with zero submissions bypassing mandatory checks.
- **From M4, the feature you scoped in your PRD this is what you're testing:** B1 – One-Click Compliance Checklist: A consolidated, pre-filled compliance workflow that enables fleet dispatchers to review, correct, validate and submit mandatory compliance checks in one action after successful validation.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** B1 – One-Click Compliance Checklist: A consolidated, pre-filled compliance form with editable information, mandatory validation, coordinator confirmation and single-action submission.
- **Persona pull your M2 persona:** Frontline Fleet Dispatcher responsible for coordinating daily logistics operations, assigning routes, monitoring delivery progress and completing operational compliance checks.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Fleet dispatchers complete mandatory compliance checks faster and more efficiently within RouteLogic, reducing administrative effort and improving frontline product adoption without compromising compliance accuracy.
- **Primary success metric the one number that defines success, from M3:** Reduce average compliance check completion time by at least 50%, from 14.6 minutes to 7.3 minutes or less.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 14.6 minutes average compliance check completion time. The best-in-class benchmark is 3 minutes.
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Compliance accuracy and completeness must remain at or above the existing baseline. Zero tolerance for submissions bypassing mandatory checks. Any observed deterioration triggers investigation and pauses rollout expansion.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** A 50% reduction in average compliance check completion time, equivalent to a reduction of 7.3 minutes from the current baseline of 14.6 minutes.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** To be determined using a sample-size calculation for continuous outcomes, with 80% statistical power, 5% significance and a minimum detectable difference of 7.3 minutes. Historical completion-time variability and eligible dispatcher population must be established before finalizing the sample size.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** Allocate eligible fleet dispatchers randomly, 50% to Control A and 50% to Variant B, balanced within each of the three pilot accounts. Maintain consistent group assignments throughout the four-week experiment.
- **Significance threshold p < 0.05 is standard, explain any deviation:** Use a statistical significance threshold of p < 0.05, with 80% statistical power. Analyse completion-time differences while accounting for repeated compliance checks performed by the same dispatcher. Make the final effectiveness assessment at the end of the four-week experiment.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Fleet dispatchers continue using the existing RouteLogic compliance workflow without any modifications. The current average compliance check completion time is 14.6 minutes against a 3-minute benchmark, with workflow completion dropping from 71% at route assignment to 48% at compliance checks. This group establishes the comparison baseline for administrative effort, completion time, compliance accuracy and completeness.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Fleet dispatchers use the One-Click Compliance Checklist, consisting of three screens:

1. Dispatch Overview: Direct access through the "Complete Compliance" button.
2. Compliance Checklist: A consolidated form with pre-filled operational data, editable fields, mandatory validation, coordinator confirmation and single-action submission.
3. Submission Confirmation: Successful completion status, checklist reference, submitting user, completion timestamp and elapsed time.

The new workflow aims to reduce completion time by 50% without compromising compliance accuracy or completeness.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** Both groups will operate under identical conditions regarding:

- Mandatory compliance requirements and validation standards.
- Fleet and route data availability.
- Product version, except for the feature under test.
- User permissions and operational responsibilities.
- Existing dispatch, reporting and scheduling capabilities.
- Customer support and general communication.
- Metric instrumentation and measurement methodology.

No additional features, including B5 Step Progress Indicator, dashboard redesign or driver notifications, will be introduced during the experiment.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that introducing the One-Click Compliance Checklist for frontline fleet dispatchers will reduce administrative effort and improve operational efficiency, as measured by at least a 50% reduction in average compliance check completion time, from 14.6 minutes to 7.3 minutes or less, within a four-week experiment.

We will protect compliance accuracy and completeness throughout the test, with zero submissions bypassing mandatory checks.
- **Your shipping criteria (filled in):** SHIP: If the variant reduces average compliance check completion time by at least 50% compared with the control, achieves 7.3 minutes or less, demonstrates statistical significance (p < 0.05), and maintains compliance accuracy and completeness.

ITERATE: If the results show a positive improvement but fall below the 50% target, or if the evidence is statistically inconclusive. Investigate remaining friction before retesting.

KILL: If sufficient evidence demonstrates no meaningful improvement or a negative impact on completion time.

SAFETY STOP: Immediately pause the experiment if mandatory compliance checks are bypassed or a material compliance risk is identified.

READ DATE: Conduct the final effectiveness assessment at the end of the four-week experiment, provided sufficient sample size has been achieved. Monitor safety guardrails throughout the test.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter to define was the sample size because our primary success metric is measured in minutes rather than percentages. The Builder's sample-size calculator is designed for percentage-based outcomes, while our experiment requires completion-time variability data to calculate a statistically reliable sample size.

This did not change our hypothesis, but it highlighted the importance of validating experiment feasibility and collecting sufficient baseline data before committing to a shipping decision.
