---
title: "ORCA — Operational Risk Copilot Agency (Technology & Cyber Risk)"
subtitle: "Product Specification (PRD) — Proposed, v0.4"
date: "22 November 2026"
---

> **Status:** Proposal for discussion. **v0.2 change:** re-scoped from general operational risk to **technology and cybersecurity operational risk (ICT risk)**, and re-targeted to be **built and used inside GitHub Copilot**. Financial crime and Basel capital modelling are now non-goals or future add-ons (§3.2). **v0.4 change:** training triggers and refresh policy (human, scheduled, event-driven; automatic training yields candidates, promotion needs human/MRM approval except tier-3 fixed-spec refits). Adds a governed **model store**: the `orca_ml` registry on the existing **Aurora PostgreSQL** cluster, with model weights in **S3**. Adds UC19, J15 and FR29–FR38. Detail is in Design §18 and `sql/orca_ml_schema.sql`. **v0.3 change:** adds user journeys (§5.1), a data-science & ML capability summary (§5.2), use cases UC15–UC18 (model lifecycle, forecasting & early warning, causal inference & experimentation, prescriptive optimisation), FR21–FR28, and roadmap updates. Detail is in Design §16–§17. **Companion documents:** `02_design_doc.md` (architecture and Copilot implementation), `03_landscape_review.md` (sources; [L-…] tags).

# 1. Summary

ORCA is a governed, multi-agent data-science harness for the **technology and cyber risk function**: 1st-line tech risk / CISO office, 2nd-line ICT risk, resilience and third-party risk teams. It turns operational telemetry into decision-ready risk analytics. The inputs are incidents, changes, vulnerabilities, identities, cloud posture, control tests and vendors. The outputs are incident and outage analytics, change-failure risk, vulnerability exposure, access risk, control/KCI/KRI monitoring, third-party and cloud concentration, resilience and impact-tolerance testing, and quantified cyber loss (FAIR / frequency–severity).

**How it is built and used:** ORCA is a Git repository developed with GitHub Copilot.

- A Python package (`orca`) holds the deterministic analytics.
- The analytics are exposed as **MCP servers**.
- Copilot runs the agents through **custom agents** (`.github/agents/*.agent.md`), **Agent Skills** (`.github/skills/*/SKILL.md`), **custom instructions**, and **hooks** that enforce policy and audit logging.
- Users work with ORCA in VS Code (Copilot harness), the Copilot CLI or the GitHub Copilot app.

All of these features are verified against GitHub/VS Code docs as of Nov 2026 [L-GHCP].

The guiding principle is unchanged from v0.1: **the LLM plans and explains; versioned code computes; named humans approve.** v0.3 adds a second principle for data science: **use the simplest method that works, prove it out of time, and validate it independently**.

# 2. Problem

1. **Tech-risk evidence is spread across systems.** Incidents, problems and changes sit in ITSM (e.g., ServiceNow). Alerts sit in the SIEM/SOC. Findings sit in vulnerability scanners. Assets and dependencies sit in the CMDB. Identity data sits in IAM/PAM. Misconfigurations sit in cloud posture tools. Control tests sit in GRC, and vendor data in TPRM tools. Analysts join these by hand, quarter after quarter.
2. **The statistics are non-trivial.**
   - Outage durations and cyber losses are heavy-tailed. Cyber losses are well modelled with peaks-over-threshold / GPD, though they are less heavy-tailed than other op losses [L-ELING]. Breach sizes follow power laws [L-MAILLART].
   - Time-to-remediate is survival data with censoring (open findings).
   - SOC alert labels are extremely imbalanced.
   - CVSS severity is not exploit likelihood (EPSS, KEV) [L-EPSS][L-KEV].
3. **Regulatory demands are multiplying and time-boxed:**
   - DORA: ICT incident classification, major-incident reporting, register of information, TLPT [L-DORA].
   - NIS2: 24-hour early warning, 72-hour notification [L-NIS2].
   - SEC: Form 8-K Item 1.05 within four business days of a materiality determination [L-SEC].
   - NIST CSF 2.0 now includes a GOVERN function [L-CSF2].
   - The FFIEC CAT was sunset on 31 Aug 2025 in favour of CSF 2.0 and CISA CPGs [L-FFIEC].
   - APRA CPS 230 has been in force since 1 Jul 2025 [L-CPS230].
   - UK PRA SS1/21 impact tolerances must be met in severe-but-plausible scenarios since 31 Mar 2025 [L-SS121].
   - BCBS PSMOR covers ICT and change-management risk [L-PSMOR].
4. **Change is a leading cause of incidents, and change-risk scoring is weak.** RBC's SENTRY work describes questionnaire-based change risk as "subjective, easy to game". It replaced it with deterministic XGBoost + RAG scoring (ROC AUC 0.87; about 3.25× the high-risk detection rate of the old process) [L-SENTRY]. Many incident-inducing changes initially close "successfully" [L-CHANGE].
5. **Generic AI agents are not fit for regulated use.** Data-science agent harnesses optimise leaderboard metrics. IT-automation agents still have low success on realistic tasks: IBM's ITBench reported 13.8% (SRE), 25.2% (CISO compliance) and 0% (FinOps) in its initial release [L-ITBENCH]. Agents need governed tools, deterministic calculations and human gates.
6. **The harness is itself a technology risk.** It is an AI system with tool access. It must follow the OWASP Agentic Top 10 [L-OWASP] and be registered and monitored. Supervisory data links AI investment to higher op losses, including system failures [L-MCL].

# 3. Goals and non-goals

## 3.1 Goals

| ID | Goal |
|---|---|
| G1 | Cut analyst effort on recurring tech-risk analytics (incident/change/vuln/IAM/control reporting, KRI packs, vendor reviews) by ≥ 40% (target; baseline in Phase 0). |
| G2 | Every number reproducible from logged code, data snapshot hash, package version, seed. |
| G3 | Turn telemetry into **forward-looking** risk signals: change-failure risk, exploit-weighted exposure, impact-tolerance breach likelihood, quantified annual cyber loss. |
| G4 | Make regulatory clocks visible and supportable: DORA/NIS2 classification aids, SEC materiality-assessment evidence packs. ORCA drafts; humans decide and submit. |
| G5 | Independent challenge of every model ORCA produces (change-risk model, FAIR/LDA cyber model, KRI thresholds). |
| G6 | Safe by design inside Copilot: least-privilege MCP tools, hook-enforced policy, terminal sandboxing, PII/secret minimisation, full audit trail, human approval for consequential actions. |
| G7 | Buildable by a small team with GitHub Copilot (Copilot writes much of the harness code under PR review) and **usable from Copilot** day to day. |

## 3.2 Non-goals (and future add-ons)

- **Out of scope:** financial-crime / AML / card-fraud analytics (v0.1 UC12). Possible future separate deployment.
- **Future add-on:** enterprise op-risk capital (Basel SMA/ILM calculator, full LDA for regulatory capital). The heavy-tail statistics library is kept and **reused for cyber loss quantification**; an SMA module can be added later.
- **Non-goal:** autonomous incident response, containment or remediation in production (no firewall, IAM or patch actions). ORCA analyses and recommends; it does not operate production systems.
- **Non-goal:** autonomous regulatory filing (DORA/NIS2 reports, SEC 8-K). Drafts and evidence only.
- **Non-goal:** replacing SIEM/SOAR, ITSM, GRC or TPRM tools. ORCA reads from them (often via their own MCP servers [L-VENDORMCP]) and writes drafts only through approved workflows.
- **Non-goal:** real-time SOC alert triage in the detection path. ORCA does analytics on alert *populations* (quality, fatigue, coverage), not live verdicts.
- **Non-goal:** training foundation models.

# 4. Users and personas

| Persona | Line | Jobs to be done | Key needs from ORCA |
|---|---|---|---|
| **Technology risk analyst** (ITRM, 1st/2nd line) | 1/2 | Incident and change reviews, KRI packs, issue tracking, RCSA for tech processes | Joined-up Q&A across ITSM/CMDB/GRC; KRI explanations; draft commentary |
| **Cyber risk manager / CISO office** | 1 | Vulnerability exposure, IAM hygiene, cloud posture, board cyber reporting, CSF 2.0 profile | Exploit-weighted exposure, remediation SLA analytics, FAIR quantification, board-ready summaries |
| **2nd-line ICT / cyber risk oversight** | 2 | Independent challenge of 1st-line metrics, risk appetite monitoring, DORA ICT risk framework | Independent recomputation, threshold calibration, appetite breach analysis |
| **Operational resilience / BCM lead** | 1/2 | Important business services, impact tolerances, severe-but-plausible scenario testing, DR test analysis | Service ↔ asset ↔ vendor maps, tolerance-breach analytics, scenario simulations |
| **Third-party / cloud risk manager** | 1/2 | Vendor assessments, DORA register of information, concentration risk, exit plans | Register completeness checks, concentration metrics, SOC-report review summaries |
| **IT control owner / control tester** | 1 | Control testing, evidence collection, access recertification | Automated test scripts, population sampling, evidence packs |
| **Incident manager / problem manager** | 1 | Major-incident handling, post-incident review, problem management | Classification aids (DORA/NIS2 criteria), RCA drafts, recurrence analysis |
| **Model validator (MRM) / independent reviewer** | 2 | Validate change-risk models, cyber quantification models, KRI thresholds | Replication, benchmarks, sensitivity, draft validation workpapers |
| **IT internal auditor** | 3 | Assurance over tech-risk processes and over ORCA itself | Read-only access to traces, evidence packs, approvals, eval results |
| **ORCA builder / platform engineer** | — | Build and maintain the harness with Copilot | Clear repo conventions, custom instructions, tests, CI, Copilot cloud agent tasks |

# 5. Use cases, prioritised

**P0** = MVP (Phase 1), **P1** = Phase 2, **P2** = Phase 3.

| # | Use case | Pri | Primary agent(s) | Data distributions involved |
|---|---|---|---|---|
| UC1 | **Incident & outage analytics:** volumes, severity mix, MTTD/MTTR, recurrence, top failing services/CIs, post-incident-review quality; taxonomy coding (internal tech-risk taxonomy, Basel "Business disruption & system failures" / ORX mapping) | P0 | Incident & Resilience | Over-dispersed counts; heavy-tailed outage durations; censored resolution times; short noisy ticket text |
| UC2 | **Major-incident classification support:** DORA criteria (clients, duration, data, critical services, geography, economic impact) [L-DORA], NIS2 significance [L-NIS2]; clocks and draft fields | P0 | Incident & Resilience, Reporting & Disclosure | Event logs; thresholded counts; text |
| UC3 | **Root-cause & recurrence analysis:** "Five Whys" over incidents + problems + changes [L-HSBC][L-RCACOPILOT]; clustering of root causes | P0 | Incident & Resilience | Text embeddings; long-tailed cluster sizes; graph links (CI dependencies) |
| UC4 | **Change-failure risk:** link changes ↔ incidents, compute change failure rate and failed-deployment recovery time [L-DORADEV], score upcoming changes (SENTRY pattern [L-SENTRY]), explain with SHAP | P0 | Change Risk | Imbalanced binary labels (incident-inducing changes rare); label noise (weak change–incident links); text |
| UC5 | **Vulnerability & patch exposure:** exploit-weighted prioritisation (CVSS v4 + EPSS + KEV + asset criticality) [L-CVSS4][L-EPSS][L-KEV], remediation-SLA survival curves, exposure ageing, exception analysis | P0 | Vulnerability & Exposure | Bounded/skewed scores (EPSS ∈ [0,1], highly skewed); censored time-to-remediate; heavy-tailed finding counts per asset |
| UC6 | **Control assurance & KCI/KRI monitoring:** automated control tests on full populations, KRI/KCI breach explanation, change-point detection, threshold calibration, CSF 2.0 mapping [L-CSF2] | P0 | Control Assurance & KRI | Time series (seasonality, breaks, missingness); ratio metrics; ordinal ratings |
| UC7 | **Identity & access risk:** orphaned/dormant accounts, privileged-access sprawl, SoD conflicts, recertification completeness, anomalous access patterns | P1 | Identity & Access Risk | Sparse bipartite user–entitlement graphs; heavy-tailed entitlement counts; imbalanced anomaly labels; log event streams |
| UC8 | **Third-party & cloud concentration:** DORA register-of-information completeness [L-DORA], vendor assessment summarisation, concentration (provider / region / critical function), fourth-party mapping | P1 | Third-Party & Cloud | Network/concentration metrics; ordinal vendor scores; semi-structured documents |
| UC9 | **Operational resilience & impact tolerances:** map important business services → apps → infra → vendors; analyse incidents against tolerances; simulate severe-but-plausible scenarios [L-SS121][L-CPS230] | P1 | Cyber Quant & Scenario, Incident & Resilience | Dependency graphs; heavy-tailed outage durations; recovery-time distributions |
| UC10 | **Cyber loss quantification:** FAIR (LEF × LM, Monte Carlo) [L-FAIR], frequency–severity LDA with heavy tails (GPD) [L-ELING][L-SHEV], control-effect modelling (FAIR-CAM) [L-FAIRCAM], loss exceedance curves for appetite and insurance | P1 | Cyber Quant & Scenario | Expert-elicited PERT ranges; heavy-tailed severities; Poisson/NB frequencies |
| UC11 | **Independent validation** of ORCA-produced models (change-risk classifier, FAIR/LDA models, KRI thresholds) | P1 | Independent Validation | All of the above + backtests |
| UC12 | **Reporting & disclosure support:** quarterly tech-risk report, board cyber dashboard, DORA/NIS2 draft fields, SEC 8-K materiality evidence pack (facts, quantification, timeline) [L-SEC] | P0 | Reporting & Disclosure | Aggregates + text |
| UC13 | **SOC alert-population analytics:** alert volumes, false-positive rates by rule, fatigue, MITRE ATT&CK coverage gaps | P2 | Control Assurance & KRI (SOC module) | **Extreme class imbalance** (true positives rare); concept drift; OCSF-normalised events [L-OCSF] |
| UC14 | **Ad-hoc analyst Q&A** in Copilot Chat ("open critical KEV vulns on internet-facing payment apps older than SLA") | P0 | Orchestrator → Data Steward | Tabular via governed queries |
| UC15 | **Model lifecycle for ORCA models:** design card, training, tuning, out-of-time backtests, calibration, model cards, MLflow registry, drift monitoring, champion/challenger | P1 | Model Lifecycle (new), Independent Validation | Imbalanced/noisy labels; censored targets; drift |
| UC16 | **Forecasting & early warning:** KRI, incident-volume and vuln-backlog forecasts with intervals; multivariate and peer-group anomaly detection; projected appetite breaches | P1 | Control Assurance & KRI, Incident & Resilience, Identity & Access | Short seasonal series; multivariate telemetry; heavy-tailed scores |
| UC17 | **Causal inference & experimentation:** "did this control or process change work?" (DiD/event study, synthetic control, ITS, DoWhy refutation); design and analysis of A/B, cluster and stepped-wedge rollouts [L-DOWHY][L-CAUSALIMPACT] | P1 | Causal & Decision (new) | Panels with staggered adoption; few treated units |
| UC18 | **Prescriptive remediation & control-investment optimisation:** capacity-, freeze- and KEV-constrained remediation plans (OR-Tools/PuLP); FAIR-linked control portfolio (P2) | P1/P2 | Causal & Decision, Cyber Quant, Vulnerability & Exposure | Integer programs; Monte Carlo loss inputs |
| UC19 | **Model store & retraining operations:** human, scheduled and event-triggered training; candidate registration; champion serving from a governed registry (`orca_ml` on Aurora PostgreSQL, weights in S3); prediction logging; drift-driven retrain requests | P1 | Model Lifecycle, Independent Validation | Registry metadata; prediction logs (time-partitioned); drift statistics |

## 5.1 User journeys (summary; detail in Design §16)

Every journey follows one skeleton: select an ORCA custom agent in Copilot → plan written to `runs/<id>/plan.yaml` and **confirmed** → hashed snapshots + DQ → deterministic skills via MCP → independent validator check → **named human approval** → deliverable rendered from approved artefacts → run sealed.

| # | Journey | Persona → what they type (example) | Output | Done when |
|---|---|---|---|---|
| J1 | Risk appetite reporting | 2nd line: "prepare the Q4 tech & cyber appetite report" (or scheduled) | Appetite dashboard: KRI vs limits, trends, forecasts, LEC vs appetite, breach commentary | All metrics have value/limit/status/owner; reds explained; 2nd-line sign-off |
| J2 | Control evaluation (DE & OE) | Tester: "evaluate DE and OE of IAM-07 for Q3" | DE rating proposal; full-population OE test + sample; GRC drafts | Population reconciled; exceptions dispositioned; conclusion approved |
| J3 | Risk assessment (RCSA / ICT) | Analyst: "pre-populate the payments RCSA" | Evidence profile per risk, proposed ratings, divergence flags | Owner rates; divergences resolved |
| J4 | Substantive testing | Auditor: "test every H2 prod change had CAB approval first" | Workpaper: full-population test, statistical sample, exceptions | Replayable logic; auditor sign-off |
| J5 | Proactive monitoring / early warning | Scheduled; analyst asks "explain this week's signals" | Early-warning digest (SPC, change-points, forecast bands, anomalies, KEV deltas) | Every signal triaged in SLA |
| J6 | Descriptive analytics | "summarise Q3 incidents for critical services" | Counts, censoring-aware MTTR, tails, charts | Traceable numbers with uncertainty |
| J7 | Diagnostic analytics | "why did P2 MTTR rise 40% in October?" | Mix/rate decomposition, change-points, Cox drivers, RCA themes | Drivers quantified; labelled associational vs causal |
| J8 | Predictive analytics | "score next week's CAB changes" | Calibrated risk scores + SHAP; forecasts with intervals | Registered, validated model; drift ok |
| J9 | Prescriptive analytics | "6-week remediation plan under team capacity" | Feasible optimised plan, sensitivities, ΔLEC | Owner picks a scenario |
| J10 | Causal inference & experimentation | "did the pre-deployment checklist reduce change incidents?" / "design an SLA-nudge experiment" | Causal design card, effect range, refutations; experiment protocol | Design approved before estimation; validator concurs |
| J11 | Ad-hoc investigation | "timeline, changes, vendors, similar incidents for last night's outage" | Investigation memo | Answers cited; regulatory flags handed over |
| J12 | Audit evidence request | Auditor: "evidence for the Q3 KRI pack" | Hash-sealed evidence pack + replay result | Replay identical; release approved |
| J13 | Model validation request | Validator: "validate change-risk model v1.3" | Validation report draft, challenger results, findings | Human validator conclusion recorded |
| J14 | Model development & lifecycle | Data scientist: "build an SLA-breach model" | MLflow candidate, model card, validation request | Beats baseline out of time; card complete |
| J15 | Scheduled retrain & drift response | Owner (no chat to start); later "compare v7 with the champion" | Candidate + gate results + digest; tier-3 auto-refresh event | Every trigger resolved; no unapproved promotion |

## 5.2 Data science & ML capability summary (detail in Design §17)

"Phase" here means the **build phase** in Design §15 (0–4), not the roadmap phase in §11.

| Area | ORCA does it? | Notes |
|---|---|---|
| Model training, tuning, validation/backtesting, metrics | **Yes** (Phase 2–3) | GBMs default for tabular; Optuna; time-split CV; imbalance-aware metrics; independent validator |
| Classical ML (supervised, clustering) | **Yes** | Change risk, SLA breach, RCA clustering, IAM peer groups |
| Statistics (counts, survival, EVT, Bayesian) | **Yes** | NB/ZINB, KM/Cox, POT-GPD, PyMC hierarchical models |
| NLP | **Yes** | LLM classification/extraction with baselines; embeddings, topics; fine-tuned small models only in Phase 4 if justified |
| Deep learning | **Conditional (Phase 4)** | Only for log/sequence anomaly and high-volume text, and only if it beats baselines out of time [L-LOGDL]; not for tabular [L-TABULAR] |
| Synthetic data (simulators, Gaussian copula, CTGAN/TVAE, LLM text) | **Yes, for building and testing** | Fixtures, cloud-agent development, red-team payloads; rare-event augmentation exploratory; never evidence [L-CTGAN][L-SYNTHPRIV] |
| Differential privacy | Exploratory (Phase 4) | smartnoise-synth/OpenDP for cross-entity sharing |
| Anomaly detection, forecasting | **Yes** (Phase 2–3) | SPC/change-points, PyOD, statsforecast + conformal intervals |
| Causal inference, experimentation | **Yes** (Phase 3) | DiD, synthetic control, ITS, DoWhy/EconML; A/B, cluster, stepped-wedge |
| Optimisation / prescriptive | **Yes** (Phase 3) | OR-Tools CP-SAT, PuLP |
| Explainability, fairness | **Yes / conditional** | SHAP, EBM challenger; Fairlearn only for models that score people |
| MLOps | **Yes** (Phase 1–3) | `orca_ml` registry on Aurora PostgreSQL + S3 weights (v0.4), model cards [L-MODELCARDS], drift monitoring, scheduled/event retraining, PR-gated promotion; MLflow tracking optional |
| LLM/agent evaluation | **Yes** (Phase 1–2) | Golden sets, deepeval/ragas, garak, red-team |
| Online learning, RL, computer vision, foundation-model training, autonomous AutoML in production | **No** | Out of scope |

# 6. Data sources and data distributions

## 6.1 Sources

| Source | Typical system | Access mode (via MCP) | Sensitivity |
|---|---|---|---|
| Incidents, problems, changes, requests | ServiceNow ITSM (official ITSM MCP server [L-VENDORMCP]), Jira SM | Read; draft write-back only via approval | Confidential |
| CMDB / service map | ServiceNow CMDB, cloud asset inventories | Read | Confidential |
| SIEM / SOC alerts and cases | Splunk (official MCP [L-VENDORMCP]), Microsoft Sentinel (hosted MCP [L-VENDORMCP]), Google SecOps | Read (aggregates preferred) | Restricted (may contain PII, IOCs) |
| Vulnerability findings | Qualys, Tenable, Rapid7, Wiz, Defender VM, SCA/SAST | Read | Confidential (exploitable detail) |
| Exploit/threat intel | FIRST EPSS daily feed [L-EPSS], CISA KEV [L-KEV], NVD/CVE, commercial CTI | Read (public / licensed) | Public / licensed |
| IAM / PAM | Entra ID, Okta, SailPoint, CyberArk; access logs | Read | Restricted (identities) |
| Cloud security posture | CSPM/CNAPP (Wiz, Defender for Cloud, Prisma), AWS Config / Azure Policy | Read | Confidential |
| Control library, tests, issues, RCSA, KRIs/KCIs | GRC (ServiceNow IRM, Archer, OpenPages, MetricStream) | Read; draft write | Confidential |
| Vendor/third-party data | TPRM tool, DORA register of information, contracts, SOC 2 reports, external ratings | Read | Confidential |
| Resilience data | Important business services, impact tolerances, BIA, DR/BCP test results | Read | Confidential |
| Loss data (cyber/tech events) | Op-risk loss DB, ORX/ORX News, insurance claims | Read | Confidential / licensed |
| Engineering delivery data | CI/CD deployments, GitHub (Actions, PRs) | Read | Internal |
| Policies, standards, regulations | Document store; NIST CSF 2.0, DORA RTS, NIS2, SEC rule | Read (RAG) | Internal / public |

## 6.2 Data distributions ORCA must handle explicitly

| Distribution | Where it appears | Pitfalls | Required methods (skills) |
|---|---|---|---|
| **Over-dispersed incident counts** | Incidents per service/week; P1/P2 counts; change counts | Poisson assumption fails; seasonality (release cycles, month-end); zero-inflation in small services | NB / ZINB GLMs with exposure offsets (changes, users); SPC charts for counts; change-point detection |
| **Time-to-event with censoring** | MTTR/MTTD, time-to-remediate vulns, time-to-revoke access, vendor issue closure | Treating open items as missing biases MTTR downward; mixing populations | Kaplan–Meier, Cox / AFT models (`lifelines`); SLA-attainment curves; competing risks (closed as fixed vs risk-accepted) |
| **Heavy-tailed outage durations and cyber losses** | Outage minutes; incident cost; breach records; cyber loss events | Mean dominated by rare events; infinite-variance tails; threshold sensitivity | Lognormal / Weibull / Burr fits; POT-GPD tail diagnostics [L-SHEV][L-ELING]; power-law checks for breach sizes [L-MAILLART]; bootstrap CIs; report medians + tail quantiles |
| **Compound annual loss** | Cyber risk scenarios; appetite (loss exceedance curves) | Monte Carlo error at tail; PERT-range miscalibration | FAIR MC (LEF × LM) [L-FAIR]; frequency–severity aggregation; convergence checks; sensitivity (tornado) |
| **Expert-elicited ranges** | FAIR inputs (min / most-likely / max), scenario estimates | Overconfidence, anchoring | Calibrated estimation guidance; PERT/lognormal fitting; consistency checks vs internal/external data |
| **Bounded, skewed scores** | CVSS (0–10, ordinal-ish), EPSS (probability, heavy mass near 0), risk ratings | Treating CVSS as likelihood; averaging ordinal scores | Use EPSS for likelihood and CVSS/asset criticality for impact; percentiles; KEV override [L-KEV]; never average ordinal ratings |
| **Extreme class imbalance** | Incident-inducing changes; true-positive SOC alerts; malicious access events | Accuracy paradox; temporal leakage | PR-AUC, recall@k, cost curves; time-based splits; calibration; class weights |
| **Weak / noisy labels** | Change ↔ incident links; root-cause categories; alert dispositions | Labels reflect process, not truth | Label-quality audits; probabilistic linkage (time window + CI overlap + text similarity); human adjudication samples |
| **Time series KRIs/KCIs** | Patch compliance %, MFA coverage, backup success, failed logins | Definition changes; bounded ratios; autocorrelation | STL; robust z / SPC; `ruptures` change-points; logit transform for ratios; threshold calibration with backtests |
| **Graphs** | Service ↔ CI dependency maps; user ↔ entitlement; vendor ↔ service ↔ critical function | Incomplete CMDB; stale edges | Graph completeness checks; centrality/blast radius; HHI concentration; SoD rule evaluation |
| **Logs and text** | Ticket descriptions, work notes, PIRs, SOC case notes, SOC 2 reports, contracts | PII, secrets, IOCs in text; prompt-injection payloads; jargon | Secret + PII redaction before LLM; injection scanning; LLM extraction with evidence spans; OCSF normalisation for events [L-OCSF] |

# 7. Functional requirements

| ID | Requirement | Pri |
|---|---|---|
| FR1 | Users can invoke ORCA from **Copilot Chat in VS Code (Copilot harness)**, the **Copilot CLI**, or the **GitHub Copilot app** by selecting an ORCA custom agent [L-GHCP-AGENTS]. | P0 |
| FR2 | The orchestrator agent produces an explicit **plan** (written to `runs/<id>/plan.yaml`) and asks the user to confirm before any P0/P1 analytic run. | P0 |
| FR3 | All reported numbers come from **deterministic `orca` package functions** called via MCP tools or sandboxed scripts. The LLM never produces reported numbers in-context. | P0 |
| FR4 | Analytic methods are **Agent Skills** in `.github/skills/` [L-GHCP-SKILLS] with ORCA metadata (`mrm_status`, `version`, `owner`). Unapproved methods are labelled exploratory and blocked from published outputs by a hook and a CI check. | P0 |
| FR5 | Data access goes only through ORCA MCP servers that enforce the user's entitlements (delegated identity), return **aggregates or redacted records** by default, and log every call. | P0 |
| FR6 | Secret/PII/IOC redaction runs in the MCP server before any record text is returned to the model. | P0 |
| FR7 | Incident classification (internal taxonomy, DORA criteria, NIS2 significance) returns label, confidence, rationale with verbatim evidence spans and criteria values; low confidence → human queue. | P0 |
| FR8 | Change-risk scoring follows the SENTRY pattern: deterministic gradient-boosted model, text signal compressed to features, per-prediction SHAP explanation [L-SENTRY]. | P0 |
| FR9 | Vulnerability prioritisation combines KEV status, EPSS probability/percentile, CVSS v4 (base/threat/environmental), asset criticality and exposure (internet-facing). Remediation SLA analytics use survival methods. | P0 |
| FR10 | Every run writes an **evidence pack** (`runs/<id>/`): plan, tool calls, code/package versions, data snapshot hashes, outputs, figures, approvals. It is sealed (hashed) on completion. | P0 |
| FR11 | **Hooks** (`.github/hooks/*.json`) enforce policy at `preToolUse` (deny disallowed tools/commands, unapproved skills, raw-data exports) and write audit logs at `userPromptSubmitted` / `postToolUse` / `sessionEnd` [L-GHCP-HOOKS]. | P0 |
| FR12 | **Maker-checker:** consequential outputs need a named human approval recorded in the evidence pack (and, for code/config/model changes, a GitHub PR review). Consequential outputs are: published KRI packs, model releases, threshold changes, GRC write-backs, regulatory drafts. | P0 |
| FR13 | Independent Validation agent runs with separate instructions, separate skills and (where available) a different model. It reads the evidence pack, not the maker's chat. | P1 |
| FR14 | Cyber Quant agent runs FAIR and frequency–severity models with loss exceedance curves, sensitivity analysis and control-effect what-ifs [L-FAIR][L-FAIRCAM]. | P1 |
| FR15 | Resilience module maps important business services to dependencies and evaluates incidents and scenarios against impact tolerances. | P1 |
| FR16 | Third-party module checks register-of-information completeness against DORA ITS templates and computes concentration. | P1 |
| FR17 | IAM module evaluates SoD rules, dormant/orphaned/privileged accounts and recertification completeness. | P1 |
| FR18 | GRC write-back as **drafts** only, via the GRC MCP server, with AI-generated content labelled. | P1 |
| FR19 | Scheduled runs (e.g., weekly KRI pack) via **GitHub Actions** calling the `orca` CLI. LLM narrative steps are optional; numbers come from the package. | P1 |
| FR20 | SOC alert-population analytics on OCSF-normalised data [L-OCSF]. | P2 |
| FR21 | ML models follow a **complexity ladder** (baseline → GLM/survival → GBM → DL). Promotion needs a pre-declared out-of-time margin. Evaluation uses chronological splits only. | P1 |
| FR22 | Every model has a design card, a model card [L-MODELCARDS], an MLflow lineage record and a tier. Promotion to champion happens only through a PR to `models/registry.yaml` approved by MRM CODEOWNERS. | P1 |
| FR23 | Drift monitoring for every champion model runs on a schedule. A breach opens a retrain/validation ticket draft. | P1 |
| FR24 | Causal analyses need a **causal design card** (estimand, DAG, assumptions) approved before estimates are shown, plus mandatory refutation tests. Results are reported as ranges with assumptions. | P1 |
| FR25 | Experiments need a pre-registered protocol (randomisation unit, power, stopping rules, guardrails) merged by PR. ORCA never proposes withholding critical security controls. | P1 |
| FR26 | Prescriptive plans satisfy hard constraints from config (capacity, freezes, KEV due dates), report sensitivity, and are decisions for the owner. | P1 |
| FR27 | Synthetic data is labelled `synthetic=true`, is blocked from published outputs and validation evidence, and must pass fidelity + privacy gates before leaving the data plane [L-SYNTHPRIV]. | P1 |
| FR28 | Control testing supports full-population tests plus documented, seeded statistical sampling (attribute, MUS, stratified) with population reconciliation. | P0 |
| FR29 | Training can be triggered by a human (Copilot request after plan approval, PR, CLI), by a schedule (GitHub Actions cron on self-hosted runners) or by events (drift, performance decay, new labels, data volume). The trigger, the requester and the triggering record are stored with the run. | P1 |
| FR30 | Automatic (scheduled/event) training produces **candidate** versions only. Each runs automatic gates (leakage, out-of-time backtest vs baseline and vs champion, calibration, stability, validator-agent replication). | P1 |
| FR31 | Promotion to champion/challenger happens only through `orca_ml.promote_version()`, by a member of the approver role who neither triggered nor requested the run. It needs an approval token, passing required gates and a passing human-validator check. Exception: tier-3 models with `refresh_policy = auto_refresh` may self-promote when the spec hash is unchanged and all gates pass, with the event logged. | P1 |
| FR32 | Exactly one champion per model, enforced by the database. Promotion demotes the previous champion atomically. All promotion events are append-only. | P1 |
| FR33 | Model weights and artefacts are stored in S3 (versioned, SSE-KMS, Object Lock; COMPLIANCE retention on champion artefacts). The registry stores `s3_uri`, `s3_version_id` and `sha256`. Inline `bytea` is allowed only for artefacts ≤ 1 MiB in JSON/text formats. | P1 |
| FR34 | Only allow-listed serialisation formats (native XGBoost/LightGBM/CatBoost, skops, ONNX, safetensors, parameter JSON). No pickle/joblib. Hash verification is required before every load. | P1 |
| FR35 | The registry records full lineage: dataset snapshot hashes and roles, feature-set version, code commit SHA, lockfile hash, image digest, parameters, seed and time split. Lineage, metrics, checks, cards and artefact rows are immutable. | P1 |
| FR36 | Scores used in outputs are logged to `prediction_log` (pseudonymised keys, explanations). Matured outcomes feed performance-decay monitoring. | P1 |
| FR37 | Database access uses IAM database authentication over TLS (`verify-full`) with least-privilege group roles (owner, trainer, scorer, monitor, validator, approver, reader) and row-level security by model entitlement. Copilot-facing MCP servers use the read-only or scorer identity only. Hooks block DB clients, DDL and S3 retention or delete commands in Copilot sessions. | P1 |
| FR38 | Schema changes ship only as Alembic migrations from a protected workflow, with CODEOWNERS (DBA + MRM). | P1 |

# 8. Non-functional requirements

| Area | Requirement |
|---|---|
| **Governance** | ORCA registered in the AI inventory with a risk tier. Copilot use under the enterprise's Copilot Business/Enterprise policies. MCP servers restricted by an **enterprise MCP allowlist** (`managed-settings.json` `allowedMcpServers`) [L-GHCP-MCPALLOW]. Models ORCA produces (change-risk, FAIR) governed under MRM policy (SR 26-2 principles; note that SR 26-2 excludes GenAI/agentic AI, so the agent layer falls under internal AI policy) [L-SR262]. Control mapping to NIST CSF 2.0, NIST AI 600-1, BCBS PSMOR. |
| **Explainability** | Numbers traceable to code + data. Classifications carry evidence spans and criteria values. Change-risk scores carry SHAP. Uncertainty reported by default. |
| **Audit trail** | Hook-generated JSONL audit logs + evidence packs stored append-only (object store with retention lock), not only in the developer's workspace. Read-only auditor access. |
| **Reproducibility** | `orca` package pinned (lockfile); data snapshots hashed; seeds fixed; `orca replay <run-id>` reproduces numeric outputs. |
| **Data privacy** | Raw telemetry never committed to the repo. Copilot **content exclusion** configured for data/snapshot paths. It is a guardrail, not a security boundary, so OS permissions and MCP-side minimisation are the real controls [L-GHCP-EXCL]. MCP tools return minimum necessary data. Secrets/PII/IOCs redacted. |
| **Security** | **Terminal sandboxing** on for ORCA sessions with network egress off except allow-listed domains (VS Code Copilot harness; enterprise-managed sandbox policy where available) [L-VSC-SANDBOX]. Least-privilege MCP credentials (read-only service accounts; `COPILOT_MCP_*` secrets for cloud sessions) [L-GHCP-MCPREPO]. OWASP Agentic Top 10 threat model [L-OWASP]. |
| **Model-risk compliance** | Independent validation of critical skills (change-risk model, FAIR/LDA engine, DORA criteria engine) before use in published outputs. Prompt/skill/agent/model changes go through PR review and an eval regression gate. |
| **Platform currency** | Use only **Copilot-harness-native** customizations: `.mcp.json` / `~/.copilot/mcp-config.json` (not `.vscode/mcp.json`), skills instead of prompt files. The VS Code Local harness, `.vscode/mcp.json` and prompt files (Local-only) are deprecated and removed in Feb 2027 [L-VSC-MIGRATE]. GitHub App-based Copilot Extensions were sunset on 10 Nov 2025, so integrations are MCP servers [L-GHCP-EXT]. |
| **Performance** | Q&A p95 < 30 s for aggregate queries. Weekly KRI pack < 15 min in CI. FAIR MC (100k iterations × 20 scenarios) < 5 min. |
| **Portability** | `orca` package and MCP servers are client-agnostic (MCP standard), usable from other MCP clients if Copilot policy changes. |
| **Cost** | Track Copilot premium-request usage per workflow. Deterministic steps run outside the LLM. |

# 9. Success metrics

| Category | Metric | Target (initial) |
|---|---|---|
| Efficiency | Analyst hours per monthly tech-risk pack | −40% vs baseline |
| Efficiency | Time from major incident to DORA/NIS2 draft classification pack | < 1 hour (draft), human-confirmed |
| Quality | Incident taxonomy classification macro-F1 vs adjudicated gold set | ≥ 0.85 |
| Quality | DORA criteria engine agreement with final human classification | 100% on deterministic criteria; ≥ 95% on extracted facts |
| Quality | Change-risk model ROC AUC / PR-AUC on time-split holdout | ≥ incumbent process + documented lift (SENTRY reports 0.87 ROC AUC as a reference point [L-SENTRY]) |
| Quality | Vulnerability prioritisation: share of exploited (KEV-added) vulns that were in ORCA's top decile beforehand | Tracked; target set in Phase 1 |
| Quality | Groundedness: narrative claims with valid citation to a record/artefact | ≥ 98% |
| Quality | Replay reproducibility of numeric outputs | 100% |
| Safety | Secret/PII leakage in model-visible tool outputs (red-team + monitoring) | 0 |
| Safety | Hook-blocked policy violations reaching published outputs | 0 |
| Safety | Prompt-injection success on red-team suite (payloads in tickets, SOC notes, vendor docs) | < 1% |
| Adoption | Weekly active users among tech-risk team | ≥ 60% |
| Build | Copilot cloud agent PRs merged after review / opened | Tracked (build-velocity signal) |

# 10. Evaluation plan (summary; detail in Design §10)

1. **Golden sets:** adjudicated incident classifications (taxonomy + DORA), labelled change ↔ incident links, historical vuln→exploitation outcomes (KEV additions), KRI series with known breaks, SoD fixtures, synthetic heavy-tailed loss datasets with known quantiles.
2. **Public suites as smoke tests:** ITBench (SRE/CISO scenarios) [L-ITBENCH], OpenRCA / AIOpsLab (RCA) [L-OPENRCA][L-AIOPSLAB], CTIBench (CVE→CWE, CVSS prediction, ATT&CK extraction) [L-CTIBENCH], CyberSecEval (prompt-injection / interpreter-abuse resilience of the harness itself) [L-CSE], plus DS-agent suites (DA-Code, DSBench) for general analysis skills.
3. **Decision-quality grading** (BLADE-style) for method choices: survival vs naive MTTR, GPD threshold, time-split CV.
4. **Red-teaming** with injection payloads embedded in tickets, work notes, vendor PDFs and SOC case notes.
5. **Promotion path:** shadow mode → maker-checker → limited auto-publish (e.g., KRI pack numbers) per use case.

# 11. Phased roadmap

| Phase | Duration | Scope | Exit criteria |
|---|---|---|---|
| **0 — Foundations** | 4–6 wks | Repo scaffold with Copilot customizations; `orca` package skeleton; read-only MCP servers for ITSM + CMDB + vuln scanner (synthetic data first); hooks + audit log; content exclusion + sandbox policy; golden sets v1; AI inventory registration; baseline metrics | Copilot agents can run a synthetic end-to-end incident report; hooks block test violations; CI green |
| **1 — MVP (P0)** | 10–12 wks | UC1–UC6, UC12, UC14 on real (read-only) data: Incident & Resilience, Change Risk, Vulnerability & Exposure, Control Assurance & KRI, Reporting; evidence packs; maker-checker | Metrics in §9 for P0; 2nd-line shadow-mode sign-off |
| **2 — Quantify & challenge (P1)** | 10–14 wks | Cyber Quant & Scenario (FAIR/LDA, impact tolerances), Independent Validation, IAM, Third-Party & Cloud; **v0.3:** Model Lifecycle (UC15); **v0.4:** `orca_ml` model store on Aurora + S3, scheduled/event retraining and tier-3 auto-refresh (UC19, J15);, forecasting & early warning (UC16), Causal & Decision (UC17–UC18), synthetic-data generator; GRC draft write-back; scheduled Actions runs | Independent validation of critical skills; validator satisfaction ≥ 4/5 |
| **3 — Extend (P2)** | ongoing | SOC alert-population analytics, CSF 2.0 profile automation, **v0.3:** conditional deep learning (log anomaly, fine-tuned text), heterogeneous causal effects, FAIR-linked control-portfolio optimisation, DP synthetic data, additional data sources; autonomy upgrades per use case | Per-use-case approvals |

Detailed build tasks per phase are in Design §15 (including the v0.3 additions table). Journeys J1–J8 and J11–J12 come with MVP (Phase 1) where their UCs are P0. J9, J10, J13 and J14 come in Phase 2.

# 12. Assumptions, dependencies, open questions

- **Assumptions:**
  - (v0.4) The existing Aurora PostgreSQL cluster can host an `orca_ml` schema (or database) with IAM database authentication and `rds.force_ssl=1`. ORCA may create S3 buckets with versioning, SSE-KMS and Object Lock in the data-plane account.
  - The organisation has Copilot Business or Enterprise, with MCP servers enabled by policy.
  - Read-only API access exists to ITSM, CMDB, scanners, IAM and GRC.
  - The team can host MCP servers internally (local stdio for developers; internal HTTP for shared use).
- **Dependencies:**
  - Enterprise admins: MCP allowlist, managed sandbox settings, content exclusion.
  - Data owners: service accounts.
  - 2nd line / MRM: acceptance of ORCA evidence packs.
- **Open questions:**
  1. Which regimes apply (DORA, NIS2, SEC, CPS 230, PRA SS1/21) by legal entity? This sets the criteria configs.
  2. May restricted telemetry (IAM, SOC) be summarised by Copilot-hosted models, or must those workflows use BYOK / local models? Note VS Code's statement that remote BYOK for the Copilot harness is still in progress [L-VSC-HARNESS].
  3. Should Copilot cloud agent be used only to **build** ORCA (code PRs), or also to **run** analyses? The recommendation is build-only at first, because cloud-agent MCP tools run without per-call approval [L-GHCP-MCPREPO].
  4. Where do evidence packs live long-term (object store vs GRC attachments)?
  5. What is the internal tech-risk taxonomy and its mapping to Basel/ORX for loss-event alignment?

# Appendix A — Reference key

**New in v0.4 (landscape §13):** AWS Aurora PostgreSQL docs (IAM DB auth, SSL, encryption, extensions/pgvector, Secrets Manager), Amazon S3 docs (Object Lock, versioning, SSE-KMS, checksums), PostgreSQL docs (TOAST, limits, large objects, RLS, partial indexes, triggers), MLflow docs (backend/artifact stores, AWS deployment, registry aliases), skops, XGBoost/LightGBM model IO, ONNX converters, Python pickle warning, safetensors.

**New in v0.3 (landscape §12):** [L-TABULAR] Grinsztajn et al., trees vs DL on tabular data · [L-LOGDL] Le & Zhang, log anomaly DL evaluation · [L-CTGAN] Xu et al., CTGAN · [L-SYNTHPRIV] Stadler et al., synthetic-data privacy · [L-DPSYNTH] DP synthetic data evaluation · [L-DOWHY] DoWhy · [L-CAUSALIMPACT] Brodersen et al., CausalImpact · [L-MODELCARDS] Mitchell et al., Model Cards.


See `03_landscape_review.md` for full links. New in v0.2:

- **Cyber/tech-risk sources:** [L-ELING] Eling & Wirfs cyber losses · [L-MAILLART] Maillart & Sornette · [L-EPSS] FIRST EPSS · [L-KEV] CISA KEV · [L-CVSS4] CVSS v4.0 · [L-FAIR] FAIR Standard v3.0 · [L-FAIRCAM] FAIR-CAM · [L-SENTRY] RBC SENTRY · [L-CHANGE] change–incident research · [L-DORADEV] DORA DevOps metrics · [L-RCACOPILOT] Microsoft RCACopilot · [L-ITBENCH] ITBench · [L-OPENRCA] OpenRCA · [L-AIOPSLAB] AIOpsLab · [L-CTIBENCH] CTIBench · [L-CSE] CyberSecEval · [L-OCSF] OCSF · [L-VENDORMCP] ServiceNow / Splunk / Sentinel MCP servers.
- **Regulation:** [L-CSF2] NIST CSF 2.0 · [L-NIS2] NIS2 Art. 23 · [L-SEC] SEC cyber disclosure rule · [L-FFIEC] FFIEC CAT sunset · [L-CPS230] APRA CPS 230 · [L-SS121] PRA SS1/21.
- **GitHub Copilot / VS Code:** [L-GHCP] GitHub Copilot docs (umbrella) · [L-GHCP-AGENTS] custom agents · [L-GHCP-SKILLS] agent skills · [L-GHCP-HOOKS] hooks · [L-GHCP-MCPREPO] repository MCP config / cloud agent · [L-GHCP-MCPALLOW] enterprise MCP allowlist · [L-GHCP-EXCL] content exclusion · [L-GHCP-EXT] Copilot Extensions sunset · [L-VSC-SANDBOX] VS Code agent sandboxing · [L-VSC-MIGRATE] Local-harness migration · [L-VSC-HARNESS] Copilot harness blog.
- **Retained from v0.1:** [L-SHEV] [L-HSBC] [L-MCL] [L-OWASP] [L-SR262] [L-PSMOR] [L-DORA] [L-NIST].
