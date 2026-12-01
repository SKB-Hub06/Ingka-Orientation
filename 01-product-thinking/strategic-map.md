# Strategic Discovery Map — RouteLogic Velocity

**Module 1 / Day 2 refinement · B2B logistics · Primary risk: usability, compounded by reliability**

## 1. Strategic foundation

**Strategic crisis:** If RouteLogic fails to address frontline complexity and unreliable operational information, enterprise customers may move to leaner competitors at renewal. UXR-04 confirms competitor evaluation; UXR-10 confirms renewal risk and the value of existing management reporting. Actual churn, revenue exposure and market-share loss are not quantified.

**Problem hook:** RouteLogic risks losing enterprise customers because drivers and dispatchers cannot consistently complete time-sensitive daily tasks without navigating unnecessary screens, dealing with unreliable route information or falling back on external tools.

**Value proposition:** For delivery drivers and fleet dispatchers, Velocity makes everyday logistics work faster, simpler and dependable across real-world operating conditions, while preserving the administrative reporting enterprise customers value.

**North-star hypothesis:** Increase the proportion of assigned delivery stops completed with accurate, timely status and proof of delivery entirely within RouteLogic, without avoidable manual intervention. Instrumentation and denominator need validation; legitimate delivery exceptions must not be penalized.

## 2. Strategic map — executive view

```mermaid
mindmap
  root((RouteLogic Velocity))
    User jobs
      Driver
        Start and access assigned route
        Navigate to correct delivery location
        Complete stop and capture proof
        Recover after connection loss or crash
      Dispatcher
        Reassign routes and confirm receipt
        Monitor accurate delivery status
        Handle exceptions without duplicate work
      Enterprise buyer
        Maintain reporting and oversight
        Protect productivity and adoption
    Evidence of friction
      Workflow complexity
        Three screens to mark delivered
        Core actions buried two to three levels
        New driver cannot locate failed delivery
      Reliability
        Crash above roughly forty stops on Android 12 or 13
        Offline stop list unavailable
        Silent photo upload failure on weak signal
      Synchronization
        Route reassignment delayed eight to fifteen minutes
        Dashboard status delayed twenty to sixty minutes
      Routing context
        Road closures and access restrictions ignored
        Local overrides cannot be saved
    Workarounds and consequences
      Text dispatcher instead of completing stop
      WhatsApp for route coordination
      Phone office for lost stops
      Screenshots and paper manifests
      Repeat proof photos and override routes
      Lost time and operational trust
    Opportunity hypotheses
      Simplify high-frequency actions
      Preserve route access and recovery
      Deliver timely acknowledged route updates
      Confirm and recover proof uploads
      Improve dispatcher status accuracy
      Incorporate local routing knowledge
    Business outcomes
      Frontline adoption
      Operational efficiency
      Enterprise renewal protection
      Preserve reporting value
    Strategic tensions
      Simplicity versus enterprise capability
      Fast visible wins versus foundational fixes
      Offline access versus data freshness
      Automation versus local driver knowledge
      Renewal protection versus paid expansion
```

## 3. Jobs, friction and opportunity — driver journey

| Journey stage | Job to be done | Evidence / friction | Existing workaround or consequence | Opportunity hypothesis | Candidate measure |
|---|---|---|---|---|---|
| Onboard | Learn essential tasks quickly | UXR-08: cannot locate failed-delivery action in week 2; BUG-2090: tutorial cannot reopen (Low) | Difficulty learning core work; workaround not specified | Discoverable core actions and contextual guidance | Time to first independent route; task success for failed delivery |
| Start route | Access the assigned stops and start work | UXR-11: frequent Start Route action buried; BUG-2079 (Medium) | Extra navigation | Core-action-first workspace | Median and p90 time to start route; navigation steps |
| Travel to stop | Follow a route reflecting actual access conditions | UXR-05; BUG-2068 (Medium): ignores closures/access constraints; no saved local overrides | Driver manually overrides daily | Validate contextual routing and reusable local knowledge | Override rate; avoidable detours; route accuracy |
| Receive change | Know current assignment before acting | UXR-02; BUG-2044 (Critical): 8–15 min propagation; no push notification | WhatsApp; wrong-direction travel | Timely route update, visible freshness and acknowledgement | p95 update latency; acknowledgement rate; stale-route incidents |
| Work without signal | Continue accessing assigned stops | UXR-06; BUG-2050 (High): blank route offline | Morning screenshots | Local route availability with explicit freshness and safe reconciliation | Offline stop-list availability; successful offline task rate |
| Recover from crash | Resume assigned route without losing progress | UXR-03: 20 minutes lost; BUG-2031 (Critical): Android 12/13 crash above ~40 stops | Call office to read remaining stops | Crash prevention and durable route recovery | Crash-free routes by device/size; recovery time; lost-route incidents |
| Complete delivery | Mark a stop delivered while handling a package outdoors | UXR-01; BUG-2055 (High): three taps across three screens | Text dispatcher instead | Reduce steps while preventing accidental completion | Median/p90 completion time; task success; off-platform completions |
| Capture proof | Know that proof is captured and transmitted | UXR-07; BUG-2061 (High): ~35% failure on weak signal, silent failure | Repeated photos; uncertainty | Visible upload state, durable retry and confirmation | First-attempt success; eventual success; duplicate photos; time to confirmation |
| Finish shift | Trust that all completed stops and exceptions are recorded | UXR-12: 5 of 7 carry paper manifests; all 7 prioritize speed | Paper backups | Reliable completion and exception reconciliation | Manual reconciliation rate; paper-backup use; in-platform completion |

## 4. Dispatcher and enterprise jobs

| Actor / job | Evidence | Impact | Opportunity hypothesis | Candidate measure |
|---|---|---|---|---|
| Dispatcher: reassign route and confirm driver sees it | UXR-02, BUG-2044 (Critical) | Wrong-direction travel; WhatsApp becomes real system | End-to-end change acknowledgement and visibility | p95 propagation latency; unacknowledged changes |
| Dispatcher: monitor actual delivery status | UXR-09, BUG-2072 (Medium): 20–60 min lag | Delivered stop still appears in progress; board cannot be trusted | Timely status propagation and freshness indicators | p95 status latency; discrepancy rate |
| Warehouse lead: obtain usable proof of delivery | UXR-07, BUG-2061 (High) | Repeated capture and uncertain evidence | Reliable proof handoff | Missing/duplicate proof rate |
| Ops manager: enable productive frontline work | UXR-04: frontline uses an estimated 5% of capabilities; competitor evaluation | Adoption and retention risk | Role-specific workflows; preserve necessary functions | Core workflow adoption; usability task tests; renewal feedback |
| Regional manager: preserve reporting and business oversight | UXR-10: reporting valued; renewal at risk | Simplification that removes reporting could destroy buyer value | Separate frontline simplicity from admin capability | Reporting task success; renewal intent; reporting usage |

## 5. Opportunity prioritization — hypotheses, not a roadmap

Rank reflects evidence severity, frequency signals, operational consequences and strategic relevance; engineering effort is unvalidated. Critical reliability work is not automatically lower priority than a quick usability win.

| Rank | Opportunity / feature hypothesis | Effort | Impact | Rationale and dependency |
|---|---|---|---|---|
| 1 | Crash prevention and route recovery | Med–High | Very high | Critical loss of route; inspect Android crash traces, persistence and server recovery |
| 2 | Timely route reassignment and acknowledgement | Med–High | Very high | Critical stale assignment; inspect event delivery, client receipt and acknowledgement |
| 3 | Simplified Start Route / Mark Delivered | Low–Med | High | High-frequency friction; validate workflow rules, accessibility and accidental completion controls |
| 4 | Offline stop access and safe reconciliation | Med–High | High | Rural work blocked; validate cache, versioning, conflict handling and device constraints |
| 5 | Confirmed proof capture and retry | Med | High | Silent failures; validate queue durability, upload retries and duplicate prevention |
| 6 | Accurate dispatcher status | Med–High | High | Trust in dashboard; investigate shared synchronization dependencies with reassignment |
| 7 | Contextual routing and saved overrides | High | Potentially high | Daily overrides reported; validate routing data availability, safety and prevalence |
| 8 | Core-action onboarding and guidance | Low–Med | Uncertain–Medium | New-driver struggle; test discoverability first, not merely tutorial expansion |
| 9 | GPS arrival accuracy | Med | Uncertain | Low severity report; validate urban frequency and downstream impact |
| 10 | Decorative dashboard themes | Low (assumed) | Low / unproven | No evidence of strategic value in supplied data |

### Technical discovery dependencies

- Route persistence and offline caching may share components; inspect architecture before assuming one fix solves both.
- Reassignment and dashboard latency may share event pipelines; trace server-to-device and device-to-dashboard separately.
- Offline completion and proof retry require conflict handling, duplicate prevention, secure local storage and clear status semantics.
- Streamlining completion must preserve mandatory proof, exceptions, permissions and audit trails where applicable; requirements not established by dataset.
- No architecture, engineering estimates or telemetry were provided; these are investigation questions, not confirmed root causes.

## 6. Business value and monetization paths

| Path | Value hypothesis | Trade-off / validation |
|---|---|---|
| Protect existing renewals (primary) | Restore frontline trust while retaining reporting | Basic usability and reliability should not be assumed to justify a surcharge; verify renewal exposure and buyer interviews |
| Improve adoption within existing accounts | More frontline users successfully operate in product | Adoption does not automatically translate into revenue; validate licensed-seat model and usage |
| Expand accounts through demonstrated productivity | Improved operational value could support broader deployment | Requires evidence of productivity and purchasing intent; pricing model unknown |
| Optional premium optimization capabilities (later hypothesis) | Advanced routing might have incremental buyer value | Charging for essential reliability could undermine trust; validate willingness to pay separately |

## 7. Adoption and retention risk map

| Risk | Evidence / mechanism | Potential mitigation hypothesis | Guardrail |
|---|---|---|---|
| Drivers abandon product workflows | UXR-01, UXR-12 | Simplify and make core tasks dependable | Do not remove mandatory delivery controls |
| Dispatchers rely on parallel system | UXR-02, UXR-09 | Reliable updates and visible freshness | Avoid duplicate or contradictory instructions |
| Drivers keep manual backups | UXR-03, UXR-06, UXR-12 | Durable route access and recovery | Do not remove backups before reliability is demonstrated |
| New-driver adoption stalls | UXR-08 | Discoverable role-specific actions | Test independent task completion |
| Enterprise renewals threatened | UXR-04, UXR-10 | Demonstrate frontline improvements while preserving reporting | No claims of actual churn without account data |
| Management value lost through simplification | UXR-10 | Role separation rather than indiscriminate feature removal | Maintain admin reporting success |

## 8. Strategic tensions to debate

| Tension | Decision question |
|---|---|
| Simplicity vs capability | Which capabilities belong in the frontline workspace and which must remain accessible to administrators? |
| Quick wins vs reliability | Can simplified navigation deliver value if the underlying route data remains unreliable? Which work can proceed in parallel? |
| Offline vs freshness | How can drivers continue safely offline without unknowingly acting on stale assignments? |
| Automation vs local knowledge | When should routing defer to driver knowledge, and how should overrides be validated? |
| Speed vs correctness | How can delivery completion become faster without accidental confirmations or missing proof? |
| Standardization vs role/account needs | Which workflows are common enough to simplify without breaking legitimate account variations? |
| Retention vs monetization | Should Velocity primarily protect renewals before pursuing premium expansion? |

## 9. Validation and measurement plan

- **Usability:** observe drivers completing Start Route, Mark Delivered and Report Failed Delivery in realistic conditions; measure completion time, steps, success and errors.
- **Reliability:** instrument crash-free routes by OS and stop count, offline stop access, recovery time and photo upload success by network quality.
- **Synchronization:** measure p50/p95/p99 reassignment and delivery-status latency end to end; count stale assignments and discrepancies.
- **Trust/adoption:** interview drivers and dispatchers about paper, messaging and screenshots; measure in-platform workflow completion and repeat usage by cohort.
- **Business:** interview ops managers and regional buyers; verify renewal pipeline, account exposure, competitor reasons and reporting usage.
- **Guardrails:** proof completeness, status accuracy, accidental completion, data security, reporting functionality and support burden.
- Establish baselines before setting numerical targets. Segment by role, connectivity, device, route size and account. The seven-driver focus group is directional, not representative of the whole customer base.

## 10. Evidence register

| Source | Finding | Source severity |
|---|---|---|
| UXR-01 / BUG-2055 | Three-screen delivery completion; texting dispatcher | High |
| UXR-02 / BUG-2044 | Stale route assignment; WhatsApp coordination; 8–15 min delay | Critical |
| UXR-03 / BUG-2031 | Crash and lost remaining stops; 20 min lost in one interview | Critical |
| UXR-04 | Competitor evaluation; frontline uses estimated 5% | Not rated |
| UXR-05 / BUG-2068 | Routing ignores local constraints; daily manual override reported | Medium |
| UXR-06 / BUG-2050 | Blank offline route; screenshots | High |
| UXR-07 / BUG-2061 | Silent proof upload failures; ~35% on weak signal | High |
| UXR-08 / BUG-2090 | New driver cannot locate failed delivery; tutorial unavailable after launch | Low for bug; broader usability concern not rated |
| UXR-09 / BUG-2072 | Dashboard status delayed 20–60 min | Medium |
| UXR-10 | Reporting valued; renewal at risk | Not rated |
| UXR-11 / BUG-2079 | Core actions buried 2–3 levels; frequent Start Route action | Medium |
| UXR-12 | 5 of 7 paper backups; 7 of 7 prioritize core speed | Not rated |
| BUG-2085 | GPS drift up to 200 m in dense urban areas | Low |

## 11. Module 1 template responses

- **Feature with no strategic answer (why is this a 12-week priority?):** Customizable driver dashboard colour themes and decorative layouts. No supplied evidence connects them to core-task speed, reliability or retention.
- **Feature that looks correct but has zero demonstrated strategic weight:** Additional advanced management reporting dashboards. Reporting is already valued; incremental dashboards have no demonstrated strategic weight for this initiative. Preserve existing reporting rather than assume it should be removed.
- **V3 vs Step 1 baseline:** The original water-tracking practice map was generic. This case-specific map connects jobs, evidence, workarounds, operational consequences, preliminary priorities, business outcomes and validation. PM context made the output more decision-oriented. This is a cross-case comparison, not a controlled prompt experiment.
- **Key takeaway:** AI organizes evidence and explores options; the PM determines strategic relevance, validates assumptions and makes trade-offs.

**Evidence boundary:** All research and bugs are fictional training sample data. Opportunity ideas, impact/effort ranks, measures and monetization paths are proposed hypotheses, not validated solutions, architecture, commitments or actual financial results.
