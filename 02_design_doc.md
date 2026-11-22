---
title: "ORCA — Operational Risk Copilot Agency (Technology & Cyber Risk)"
subtitle: "Technical Design Document — Proposed, v0.4 (GitHub Copilot implementation; journeys, DS/ML coverage, training triggers and Aurora/S3 model store)"
date: "22 November 2026"
---

> **Companion documents:** `01_spec_prd.md` (requirements; use cases UC1–UC18), `03_landscape_review.md` (sources; [L-…] tags). **v0.2 change:** agents restructured around technology and cyber operational risk; the implementation is now a code repository built with and run inside **GitHub Copilot**. Copilot capabilities were verified against docs.github.com and code.visualstudio.com in Nov 2026 (see §4 and landscape §8). **v0.3 change:** adds **user journeys** (§16, diagrams 3–4), a **data science & ML capability matrix** (§17), two agents (`model-lifecycle`, `causal-decision`), the `orca-ml` MCP server, new skills, and roadmap updates. New method sources are in landscape §12. **v0.4 change:** adds **training triggers and refresh policy** and the **model store** (§18): a governed `orca_ml` registry schema on Aurora PostgreSQL with weights in S3 (DDL: `sql/orca_ml_schema.sql`, diagrams 5–6). It also updates J14, adds J15 (scheduled retrain and drift), and adds wiring through `orca.ml.registry`, the `orca-ml` MCP tools and hooks. Sources are in landscape §13.

# 1. Design principles

1. **The LLM plans and explains; deterministic code computes.** Every reported number comes from the `orca` Python package (versioned, unit-tested). This follows FinRobot's deterministic operators and Morgan Stanley FIXR's promotion of decisions to rules [L-FINROBOT][L-FIXR]. In tech risk, RBC's SENTRY deliberately keeps change-risk scoring deterministic and compresses LLM/RAG signal into a single feature [L-SENTRY].
2. **Copilot is the agent runtime and UI; MCP is the tool contract.** The Copilot harness (VS Code, CLI, Copilot app) supplies planning, chat and subagents. ORCA supplies custom agents, skills, instructions, hooks and **MCP servers**. GitHub App-based Copilot Extensions are retired, and MCP is the supported integration path [L-GHCP-EXT].
3. **Deterministic pipelines live in code, not in chat.** Copilot sessions are not a durable workflow engine. Multi-step analytics run as `orca` pipelines, callable via MCP or CLI, with state and evidence persisted in `runs/<id>/`.
4. **Phase gates with tests** (AutoKaggle [L-AUTOKAGGLE]) and a **library of approved methods** (DS-Agent / Agent Skills [L-DSA][L-GHCP-SKILLS]).
5. **Maker ≠ checker.** An independent Validation agent with separate skills and model [L-MRMCREW].
6. **Policy as code at the harness boundary.** Copilot **hooks** (`preToolUse`) deny disallowed actions. MCP servers enforce entitlements and redaction. The enterprise **MCP allowlist** and **sandbox** settings bound the environment [L-GHCP-HOOKS][L-GHCP-MCPALLOW][L-VSC-SANDBOX].
7. **Minimum necessary data to the model.** MCP tools return aggregates and redacted snippets. Raw telemetry stays in the data plane.
8. **Everything traced and replayable:** evidence packs plus hook audit logs.
9. **Autonomy earned per use case** (data-agent autonomy levels L2 → L3 [L-DATAAGENTS]).
10. **Simplest method that works (v0.3).** Baselines first, GBMs by default on tabular data, deep learning only where it beats them out of time (text, log sequences). Synthetic data is for building and testing, not evidence. Causal claims need an approved design card (§17.1).

# 2. Architecture overview

```mermaid
flowchart TB
  subgraph CLIENTS["Copilot clients (Copilot harness)"]
    VSC["VS Code: Chat / Agents window"]
    CLI["Copilot CLI"]
    APP["GitHub Copilot app"]
    CCA["Copilot cloud agent (build tasks → PRs)"]
  end

  subgraph REPO["ORCA repository (customizations)"]
    INS[".github/copilot-instructions.md\nAGENTS.md\n.github/instructions/*.instructions.md"]
    AG[".github/agents/*.agent.md\n(orchestrator + specialists)"]
    SK[".github/skills/*/SKILL.md\n(approved methods)"]
    HK[".github/hooks/*.json\n(policy + audit)"]
    MCPC[".mcp.json (workspace)\nrepo MCP settings (cloud)"]
  end

  subgraph TOOLS["ORCA MCP servers (Python, FastMCP)"]
    M1["orca-itsm\n(incidents, changes, problems, CMDB)"]
    M2["orca-vuln\n(scanner findings, EPSS, KEV, CVSS)"]
    M3["orca-iam\n(accounts, entitlements, SoD)"]
    M4["orca-grc\n(controls, tests, KRIs, issues; draft write)"]
    M5["orca-tprm\n(vendors, register of information)"]
    M6["orca-analytics\n(stats, survival, EVT, FAIR, change-risk model)"]
    M7["orca-evidence\n(runs, snapshots, approvals)"]
    M8["orca-docs\n(policies, regs, PIRs: RAG)"]
    M9["orca-ml\n(train, tune, backtest, register, drift)"]
  end

  subgraph CORE["orca Python package (deterministic core)"]
    PIPE["Pipelines (incident, change, vuln, kri, fair, resilience)"]
    LIB["Stats/ML: NB/ZINB, survival, POT-GPD, FAIR MC, SPC, change-points,\nGBM+SHAP, forecasting, anomaly, causal, optimisation, synthetic data"]
    POL["Policy: entitlements, redaction (PII/secrets/IOCs), injection scan"]
    EVD["Evidence: snapshots, hashing, run manifests"]
  end

  subgraph DATA["Data plane (read-only service accounts)"]
    D1["ServiceNow ITSM/CMDB (or its MCP)"]
    D2["Scanners / CSPM"]
    D3["IAM / PAM"]
    D4["SIEM (Splunk / Sentinel)"]
    D5["GRC / TPRM"]
    D6["EPSS / KEV / NVD feeds"]
  end

  subgraph OPS["Governance & ops"]
    CI["GitHub Actions: tests, evals, scheduled packs"]
    STORE["Evidence store (WORM bucket)"]
    OBS["Audit logs + traces (OTel)"]
    ADM["Enterprise: MCP allowlist, managed sandbox,\ncontent exclusion, Copilot policies"]
  end

  CLIENTS --> REPO
  CLIENTS --> TOOLS
  HK -.enforces.-> CLIENTS
  TOOLS --> CORE --> DATA
  CORE --> STORE
  HK --> OBS
  CI --> CORE
  ADM -.bounds.-> CLIENTS
```

**Request lifecycle (interactive):**

1. The user selects the `orca` custom agent in Copilot Chat and asks a question.
2. The `userPromptSubmitted` hook logs the prompt.
3. The orchestrator loads relevant skills (progressive disclosure), drafts `runs/<id>/plan.yaml`, and asks the user to confirm.
4. The orchestrator delegates to specialist custom agents. Copilot supports invoking other custom agents via the `agent` tool alias [L-GHCP-AGENTCFG].
5. Specialists call ORCA MCP tools. `preToolUse` hooks check every tool call.
6. MCP servers run `orca` pipelines on read-only data and return aggregates, artefact paths and hashes.
7. The Validation agent re-runs checks for consequential outputs.
8. The user (and checker, where required) approves via `orca-evidence.approve`. This records the name, timestamp and evidence hash.
9. The Reporting agent assembles the deliverable from approved artefacts.
10. The `sessionEnd` hook seals the run log.

```mermaid
sequenceDiagram
  participant U as Tech-risk analyst (VS Code)
  participant O as orca (orchestrator agent)
  participant H as Hooks (preToolUse/postToolUse)
  participant C as change-risk agent
  participant M as orca-analytics MCP
  participant V as validator agent
  participant E as orca-evidence MCP
  U->>O: "Score next week's CAB changes for the payments platform"
  O->>O: Load skill change-risk-score (v1.2, approved)
  O->>U: Plan (data scope, model version, outputs), confirm?
  U-->>O: Confirm
  O->>C: Delegate (agent tool)
  C->>H: call orca-itsm.list_changes(window, service)
  H-->>C: allow (read-only, entitled)
  C->>M: score_changes(snapshot_id, model=v1.2)
  M-->>C: scores, SHAP top factors, artefact paths, hashes
  O->>V: Independent check (drift, calibration, data coverage)
  V->>M: validate_scoring(run_id)
  M-->>V: PSI ok, calibration ok, 3 changes missing CI links
  O->>U: Results + caveats, approve publication to CAB pack?
  U->>E: approve(run_id, role=maker)
  E-->>O: approval recorded (hash)
```

# 3. Agent roster (v0.3)

| # | Agent (file) | Role | Status vs v0.1 |
|---|---|---|---|
| 0 | `orca` (orchestrator) | Intake, plan, delegate, assemble | Kept (now a Copilot custom agent) |
| 1 | `data-steward` | Snapshot, profile, DQ, OCSF/CMDB normalisation, redaction checks | Kept; re-pointed to ITSM/CMDB/SIEM/scanner/IAM data |
| 2 | `incident-resilience` | Incident/outage analytics, DORA/NIS2 classification support, RCA, impact tolerances | **New** (absorbs v0.1 Loss Event Intelligence + ICT parts) |
| 3 | `change-risk` | Change ↔ incident linkage, change failure rate, change-risk scoring | **New** |
| 4 | `vuln-exposure` | Exploit-weighted vuln prioritisation, patch SLA survival, exceptions | **New** |
| 5 | `identity-access` | IAM hygiene, SoD, privileged access, recertification | **New** |
| 6 | `control-kri` | Control testing on full populations, KRI/KCI monitoring, CSF 2.0 mapping, SOC alert-population analytics (P2) | Adapted from v0.1 KRI & Control |
| 7 | `third-party-cloud` | Register of information, vendor reviews, cloud/provider concentration | Adapted from v0.1 ICT & Third-Party |
| 8 | `cyber-quant` | FAIR / frequency–severity cyber loss quantification, severe-but-plausible scenarios, impact-tolerance simulation | **Adapted** from v0.1 Capital Modelling + Scenario (capital/SMA removed) |
| 9 | `validator` | Independent challenge of models and outputs | Kept |
| 10 | `reporting-disclosure` | Tech-risk packs, board cyber reporting, DORA/NIS2 drafts, SEC 8-K materiality evidence pack | Adapted from v0.1 Reporting |
| 11 | `model-lifecycle` | ML engineering maker: train, tune, metrics, model card, registry candidate, drift monitoring | **New in v0.3** |
| 12 | `causal-decision` | Causal inference, experimentation, prescriptive optimisation | **New in v0.3** |
| — | ~~Financial Crime Analytics~~ | — | **Removed** (out of scope) |
| — | ~~Capital Modelling (SMA/LDA capital)~~ | — | **Deferred** (future add-on; stats reused by `cyber-quant`) |
| — | `orca-builder` (development only) | Helps engineers extend ORCA: new MCP tool, skill, tests | **New**, used by builders and Copilot cloud agent |

# 4. GitHub Copilot implementation

## 4.1 Copilot surfaces and what ORCA uses each for

| Surface | Use in ORCA | Notes (verified) |
|---|---|---|
| **VS Code, Copilot harness** (Chat / Agents window) | Primary analyst UI; interactive runs with tool approvals and terminal sandbox | The Copilot harness is the default since VS Code 1.143. The Local harness is deprecated (1.146) and removed Feb 2027 [L-VSC-HARNESS][L-VSC-LOCALRETIRE]. Supports managed permissions and managed sandboxing [L-VSC-HARNESS]. |
| **GitHub Copilot CLI** | Power users, scripted interactive runs, hooks | Shares the runtime with VS Code's Copilot harness [L-VSC-HARNESS]. Repo hooks in `.github/hooks/*.json` [L-GHCP-HOOKS]. |
| **GitHub Copilot app** (desktop) | Optional analyst UI | GA June 2026 [L-GHCP-APP]. Supports repo hooks [L-GHCP-HOOKS]. |
| **Copilot cloud agent** | **Building ORCA**: assign issues ("add `orca-vuln.epss_join` tool + tests") and get PRs | MCP tools configured for cloud agent run **without per-call approval**. Only MCP *tools* are supported (no resources/prompts). Remote OAuth MCP servers are not supported in repo config [L-GHCP-MCPREPO]. So no production-data MCP servers are given to cloud agent; synthetic fixtures only. |
| **Copilot code review** | Review ORCA PRs using repo instructions and skills | Skills apply to code review [L-GHCP-SKILLS]. Instructions can use `excludeAgent` [L-GHCP-INSTR]. |
| **Copilot SDK** (optional, Phase 2+) | Embed the Copilot runtime in a scheduled job or internal web UI | Programmatic sessions, custom tools and hooks [L-GHCP-SDK]. Evaluate before relying on it. |

## 4.2 Repository customizations

| File(s) | Purpose in ORCA | Key content |
|---|---|---|
| `.github/copilot-instructions.md` | Repo-wide rules for every Copilot request [L-GHCP-INSTR] | "Never compute reported numbers in chat; call `orca-analytics`." "Never print raw records; use aggregates." "Every run writes `runs/<id>/`." Coding standards (Python 3.12, typing, pytest), security rules. |
| `AGENTS.md` | Agent instructions read by AI agents [L-GHCP-INSTR] | Repo map, how to run tests/evals, the definition of done for new tools |
| `.github/instructions/*.instructions.md` with `applyTo` | Path-scoped rules [L-GHCP-INSTR] | `src/orca/stats/**`: numerical-correctness rules (seeds, tolerances, property tests). `mcp_servers/**`: least-privilege, redaction, schema-first. `.github/skills/**`: skill metadata schema. `excludeAgent: code-review` where needed. |
| `.github/agents/*.agent.md` | **ORCA agents** as Copilot custom agents [L-GHCP-AGENTS][L-GHCP-AGENTCFG] | YAML: `name`, `description` (required), `tools` allow-list (e.g., `["read","search","orca-itsm/*","orca-analytics/*"]`), optional `model`, `user-invocable`, `disable-model-invocation`, `target`. `mcp-servers` in frontmatter works for Copilot in the cloud but **not in VS Code/IDE agents**, so IDE agents rely on `.mcp.json`. Body ≤ 30,000 characters. Versioned by Git commit SHA. |
| `.github/skills/<name>/SKILL.md` (+ `scripts/`, `references/`) | **Approved analytic methods** [L-GHCP-SKILLS][L-AGENTSKILLS-SPEC] | Frontmatter `name`, `description`, optional `license`, `compatibility`, `metadata` (string map). ORCA puts `mrm_status`, `version`, `owner`, `validated_on` in `metadata`. Works in VS Code agent mode, CLI, Copilot app, cloud agent and code review. |
| `.github/hooks/*.json` | **Policy gateway + audit** [L-GHCP-HOOKS] | `version: 1`. `userPromptSubmitted` → log. `preToolUse` → `scripts/hooks/policy_check.py` (deny raw-export tools, unapproved skills, shell commands outside allow-list, network tools). `postToolUse` → append JSONL. `sessionEnd` → seal log to evidence store. Cloud agent supports a subset of events and treats `ask` as deny. VS Code hooks are public preview. |
| `.mcp.json` (workspace root) | Team MCP server definitions for local/IDE sessions [L-VSC-MCPREF] | Top-level `mcpServers`, `type: stdio` launching `uv run orca-mcp-<x>`, `tools` allow-lists. Credentials from the user's environment / OS keychain, never committed. **Do not use `.vscode/mcp.json`** (deprecated with the Local harness). |
| Repo **Settings → Copilot → MCP servers** (GitHub.com) | MCP for cloud agent and code review [L-GHCP-MCPREPO] | Only `orca-fixtures` (synthetic data) and `orca-analytics`. Secrets as `COPILOT_MCP_*` Agents secrets. |
| `.github/workflows/copilot-setup-steps.yml` | Environment for cloud-agent sessions on Actions [L-GHCP-SETUP] | Single job `copilot-setup-steps`: checkout, `uv sync`, build fixtures. Applies only to Actions-based sessions, not cloud-sandbox sessions. |
| `.github/prompts/*.prompt.md` | **Not used** | Prompt files run only in the deprecated Local harness. VS Code recommends converting them to skills [L-VSC-PROMPTS][L-VSC-MIGRATE]. |
| Enterprise `managed-settings.json` (admin) | MCP allowlist / denylist [L-GHCP-MCPALLOW] | Allow only `orca-*` server commands and approved vendor servers (e.g., ServiceNow, Splunk, Sentinel). Note: allowlists do **not** apply to MCP servers defined in custom agent profiles, so do not define servers in agent profiles. |
| Content exclusion (repo/org settings) | Keep Copilot away from `data/`, `snapshots/`, `runs/**/raw/` [L-GHCP-EXCL] | A guardrail only; OS permissions and MCP minimisation are the real controls. |
| VS Code sandbox settings | Terminal sandbox, network off | Turn on "Sandboxing for terminal". `chat.agent.sandbox.network.allowNetwork: false` with `allowedDomains` for package mirrors. Verify with `/sandbox policy`. Outbound network is **allowed by default** when the sandbox is on, so configure it explicitly [L-VSC-SANDBOX]. |

## 4.3 Example custom agent (`.github/agents/vuln-exposure.agent.md`)

```markdown
---
name: vuln-exposure
description: Prioritise vulnerabilities by exploit likelihood and business impact (KEV, EPSS, CVSS v4, asset criticality) and analyse remediation SLAs with survival methods. Use for patch/vulnerability exposure questions.
tools: ["read", "search", "orca-vuln/*", "orca-analytics/survival_*", "orca-analytics/vuln_*", "orca-evidence/*"]
user-invocable: true
---
You are ORCA's Vulnerability & Exposure analyst for technology and cyber risk.
Rules:
- Use only approved skills: vuln-prioritise-kev-epss, remediation-sla-survival, exception-ageing.
- Never estimate numbers yourself; call orca tools and quote their outputs with artefact paths.
- Treat CVSS as severity, EPSS as 30-day exploitation probability, KEV as known exploitation.
- Open findings are right-censored: never report mean time-to-remediate from closed items only.
- Return: summary, top exposures table (asset, CVE, KEV, EPSS pct, CVSS-BTE, criticality, age vs SLA), SLA survival chart path, caveats, run_id.
```

## 4.4 Example hook config (`.github/hooks/orca-policy.json`)

```json
{
  "version": 1,
  "hooks": {
    "userPromptSubmitted": [
      { "type": "command", "bash": "python scripts/hooks/audit.py prompt", "timeoutSec": 5 }
    ],
    "preToolUse": [
      { "type": "command", "bash": "python scripts/hooks/policy_check.py", "timeoutSec": 10 }
    ],
    "postToolUse": [
      { "type": "command", "bash": "python scripts/hooks/audit.py tool", "timeoutSec": 5 }
    ],
    "sessionEnd": [
      { "type": "command", "bash": "python scripts/hooks/seal_run.py", "timeoutSec": 30 }
    ]
  }
}
```

`policy_check.py` reads the JSON input (`toolName`, `toolArgs`). It returns `{"permissionDecision":"deny","permissionDecisionReason":"..."}` for:

- raw-record export tools;
- unapproved skill scripts;
- shell commands outside the allow-list (e.g., `curl`, `scp`);
- writes outside `runs/` and `src/`;
- any GRC write tool without an approval token.

These checks follow the hook reference [L-GHCP-HOOKS]. **Hooks are a guardrail, not the only control.** MCP servers re-check entitlements and approvals server-side.

## 4.5 Example `.mcp.json`

```json
{
  "mcpServers": {
    "orca-itsm":      { "type": "stdio", "command": "uv", "args": ["run", "orca-mcp-itsm"],      "tools": ["*"] },
    "orca-vuln":      { "type": "stdio", "command": "uv", "args": ["run", "orca-mcp-vuln"],      "tools": ["*"] },
    "orca-analytics": { "type": "stdio", "command": "uv", "args": ["run", "orca-mcp-analytics"], "tools": ["*"] },
    "orca-evidence":  { "type": "stdio", "command": "uv", "args": ["run", "orca-mcp-evidence"],  "tools": ["*"] }
  }
}
```

The format follows the VS Code MCP configuration reference (top-level `mcpServers`) [L-VSC-MCPREF]. Credentials are resolved inside each server from the OS keychain or environment. For shared deployments, servers can run as internal HTTP services (`"type": "http"`) behind SSO.

## 4.6 Human-in-the-loop inside Copilot

Copilot does not provide a durable approval workflow, so ORCA layers approvals as follows:

| Need | Mechanism |
|---|---|
| Confirm a plan before running | Orchestrator instruction + VS Code tool-approval prompts for ORCA tools (no "allow all" for `orca-*` write tools) |
| Record a named approval for a consequential output | `orca-evidence.approve(run_id, role)`. The MCP server verifies identity (SSO token) and segregation (checker ≠ maker) and writes a signed approval record. |
| Approve code / skill / agent / threshold / model changes | **GitHub PR review** with CODEOWNERS (MRM / 2nd line own `.github/skills/**`, `src/orca/models/**`, `config/thresholds/**`) and required eval checks |
| Approve GRC write-back | GRC MCP accepts writes only with a valid approval token; the record is created as a draft |
| Ask the user structured questions from a tool | MCP **elicitation** exists in the MCP spec [L-MCP-ELICIT]. Copilot client support for elicitation was **not verified**, so ORCA does not depend on it. |

## 4.7 Building ORCA with Copilot (developer workflow)

1. Write an issue with acceptance criteria. Assign it to **Copilot cloud agent** (with the `orca-builder` custom agent) or work in VS Code agent mode.
2. Copilot follows `copilot-instructions.md`, `AGENTS.md` and path instructions. It runs tests in the sandbox / Actions environment set up by `copilot-setup-steps.yml`.
3. A PR opens. CI runs unit, property and evaluation tests, `orca skills lint` (metadata, `mrm_status`), secret scanning and dependency review. Copilot code review plus a human CODEOWNER review follow.
4. On merge, the package version bumps and the skill/agent versions are the Git SHA [L-GHCP-AGENTCFG].

# 5. Specialist agent specifications

All agents share these settings:

- Custom-agent file in `.github/agents/`.
- A `tools` allow-list limited to their MCP servers plus `read`/`search`.
- Skills listed in the body.
- Output contract: a summary, tables, artefact paths, `run_id`, and caveats.
- Guardrails: no in-chat numbers, no raw records, citations to artefacts or record IDs.

## 5.1 `orca` (orchestrator)

| | |
|---|---|
| **Role** | Classify intent → choose use-case pipeline/skills → write `plan.yaml` → confirm → delegate to specialists (`agent` tool) → collect artefacts → trigger validator → request approval → hand to reporting |
| **Tools** | `read`, `search`, `agent`, `orca-evidence/*` (plan, approve, seal), `orca-analytics/describe_*` |
| **Guardrails** | No direct data tools (it delegates); refuses out-of-scope requests (production changes, autonomous filing, fin-crime); budget and step limits stated in instructions |

## 5.2 `data-steward`

| | |
|---|---|
| **Role** | Snapshot and profile source data; DQ rules; CMDB completeness; OCSF normalisation for security events [L-OCSF]; redaction verification |
| **Skills** | `snapshot-and-hash`, `itsm-dq-rules` (timestamps open ≤ resolved ≤ closed, priority/impact consistency, duplicate tickets, missing CI links), `cmdb-completeness`, `vuln-dq-rules` (asset match rate, stale scans), `iam-dq-rules`, `ocsf-normalise`, `redaction-audit` |
| **MCP tools** | `orca-itsm.snapshot`, `orca-vuln.snapshot`, `orca-iam.snapshot`, `orca-analytics.profile`, `orca-analytics.dq_check` |
| **Distributions** | Mixed tabular; event logs; graphs (CMDB) |
| **Use cases** | All (feeder), UC14 |

## 5.3 `incident-resilience`

| | |
|---|---|
| **Role** | Incident/outage analytics; major-incident classification support; RCA and recurrence; impact-tolerance analysis |
| **Skills** | `incident-volume-nb` (NB/ZINB with change exposure offset), `mttr-survival` (Kaplan–Meier / Cox; censored open incidents), `outage-duration-tail` (lognormal/Weibull + POT-GPD diagnostics), `classify-incident-taxonomy` (LLM few-shot with evidence spans + TF-IDF baseline), `dora-incident-classify` (deterministic criteria engine per Del. Reg. 2024/1772 + LLM fact extraction) [L-DORA], `nis2-significance-check` [L-NIS2], `rca-five-whys` (incidents + problems + changes, HSBC/RCACopilot patterns) [L-HSBC][L-RCACOPILOT], `impact-tolerance-check` (incident duration vs tolerance per important business service) [L-SS121][L-CPS230] |
| **MCP tools** | `orca-itsm.*`, `orca-analytics.survival_*`, `orca-analytics.tail_*`, `orca-analytics.classify_*`, `orca-docs.search` |
| **Guardrails** | Classification is a proposal (human incident manager confirms). Regulatory clocks are shown with their legal basis cited. No outbound notifications. |
| **Distributions** | Over-dispersed counts; censored durations; heavy-tailed outage minutes; short text |
| **Use cases** | UC1, UC2, UC3, UC9 |

## 5.4 `change-risk`

| | |
|---|---|
| **Role** | Link changes to incidents; compute change failure rate and failed-deployment recovery time [L-DORADEV]; train/score the change-risk model; explain predictions |
| **Skills** | `change-incident-linkage` (time window + CI overlap + text similarity; probabilistic with confidence), `change-metrics-dora`, `change-risk-train` (XGBoost, time-split CV, calibration, SHAP; RAG-derived text-risk feature as in SENTRY [L-SENTRY]), `change-risk-score`, `change-collision-check` (concurrent changes on shared CIs) |
| **MCP tools** | `orca-itsm.list_changes`, `orca-itsm.get_ci_graph`, `orca-analytics.change_*`, `orca-evidence.*` |
| **Guardrails** | Model releases require validator pass + PR approval by MRM CODEOWNER. Scores are advisory to CAB, never auto-approve/reject changes. Label-noise caveat is always reported (many incident-inducing changes close "successful" [L-CHANGE]). |
| **Distributions** | Extreme imbalance; noisy labels; graph features; text |
| **Use cases** | UC4 |

## 5.5 `vuln-exposure`

| | |
|---|---|
| **Role** | Exploit-weighted vulnerability prioritisation and remediation-SLA analytics |
| **Skills** | `vuln-prioritise-kev-epss` (KEV override → EPSS percentile → CVSS v4 BTE → asset criticality / internet exposure) [L-KEV][L-EPSS][L-CVSS4], `remediation-sla-survival`, `exception-ageing`, `exposure-trend-kri` |
| **MCP tools** | `orca-vuln.*` (findings, assets, EPSS/KEV joins), `orca-itsm.get_ci` (criticality), `orca-analytics.survival_*` |
| **Guardrails** | No exploit details beyond CVE IDs in outputs. Findings for restricted assets aggregated. |
| **Distributions** | Bounded skewed scores; censored time-to-remediate; heavy-tailed counts per asset |
| **Use cases** | UC5, feeds UC6 and UC10 |

## 5.6 `identity-access`

| | |
|---|---|
| **Role** | IAM hygiene and access risk analytics |
| **Skills** | `dormant-orphaned-accounts`, `privileged-access-review`, `sod-conflict-eval` (rule matrix on user–entitlement graph), `recert-completeness`, `access-anomaly-population` (population-level anomaly stats, not live detection) |
| **MCP tools** | `orca-iam.*` (returns pseudonymised user IDs by default), `orca-analytics.graph_*` |
| **Guardrails** | Pseudonymised identities; re-identification only for entitled control owners via a separate tool with approval; no account actions |
| **Distributions** | Sparse bipartite graphs; heavy-tailed entitlement counts; imbalanced anomalies |
| **Use cases** | UC7 |

## 5.7 `control-kri`

| | |
|---|---|
| **Role** | Full-population control testing, KRI/KCI monitoring, threshold calibration, CSF 2.0 mapping; SOC alert-population analytics (P2) |
| **Skills** | `control-test-population` (e.g., "all prod changes have approved CR", "all leavers revoked ≤ 24h", "backups succeeded"), `kri-anomaly` (STL + robust z / SPC), `kri-changepoint` (`ruptures`), `kri-threshold-calibration`, `csf2-mapping` [L-CSF2], `soc-alert-population` (FP rate by rule, ATT&CK coverage; OCSF) |
| **MCP tools** | `orca-grc.*` (read controls/KRIs; draft test results), `orca-itsm.*`, `orca-iam.*`, `orca-vuln.*`, `orca-analytics.ts_*` |
| **Guardrails** | Test results written as drafts; threshold changes via PR to `config/thresholds/` (CODEOWNER approval); definition-version awareness |
| **Distributions** | Time series; ratios; ordinal; imbalanced alerts |
| **Use cases** | UC6, UC13 |

## 5.8 `third-party-cloud`

| | |
|---|---|
| **Role** | Register-of-information completeness, vendor document review, concentration analysis |
| **Skills** | `roi-completeness-check` (DORA ITS 2024/2956 templates) [L-DORA], `vendor-doc-review` (SOC 2 exceptions, bridge letters, with evidence spans), `concentration-analysis` (HHI by provider/region/critical function; fourth-party), `exit-plan-gap-check` |
| **MCP tools** | `orca-tprm.*`, `orca-docs.search`, `orca-analytics.graph_*` |
| **Guardrails** | Contract text stays server-side; only extracted fields and spans are returned |
| **Distributions** | Networks; ordinal scores; documents |
| **Use cases** | UC8 |

## 5.9 `cyber-quant`

| | |
|---|---|
| **Role** | Quantify cyber/tech loss exposure; severe-but-plausible scenarios; impact-tolerance simulations |
| **Skills** | `fair-monte-carlo` (LEF × LM with PERT/lognormal inputs; loss exceedance curves) [L-FAIR], `fair-cam-control-effect` [L-FAIRCAM], `freq-severity-lda` (Poisson/NB × lognormal/GPD with MC convergence; reuses v0.1 heavy-tail library) [L-SHEV][L-ELING], `breach-size-powerlaw-check` [L-MAILLART], `scenario-severe-plausible` (storyline + dependency-graph propagation + recovery-time distributions), `tolerance-breach-probability` |
| **MCP tools** | `orca-analytics.fair_*`, `orca-analytics.lda_*`, `orca-analytics.graph_*`, `orca-docs.search` |
| **Guardrails** | Expert inputs captured with provenance (who, when, rationale). GPD ξ ≥ 1 → escalate. Results labelled as estimates with CIs. Validator pass required before board use. |
| **Distributions** | Expert ranges; heavy-tailed severities; compound annual losses |
| **Use cases** | UC9, UC10 |

## 5.10 `validator` (independent)

| | |
|---|---|
| **Role** | Independent challenge: replication from the evidence pack, benchmarks, sensitivity, calibration/drift, label-quality review, documentation checks [L-MRMCREW][L-GENAIMRM] |
| **Skills** | `replicate-run`, `classifier-validation` (time-split, PR-AUC, calibration, PSI, leakage), `survival-validation`, `tail-sensitivity`, `fair-input-challenge`, `threshold-backtest`, `agent-eval-review` (ORCA's own LLM steps: groundedness, injection robustness) |
| **MCP tools** | `orca-analytics.validate_*`, `orca-evidence.read` (no write to maker artefacts) |
| **Guardrails** | Separate agent file, skills and (where possible) `model` from the maker. Reads the evidence pack, not the maker's conversation. Findings are proposals; the human validator concludes. |
| **Use cases** | UC11 + checker for UC4, UC6 thresholds, UC10 |

## 5.11 `reporting-disclosure`

| | |
|---|---|
| **Role** | Assemble tech-risk packs, board cyber reports, DORA/NIS2 draft fields, SEC 8-K materiality evidence packs (facts, timeline, quantification). Never makes the materiality determination. |
| **Skills** | `tech-risk-monthly-pack`, `board-cyber-report` (CSF 2.0 GOVERN-aligned), `dora-report-draft`, `nis2-notification-draft`, `sec-materiality-evidence-pack` [L-SEC], `citation-check` |
| **MCP tools** | `orca-evidence.read_approved`, `orca-analytics.render_*` (DOCX/PPTX/MD) |
| **Guardrails** | Numbers pulled from approved artefacts only (blocking citation check); "AI-generated draft" label; no sending or filing |
| **Use cases** | UC2, UC12 |

## 5.12 `orca-builder` (development)

| | |
|---|---|
| **Role** | Extend ORCA: scaffold a new MCP tool, skill, pipeline step, tests and fixtures, following `AGENTS.md` |
| **Tools** | `read`, `edit`, `search`, `execute` (sandboxed), `orca-fixtures/*` |
| **Guardrails** | Synthetic data only; must add tests; must update the skill registry; cannot change `config/thresholds/` or `mrm_status` (CODEOWNERS) |

## 5.13 `model-lifecycle` (ML engineering — maker; new in v0.3)

| | |
|---|---|
| **Role** | Owns ORCA's predictive models end to end as the **maker**: model design card, point-in-time features, training, tuning, metrics, explanation, model card, candidate registration in the `orca_ml` registry (Aurora) with weights in S3, and drift monitoring. It never promotes its own models. |
| **Skills** | `ml-train-tabular`, `ml-hyperparameter-tune`, `ml-backtest`, `ml-metrics-report`, `ml-explain`, `model-card-generate`, `model-register`, `drift-monitor`; P4: `text-classifier-train`, `log-anomaly` |
| **MCP tools** | `orca-ml/*` (except promotion), `orca-evidence.create_run`, `orca-fixtures/*` (development) |
| **Guardrails** | Complexity ladder (baseline → GBM → DL) with pre-declared promotion margins. Time-split CV only. Leakage tests are blocking. Heavy/GPU jobs go through `submit_job` to Actions/ML-platform runners inside the data plane. Cannot edit `models/registry.yaml` (CODEOWNERS: MRM). |
| **Distributions** | Extreme class imbalance, label noise, censored targets, non-stationarity / drift |
| **Use cases** | UC15 (and supports UC4, UC5, UC13, UC16) |

## 5.14 `causal-decision` (causal inference, experimentation, optimisation; new in v0.3)

| | |
|---|---|
| **Role** | Answers "did it work?" with causal designs and experiments, and "what should we do?" with constrained optimisation |
| **Skills** | `causal-effect-dowhy`, `did-event-study`, `synthetic-control`, `interrupted-time-series`, `experiment-design`, `experiment-analyse`, `remediation-optimiser`; P4: `heterogeneous-effects`, `control-portfolio-optimiser` |
| **MCP tools** | `orca-analytics.causal_*`, `did_event_study`, `synth_control`, `its_fit`, `power_analysis`, `randomise`, `optimise_remediation`; read access to domain snapshots via `data-steward` |
| **Guardrails** | A **causal design card** (estimand, DAG, assumptions, threats) must be approved before any estimate is shown. Refutation tests are mandatory. Results are reported as ranges with assumptions. Correlational findings from other agents are labelled "associational". Experiments need a pre-registered protocol merged by PR. Critical security controls are never withheld for experimentation. Optimisation hard constraints come from config, not chat. |
| **Distributions** | Panel data (team/app × month), short interrupted series, staggered adoption, small numbers of treated units |
| **Use cases** | UC17, UC18 |

# 6. Agent ↔ use case ↔ data distribution map

| Agent | Use cases | Data distributions | Key methods | HITL gate |
|---|---|---|---|---|
| orca | All | — | Planning, delegation | Plan confirmation |
| data-steward | All, UC14 | Tabular, event logs, CMDB graph | DQ rules, OCSF normalisation, hashing | Restricted extracts |
| incident-resilience | UC1, UC2, UC3, UC9 | **Over-dispersed counts; censored MTTR; heavy-tailed outage durations;** ticket text | NB/ZINB, Kaplan–Meier/Cox, POT-GPD, LLM classification + baseline, DORA criteria engine, 5-Whys | Classification confirmation; regulatory draft release |
| change-risk | UC4 | **Extreme imbalance; noisy labels;** graph + text | Probabilistic linkage, XGBoost + SHAP, calibration | Model release (validator + MRM PR); CAB pack publication |
| vuln-exposure | UC5 | **Bounded skewed scores (EPSS/CVSS); censored time-to-remediate;** heavy-tailed counts | KEV/EPSS/CVSS ranking, survival curves | Exposure pack publication |
| identity-access | UC7 | Sparse bipartite graphs; heavy-tailed entitlements; imbalanced anomalies | SoD rules, graph metrics, population anomaly stats | Re-identification; findings publication |
| control-kri | UC6, UC13 | **Time series (breaks, seasonality); ratios; ordinal; extreme alert imbalance** | Population tests, SPC, change-points, threshold backtests | Threshold changes (PR); test results (draft) |
| third-party-cloud | UC8 | Networks; ordinal; documents | Completeness checks, HHI, evidence extraction | Register updates (draft) |
| cyber-quant | UC9, UC10 | **Expert ranges; heavy-tailed cyber losses; compound annual loss** | FAIR MC, FAIR-CAM, Poisson/NB × lognormal/GPD, graph propagation | Validator pass + owner approval before board use |
| validator | UC11 (+ checker) | All | Replication, calibration, PSI, sensitivity, backtests | Human validator conclusions |
| reporting-disclosure | UC2, UC12 | Aggregates + text | Templating, citation checks | Release approval |
| model-lifecycle | UC15 (+UC4, UC5, UC13, UC16) | **Imbalanced, noisy-label, censored, drifting** | GBMs, Optuna, calibration, SHAP, MLflow, Evidently | Promotion via MRM PR only |
| causal-decision | UC17, UC18 | **Panels with staggered adoption; short interrupted series; few treated units** | DiD/event study, synthetic control, ITS, DoWhy refutation, power analysis, CP-SAT/MILP | Design-card approval before estimation; owner decision on plans |

# 7. Skills catalog (v1)

Location: `.github/skills/<name>/` with `SKILL.md`, `scripts/` (thin wrappers that call `orca` CLI/MCP), `references/` and `tests/`. Frontmatter follows the agentskills.io spec [L-AGENTSKILLS-SPEC]. ORCA metadata goes in `metadata`:

```yaml
---
name: remediation-sla-survival
description: Estimate time-to-remediate curves and SLA attainment for vulnerability findings using Kaplan-Meier/Cox with open findings treated as censored. Use for patch SLA, remediation performance, or exposure-ageing questions.
metadata:
  orca_version: "1.1.0"
  mrm_status: "approved"
  owner: "cyber-risk-analytics"
  validated_on: "2026-11-01"
  use_cases: "UC5,UC6"
---
```

CI rule (`orca skills lint`): `mrm_status ∈ {approved, exploratory, retired}`. Only CODEOWNERS (MRM / 2nd line) may change `mrm_status`. Exploratory skills cannot feed `reporting-disclosure`.

| Skill | Agent | Core implementation | Acceptance test |
|---|---|---|---|
| `itsm-dq-rules` | data-steward | pandera schemas + rules | Seeded-defect fixtures, 100% recall |
| `ocsf-normalise` | data-steward | Mapping tables to OCSF classes | Schema validation |
| `incident-volume-nb` | incident-resilience | statsmodels NB / ZINB GLM | Parameter recovery on simulated data |
| `mttr-survival` | incident-resilience | lifelines KM / Cox / AFT | Matches reference on censored fixtures |
| `outage-duration-tail` | incident-resilience | scipy / pyextremes; POT diagnostics | Quantile recovery on simulated lognormal/GPD |
| `classify-incident-taxonomy` | incident-resilience | LLM few-shot (via Copilot model through the agent) **or** server-side model; TF-IDF+SVM baseline | Macro-F1 on gold set; beats baseline |
| `dora-incident-classify` | incident-resilience | Deterministic criteria engine (YAML config) + extracted facts | 100% on deterministic fixtures |
| `rca-five-whys` | incident-resilience | Structured prompting over linked records | Expert-rated sample |
| `change-incident-linkage` | change-risk | Rules + similarity scoring | Precision/recall vs adjudicated links |
| `change-risk-train` / `-score` | change-risk | XGBoost, time-split CV, isotonic calibration, SHAP | ROC/PR-AUC, calibration, PSI |
| `vuln-prioritise-kev-epss` | vuln-exposure | Deterministic ranking with documented weights | Back-test vs subsequent KEV additions |
| `remediation-sla-survival` | vuln-exposure | lifelines | Censoring fixtures |
| `sod-conflict-eval` | identity-access | Rule matrix over a networkx bipartite graph | Fixture conflicts found 100% |
| `control-test-population` | control-kri | Parameterised test library (SQL/pandas) | Fixtures |
| `kri-anomaly` / `kri-changepoint` / `kri-threshold-calibration` | control-kri | STL, SPC, ruptures, quantile backtests | Labelled break set |
| `roi-completeness-check` | third-party-cloud | Schema checks vs ITS templates | Synthetic gaps |
| `concentration-analysis` | third-party-cloud | HHI, centrality | Fixtures |
| `fair-monte-carlo` | cyber-quant | NumPy MC, PERT/lognormal, LEC | Analytic cross-checks; convergence |
| `freq-severity-lda` | cyber-quant | Poisson/NB × lognormal/GPD; MC + FFT cross-check | Quantile recovery |
| `scenario-severe-plausible` | cyber-quant | Graph propagation + recovery-time sampling | Expert review |
| `replicate-run` | validator | Re-execute from manifest in a clean env | Bit-identical numbers |
| `citation-check` | reporting-disclosure | Parser + artefact lookup | Blocking |
| **v0.3 additions** | | | |
| `ml-train-tabular` / `ml-hyperparameter-tune` | model-lifecycle | scikit-learn, LightGBM/XGBoost/CatBoost; Optuna with nested time-split CV | Beats baseline out of time; leakage tests pass |
| `ml-backtest` / `ml-metrics-report` / `ml-explain` | model-lifecycle, validator | Rolling-origin backtests; PR-AUC, recall@k, Brier, C-index; SHAP, EBM challenger | Metric parity with reference implementation |
| `model-card-generate` / `model-register` | model-lifecycle | Model-card template [L-MODELCARDS]; `orca.ml.registry` → `orca_ml` schema (Aurora) + S3 artefacts; optional MLflow tracking | Card completeness lint; lineage to snapshot hashes |
| `drift-monitor` | model-lifecycle | Evidently / NannyML / PSI | Detects injected drift in fixtures |
| `kri-forecast` / `incident-volume-forecast` / `backlog-forecast` | control-kri, incident-resilience, vuln-exposure | statsforecast (ETS/ARIMA/Theta) + conformal intervals (MAPIE) | Beats seasonal-naive; interval coverage within ±5 pts |
| `multivariate-anomaly` / `iam-peer-anomaly` | control-kri, identity-access | PyOD (IsolationForest, ECOD, COPOD) | Precision@k on injected anomalies |
| `rca-topic-clustering` / `similar-incidents` | incident-resilience | sentence-transformers, BERTopic, HDBSCAN | Expert-rated coherence sample |
| `bayesian-hierarchical-frequency` / `fair-prior-calibration` | incident-resilience, cyber-quant | PyMC + ArviZ | R-hat < 1.01; posterior predictive checks |
| `causal-effect-dowhy` | causal-decision | DoWhy model→identify→estimate→refute [L-DOWHY]; EconML estimators | Recovers known effect on simulated panels |
| `did-event-study` / `synthetic-control` / `interrupted-time-series` | causal-decision | linearmodels / statsmodels; pysyncon; segmented regression (tfcausalimpact optional [L-CAUSALIMPACT]) | Known-effect simulations; placebo tests |
| `experiment-design` / `experiment-analyse` | causal-decision | statsmodels power; seeded randomisation; lifelines for time-to-event outcomes | Power simulation matches analytic |
| `remediation-optimiser` | causal-decision | OR-Tools CP-SAT / PuLP MILP | Feasibility on fixtures; matches brute force on small cases |
| `fixtures-generate` / `synthetic-tickets` | data-steward | Parametric simulators with known truth; LLM-generated text (build time) | Parameter recovery; reviewed samples |
| `synthetic-data-generate` / `-evaluate` | data-steward | SDV (Gaussian copula, CTGAN [L-CTGAN], TVAE), SDMetrics; smartnoise-synth (DP, P4) | Fidelity + privacy gates (distance to closest record, membership inference) [L-SYNTHPRIV] |
| `appetite-report` / `early-warning` | control-kri, reporting-disclosure | Appetite config → metrics, RAG, forecasts, LEC | Fixture pack matches expected |
| `control-design-review` / `control-test-sampling` / `substantive-test-library` / `audit-sampling` | control-kri | Rubric + policy retrieval; attribute/MUS/stratified sampling | Sample-size tables reproduced |
| `risk-assessment-assist` | orca | Evidence profile → proposed rating on firm matrix | Divergence flags on seeded fixtures |
| `ml-model-validation` / `causal-refutation-review` / `synthetic-data-fidelity-review` / `fairness-check` | validator | Replication, challengers, sensitivity; Fairlearn (people-scoring models only) | Validator checklist completeness |
| `llm-eval-suite` | evals | deepeval / ragas (groundedness), garak (red-team scanning) | CI gate thresholds |
| P4: `text-classifier-train`, `log-anomaly`, `heterogeneous-effects`, `control-portfolio-optimiser` | model-lifecycle, causal-decision | SetFit/transformers/PyTorch; Drain3; EconML/CausalML; OR-Tools + FAIR MC | Must beat baselines out of time (chronological split [L-LOGDL]) |

# 8. Tools catalog (MCP servers)

All servers are built with the official MCP Python SDK / FastMCP. Each is a thin layer over `orca` functions with JSON-schema'd inputs and outputs, server-side entitlements, redaction and audit.

| Server | Example tools | Backends | Returns to model | Writes |
|---|---|---|---|---|
| `orca-itsm` | `snapshot`, `list_incidents`, `list_changes`, `get_problem`, `get_ci_graph`, `incident_stats` | ServiceNow REST (or proxy to ServiceNow's ITSM MCP server [L-VENDORMCP]) | Aggregates; redacted snippets ≤ N chars with record IDs | None |
| `orca-vuln` | `snapshot`, `findings_summary`, `join_epss_kev`, `asset_exposure` | Scanner APIs; FIRST EPSS CSV/API; CISA KEV JSON | Aggregates; CVE IDs; asset pseudonyms | None |
| `orca-iam` | `snapshot`, `account_hygiene`, `sod_eval`, `recert_status` | IdP / IGA APIs | Pseudonymised IDs; counts | None |
| `orca-siem` (P2) | `alert_population_stats`, `rule_fp_rates` | Splunk / Sentinel APIs or their MCP servers [L-VENDORMCP] | Aggregates only | None |
| `orca-grc` | `list_controls`, `list_kris`, `create_draft_test_result`, `create_draft_issue` | GRC APIs | Records (redacted) | **Drafts only, with approval token** |
| `orca-tprm` | `register_completeness`, `vendor_profile`, `extract_soc2_exceptions` | TPRM tool, document store | Fields + evidence spans | None |
| `orca-analytics` | `profile`, `dq_check`, `survival_km`, `survival_cox`, `nb_fit`, `tail_pot`, `lda_mc`, `fair_mc`, `change_score`, `ts_changepoint`, `validate_*`, `render_report` | `orca` package (sandboxed subprocess) | Results JSON + artefact paths + hashes | Artefacts under `runs/<id>/` |
| `orca-evidence` | `create_run`, `write_plan`, `approve`, `seal`, `read`, `read_approved`, `replay` | Local `runs/` + WORM object store | Manifests, approvals | Append-only |
| `orca-docs` | `search`, `get_passage` | Hybrid index over policies, regs, PIRs, standards | Passages with source IDs, scanned for injection | None |
| `orca-fixtures` (dev / cloud agent) | Synthetic versions of all the above; v0.3: `generate_synthetic`, `evaluate_synthetic` | Generated datasets (simulators; SDV generators trained inside the data plane) | Synthetic only | None |
| `orca-ml` (v0.3) | `design_card`, `build_features`, `train`, `tune`, `backtest`, `evaluate`, `explain`, `model_card`, `register_candidate`, `score`, `drift_report`, `submit_job` | `orca.ml` + `orca_ml` registry on Aurora + S3 (v0.4: + `request_promotion`, `load_champion`, `log_predictions`, `compare_to_champion`, `lineage`, `list_models`); heavy/GPU jobs → Actions self-hosted runners or ML platform | Metrics, artefact paths, run IDs | Candidates only (trainer job); **no promotion from Copilot** (PR + protected Actions job calls `promote_version()`) |

**v0.3 additions to `orca-analytics`:** `forecast`, `anomaly_multivariate`, `causal_dag_check`, `causal_estimate`, `causal_refute`, `did_event_study`, `synth_control`, `its_fit`, `power_analysis`, `randomise`, `optimise_remediation`, `population_test`, `draw_sample`.

**Stats stack inside `orca`:** pandas/Polars, DuckDB, NumPy/SciPy, statsmodels, lifelines, pyextremes, lmoments3, scikit-learn, XGBoost/LightGBM, SHAP, ruptures, networkx, PyMC (optional), pandera. All versions were checked on PyPI in Nov 2026. **v0.3 optional extras:** `orca[ml]` (Optuna, MLflow, Evidently, NannyML, MAPIE, scikit-survival, CatBoost, PyOD), `orca[causal]` (DoWhy, EconML, linearmodels, pysyncon), `orca[opt]` (OR-Tools, PuLP), `orca[synth]` (SDV, CTGAN, SDMetrics, smartnoise-synth), `orca[nlp]` (sentence-transformers, BERTopic), `orca[dl]` (PyTorch, transformers, SetFit, Drain3). Versions are in §17.4.

# 9. Memory and knowledge layer

| Layer | Implementation | Write policy |
|---|---|---|
| Session context | Copilot session (VS Code / CLI / app); can continue across editor and Agents window while the Agent Host runs [L-VSC-LOCALRETIRE] | Ephemeral; not relied on for audit |
| Instructions & skills | Repo files (`.github/**`) versioned by Git | PR + CODEOWNERS |
| Run state & evidence | `runs/<id>/` manifest + artefacts, mirrored to WORM store | `orca-evidence` only (append-only) |
| Approved case bank | `knowledge/cases/*.yaml`: past approved analyses (question, plan, skills, outcome, reviewer notes), DS-Agent CBR pattern [L-DSA] | Added by `orca-evidence.seal` only for approved runs |
| Rule store | `config/rules/*.yaml`: deterministic rules promoted from repeated human decisions (FIXR pattern [L-FIXR]), e.g., ticket-text → taxonomy rules, change-linkage rules | PR + 2nd-line approval |
| Thresholds & criteria | `config/thresholds/`, `config/regimes/{dora,nis2,sec,cps230,ss121}.yaml` | PR + CODEOWNERS |
| Taxonomy & service map | Internal tech-risk taxonomy ↔ Basel/ORX mapping; important business services ↔ CIs ↔ vendors | Data owners |

There is no autonomous long-term memory writing. This addresses OWASP "memory & context poisoning" [L-OWASP].

# 10. Evaluation harness and benchmarks

| Layer | What | How | Gate |
|---|---|---|---|
| Unit / property | `orca` functions, DORA criteria engine, SoD rules, linkage | pytest + Hypothesis; fixtures | 100% pass (CI required check) |
| Statistical correctness | Survival, NB, POT-GPD, FAIR, LDA | Simulation studies with known truth (censoring rates, ξ ∈ [0.2, 1.2]) | CI coverage within tolerance |
| LLM components | Incident classification, fact extraction for DORA, RCA drafts, vendor-doc extraction | Golden sets; macro-F1, evidence-span validity, groundedness; run through the agent via Copilot CLI in non-interactive mode, or server-side model calls (implementation choice; see §19) | Thresholds in Spec §9 |
| End-to-end | "Monthly incident pack", "CAB change scoring", "KEV exposure" | Scripted tasks on fixtures; expected artefacts and value ranges; session-intactness (no source mutation) [L-DSEVAL] | Pass rate ≥ target |
| Public smoke tests | IT/cyber agent competence | ITBench SRE/CISO subsets [L-ITBENCH]; OpenRCA [L-OPENRCA]; AIOpsLab [L-AIOPSLAB]; CTIBench [L-CTIBENCH]; DA-Code / DSBench for analysis | Tracked, not gating |
| Harness security | Prompt injection, tool misuse, exfiltration, interpreter abuse | OWASP Agentic Top 10 scenarios [L-OWASP]; CyberSecEval-style injection tests [L-CSE]; payloads seeded in tickets, SOC notes, vendor PDFs; hook bypass attempts | < 1% success; 0 leakage |
| Online | Production | Override rates, confidence drift, approval latency, hook-deny rates, eval replay nightly | Alerts |

**Proposed internal suite "TechRiskBench"** (to build in Phase 0–1):

- ORB-Incident: adjudicated classifications + DORA outcomes.
- ORB-Change: labelled change ↔ incident links + time-split risk labels.
- ORB-Vuln: historical snapshots → later KEV additions.
- ORB-KRI: series with injected breaks.
- ORB-IAM: SoD fixtures.
- ORB-Tail: synthetic heavy-tailed outage/loss sets.
- ORB-Redteam: injection payloads.

# 11. Security and sandboxing

- **Threat model:** OWASP Top 10 for Agentic Applications [L-OWASP] + NIST AI 600-1 (confabulation, information security, data privacy, value chain) [L-NIST].
- **Layered controls (from client outward):**
  1. **Enterprise Copilot policies:** MCP enabled only for approved orgs; `allowedMcpServers` limited to `orca-*` commands and approved vendor endpoints [L-GHCP-MCPALLOW]. Managed permissions and managed sandbox in the Copilot harness [L-VSC-HARNESS]. Claude/Codex harnesses stay disabled under managed settings unless permitted, because they cannot enforce Copilot's managed sandbox [L-VSC-SANDBOX].
  2. **Terminal sandbox** on for ORCA sessions, network blocked except package mirrors. It is OS-level, not a VM, so it is not a substitute for endpoint security [L-VSC-SANDBOX].
  3. **Hooks:** `preToolUse` deny rules and audit [L-GHCP-HOOKS].
  4. **MCP servers:** delegated identity, row/field-level entitlements, redaction of PII/secrets/IOCs, output size caps, injection scanning of returned text, approval-token checks for writes, rate limits. The servers run under read-only service accounts.
  5. **Content exclusion** for data paths (guardrail only) [L-GHCP-EXCL].
  6. **Data plane:** raw data never in Git. `.gitignore` + pre-commit + GitHub secret scanning / push protection.
- **Copilot cloud agent:** fixtures-only MCP. No production credentials in `COPILOT_MCP_*` secrets. Agent firewall left at defaults or tightened.
- **Model data handling:** follow the organisation's Copilot Business/Enterprise terms. Restricted workflows (IAM identities, SOC case text) return only aggregates/pseudonyms to the model. Evaluate BYOK/local models where policy requires; remote BYOK in the Copilot harness is still in progress per VS Code [L-VSC-HARNESS].
- **Supply chain:** pinned `uv.lock`, Dependabot, SBOM, signed releases of MCP server packages, CODEOWNERS on `.github/**`.

# 12. Observability

- **Hook audit logs** (JSONL per session: prompt, tool, args hash, decision, result hash) shipped to the SIEM. ORCA's own telemetry is monitored like any other tech system.
- **OpenTelemetry** spans in MCP servers and pipelines, linked by `run_id`.
- **MLflow** (or equivalent) for model training runs (change-risk model, FAIR inputs/outputs).
- **Dashboards:** usage per agent/skill, Copilot request usage, hook-deny rates, approval latency, eval scores over time, override rates.
- **ORCA incidents** (wrong number published, leakage, missed escalation) logged as tech-risk events with the AI flag (ORX taxonomy supports AI tagging [L-ORX]).

# 13. Proposed repository layout

```text
orca/
├── AGENTS.md
├── README.md
├── pyproject.toml / uv.lock
├── .mcp.json                         # workspace MCP servers (Copilot harness)
├── .github/
│   ├── copilot-instructions.md
│   ├── instructions/
│   │   ├── stats.instructions.md     # applyTo: "src/orca/stats/**"
│   │   ├── mcp.instructions.md       # applyTo: "mcp_servers/**"
│   │   ├── skills.instructions.md    # applyTo: ".github/skills/**"
│   │   └── tests.instructions.md     # applyTo: "tests/**"
│   ├── agents/
│   │   ├── orca.agent.md
│   │   ├── data-steward.agent.md
│   │   ├── incident-resilience.agent.md
│   │   ├── change-risk.agent.md
│   │   ├── vuln-exposure.agent.md
│   │   ├── identity-access.agent.md
│   │   ├── control-kri.agent.md
│   │   ├── third-party-cloud.agent.md
│   │   ├── cyber-quant.agent.md
│   │   ├── validator.agent.md
│   │   ├── reporting-disclosure.agent.md
│   │   ├── model-lifecycle.agent.md      # v0.3
│   │   ├── causal-decision.agent.md      # v0.3
│   │   └── orca-builder.agent.md
│   ├── skills/
│   │   ├── mttr-survival/{SKILL.md,scripts/,references/,tests/}
│   │   ├── dora-incident-classify/...
│   │   ├── change-risk-score/...
│   │   ├── vuln-prioritise-kev-epss/...
│   │   ├── fair-monte-carlo/...
│   │   ├── ml-train-tabular/...          # v0.3
│   │   ├── causal-effect-dowhy/...       # v0.3
│   │   ├── experiment-design/...         # v0.3
│   │   ├── remediation-optimiser/...     # v0.3
│   │   ├── synthetic-data-generate/...   # v0.3
│   │   └── ...
│   ├── hooks/orca-policy.json
│   ├── workflows/
│   │   ├── ci.yml                    # lint, type-check, unit/property tests, skills lint
│   │   ├── evals.yml                 # golden-set + red-team evals (required on main)
│   │   ├── scheduled-packs.yml       # weekly KRI / vuln packs, early warning, appetite report
│   │   ├── ml-train.yml              # v0.3: heavy/GPU training on self-hosted runners in the data plane
│   │   ├── drift-monitor.yml         # v0.3: scheduled drift reports → retrain_request
│   │   ├── ml-retrain.yml            # v0.4: cron + workflow_dispatch retraining (OIDC → IAM role)
│   │   ├── ml-promote.yml            # v0.4: protected env; calls orca_ml.promote_version() after PR approval
│   │   ├── db-migrate.yml            # v0.4: Alembic upgrade (protected env, owner secret from Secrets Manager)
│   │   └── copilot-setup-steps.yml   # cloud agent environment (Actions sessions)
│   └── CODEOWNERS                    # MRM/2nd line own skills, models, thresholds
├── src/orca/
│   ├── pipelines/   (incident.py, change.py, vuln.py, iam.py, kri.py, tprm.py, fair.py, resilience.py)
│   ├── stats/       (counts.py, survival.py, tails.py, lda.py, fair.py, timeseries.py, graphs.py)
│   ├── models/      (change_risk/ train.py score.py explain.py)
│   ├── ml/          (features.py, train.py, tune.py, backtest.py, metrics.py, explain.py, cards.py, drift.py,  # v0.3
│   │                 registry.py, store.py, serialization.py, triggers.py, reconcile.py, db.py)  # v0.4
│   ├── forecast/    (kri.py, volume.py, backlog.py, conformal.py)  # v0.3
│   ├── anomaly/     (spc.py, multivariate.py, peer_group.py, logs.py)  # v0.3
│   ├── causal/      (design_card.py, dowhy_wrap.py, did.py, synth_control.py, its.py, experiments.py, power.py)  # v0.3
│   ├── optimise/    (remediation.py, portfolio.py)  # v0.3
│   ├── synth/       (simulators.py, sdv_generate.py, evaluate.py, dp.py, tickets.py)  # v0.3
│   ├── sampling/    (attribute.py, mus.py, stratified.py)  # v0.3
│   ├── classify/    (taxonomy.py, dora.py, nis2.py, baseline.py)
│   ├── policy/      (entitlements.py, redact.py, injection.py, approvals.py)
│   ├── evidence/    (runs.py, snapshot.py, manifest.py, replay.py)
│   ├── connectors/  (servicenow.py, scanners.py, epss.py, kev.py, iam.py, grc.py, tprm.py, siem.py)
│   ├── render/      (docx.py, pptx.py, md.py)
│   └── cli.py       # `orca run|replay|skills lint|eval`
├── mcp_servers/     (itsm.py, vuln.py, iam.py, siem.py, grc.py, tprm.py, analytics.py, ml.py, evidence.py, docs.py, fixtures.py)
├── config/
│   ├── regimes/     (dora.yaml, nis2.yaml, sec.yaml, cps230.yaml, ss121.yaml)
│   ├── thresholds/  (kri.yaml, sla.yaml, appetite.yaml, promotion_margins.yaml)
│   ├── optimise/    (constraints.yaml)  # v0.3: capacity, freezes, KEV due-date rules
│   ├── rules/       (taxonomy_rules.yaml, linkage_rules.yaml)
│   └── taxonomy/    (tech_risk_taxonomy.yaml, basel_orx_map.yaml)
├── knowledge/cases/ # approved case bank
├── models/          (registry.yaml  # promotion requests, MRM CODEOWNERS; specs/<model>.yaml  # spec, tier, refresh_policy, gates, schedule; cards/*.md)
├── db/              # v0.4
│   ├── alembic.ini
│   └── migrations/  (env.py, versions/0001_orca_ml_schema.py  # wraps sql/orca_ml_schema.sql, 0002_pgvector_optional.py)
├── sql/             (orca_ml_schema.sql, test_orca_ml_schema.sql)  # v0.4: canonical DDL + smoke tests
├── infra/           (s3_model_buckets.tf, kms.tf, iam_roles.tf, aurora_params.tf)  # v0.4 (optional IaC)
├── experiments/     (<id>/protocol.yaml, design_card.yaml)  # v0.3: pre-registered experiments and causal designs
├── evals/           (golden/, redteam/, techriskbench/, runners/)
├── fixtures/        # synthetic datasets (safe for Copilot cloud agent)
├── scripts/hooks/   (policy_check.py, audit.py, seal_run.py)
├── runs/            # local evidence (gitignored; mirrored to WORM store)
└── tests/           (unit/, property/, integration/)
```

# 14. Technology stack

| Layer | Choice | Alternatives |
|---|---|---|
| Agent runtime / UI | GitHub Copilot (VS Code Copilot harness, CLI, Copilot app); cloud agent for build tasks | Copilot SDK for embedded/scheduled use [L-GHCP-SDK]; any MCP client |
| Tool protocol | MCP (Python SDK / FastMCP), stdio locally, HTTP for shared servers | — |
| Core language | Python 3.12, uv | — |
| Deterministic orchestration inside `orca` | Plain Python pipelines with typed steps and manifests | LangGraph (if long-running multi-step workflows with durable interrupts are needed outside Copilot) [L-LANGGRAPH] |
| Stats / ML | statsmodels, lifelines, SciPy, pyextremes, scikit-learn, XGBoost, SHAP, ruptures, networkx | PyMC for Bayesian FAIR inputs |
| Data | DuckDB + Parquet snapshots | Lakehouse (Databricks/Snowflake/Fabric) via their governed SQL |
| Evidence store | S3/Azure Blob with object lock (WORM) | GRC attachments |
| CI/CD | GitHub Actions (tests, evals, scheduled packs) | — |
| Observability | OpenTelemetry → existing SIEM/APM; MLflow | Langfuse |
| ML lifecycle (v0.3/v0.4) | **`orca_ml` registry on Aurora PostgreSQL + S3 artefacts** (v0.4, §18), Alembic, SQLAlchemy 2 + psycopg 3, boto3; Optuna, Evidently/NannyML; MLflow tracking (optional, experiments only) | Organisation's ML platform (Databricks / Azure ML / SageMaker) registry |
| Causal / optimisation (v0.3) | DoWhy, EconML, linearmodels, pysyncon; OR-Tools, PuLP | CausalML, cvxpy, Pyomo |
| Synthetic data (v0.3) | Simulators (NumPy/SciPy), SDV + SDMetrics | synthcity; smartnoise-synth/OpenDP for DP |
| Heavy / GPU compute (v0.3) | GitHub Actions self-hosted runners inside the data plane | ML-platform jobs |
| Vendor connectors | Direct REST, or proxy to vendor MCP servers (ServiceNow ITSM, Splunk, Sentinel) [L-VENDORMCP] | — |

# 15. Phased build plan (with Copilot)

| Phase | Weeks | Build tasks (most are good Copilot cloud-agent issues) | Human-only tasks | Exit |
|---|---|---|---|---|
| **0: Scaffold** | 1–2 | Repo skeleton (layout §13); `pyproject`; `copilot-instructions.md`, `AGENTS.md`, path instructions; `orca-builder` agent; CI (ruff, mypy, pytest); `copilot-setup-steps.yml`; synthetic fixture generators (incidents, changes, vulns, IAM, KRIs) | Enterprise: MCP allowlist, sandbox policy, content exclusion; CODEOWNERS; AI inventory entry | Cloud agent can open a green PR adding a tool + tests |
| **1: Core + evidence** | 3–5 | `orca.evidence` (runs, manifests, hashing, replay); `orca-evidence` + `orca-analytics` MCP servers; hooks (`policy_check.py`, audit, seal); `orca` orchestrator agent; first skills (`snapshot-and-hash`, `itsm-dq-rules`, `mttr-survival`, `incident-volume-nb`) | Policy rules for hooks; review of redaction | End-to-end synthetic "monthly incident pack" with evidence + replay |
| **2: Real read-only data (P0)** | 6–10 | Connectors + MCP for ServiceNow ITSM/CMDB and one scanner; EPSS/KEV ingestion; agents `incident-resilience`, `change-risk`, `vuln-exposure`, `control-kri`, `reporting-disclosure`; skills for UC1–UC6, UC12, UC14; DORA/NIS2 criteria configs; golden-set eval runner | Service accounts; golden-set adjudication; DORA/NIS2 config sign-off | Spec §9 P0 metrics in shadow mode |
| **3: Challenge & quantify (P1)** | 11–16 | `validator` agent + skills; change-risk model v1 + validation; `cyber-quant` (FAIR, LDA, scenarios, tolerance checks); `identity-access`; `third-party-cloud`; GRC draft write-back with approval tokens; scheduled packs workflow | Independent validation sign-off; FAIR expert-input sessions | Validated models; scheduled weekly packs |
| **4: Harden & extend (P2)** | 17+ | `orca-siem` + SOC alert-population analytics; red-team suite expansion; OTel/SIEM integration; optional Copilot SDK service | Internal audit review of ORCA | Production approval per use case |

**v0.3 additions to the build plan**

| Phase | v0.3 build tasks (Copilot cloud-agent friendly unless noted) | Human-only | Exit |
|---|---|---|---|
| **0** | Parametric simulators with known truth (`orca.synth.simulators`) for incidents, changes, vulns, IAM, KRIs, panels with known causal effects, and optimisation instances; `synthetic-tickets` red-team corpus | Review of synthetic corpora | Cloud agent can develop every skill on fixtures |
| **1** | `llm-eval-suite` in `evals.yml`; `control-test-sampling`, `substantive-test-library`, `audit-sampling`; journeys J6 and J12 end to end on fixtures | Sampling methodology sign-off (Internal Audit) | J6/J12 replay on fixtures |
| **2** | `orca-ml` server (train/evaluate/explain/score); change-risk model v1 via `ml-train-tabular`; `appetite-report`, `early-warning`, `control-design-review`, `risk-assessment-assist`; `rca-topic-clustering`; journeys J1, J2, J3, J4, J5, J7, J8, J11 | Appetite config ownership; tester acceptance | J1–J8 + J11 in shadow mode |
| **3** | `model-lifecycle` + `causal-decision` agents; Optuna, model registry + `models/registry.yaml` promotion PR flow (v0.4: `orca_ml` on Aurora + S3); `drift-monitor.yml`; forecasting, multivariate/peer anomaly, Bayesian hierarchical skills; DiD/synthetic control/ITS/DoWhy; `experiment-design`; `remediation-optimiser`; SDV synthetic generator + evaluator; validator ML/causal/synthetic reviews; journeys J9, J10, J13, J14 | MRM standard for ORCA models; first pre-registered experiment; Privacy review of synthetic-data gates | First model promoted through J14 → J13; first causal memo approved |
| **4** | Conditional DL (`log-anomaly`, `text-classifier-train`) only if baselines are beaten out of time; `heterogeneous-effects`; `control-portfolio-optimiser`; DP synthetic data; `ml-train.yml` GPU runners | GPU runner provisioning; DPIA for DP sharing | Per-capability go/no-go recorded |

**v0.4 additions to the build plan**

| Phase | v0.4 build tasks | Human-only | Exit |
|---|---|---|---|
| **1** | `sql/orca_ml_schema.sql` + Alembic migration `0001`; `orca.ml.db` (IAM-token connections, `verify-full`); smoke tests in CI against a Postgres service container; S3 bucket IaC (versioning, Object Lock, SSE-KMS, bucket policy) | DBA review; Records Management retention periods; KMS key policy; Aurora `rds.force_ssl` + IAM auth enabled | Schema deployed to dev Aurora; tests green |
| **2** | `orca.ml.registry` / `store` / `serialization`; `orca-ml` tools `list_models`, `load_champion`, `score`, `log_predictions`; change-risk v1 registered as candidate and promoted through `ml-promote.yml` | MRM approver identities mapped to `orca_ml_approver` | First champion served from the registry with hash-verified load |
| **3** | `ml-retrain.yml`, `drift-monitor.yml` → `retrain_request`, `orca ml dispatch`, `reconcile`; `auto_refresh` for tier-3 KRI forecasts; optional MLflow tracking server (Postgres backend `mlflow` DB + S3) | Approval of the refresh policy per model | J15 running in production for ≥ 2 models |
| **4** | pgvector `text_embedding` (optional); ONNX export path; safetensors for P4 DL models | — | Per-capability go/no-go |

# 16. User journeys (v0.3)

This section shows how each kind of work looks end to end inside GitHub Copilot. Every journey uses the same skeleton (§16.1). The per-journey tables (§16.3 onward) only describe what is specific to that journey. Journeys refer to use cases UC1–UC18 in the Spec and to the capability matrix in §17.

## 16.1 Common skeleton (every journey)

1. **Start.** The user opens Copilot Chat (VS Code Copilot harness, Copilot CLI or the Copilot app) and selects a custom agent, usually `orca`. A specialist (for example `control-kri`) can be selected directly for narrow tasks. Scheduled journeys start from a GitHub Actions workflow that calls the `orca` CLI. There is no chat in that case; the narrative step is optional.
2. **Intake and plan.** `orca` restates the question, loads the matching skills (progressive disclosure), and writes `runs/<id>/plan.yaml`. The plan records scope, data sources, skills and versions, methods, outputs, and which approvals are needed. The user confirms or edits the plan. This is **checkpoint A: plan approval**.
3. **Snapshot.** `data-steward` takes hashed, read-only snapshots through the domain MCP servers (`orca-itsm`, `orca-vuln`, `orca-iam`, `orca-grc`, `orca-tprm`, `orca-siem`) and runs DQ rules. A DQ failure stops the run or adds a caveat, depending on severity.
4. **Compute.** Specialists call `orca-analytics` / `orca-ml` tools. These run deterministic `orca` code in a sandboxed subprocess. The model sees aggregates, artefact paths and hashes, not raw rows. `preToolUse` hooks check every call.
5. **Challenge.** For consequential outputs, `validator` re-runs the analysis from the manifest and applies its own checks. It reads the evidence pack, not the maker's chat.
6. **Approve.** The maker (and checker where required) approves through `orca-evidence.approve`. This is **checkpoint B: output approval**. Code, threshold, model or skill changes go through a GitHub PR with CODEOWNERS review instead. This is **checkpoint C: change approval**. Write-backs to GRC are drafts and need an approval token.
7. **Deliver and seal.** `reporting-disclosure` renders the deliverable (docx/pptx/md) from approved artefacts only, and `citation-check` blocks unsupported claims. The `sessionEnd` hook seals the run. Approved runs can be added to the case bank.

**Artefacts in every run:** `plan.yaml`, `manifest.json` (code version, skill versions, snapshot hashes, seeds), `dq_report.html`, `results/*.parquet|json`, `figures/*.png`, `narrative.md` (with citations), `approvals.jsonl`, and the hook audit log.

## 16.2 Summary table

| # | Journey | Primary persona | Trigger | Lead agent(s) | Core methods | Main output | HITL |
|---|---|---|---|---|---|---|---|
| J1 | Risk appetite reporting | 2nd-line ICT risk oversight | Month/quarter end (scheduled) or request | control-kri, cyber-quant, reporting-disclosure | KRI vs appetite/tolerance, trend + forecast, LEC vs appetite | Appetite dashboard + breach commentary | A, B (2nd line sign-off) |
| J2 | Control evaluation (DE & OE) | IT control tester / owner | Test calendar, new control, issue closure | control-kri, data-steward | Design walkthrough vs CSF/policy; full-population OE test; sampling | GRC draft test result + issues | A, B, draft write-back |
| J3 | Risk assessment (RCSA / ICT risk assessment) | Tech risk analyst + risk owner | Annual cycle, material change, new system | orca → domain agents, cyber-quant | Evidence-based inherent/residual scoring, FAIR range, KRI/incident evidence | Pre-populated assessment + rating proposal | A, B (risk owner decides rating) |
| J4 | Substantive testing | Internal auditor / control tester | Audit plan, OE test | control-kri, data-steward, validator | Full-population analytics, statistical sampling (attribute/MUS), exception analysis | Workpaper + exception list | A, B (auditor) |
| J5 | Proactive monitoring / early warning | 2nd-line, CISO office | Daily/weekly schedule | control-kri, vuln-exposure, change-risk, incident-resilience | SPC, change-points, forecast bands, multivariate anomaly, KEV/EPSS deltas | Early-warning digest + alerts | B (before escalation) |
| J6 | Descriptive analytics | Tech risk analyst | Ad hoc or pack | incident-resilience / any | Profiles, counts with over-dispersion, survival-based MTTR, tails | Charts + tables with uncertainty | A |
| J7 | Diagnostic analytics | Problem manager, analyst | KRI breach, MTTR rise | incident-resilience, change-risk | Decomposition, segment drill-down, change-points, Cox/SHAP drivers, RCA clustering | Driver analysis + RCA themes | A, B |
| J8 | Predictive analytics | CAB chair, vuln manager, resilience lead | CAB cycle, patch cycle, planning | change-risk, model-lifecycle, control-kri | GBM change-risk, survival time-to-remediate, KRI/incident forecasts | Scores + intervals + explanations | A, B; model release via C |
| J9 | Prescriptive analytics | CISO office, platform owner | Budget/sprint planning, KEV wave | causal-decision, vuln-exposure, cyber-quant | Constrained optimisation (OR-Tools/PuLP), FAIR risk-reduction per cost | Ranked, capacity-feasible remediation plan | A, B (owner decides) |
| J10 | Causal inference & experimentation | 2nd line, control owner, CISO office | "Did X work?", control rollout design | causal-decision, validator | DiD/event study, synthetic control, ITS, DoWhy refutation; A/B or stepped-wedge design | Effect estimate + assumptions memo; experiment protocol | A (design), B |
| J11 | Ad-hoc investigation / deep dive | Analyst, CRO office | Major incident, exec question | orca + domain agents | Exploratory joins, timelines, graph blast radius | Investigation memo | A, B |
| J12 | Audit evidence request | IT internal auditor, external auditor, regulator | Audit PBC list, regulator request | orca, data-steward, reporting-disclosure | Replay, evidence retrieval, completeness reconciliation | Evidence pack (hash-sealed) | B (release), legal for regulators |
| J13 | Model validation request | Model validator (MRM) | New model, annual review, material change | validator, model-lifecycle | Replication, backtesting, benchmark challengers, sensitivity, drift | Validation report draft + findings | B (validator conclusion), C |
| J14 | Model development & lifecycle | ORCA data scientist / builder | New predictive need, drift alert | model-lifecycle, orca-builder, validator | Baselines → GBM → (DL if justified), Optuna, time-split CV, calibration, model card | Registered candidate model + model card | C (MRM PR), B |
| J15 | Scheduled retrain & drift response (v0.4) | Model owner; MRM approver | Cron or drift/decay/new-label event | model-lifecycle, validator | Fixed-spec refit, auto gates vs champion, drift reports | Candidate + digest (tier-3 auto-refresh) | C for promotion (none for tier-3 auto-refresh within guardrails) |

## 16.3 J1 — Risk appetite reporting

| | |
|---|---|
| **Persona** | 2nd-line ICT/cyber risk oversight. Consumers: CRO, Board Risk Committee. |
| **Trigger** | `scheduled-packs.yml` at month or quarter end, or the user types: *"@orca prepare the Q4 technology & cyber risk appetite report against the board statement."* |
| **Copilot flow** | (1) `orca` loads `appetite-report` and reads `config/thresholds/appetite.yaml`, which maps each appetite statement to metrics, limits and triggers. (2) Plan lists metrics, periods and owners. User confirms (A). (3) `data-steward` snapshots ITSM, scanner, IAM, GRC and TPRM data. (4) `control-kri` computes KRIs, RAG status against limits, trend and change-points (`kri-changepoint`), and a forecast to next quarter end (`kri-forecast`, with intervals). (5) `cyber-quant` refreshes the loss exceedance curve (LEC) and compares P(annual loss > tolerance) with quantitative appetite. (6) `incident-resilience` lists impact-tolerance breaches. (7) `validator` recomputes headline KRIs and checks the threshold version. (8) `reporting-disclosure` drafts a breach commentary for each amber/red metric, citing artefacts. (9) The 2nd-line owner approves (B). Optional GRC draft for breaches. |
| **Data** | Incidents/changes (ITSM), vuln findings + EPSS/KEV, IAM hygiene, control test results, issues, vendor register, FAIR scenario library. |
| **Methods** | Ratio KRIs with Wilson intervals; SPC and change-points; statsforecast ETS/Theta with conformal intervals; FAIR/LDA Monte Carlo LEC. |
| **Outputs** | `appetite_dashboard.pptx`, `appetite_metrics.parquet`, breach commentary, forward-looking "projected breach" list. |
| **Done when** | Every appetite metric has a value, limit, status, trend and owner. Every red/amber item has commentary with citations. Validator recompute matches. 2nd-line approval is recorded. |

## 16.4 J2 — Control evaluation (design & operating effectiveness)

| | |
|---|---|
| **Persona** | IT control tester (1st-line testing or 2nd-line assurance); control owner. |
| **Trigger** | GRC test calendar, new or changed control, or issue-closure retest: *"@control-kri evaluate design and operating effectiveness of IAM-07 for Q3."* |
| **Copilot flow — design effectiveness (DE)** | (1) `orca-grc.get_control` returns the control description, attributes, frequency and owner. (2) `control-design-review` checks the description against the linked risk, policy (`orca-docs`) and CSF 2.0 outcome. It covers who, what, when, how much and evidence, and whether the control is preventive or detective and automated or manual. (3) It also checks whether the control *could* mitigate the risk, for example whether its 24h SLA matches the policy's 24h. (4) The output is a DE rating proposal with gaps. The tester decides. |
| **Copilot flow — operating effectiveness (OE)** | (1) The plan sets the population definition and test attributes (A). (2) `data-steward` snapshots the population and reconciles completeness to the source, for example HR leavers vs IdP disables. (3) `control-test-population` tests 100% of the population where data allows. `control-test-sampling` draws a statistical or judgemental sample (seeded) for evidence inspection where a human must look at artefacts. (4) It computes exceptions, exception rate and an upper confidence bound. (5) `validator` re-performs the test. (6) The tester confirms the conclusion (B). `orca-grc.create_draft_test_result` and `create_draft_issue` run with an approval token. See diagram below. |
| **Data** | GRC control library, ITSM/IAM/HR/scanner populations, evidence documents. |
| **Methods** | Rule-based population tests (SQL/pandas); attribute sampling with upper error limit; exception root-cause clustering. |
| **Outputs** | DE assessment, OE workpaper (`oe_workpaper.docx`), exception list (pseudonymised), GRC drafts. |
| **Done when** | Population completeness is reconciled. Every attribute is tested. Exceptions are adjudicated (true, approved exemption, or data issue). The conclusion is approved and the GRC draft is created. |

```mermaid
sequenceDiagram
  participant T as Control tester (VS Code)
  participant O as orca (orchestrator)
  participant K as control-kri agent
  participant D as data-steward agent
  participant G as orca-grc MCP
  participant A as orca-analytics MCP
  participant V as validator agent
  participant E as orca-evidence MCP
  T->>O: "Test operating effectiveness of IAM-07 (leaver access removed within 24h), Q3, all apps"
  O->>G: get_control(IAM-07), get_test_procedure
  G-->>O: control design, attributes, prior results
  O->>T: Plan: population, attributes, full-population test + judgemental sample for evidence, confirm?
  T-->>O: Confirm
  O->>D: Snapshot HR leavers + IdP disable events (hash)
  D-->>O: snapshot ids, DQ report, completeness reconciliation
  O->>K: Run skill control-test-population
  K->>A: population_test(rule=disable_within_24h, snapshot_ids)
  A-->>K: 1,912 leavers, 37 exceptions, exception list (pseudonymised)
  K->>A: draw_sample(method=attribute, n=25, seed)
  A-->>K: sample ids for evidence inspection
  K-->>O: exceptions, rate, CI, sample, draft conclusion
  O->>V: Re-perform test from manifest
  V-->>O: replay identical, 2 exceptions are approved exemptions
  O->>T: Draft OE conclusion (Effective with exceptions), approve draft write-back?
  T->>E: approve(run_id, role=maker)
  E-->>G: approval token
  G-->>T: draft test result + 1 draft issue in GRC (AI-labelled)
```

## 16.5 J3 — Risk assessment (RCSA / ICT risk assessment)

| | |
|---|---|
| **Persona** | Technology risk analyst (facilitator). Decision-maker: risk owner. Challenger: 2nd line. |
| **Trigger** | Annual RCSA cycle, DORA ICT risk assessment for a major change or new critical system, or: *"@orca pre-populate the RCSA for the payments platform."* |
| **Copilot flow** | (1) `orca` pulls the risk register entries and the linked controls for the scope (`orca-grc`). (2) Domain agents assemble an **evidence profile** for each risk: incident frequency and severity (`incident-resilience`), change failure rate (`change-risk`), exploitable exposure (`vuln-exposure`), IAM hygiene (`identity-access`), vendor dependencies and concentration (`third-party-cloud`), and control test results and open issues (`control-kri`). (3) `cyber-quant` gives a FAIR range for the top scenarios. (4) `risk-assessment-assist` proposes inherent/residual likelihood and impact on the firm's matrix, and flags where the self-assessment differs from the evidence. (5) The risk owner rates (B). ORCA never sets the final rating. (6) Drafts go to GRC. |
| **Data** | Risk register, control library, ITSM, scanner, IAM, TPRM, FAIR scenarios, prior RCSA. |
| **Methods** | Evidence aggregation; ordinal mapping; FAIR MC; "evidence vs self-assessment" divergence flags. |
| **Outputs** | Pre-filled RCSA workbook, evidence profile per risk, divergence list. |
| **Done when** | Each risk has an evidence profile, a proposed and a final rating with owner, and a rationale. Divergences are resolved or justified. |

## 16.6 J4 — Substantive testing (full-population tests and sampling)

| | |
|---|---|
| **Persona** | IT internal auditor (3rd line) or control tester. |
| **Trigger** | Audit fieldwork: *"@orca test that every production change in H2 had an approved CAB record before implementation."* |
| **Copilot flow** | (1) The plan sets the assertion, population, period, data sources and the tolerable exception rate (A). (2) `data-steward` snapshots changes + approvals + deployment logs and reconciles counts to the source system. (3) `substantive-test-library` runs the full-population test, for example comparing approval timestamp < implementation start. (4) Where evidence must be inspected manually, `audit-sampling` draws an attribute or monetary-unit sample, or a stratified sample by risk tier, with a seed and a documented sample size. (5) Exceptions are clustered and profiled. (6) `validator` replays. (7) The auditor concludes (B). The workpaper is exported. |
| **Data** | ITSM change records, CAB minutes, CI/CD deployment logs, IAM logs. |
| **Methods** | Full-population analytics; attribute sampling (sample size from confidence and tolerable rate); stratification; Benford-style or duplicate checks where relevant. |
| **Outputs** | Workpaper with population reconciliation, test logic (code hash), exceptions, sample selection record. |
| **Done when** | The population is reconciled, the logic is replayable, every exception is dispositioned, and the auditor's sign-off is recorded. |

## 16.7 J5 — Proactive monitoring and early warning

| | |
|---|---|
| **Persona** | 2nd-line oversight, CISO office, resilience lead. |
| **Trigger** | `scheduled-packs.yml` runs daily or weekly with no chat. Analysts review the digest in Copilot: *"@orca explain this week's early-warning items."* |
| **Copilot flow** | (1) The CLI runs the `early-warning` pipeline with approved skills only. (2) It applies SPC and change-points to KRIs, compares against forecast bands (an out-of-band value is a signal), runs multivariate anomaly detection on service-level telemetry features (`multivariate-anomaly`, PyOD), looks for new KEV entries that hit internet-facing assets, flags upcoming high-risk changes, and checks IAM drift. (3) Signals are de-duplicated and scored. (4) The digest is written as an artefact. (5) In chat, the analyst asks `orca` to diagnose a signal, which hands off to J7. (6) Escalation to an owner or a GRC issue draft needs analyst approval (B). |
| **Data** | All domain snapshots (incremental). |
| **Methods** | SPC/EWMA, ruptures change-points, statsforecast bands, IsolationForest/ECOD, KEV/EPSS deltas. |
| **Outputs** | `early_warning_digest.md`, `signals.parquet`, optional Teams/email notification through existing tooling. |
| **Done when** | Each signal is triaged (dismiss, monitor or escalate) within the SLA. Precision of signals is tracked monthly, and false-positive feedback goes back into thresholds by PR. |

## 16.8 J6 — Descriptive analytics ("what happened?")

| | |
|---|---|
| **Persona** | Technology risk analyst. |
| **Trigger** | *"@orca summarise Q3 incidents for critical services: volume, severity, MTTR, top CIs."* |
| **Copilot flow** | Plan (A) → snapshot → `incident-volume-nb` (counts with over-dispersion-aware intervals), `mttr-survival` (KM median MTTR with open incidents censored, not a naive mean), `outage-duration-tail` (P90/P99) → charts → narrative with citations. |
| **Data** | ITSM incidents, CMDB. |
| **Methods** | Profiling; NB intervals; Kaplan–Meier; empirical quantiles and tail diagnostics. |
| **Outputs** | Tables and figures, short narrative. |
| **Done when** | Numbers trace to the snapshot, uncertainty is shown, and censoring is handled. |

## 16.9 J7 — Diagnostic analytics ("why did it happen?")

| | |
|---|---|
| **Persona** | Problem manager, analyst. |
| **Trigger** | A KRI breach or J5 signal: *"@orca why did MTTR for P2 incidents rise 40% in October?"* |
| **Copilot flow** | (1) `orca` plans a driver analysis (A). (2) `incident-resilience` decomposes the change into mix vs rate (severity, service, assignment group, shift), then dates the shift with change-points. It fits a Cox model with candidate drivers (for example vendor-handled tickets, new monitoring tool, staffing) and reports hazard ratios, explicitly labelled **associational**. (3) `change-risk` checks change-induced incidents in the window. (4) `rca-five-whys` and `rca-topic-clustering` (BERTopic over redacted PIR text) surface recurring themes. (5) If the user asks whether a specific intervention caused the change, `orca` hands off to J10. (6) Validator spot-checks (B). |
| **Data** | ITSM incidents/problems/changes, PIRs, CMDB, staffing rota (if permitted). |
| **Methods** | Mix/rate decomposition, change-points, Cox PH, SHAP on the change-risk model, topic modelling. |
| **Outputs** | Driver waterfall, change-point chart, RCA theme table, hypotheses list. |
| **Done when** | Drivers are quantified with uncertainty and labelled associational vs causal. The top hypotheses have an owner and a next step. |

## 16.10 J8 — Predictive analytics ("what will happen?")

| | |
|---|---|
| **Persona** | CAB chair, vulnerability manager, resilience lead. |
| **Trigger** | Weekly CAB: *"@change-risk score next week's changes for payments."* Also: *"@vuln-exposure which KEV-listed findings will miss SLA?"* and *"@control-kri forecast patch-SLA KRI for next quarter."* |
| **Copilot flow** | Plan (A) → snapshot → score with the **registered champion model** (`orca-ml.score`, which reads `orca_ml.v_champion` on Aurora and loads the hash-verified S3 artefact). This returns calibrated probabilities, SHAP top factors and prediction intervals (MAPIE / conformal for regressions and forecasts). `validator` checks drift (PSI) and data coverage → user approves publication (B). See diagram 2 (§2). A new or retrained model goes through J14 and J13, never inside J8. |
| **Data** | Upcoming changes + history; open findings + EPSS; KRI history. |
| **Methods** | XGBoost/LightGBM (change risk); Cox/AFT or survival GBM (time-to-remediate); statsforecast (KRIs); isotonic calibration; SHAP. |
| **Outputs** | `cab_risk_pack.docx`, scored list, forecast charts with intervals. |
| **Done when** | Scores come from a registered, validated model version. Drift checks pass or are caveated. The pack is approved. |

## 16.11 J9 — Prescriptive analytics ("what should we do?")

| | |
|---|---|
| **Persona** | CISO office, platform owner, remediation PMO. |
| **Trigger** | *"@causal-decision build a 6-week remediation plan for KEV/high-EPSS findings given 3 teams × 120 engineer-hours/week, maximising risk reduction, with all KEV-due-date items done first."* |
| **Copilot flow** | (1) The plan sets the objective (expected risk reduction from EPSS × asset criticality × exposure, or FAIR ΔALE), hard constraints (KEV due dates, change freezes, team capacity, dependencies) and soft constraints (A). (2) `vuln-exposure` builds the candidate action set with effort estimates (historical survival medians by fix type). (3) `remediation-optimiser` solves with OR-Tools CP-SAT, or PuLP MILP for simpler cases. (4) It reports the plan, shadow prices or binding constraints, and the "what if +1 team" sensitivity. (5) `cyber-quant` translates the plan into a ΔLEC. (6) The owner chooses among scenarios (B). ORCA does not create tickets automatically; it writes optional drafts. |
| **Data** | Findings, assets, EPSS/KEV, team capacity, change calendar, FAIR scenarios. |
| **Methods** | Knapsack / scheduling MILP or CP-SAT; multi-objective via weighted or ε-constraint; Monte Carlo robustness of the plan under effort uncertainty. |
| **Outputs** | `remediation_plan.xlsx`, scenario comparison, ΔLEC chart. |
| **Done when** | The plan is feasible against all hard constraints, its sensitivity is reported, and the owner has selected a scenario. |

## 16.12 J10 — Causal inference and experimentation

| | |
|---|---|
| **Persona** | 2nd-line ICT risk, control owner, CISO office. |
| **Trigger (observational)** | *"@causal-decision did the mandatory pre-deployment checklist (rolled out by team from March) reduce change-induced incidents?"* |
| **Copilot flow (observational)** | (1) `causal-decision` drafts a **causal design card**: estimand (ATT), unit (team-month), treatment timing, outcome, confounders, a DAG (DoWhy graph), assumptions (parallel trends, no anticipation, SUTVA) and threats (concurrent platform migration, Q4 freeze). (2) The user edits and approves the design **before any estimate is shown** (A). This prevents specification shopping. (3) Estimation: staggered DiD / event study (`did-event-study`); synthetic control for single-unit interventions (`synthetic-control`, pysyncon); ITS (`interrupted-time-series`, segmented regression; Bayesian structural time series optional [L-CAUSALIMPACT]); and propensity/DML via DoWhy + EconML where unit-level covariates exist [L-DOWHY]. (4) Refutation (placebo treatment, random common cause, data subsets) and pre-trend tests. (5) `validator` challenges (B). The result is reported as a range with assumptions, never as a single "proof". See diagram below. |
| **Trigger (experimental)** | *"@causal-decision design an experiment to test whether SLA nudges to app owners reduce time-to-remediate."* |
| **Copilot flow (experimental)** | `experiment-design` proposes the unit of randomisation (team/app, to limit contamination), design (A/B, cluster-randomised, or **stepped-wedge** when everyone must eventually get the control), power analysis (statsmodels), stopping rules, guardrail metrics and a pre-registration file (`experiments/<id>/protocol.yaml`, merged by PR (C) with owner and 2nd-line approval). Random assignment uses a seeded, logged draw. After the run, `experiment-analyse` estimates effects (survival for time-to-remediate) per the protocol. |
| **Where A/B is feasible in tech risk** | Phishing-simulation templates, SLA reminder or nudge formats, alert-tuning rules on a random subset of hosts (detection quality measured on held-out red-team signals), CAB checklist variants, phased control rollouts (stepped-wedge). **Not feasible or ethical:** withholding critical patches or security controls, so use quasi-experiments instead. |
| **Data** | Team/app panels from ITSM, scanners and IAM; rollout calendars. |
| **Outputs** | Causal design card, effect estimate + intervals, event-study plot, refutation table, limitations; experiment protocol and analysis. |
| **Done when** | The design was approved before estimation, refutations were run and reported, the validator concurred or its dissent is recorded, and the conclusion wording is approved. |

```mermaid
sequenceDiagram
  participant R as 2nd-line ICT risk (VS Code)
  participant O as orca (orchestrator)
  participant C as causal-decision agent
  participant A as orca-analytics MCP
  participant V as validator agent
  participant E as orca-evidence MCP
  R->>O: "Did the mandatory pre-deployment checklist reduce change-induced incidents?"
  O->>C: Delegate (causal question)
  C->>R: Draft causal design: DAG, treated teams vs not-yet-treated, outcome, confounders, assumptions, confirm?
  R-->>C: Confirm design (edits DAG, adds platform-migration confounder)
  C->>A: did_event_study(panel=team-month, staggered rollout)
  A-->>C: ATT, event-study leads/lags, pre-trend test
  C->>A: synth_control(treated=payments, donors=other platforms)
  A-->>C: effect path, placebo ranks
  C->>A: causal_refute(placebo treatment, random common cause, subset)
  A-->>C: refutation results
  O->>V: Independent challenge of assumptions and robustness
  V-->>O: pre-trends ok, effect sensitive to excluding Q4 freeze, report as range
  O->>R: Effect estimate range + assumptions + limitations, approve memo?
  R->>E: approve(run_id, role=maker)
  E-->>O: approval recorded (hash)
```

## 16.13 J11 — Ad-hoc investigation / deep dive

| | |
|---|---|
| **Persona** | Analyst, CRO office. |
| **Trigger** | *"@orca after last night's payments outage, show the timeline, related changes, vendor involvement and similar past incidents."* |
| **Copilot flow** | Plan (A) → `incident-resilience` builds the timeline (incident, changes and alerts on the CI graph) → `change-risk` finds candidate changes (linkage confidence) → `third-party-cloud` checks vendor dependencies → embedding search for similar past incidents → `cyber-quant` gives a quick impact range → memo. If DORA/NIS2 criteria may be met, `orca` raises a flag and hands off to UC2 (classification support). It does not decide. |
| **Outputs** | Investigation memo, timeline figure, linked-record list. |
| **Done when** | Questions are answered with citations and open questions are listed. Any regulatory flag is handed to the incident manager. |

## 16.14 J12 — Audit evidence request

| | |
|---|---|
| **Persona** | IT internal auditor, external auditor (via the internal team), or regulator request (via Compliance). |
| **Trigger** | A PBC list item: *"@orca provide evidence for the Q3 KRI pack: data, logic, approvals."* |
| **Copilot flow** | (1) `orca-evidence.read_approved` retrieves the run(s). (2) `replay-run` reproduces the numbers in a clean environment and confirms the hashes. (3) `data-steward` reconciles snapshot counts to source-system counts as at that date where still available. (4) `reporting-disclosure` assembles an evidence pack: plan, manifest, code version, skill `mrm_status`, approvals, hook audit extract, and validator results. (5) Release needs approval (B), plus Legal/Compliance for regulator requests. |
| **Outputs** | `evidence_pack_<run>.zip` (hash-sealed) + index. |
| **Done when** | The replay is bit-identical (or differences are explained), the pack index is complete, and the release is approved. |

## 16.15 J13 — Model validation request

| | |
|---|---|
| **Persona** | Model validator (MRM / 2nd line). |
| **Trigger** | New model, material change, or annual review: *"@validator validate change-risk model v1.3 against the MRM standard."* |
| **Copilot flow** | (1) `validator` loads `ml-model-validation` and the model card, training run and lineage (`orca_ml` registry) from `orca-ml`. (2) Replication: it retrains from the manifest and checks for identical metrics. (3) Conceptual soundness review against the documented design. (4) Out-of-time backtest and stability by segment. Calibration (reliability, Brier). Benchmark challengers (logistic regression, EBM glass-box). Sensitivity and stress (feature ablation, label-noise injection). Drift baseline. Fairness checks only if the model scores people (§17). (5) For causal or FAIR models: assumption review, refutation re-runs, prior sensitivity. (6) The draft validation report and findings go to the human validator, who writes the conclusion (B). Only CODEOWNERS can change `mrm_status` (C). |
| **Outputs** | `validation_report.docx`, findings register entries (draft), challenger comparison. |
| **Done when** | The validator's conclusion and conditions are recorded, findings are logged, and the registry status is updated by PR. |

## 16.16 J14 — Model development and lifecycle

| | |
|---|---|
| **Persona** | ORCA data scientist / builder (1st line). |
| **Trigger** | A new predictive need, for example *"@model-lifecycle build a model predicting which findings will breach SLA"*, or a drift alert from monitoring. |
| **Copilot flow** | (1) `model-lifecycle` writes a **model design card**: target, unit, prediction time, leakage cut-off, metric, baseline, and intended use and tier. The user approves (A). (2) It builds features from snapshots (point-in-time correct). (3) `ml-train-tabular` trains baselines first (rules, logistic regression), then GBMs (LightGBM/XGBoost/CatBoost) with time-split CV. `ml-hyperparameter-tune` (Optuna) runs within a compute budget. A DL challenger is tried only for text or log sequences (§17). (4) `ml-metrics-report` covers PR-AUC, recall@k, calibration and segment stability. (5) `model-card-generate` [L-MODELCARDS]. (6) The Copilot session calls `orca-ml.submit_job` (trigger `human_chat`, `requested_by` = the user). Training runs in `ml-train.yml` on a self-hosted runner in the data plane. The job uploads weights to S3 (`s3://orca-models-<env>/<model>/<version>/`, SSE-KMS, SHA-256 checksum) and registers `training_run`, `model_version` (status `candidate`), `model_artifact` (S3 URI + version ID + sha256), `metric` and `model_card` rows in **`orca_ml` on Aurora** (§18). Experiment details can also go to MLflow tracking, linked by `mlflow_run_id`. (7) Automatic gates write `validation_check` rows. (8) `orca-ml.request_promotion` opens a PR to `models/registry.yaml`. After J13 and MRM CODEOWNERS approval (C), a protected Actions job calls `orca_ml.promote_version()` with the approver's identity and applies S3 Object Lock retention to the champion's objects. (9) The model's `refresh_policy` and schedule are set in `models/specs/<model>.yaml`, and `drift-monitor.yml` starts watching it (J15). |
| **Data** | Snapshots only. Synthetic fixtures for development and cloud-agent work. |
| **Outputs** | `orca_ml` registry rows (run, candidate version, metrics, checks, card), S3 artefacts, optional MLflow run, promotion PR. |
| **Done when** | The candidate beats the baseline on out-of-time data with calibration within tolerance, the model card is complete, and the validation request is opened. |


## 16.17 J15 — Scheduled retraining and drift response (v0.4)

| | |
|---|---|
| **Persona** | Model owner (1st line). Approver: MRM. No chat is needed to start. |
| **Trigger** | `ml-retrain.yml` cron (`schedule`), or a `retrain_request` raised by `drift-monitor.yml` (`drift`, `performance_decay`), a label batch (`new_labels`) or volume growth (`data_volume`) (§18.1). |
| **Flow** | (1) The `orca ml dispatch` job reads open `retrain_request` rows, applies cooldown and budget, and dispatches training on the runner with the **unchanged approved spec**. (2) The job snapshots data (`dataset_snapshot`), trains, uploads to S3 and registers a **candidate**. (3) Automatic gates run: leakage, out-of-time backtest vs baseline and vs champion, calibration, segment stability, and validator-agent replication. (4) What happens next depends on `refresh_policy`. **`auto_refresh` (tier 3 only)**: if all gates pass and the output shift is within bounds, the trainer calls `promote_version(..., 'auto_refresh')`; the event is logged and the owner is notified. **`auto_candidate`**: the owner gets a "candidate vs champion" digest. In Copilot they type *"@model-lifecycle compare change-risk-payments v7 with the champion and explain the drift"*, which uses the `compare_to_champion` and `drift_report` tools. If they agree, they open `request_promotion`, which continues as J13 → approver (C). (5) If gates fail, the candidate is rejected, the champion stays, and a drift breach stays open with an owner action (investigate data change, re-specify the model by PR, or accept with rationale). |
| **Data** | Incremental snapshots, `prediction_log` + `prediction_outcome`, `drift_report`. |
| **Outputs** | Candidate version + gate results, digest, drift report (S3), optional auto-refresh event. |
| **Done when** | Every trigger is resolved with an outcome (`done`, `suppressed` or `failed`, with reason). Champion metrics stay within the spec floor. No model was promoted without the required approvals. |

# 17. Data science & ML capability coverage (v0.3)

**Short answer:** yes, ORCA trains, tunes, validates, registers and monitors models, and it covers classical ML, NLP, Bayesian, causal, forecasting, anomaly detection, optimisation and synthetic data. It does this through deterministic `orca` code exposed as skills and MCP tools, with Copilot planning and explaining. Deep learning and GAN-based synthetic data are included **only where they earn their place**. Foundation-model training is out of scope.

## 17.1 Pragmatic method policy

1. **Baseline first, complexity ladder.** Rules/heuristics → GLM/logistic/survival → gradient-boosted trees → deep learning. Each step must beat the previous one on **out-of-time** data by a pre-declared margin to be promoted. On tabular data, tree ensembles typically beat deep nets [L-TABULAR], so **GBMs are the default** for tabular risk models.
2. **Time is the split.** All supervised evaluation uses chronological splits. In log anomaly detection, random splits leak future information and inflate F-scores (for example, DeepLog drops from 0.93 to 0.43 F1 on BGL under a chronological split) [L-LOGDL].
3. **Synthetic data is for building and testing ORCA, not for evidence.** Reported metrics, KRIs and validation conclusions use real (snapshotted) data only. Synthetic data is not automatically privacy-safe [L-SYNTHPRIV][L-DPSYNTH].
4. **Causal claims need a design card approved before estimation**, plus refutation tests [L-DOWHY].
5. **Every model has a tier, a card and a validator** [L-MODELCARDS][L-SR262]. Models that produce numbers for published outputs need `mrm_status: approved`.
6. **Copilot orchestrates; compute runs elsewhere.** Small jobs run in the sandboxed `orca` subprocess. Heavy or GPU jobs run as GitHub Actions jobs on internal self-hosted runners, or on the organisation's ML platform, inside the data plane. The Copilot session submits the job and reads the metrics.

## 17.2 Capability matrix

Status key: **Core** = in v0.3 scope, delivered by build Phase 2–3 (Design §15). **P4** = Phase 4, conditional. **Out** = out of scope. Libraries were checked on PyPI on 22 Nov 2026 (versions in §17.4).

| Capability | Status | Agent · skill · MCP tool | Libraries | Tech/cyber op-risk use case | Governance / model-risk controls |
|---|---|---|---|---|---|
| **Model training (tabular)** | Core (P2 change-risk; P3 generalised) | `model-lifecycle` · `ml-train-tabular` · `orca-ml.train` | scikit-learn, LightGBM, XGBoost, CatBoost | Change-failure risk, SLA-breach prediction, incident escalation risk | Model design card approved first; point-in-time features; leakage tests in CI; trained only on snapshots |
| **Hyperparameter tuning** | Core (P3) | `model-lifecycle` · `ml-hyperparameter-tune` · `orca-ml.tune` | Optuna | All supervised models | Fixed compute budget; nested time-split CV; search space and seed logged; no tuning on the test fold |
| **Validation & backtesting** | Core (P2–P3) | `validator` · `ml-model-validation`, `ml-backtest`, `replicate-run` · `orca-ml.backtest` | scikit-learn, scikit-survival, MAPIE | Out-of-time backtests; KRI-threshold backtests; vuln ranking vs later KEV additions | Independent agent + human validator; challenger models; replication; findings register |
| **Metrics** | Core (P1–P2) | `ml-metrics-report` · `orca-ml.evaluate` | scikit-learn, MAPIE | PR-AUC, recall@k (CAB capacity), Brier/calibration, C-index for survival, pinball/coverage for forecasts, macro-F1 for text | Metric chosen in the design card; imbalance-aware by default (no plain accuracy); segment stability |
| **Classical ML (supervised)** | Core | change-risk, vuln-exposure, model-lifecycle | scikit-learn, LightGBM, XGBoost, CatBoost | Change risk; remediation delay; incident priority mis-assignment | Calibration (isotonic); SHAP per prediction; PSI drift |
| **Classical ML (unsupervised)** | Core (P2–P3) | incident-resilience, identity-access | scikit-learn, HDBSCAN, UMAP | RCA theme clustering; IAM peer groups; asset segmentation | Clusters are advisory; human labelling of themes |
| **Survival / time-to-event** | Core (P2) | `mttr-survival`, `remediation-sla-survival` | lifelines, scikit-survival | MTTR, time-to-remediate, time-to-recertify with censoring | Censoring fixtures; KM vs naive-mean check in validator |
| **Count & heavy-tail statistics** | Core (P2–P3) | `incident-volume-nb`, `outage-duration-tail`, `freq-severity-lda` | statsmodels, SciPy, pyextremes, lmoments3 | Incident counts, outage durations, cyber loss severities | Simulation-based parameter recovery; threshold-stability plots for GPD |
| **NLP: LLM classification & extraction** | Core (P2) | `classify-incident-taxonomy`, `dora-incident-classify`, `extract-soc2-exceptions` | Copilot-hosted model through the agent, or a server-side model; spaCy/Presidio for redaction | Incident taxonomy, DORA facts, vendor-report exceptions | Gold sets; TF-IDF+linear baseline must be beaten; evidence spans; low confidence → human queue |
| **NLP: embeddings, topics, similarity** | Core (P2) | `rca-topic-clustering`, `similar-incidents` | sentence-transformers, BERTopic | Recurring root causes; "similar past incidents"; control-description de-duplication | Embedding model pinned; redacted text only |
| **NLP: fine-tuned small models** | P4 (conditional) | `text-classifier-train` | SetFit, transformers, PyTorch | High-volume ticket classification where LLM cost/latency is too high | Must beat LLM few-shot and TF-IDF baseline on gold set; model card; drift monitor |
| **Deep learning: log / sequence anomaly** | P4 (conditional) | `log-anomaly` · `orca-ml.train` | Drain3 (templating), PyTorch; PyOD deep detectors | Log-based early warning for critical services | Chronological evaluation mandatory [L-LOGDL]; must beat template-count + IsolationForest baseline; GPU jobs off-box |
| **Deep learning: tabular / forecasting** | Out (default) | — | — | — | GBMs/statistical models are the default [L-TABULAR]. KRI series are short monthly series, so DL forecasting is not justified. Revisit only with high-frequency telemetry. |
| **Synthetic data: rule-based simulators with known truth** | Core (P0–P1) | `data-steward` · `fixtures-generate` · `orca-fixtures` | NumPy, SciPy | Fixtures for every skill; parameter-recovery tests; Copilot cloud-agent development | Generators versioned; fixed seeds; no real data used |
| **Synthetic data: learned generators (Gaussian copula, CTGAN, TVAE)** | Core (P3) | `synthetic-data-generate`, `synthetic-data-evaluate` · `orca-fixtures.generate_synthetic` | SDV, CTGAN [L-CTGAN], SDMetrics; synthcity (optional) | Realistic dev/test datasets mirroring ITSM/IAM schemas; demo environments; load tests | Trained inside the data plane only; fidelity + privacy metrics (SDMetrics, distance-to-closest-record, membership-inference test) must pass before export; labelled `synthetic=true` [L-SYNTHPRIV] |
| **Synthetic data: rare-event augmentation** | P4 (exploratory) | `synthetic-data-generate` (augment mode) | SDV/CTGAN, imbalanced-learn (SMOTE) | Augmenting rare incident-inducing changes or rare outage types for training | Training only, never test/validation folds; must improve real out-of-time PR-AUC; validator review; `mrm_status: exploratory` until proven |
| **Synthetic data: LLM-generated text** | Core (P1–P2) | `synthetic-tickets` · `orca-fixtures` | Copilot model (build time) | Synthetic tickets, PIRs and vendor docs for classifier tests and **prompt-injection red-team payloads** | Never mixed with gold sets; reviewed sample; labelled |
| **Differential privacy for synthetic data** | P4 (exploratory) | `synthetic-data-generate` (dp mode) | smartnoise-synth, OpenDP | Sharing IAM/SOC-derived datasets with vendors or across entities | ε budget approved by Privacy; utility loss reported; DP-GANs can be unstable [L-DPSYNTH] |
| **Anomaly detection: univariate / SPC** | Core (P2) | `kri-anomaly`, `kri-changepoint` | statsmodels (STL), ruptures | KRI breaks, alert-volume shifts | Labelled break set; false-alarm rate tracked |
| **Anomaly detection: multivariate / peer-group** | Core (P3) | `multivariate-anomaly`, `iam-peer-anomaly` · `orca-analytics.anomaly_multivariate` | PyOD (IsolationForest, ECOD, COPOD), scikit-learn | Service-health anomalies; anomalous entitlements vs peer group; vendor posture shifts | Scores advisory; analyst feedback loop; precision@k tracked; IAM outputs pseudonymised |
| **Drift / concept drift** | Core (P3) | `drift-monitor` · `orca-ml.drift_report` | Evidently, NannyML, alibi-detect (optional) | Change-risk and SLA models; classifier label drift | Scheduled in Actions; drift breach → retrain ticket + validator notice |
| **Forecasting** | Core (P3) | `kri-forecast`, `incident-volume-forecast`, `backlog-forecast` · `orca-analytics.forecast` | statsforecast (ETS, ARIMA, Theta), MAPIE/conformal; Prophet, sktime, darts (optional) | Projected appetite breaches; vuln backlog burn-down; incident volume planning | Rolling-origin backtests; interval coverage reported; naive/seasonal-naive benchmark |
| **Causal inference (quasi-experimental)** | Core (P3) | `causal-decision` · `did-event-study`, `synthetic-control`, `interrupted-time-series`, `causal-effect-dowhy` · `orca-analytics.causal_*` | DoWhy, linearmodels, statsmodels, pysyncon; tfcausalimpact (optional) [L-DOWHY][L-CAUSALIMPACT] | Did a control, policy, tool or process change reduce incidents, MTTR, change failures or exposure? | Design card approved before estimation; refutations mandatory; validator challenge; language rules ("estimated effect under assumptions …") |
| **Causal ML (heterogeneous effects, uplift)** | P4 | `causal-decision` · `heterogeneous-effects` | EconML, CausalML | Which teams or apps benefit most from a control (targeting rollouts) | Only with sufficient units; honest CIs; validator |
| **Experimentation (A/B, cluster, stepped-wedge)** | Core (P3) | `causal-decision` · `experiment-design`, `experiment-analyse` | statsmodels (power), NumPy (seeded randomisation), lifelines | Phishing-sim templates, SLA nudges, alert-tuning, CAB checklist variants, phased control rollouts | Pre-registered protocol merged by PR; owner + 2nd-line approval; never withhold critical controls |
| **Optimisation / prescriptive** | Core (P3) | `causal-decision` · `remediation-optimiser` · `orca-analytics.optimise_remediation` | OR-Tools (CP-SAT), PuLP; cvxpy (optional) | Remediation scheduling under capacity, freezes and KEV due dates; test-sample allocation | Hard constraints from config; sensitivity reported; owner decides |
| **Control-portfolio optimisation (FAIR-linked)** | P4 | `cyber-quant` + `causal-decision` · `control-portfolio-optimiser` | OR-Tools, PuLP, NumPy MC; Pyomo (optional) | Which control investments minimise ΔALE / tail loss per budget | Depends on validated FAIR-CAM inputs; robustness across MC draws |
| **Bayesian modelling** | Core (P3) | `cyber-quant`, `incident-resilience` · `bayesian-hierarchical-frequency`, `fair-prior-calibration` | PyMC, ArviZ | Partial pooling of incident frequencies across small services; combining expert FAIR ranges with sparse internal data | Prior sensitivity; R-hat/ESS diagnostics gate; posterior predictive checks |
| **Explainability** | Core (P2–P3) | `ml-explain` · `orca-ml.explain` | SHAP; interpret (EBM) challenger; DiCE (P4) | Per-change risk factors for CAB; validator glass-box benchmark; "what would lower this score" | SHAP shown with caveats; EBM benchmark in validation; explanations not used as causal claims |
| **Fairness** | Conditional (only for models that score people) | `validator` · `fairness-check` | Fairlearn | IAM/insider-style anomaly scoring of accounts tied to employees; any staff-level performance analytics | Default: ORCA scores assets, changes and controls, not people. Any people-scoring model needs HR/Legal/works-council review, a fairness assessment and EU AI Act screening. |
| **MLOps: tracking, registry, deployment** | Core (P3) | `model-lifecycle` · `model-register` · `orca-ml.register_candidate` | `orca_ml` schema on Aurora PostgreSQL + S3 (v0.4); MLflow tracking optional | All ORCA models | Promotion only via `promote_version()` after PR to `models/registry.yaml` (MRM CODEOWNERS); one champion per model enforced in DB; lineage to snapshots |
| **Model cards & documentation** | Core (P3) | `model-card-generate` | Markdown templates [L-MODELCARDS] | All models | Card required before validation; reviewed by validator |
| **Data validation** | Core (P1) | `itsm-dq-rules` | pandera; Great Expectations (optional) | All pipelines | Blocking DQ gates |
| **Privacy (PII/secret redaction)** | Core (P1) | MCP servers · `orca.policy.redact` | presidio-analyzer | All text returned to the model | Red-team leakage tests = 0 |
| **LLM / agent evaluation** | Core (P1–P2) | evals runner · `llm-eval-suite` | deepeval, ragas, garak (red-team scanning) | Classification quality, groundedness of narratives, injection resilience | Required CI gate on `main`; thresholds in Spec §9 |
| **Online / streaming ML** | Out | — | (river exists, not used) | — | Not in the detection path (Spec non-goal) |
| **Reinforcement learning** | Out | — | — | — | No safe, valuable use case identified |
| **Autonomous AutoML / agentic model search** (AIDE, R&D-Agent style) | Out for production; P4 sandbox on synthetic data | `orca-builder` | — | Idea generation for features or models | Results must be re-implemented as reviewed skills |
| **Foundation-model training / LLM fine-tuning** | Out | — | — | — | Spec non-goal; use Copilot-hosted or approved models |
| **Computer vision** | Out | — | — | — | No material use case (documents are handled as text) |

## 17.3 New agents, skills and tools introduced by v0.3

**Agents**

- `model-lifecycle` (§5.13). The ML engineering **maker**: design card, features, training, tuning, metrics, model card, registration, drift monitoring.
- `causal-decision` (§5.14). Causal inference, experimentation design and analysis, and prescriptive optimisation.

**Skills (new)**

- **model-lifecycle:** `ml-train-tabular`, `ml-hyperparameter-tune`, `ml-backtest`, `ml-metrics-report`, `ml-explain`, `model-card-generate`, `model-register`, `drift-monitor`, `text-classifier-train` (P4), `log-anomaly` (P4).
- **causal-decision:** `causal-effect-dowhy`, `did-event-study`, `synthetic-control`, `interrupted-time-series`, `heterogeneous-effects` (P4), `experiment-design`, `experiment-analyse`, `remediation-optimiser`, `control-portfolio-optimiser` (P4).
- **data-steward:** `fixtures-generate`, `synthetic-data-generate`, `synthetic-data-evaluate`, `synthetic-tickets`.
- **control-kri / incident-resilience / vuln-exposure:** `kri-forecast`, `incident-volume-forecast`, `backlog-forecast`, `multivariate-anomaly`, `rca-topic-clustering`, `similar-incidents`, `bayesian-hierarchical-frequency`.
- **identity-access:** `iam-peer-anomaly`.
- **cyber-quant:** `fair-prior-calibration`.
- **control-kri / journeys:** `appetite-report`, `control-design-review`, `control-test-sampling`, `risk-assessment-assist`, `substantive-test-library`, `audit-sampling`, `early-warning`.
- **validator:** `ml-model-validation`, `causal-refutation-review`, `synthetic-data-fidelity-review`, `fairness-check`.
- **evals:** `llm-eval-suite`.

**MCP tools**

- New server **`orca-ml`**: `design_card`, `build_features`, `train`, `tune`, `backtest`, `evaluate`, `explain`, `model_card`, `register_candidate`, `score`, `drift_report`, `submit_job` (heavy/GPU jobs to Actions/ML platform).
- **`orca-analytics`** gains `forecast`, `anomaly_multivariate`, `causal_dag_check`, `causal_estimate`, `causal_refute`, `did_event_study`, `synth_control`, `its_fit`, `power_analysis`, `randomise`, `optimise_remediation`, `population_test`, `draw_sample`.
- **`orca-fixtures`** gains `generate_synthetic`, `evaluate_synthetic`.

## 17.4 Library versions checked (PyPI, 22 Nov 2026)

dowhy 0.14 · econml 0.17.1 · causalml 0.18.0 · linearmodels 7.1 · pysyncon 1.7.0 · tfcausalimpact 0.0.19 · sdv 2.2.0 · ctgan 0.13.0 · sdmetrics 0.33.0 · synthcity 0.2.12 · smartnoise-synth 1.0.8 · opendp 0.16.0 · ortools 9.15 · PuLP 4.3.1 · cvxpy 1.9.3 · pyomo 6.11.0 · statsforecast 2.1.1 · prophet 1.5.0 · darts 0.48.1 · sktime 1.3.0 · MAPIE 1.6.0 · pyod 3.6.9 · drain3 0.9.11 · scikit-survival 0.28.0 · optuna 5.1.0 · mlflow 3.18.0 · evidently 0.7.23 · nannyml 0.13.1 · alibi-detect 0.13.0 · fairlearn 0.15.0 · sentence-transformers 6.3.0 · transformers 5.24.0 · torch 2.15.0 · setfit 1.2.0 · bertopic 0.17.4 · hdbscan 0.8.44 · umap-learn 0.6.0 · spacy 3.8.18 · interpret 0.7.8 · dice-ml 0.12 · shap 0.54.1 · pymc 6.4.0 · arviz 1.3.0 · xgboost 3.4.1 · lightgbm 4.7.0 · catboost 1.2.10 · deepeval 4.3.4 · ragas 0.4.4 · garak 0.17.1 · great-expectations 1.25.0 · pandera 0.36.0 · presidio-analyzer 2.2.366. Each library is an optional extra in `pyproject.toml` (`orca[ml]`, `orca[causal]`, `orca[synth]`, `orca[dl]`, `orca[opt]`), so the core install stays light.

# 18. Model training triggers and the model store (v0.4)

**Short answer:**

- **Does ORCA train proactively?** Yes. ORCA trains models when a human asks (Copilot or a PR), on a schedule (GitHub Actions cron on self-hosted runners), and when an event fires (drift, performance decay, new labels, data volume).
- **Can automatic training promote a model?** No. Automatic training produces **candidate** models only. Every candidate is backtested and checked by the validator automatically. A candidate becomes the **champion** only with independent human / model-risk approval. The one narrow exception is fixed-spec, tier-3 refits (§18.3).
- **Where are the weights?** In **S3**. A versioned bucket with SSE-KMS and Object Lock holds weights and other artefacts. The **`orca_ml` schema on your Aurora PostgreSQL cluster** is the registry and system of record. It holds models, versions, runs, lineage, metrics, gates, model cards, approvals, prediction logs and drift reports, plus each artefact's `s3_uri` + `s3_version_id` + `sha256`. Inline `bytea` is optional, for tiny artefacts (≤ 1 MiB parameter JSON) only.
- **DDL:** [`sql/orca_ml_schema.sql`](sql/orca_ml_schema.sql). It was tested on PostgreSQL 17 with the smoke tests in `sql/test_orca_ml_schema.sql`. Aurora-specific statements are guarded.

## 18.1 Training triggers

| Trigger | `trigger_type` | Who / what starts it | Where it runs | What it may produce |
|---|---|---|---|---|
| **Human: Copilot request** | `human_chat` | A user asks `@model-lifecycle` (J14). The agent calls `orca-ml.submit_job` after **plan approval** | `sandbox` for small fits; `actions_runner` / `ml_platform` for heavy jobs | Candidate |
| **Human: pull request** | `pull_request` | A PR that changes `models/specs/<model>.yaml`, the feature set or training code runs `ml-train.yml` on the PR (fixtures in CI; real data only on a protected environment after review) | Actions self-hosted runner in the data plane | Candidate (+ PR comment with metrics) |
| **Human: CLI** | `manual_cli` | `orca ml train <model>` by an entitled engineer | Runner / ML platform | Candidate |
| **Scheduled** | `schedule` | `ml-retrain.yml` cron, per `spec.schedule` (for example monthly for change-risk, weekly for KRI forecasts) | Actions self-hosted runner (GitHub OIDC → IAM role) | Candidate, or an auto-refreshed champion for tier-3 `auto_refresh` models |
| **Event: drift** | `drift` | `drift-monitor.yml` writes `drift_report`. A breach inserts a `retrain_request`. A unique index keeps at most one open request per model and trigger | Runner | Candidate |
| **Event: performance decay** | `performance_decay` | Matured outcomes (`prediction_outcome`) show the champion below its floor, for example PR-AUC < spec floor over a rolling 90 days | Runner | Candidate + alert to the owner |
| **Event: new labels** | `new_labels` | A label batch arrives (for example adjudicated change↔incident links) above `spec.min_new_labels` | Runner | Candidate |
| **Event: data volume** | `data_volume` | Training-eligible rows grow by more than `spec.min_growth_pct` since the last fit | Runner | Candidate |

**Dispatcher.** A small scheduled job (`orca ml dispatch`) reads open `retrain_request` rows. It applies cooldowns and the budget (`spec.max_runs_per_week`) and dispatches `ml-retrain.yml` through `workflow_dispatch`. It writes `resulting_run_id`. Requests can be marked `suppressed`, with the reason recorded, for example during a change freeze.

**Every automatic run then executes the same automatic gates:**

1. Leakage tests.
2. Out-of-time backtest versus the baseline **and** versus the current champion (`champion_compare` split).
3. Calibration check.
4. Segment stability.
5. Validator-agent replication.

Results are written to `validation_check`. A failing candidate can never be promoted, because `promote_version()` re-checks every gate. An approver marks it `rejected` when closing the request. Candidates are never deleted.

## 18.2 Refresh policy (per model, in `model.refresh_policy`)

| Policy | Eligible models | Automatic training | Promotion to champion |
|---|---|---|---|
| `manual` | Default for new models and any tier-1 model | No: human triggers only | Approver (MRM / model owner) via `promote_version()` after a **human_validator** pass, with an approval token and a PR to `models/registry.yaml` |
| `auto_candidate` | Tier 1–2 models with a stable spec (for example change-risk, SLA-breach) | Yes: schedule and event triggers create candidates | Same as `manual`. Humans are notified with a comparison against the champion. |
| `auto_refresh` | **Tier 3 only** (enforced by a CHECK constraint). Fixed-spec refits whose outputs are advisory, for example the KRI forecast refit with a fixed ETS/Theta spec, or seasonal baselines for SPC bands | Yes | Self-promotion by `svc_orca_trainer` is allowed **only if** all of: the spec hash is unchanged (same algorithm, features, hyper-parameter grid); all `required_gates` pass, including interval coverage and beating seasonal-naive; the change in key outputs is within `spec.max_output_shift`; the event is logged as `auto_refresh` in `approval_event`; the owner is notified. Any gate failure leaves the current champion in place. |

**Policy statement:**

- No model whose outputs feed **published** risk numbers, CAB decisions or regulatory drafts may be `auto_refresh`.
- Changing a model's spec, features, algorithm family or tier always needs a PR and re-validation.
- `emergency_rollback` (retired → champion) is an approver action, logged with a reason.

## 18.3 Model version lifecycle

```mermaid
stateDiagram-v2
  [*] --> candidate: register_candidate (trainer, any trigger)
  candidate --> rejected: gates fail / approver rejects
  candidate --> challenger: approver (shadow scoring)
  candidate --> champion: approver + human_validator pass + token
  challenger --> champion: approver + human_validator pass + token
  candidate --> champion: auto_refresh (tier-3, fixed spec, gates pass)
  challenger --> retired: approver
  champion --> retired: superseded (atomic) or approver
  retired --> champion: emergency_rollback (approver, logged)
  rejected --> [*]
  retired --> [*]
```

## 18.4 Storage design: S3 for weights, Aurora for the registry

**Option comparison for model weights**

| Option | Limits / behaviour | Use in ORCA |
|---|---|---|
| `bytea` column (TOAST) | Hard limit of 1 GB per value; TOAST moves values > ~2 kB out of line; whole-value reads and writes [L-PG-TOAST][L-PG-LIMITS] | **Optional, tiny artefacts only** (≤ 1 MiB, JSON params / coefficients), enforced by a CHECK. It bloats backups and replicas and fills the buffer cache if used for real weights. |
| Large objects (`pg_largeobject`) | Up to 4 TB, chunked; not deleted with the row (needs `lo_unlink`) [L-PG-LO] | **Not used.** Orphan management and backup size outweigh the benefit, given that S3 is allowed. |
| **S3 object + pointer in Postgres** | Object versioning, SSE-KMS, Object Lock WORM, SHA-256 checksums [L-S3-LOCK][L-S3-VER][L-S3-KMS][L-S3-CHK] | **Recommended for all weights and artefacts** (model files, ONNX exports, calibrators, explainer backgrounds, model-card PDFs, validation reports). |

**S3 bucket design**

- **Buckets:** `orca-models-<env>` for weights and artefacts, and `orca-ml-evidence-<env>` for validation reports, drift reports and model-card renders. Both are in the data-plane account and region, with Block Public Access on.
- **Versioning on, Object Lock on** (Object Lock requires versioning and cannot be turned off once enabled [L-S3-LOCK]).
  - Default retention is **GOVERNANCE** mode for 30 days on every object, which protects candidates against accidental overwrite.
  - On promotion to champion, `orca.ml.registry` applies **COMPLIANCE**-mode retention to the champion's object versions (for example 7 years, per records policy) or a legal hold, and records `object_lock_mode` / `retain_until`. Evidence objects use COMPLIANCE by default.
  - Compliance mode cannot be shortened or removed, even by root, so Records Management must agree the retention period first [L-S3-LOCK].
- **Encryption:** SSE-KMS with a customer-managed key per environment [L-S3-KMS]. The bucket policy denies non-TLS requests and `PutObject` without `aws:kms`. Key policy grants decrypt only to the scorer, trainer and validator roles.
- **Prefix layout:**
  - `s3://orca-models-<env>/<model_name>/<version>/weights.<ext>`
  - `…/<version>/calibrator.<ext>`
  - `…/<version>/onnx/model.onnx`
  - `…/<version>/manifest.json` (hashes, framework versions, feature-set ID)
  - `s3://orca-ml-evidence-<env>/<model_name>/<version>/{validation_report.pdf, model_card.md, drift/<window>.html}`
- **Integrity:** uploads send a SHA-256 checksum (`x-amz-checksum-sha256`) [L-S3-CHK]. The same hex digest is stored in `model_artifact.sha256`. `load_champion` re-hashes the downloaded bytes and refuses to deserialise on mismatch. `s3_version_id` pins the exact object version, so a later PUT to the same key cannot change what a registry row points to.
- **Access (IAM roles, no keys):**

| Role | S3 permissions |
|---|---|
| `orca-trainer` (Actions OIDC) | `PutObject` under `<model>/*` |
| `orca-scorer` | `GetObject` only |
| `orca-validator` | `GetObject` |
| `orca-registry-admin` (break-glass) | Retention changes; requires MFA |

  Nobody has `s3:BypassGovernanceRetention` except break-glass. The Copilot session itself never holds S3 credentials. MCP servers use their own role.

**Consistency between S3 and Postgres**

The trainer writes in this order:

1. Upload the object to S3 and get the version ID.
2. Insert the `model_version` + `model_artifact` rows in one transaction.

If step 2 fails, the orphaned S3 version is harmless: it is unreferenced and expires after the governance retention via a lifecycle rule. A nightly `orca ml reconcile` checks that every registry pointer exists and that its hash matches.

## 18.5 Safe serialisation policy

| Model family | Format (`serialization_format`) | Notes |
|---|---|---|
| XGBoost | `xgboost_ubj` / `xgboost_json` via `save_model` | XGBoost recommends its own JSON/UBJ model format over pickle for portability across versions [L-XGB-IO] |
| LightGBM | `lightgbm_txt` via `Booster.save_model` | Plain-text model [L-LGBM] |
| CatBoost | `catboost_cbm` | Native format |
| scikit-learn pipelines, calibrators | `skops` | `skops.io` loads only trusted types. Review `get_untrusted_types()` and pin an allow-list in code. `trusted=True` was removed in skops 0.10 [L-SKOPS][L-SKL-PERSIST] |
| Cross-framework scoring | `onnx` (skl2onnx / onnxmltools), served with onnxruntime | Optional, for portable or low-latency scoring [L-ONNX] |
| Neural nets (P4) | `safetensors` (weights only) + code from the pinned commit | No pickled `torch.save` checkpoints [L-SAFETENSORS] |
| statsmodels / statsforecast / FAIR parameters | `params_json` / `statsmodels_json` | Re-fit-free reconstruction from parameters, small enough for inline storage |

**`pickle` / `joblib` / `cloudpickle` are not in the allowed format enum.** Python's documentation warns that unpickling untrusted data can execute arbitrary code [L-PICKLE]. Loading always follows these steps:

1. Verify `sha256` against the registry.
2. Check that the format is in the allow-list.
3. Deserialise in the scoring sandbox.

## 18.6 Data model (`orca_ml` schema)

```mermaid
erDiagram
  MODEL ||--o{ TRAINING_RUN : "trained by"
  MODEL ||--o{ MODEL_VERSION : "has versions"
  MODEL ||--o{ RETRAIN_REQUEST : "trigger queue"
  TRAINING_RUN ||--|| MODEL_VERSION : produces
  TRAINING_RUN ||--o{ RUN_DATASET : uses
  DATASET_SNAPSHOT ||--o{ RUN_DATASET : "role train/valid/test/oot"
  FEATURE_SET ||--o{ TRAINING_RUN : "features"
  TRAINING_RUN ||--o{ METRIC : records
  MODEL_VERSION ||--o{ MODEL_ARTIFACT : "S3 pointers + sha256"
  MODEL_VERSION ||--o{ VALIDATION_CHECK : gates
  MODEL_VERSION ||--o{ MODEL_CARD : "card revisions"
  MODEL_VERSION ||--o{ APPROVAL_EVENT : "promotion audit"
  MODEL_VERSION ||--o{ PREDICTION_LOG : scores
  MODEL_VERSION ||--o{ DRIFT_REPORT : monitored
  MODEL_VERSION |o--o{ MODEL_VERSION : "parent (lineage)"
  DRIFT_REPORT |o--o| RETRAIN_REQUEST : raises
  RETRAIN_REQUEST |o--o| TRAINING_RUN : dispatches
  MODEL {
    uuid model_id PK
    text name UK
    smallint risk_tier
    refresh_policy refresh_policy
    jsonb spec
    char spec_sha256
    text entitlement_role
  }
  MODEL_VERSION {
    uuid model_version_id PK
    uuid model_id FK
    int version
    uuid run_id FK
    version_status status
    text mrm_status
  }
  TRAINING_RUN {
    uuid run_id PK
    trigger_type trigger_type
    text triggered_by
    text requested_by
    char code_commit_sha
    char lockfile_sha256
    jsonb params
    bigint seed
  }
  MODEL_ARTIFACT {
    uuid artifact_id PK
    text artifact_role
    serialization_format serialization
    text s3_uri
    text s3_version_id
    char sha256
    bytea inline_bytes
  }
  PREDICTION_LOG {
    bigint prediction_id PK
    timestamptz scored_at PK
    text entity_key
    float score
    jsonb explanation
  }
```

| Table | Purpose | Key constraints |
|---|---|---|
| `model` | Model "slot" and spec (target, features, algorithm family, `required_gates`, schedule, promotion margins), owner, tier, refresh policy, entitlement role | `name` unique; `auto_refresh` only if tier 3; spec changes need a new `spec_sha256`; no deletes |
| `dataset_snapshot` | Registry of hashed training/validation/reference snapshots (data in S3/lakehouse) | `content_sha256` unique; `is_synthetic` flag; immutable |
| `feature_set` | Versioned feature definitions + code commit | `(name, version)` unique; immutable |
| `training_run` | One fit: trigger, `triggered_by` (DB identity), `requested_by` (human), commit SHA, `uv.lock` hash, image digest, spec hash, params, search space, seed, time split, compute, timings, status | Lineage fields immutable; row frozen once not `running` |
| `run_dataset` | Which snapshots a run used, and in which role | Composite PK; immutable |
| `model_version` | Versioned model with status and MRM status, framework, schemas, parent version | `(model_id, version)` unique; **one champion per model** (partial unique index); inserted only as `candidate`; status changes only via `promote_version()` |
| `model_artifact` | Pointer to S3 object version (or tiny inline bytes) + sha256, size, format, KMS key, Object Lock state | `storage_consistency` CHECK (S3 needs `s3_version_id`; inline ≤ 1 MiB and exact length); one per `(version, role)`; immutable |
| `metric` | Metrics per run / split / segment, with CIs | `(run, split, metric, segment)` unique; immutable |
| `validation_check` | Gate results (`auto_backtest`, `validator_agent`, `human_validator`) | Identity forced to `session_user`; validator kinds need `orca_ml_validator`; validator ≠ requester; immutable |
| `model_card` | Card revisions (markdown + structured JSON + hash) | `(version, revision)` PK; immutable |
| `approval_event` | Append-only promotion and demotion audit with token hash and PR URL | Written only by `promote_version()`; no UPDATE/DELETE/TRUNCATE |
| `retrain_request` | Event-trigger queue | At most one open request per model and trigger type (partial unique index) |
| `drift_report` | Drift / performance / volume checks per window, with S3 report link | Breach index; immutable |
| `prediction_log` | Scores + explanations for monitoring and audit (pseudonymised entity keys) | Monthly range partitions; RLS insert only for champion/challenger versions |
| `prediction_outcome` | Matured labels for performance-decay monitoring | Label source + confidence |
| `v_champion` (view) | Current champion + weights pointer per model | — |

**Key DDL excerpts** (full script in `sql/orca_ml_schema.sql`):

```sql
CREATE UNIQUE INDEX one_champion_per_model
  ON orca_ml.model_version (model_id) WHERE status = 'champion';

CONSTRAINT storage_consistency CHECK (
  (storage = 's3' AND s3_uri ~ '^s3://[a-z0-9.-]+/.+' AND s3_version_id IS NOT NULL
     AND inline_bytes IS NULL)
  OR
  (storage = 'inline' AND inline_bytes IS NOT NULL AND s3_uri IS NULL
     AND size_bytes <= 1048576 AND octet_length(inline_bytes) = size_bytes))

-- the only path to challenger / champion / retired:
orca_ml.promote_version(p_model_version_id uuid, p_to_status version_status,
                        p_action text, p_token_sha256 char(64), p_pr_url text, p_comment text)
  -- SECURITY DEFINER; checks: allowed transition, approver role (or tier-3 auto_refresh by trainer
  -- with unchanged spec hash), maker != checker, approval token, all required gates passed,
  -- human_validator pass for champion; demotes the old champion atomically; writes approval_event.
```

**Tested behaviour** (`sql/test_orca_ml_schema.sql`, PostgreSQL 17):

- Artefact UPDATE is blocked.
- A trainer cannot forge a human-validator check.
- A trainer cannot promote.
- Direct status updates are denied.
- The read-only MCP role cannot read `inline_bytes`.
- An approver who requested the run is blocked (maker-checker).
- A missing token is blocked.
- Promoting v2 retires v1 atomically.
- Tier-3 `auto_refresh` succeeds; tier-2 `auto_refresh` is blocked.
- Logging predictions against a retired version is blocked by RLS.
- Even the superuser cannot UPDATE or DELETE immutable rows (trigger).

## 18.7 Access control, authentication and encryption

**Database roles** (NOLOGIN groups; login identities are mapped to them):

| Group role | Used by | Can |
|---|---|---|
| `orca_ml_owner` | Alembic migrations only (CI deploy job) | Own objects, DDL, create `model` rows from `models/specs/*.yaml` |
| `orca_ml_trainer` | `svc_orca_trainer` (Actions runner) | Insert snapshots, runs, candidate versions, artefacts, metrics, cards, `auto_backtest` checks; finish own runs; `auto_refresh` for tier 3 |
| `orca_ml_scorer` | `svc_orca_scorer` (scoring pipeline / `orca-ml` MCP server) | Read registry; insert `prediction_log` for champion/challenger only |
| `orca_ml_monitor` | `svc_orca_monitor` (drift job) | Insert `drift_report`, `retrain_request`, `prediction_outcome` |
| `orca_ml_validator` | Human validators; validator-agent service identity | Insert `validator_agent` / `human_validator` checks (not on runs they requested) |
| `orca_ml_approver` | Named MRM approvers / model owners (own IAM-mapped users) | Execute `promote_version()` |
| `orca_ml_reader` | `svc_orca_mcp_ro` (Copilot-facing MCP), auditors | Read metadata, subject to RLS; **no `inline_bytes`** (column grant) |

- **Row-level security.** `model.entitlement_role` limits which reader roles see a model and its versions and predictions. For example, identity-access models are visible only to `orca_ml_reader_iam`. Pipeline, validator and approver roles see all models [L-PG-RLS].
- **Aurora authentication.** Service users get `rds_iam`, and connect with **IAM database authentication** tokens. Tokens last 15 minutes and require TLS. The IAM policy grants `rds-db:connect` on `dbuser:<cluster-resource-id>/<user>` [L-AUR-IAM][L-AUR-IAMUSER].
  - GitHub Actions obtains the IAM role through OIDC, so no long-lived keys exist.
  - For a VS Code developer, `orca` generates the token from the developer's SSO profile at connect time.
  - The master/owner password is managed by **Secrets Manager** (RDS-managed master user password) and used only by the migration job [L-AUR-SM].
  - AWS notes that IAM auth needs 300–1000 MiB extra DB memory for reliable connectivity, and that `generate-db-auth-token` calls aren't logged in CloudTrail [L-AUR-IAM].
- **In transit.** Set `rds.force_ssl = 1`. It is the default on Aurora PostgreSQL 17+ but **off by default on 16 and earlier** [L-AUR-SSL]. Clients use `sslmode=verify-full` with the RDS CA bundle.
- **At rest.** Aurora storage encryption with a customer-managed KMS key covers data, logs, backups and snapshots [L-AUR-ENC]. S3 uses SSE-KMS (§18.4).
- **pgvector (optional).** Aurora PostgreSQL supports `pgvector`: 0.8.x on current 15–18 minor versions [L-AUR-EXT]. The commented migration at the end of the SQL file adds `orca_ml.text_embedding` with an HNSW index. It can back `similar-incidents` / `rca-topic-clustering` embeddings instead of a separate vector store.

## 18.8 MLflow (Postgres backend + S3 artefacts) vs custom `orca_ml` schema

| Criterion | MLflow tracking server: Aurora PostgreSQL backend store + S3 artifact store | Custom `orca_ml` schema + S3 |
|---|---|---|
| Supported topology | Yes. The backend store supports `postgresql` via SQLAlchemy; the artefact store supports S3; MLflow documents an ECS + RDS PostgreSQL + S3 deployment [L-MLF-BACKEND][L-MLF-ARTIFACT][L-MLF-AWS] | Yes (this design) |
| Experiment tracking UI, run comparison, autologging | **Strong** | Minimal (metrics tables; dashboards via SQL) |
| Registry lifecycle | Versions + **aliases** (for example `@champion`); stages are deprecated [L-MLF-REG] | Explicit status enum, one-champion index, promotion function |
| Maker-checker, gate checks, token-bound approvals | Not built into the registry; needs a wrapper service (not verified in detail) | **Enforced inside the database** (`promote_version`, triggers) |
| Immutability / append-only audit | Application-level | DB triggers on artefacts, metrics, checks, approvals |
| Row-level entitlements | Server-level auth; per-model DB RLS not available | Postgres RLS per model |
| IAM DB auth to Aurora | Backend URI expects embedded credentials. Passwordless / workload-identity auth is an **open feature request** (#24570, opened July 2026) [L-MLF-IAM] | Native IAM tokens from `orca` |
| Schema ownership | MLflow-managed migrations (`mlflow db upgrade`) [L-MLF-BACKEND] | Alembic migrations in the ORCA repo |
| Ops burden | Run and secure a tracking server | Library + DB only |

**Recommendation: hybrid.**

- **System of record.** The custom `orca_ml` schema on Aurora plus S3 is the governed registry. Scoring, monitoring, MCP tools, promotion and audit all read and write it.
- **Optional MLflow tracking for experimentation.** Run an MLflow tracking server with its backend store in a **separate database or schema (`mlflow`) on the same Aurora cluster**, with artefacts under `s3://orca-models-<env>/_mlflow/`. Data scientists then get the tracking UI and autologging during J14.
  - `training_run.mlflow_run_id` links the two.
  - MLflow's registry is **not** used for promotion, which avoids two sources of truth.
  - MLflow's DB credentials come from Secrets Manager with rotation until IAM auth is supported.
- **If the organisation already runs a managed MLflow** (for example on Databricks or SageMaker), keep the same split: MLflow for experiments, `orca_ml` for governed status.

## 18.9 Wiring: package, MCP tools, Copilot, hooks

**`orca.ml.registry`** (SQLAlchemy 2 + psycopg 3; S3 via boto3) — sketch:

```python
class Registry:
    def __init__(self, dsn: str, *, iam_auth: bool = True, region: str): ...
        # iam_auth: boto3 rds.generate_db_auth_token() per connection, sslmode=verify-full
    def register_snapshot(self, df_uri: str, content_sha256: str, **meta) -> UUID: ...
    def start_run(self, model: str, trigger: TriggerType, requested_by: str | None, spec_sha256: str,
                  commit_sha: str, lock_sha256: str, params: dict, seed: int, time_split: dict) -> UUID: ...
    def register_candidate(self, run_id: UUID, artefacts: dict[str, Path], fmt: SerializationFormat,
                           framework: str, framework_version: str, input_schema: dict,
                           output_schema: dict, parent: UUID | None = None) -> UUID:
        # 1) sha256 each file  2) S3 put with ChecksumSHA256, SSE-KMS -> version_id
        # 3) one DB transaction: model_version + model_artifact rows
    def log_metrics(self, run_id: UUID, split: str, metrics: dict[str, float], segment: str = "all"): ...
    def record_check(self, version_id: UUID, gate: str, passed: bool, kind: str, details: dict): ...
    def load_champion(self, model: str) -> LoadedModel:
        # v_champion -> S3 get (VersionId) -> verify sha256 -> allow-listed deserialiser only
    def log_predictions(self, version_id: UUID, rows: Iterable[Prediction]): ...  # COPY into prediction_log
    def promote(self, version_id: UUID, to: Status, token: ApprovalToken, pr_url: str): ...
        # calls orca_ml.promote_version(); then applies S3 COMPLIANCE retention to champion objects
```

Supporting modules: `orca.ml.store` (S3 put/get, checksums, Object Lock), `orca.ml.serialization` (format allow-list, skops trusted-type allow-list), `orca.ml.triggers` (drift → request, dispatcher), and `orca.ml.reconcile`.

**`orca-ml` MCP tools** (v0.4 additions and changes):

| Tool | Runs as DB role | Notes |
|---|---|---|
| `submit_job(model, trigger, plan_run_id)` | none (dispatches `workflow_dispatch`) | Needs an approved plan (`orca-evidence`) for `human_chat` |
| `register_candidate` | trainer (inside the job, not the chat) | Not exposed to Copilot sessions; listed for completeness |
| `list_models`, `get_version`, `compare_to_champion`, `get_model_card`, `lineage(version)` | reader | RLS-filtered; returns metadata, never weights |
| `load_champion` + `score(model, snapshot_id)` | scorer | Hash-verified load in the sandbox; returns scores/artefact paths |
| `log_predictions` | scorer | Called by `score` automatically |
| `drift_report(model, window)` | reader | Reads `drift_report` + S3 report link |
| `request_promotion(version, to)` | reader + `orca-evidence` | Creates the approval request and opens a PR to `models/registry.yaml`. **Promotion itself executes in a protected GitHub Actions environment** after PR approval by MRM CODEOWNERS, using the approver's identity. Copilot never calls `promote_version()` directly. |

**Copilot workflow and hooks:**

- `.mcp.json` points `orca-ml` at `uv run orca-mcp-ml`, which connects as `svc_orca_mcp_ro` / `svc_orca_scorer` with IAM tokens. No DB passwords exist in the repo or the chat.
- `preToolUse` hook rules (added to `scripts/hooks/policy_check.py`):
  - Deny terminal commands matching `psql`, `pg_dump`, `pg_restore`, `aws s3 (rm|cp .* s3://orca-models)`, `aws s3api put-object-(retention|legal-hold)`, `alembic (upgrade|downgrade)`, and any SQL DDL / DML keywords piped to a DB client.
  - Deny MCP calls to any generic SQL tool against the `orca_ml` schema.
  - Allow only the `orca-ml` tools above.
  - `request_promotion` requires a valid `orca-evidence` approval token in its arguments.
- Migrations run only from `db-migrate.yml` (protected environment, `orca_ml_owner` via Secrets Manager). CODEOWNERS: DBA + MRM on `db/migrations/**` and `sql/**`.
- Content exclusion covers `sql/seed_*.sql` and any local DB dumps.

# 19. Risks and open questions

| Risk | Mitigation |
|---|---|
| **Copilot platform churn** (Local harness removal Feb 2027; prompt files → skills; `.vscode/mcp.json` → `.mcp.json`; VS Code hooks in preview) | Use only Copilot-harness-native locations. Keep logic in `orca` + MCP (client-agnostic). Pin the VS Code version for analysts. Re-verify docs each quarter. |
| **Cloud-agent MCP tools run without approval** | Cloud agent gets fixtures only. Production MCP servers are local or internal HTTP with server-side approvals. |
| **Hooks bypass or misconfiguration** | Server-side enforcement in MCP. Hooks are defence-in-depth. Red-team tests for hook bypass. |
| **LLM confabulation in narratives/classifications** | Numbers from artefacts only; citation check blocking; evidence spans validated; human confirmation |
| **Sensitive telemetry exposure to model** | Aggregates/pseudonyms by default; redaction; content exclusion; restricted workflows on BYOK/local models if required |
| **Prompt injection via tickets, SOC notes, vendor docs** | Injection scanning in MCP outputs; labelled untrusted content; no write tools in the same flow without approval token |
| **Weak labels (change ↔ incident, root causes)** | Probabilistic linkage with confidence; adjudication samples; validator label-quality review |
| **Over-reliance on scores (CAB rubber-stamping)** | Scores are advisory; SHAP and caveats shown; monitor approval latency and overrides |
| **Regulatory interpretation errors** (DORA thresholds, SEC materiality) | Criteria configs owned by Compliance/Legal; ORCA never determines materiality; legal-basis citations |
| **Synthetic data mistaken for evidence or leaking real records** (v0.3) | `synthetic=true` label blocks use in published outputs; fidelity/privacy gates; generators trained inside the data plane only [L-SYNTHPRIV] |
| **Causal over-claiming / specification shopping** (v0.3) | Design card approved before estimates; mandatory refutations; validator challenge; wording rules |
| **Over-engineered ML (DL where GBMs suffice)** (v0.3) | Complexity ladder with promotion margins; out-of-time evaluation [L-TABULAR][L-LOGDL] |
| **Goodhart effects on KRIs and optimised plans** (v0.3) | Guardrail metrics in experiments and optimisation; 2nd-line review of objective functions |
| **Malicious or tampered model artefacts (deserialisation RCE)** (v0.4) | No pickle/joblib in the format enum; skops trusted-type allow-list; sha256 + S3 version-ID verification before load; scoring sandbox; Object Lock on champions [L-PICKLE][L-SKOPS] |
| **Registry/S3 inconsistency or orphaned objects** (v0.4) | Upload-then-register ordering; nightly `reconcile`; lifecycle expiry of unreferenced versions after governance retention |
| **Runaway automatic retraining (cost, churn, silent degradation)** (v0.4) | Candidates only by default; one open request per trigger; cooldown + weekly budget; `auto_refresh` limited to tier 3 with a fixed spec and output-shift bounds |
| **Privilege creep on the model store** (v0.4) | NOLOGIN group roles; IAM auth with 15-minute tokens; promotion only via SECURITY DEFINER function; maker-checker inside the DB; hooks deny DB clients and DDL from Copilot sessions |
| **MLflow and `orca_ml` diverging as two registries** (v0.4) | MLflow used for tracking only; `orca_ml` is the single source of promotion status |
| **SR 26-2 excludes GenAI/agentic AI** | Govern the agent layer under internal AI policy; govern ORCA-produced models under MRM; track the interagency AI RFI [L-SR262] |

**Open questions**

1. How should LLM classification steps be evaluated automatically in CI? Options: Copilot CLI non-interactive runs (check licensing/usage policy), the Copilot SDK, or a server-side model endpoint for batch classification.
2. Is MCP elicitation supported by Copilot clients for in-tool approvals? (Not verified; ORCA currently uses approval tools + PR reviews.)
3. Do important business services and impact tolerances already exist in machine-readable form, or must ORCA's resilience module host them?
4. Which vendor MCP servers (ServiceNow, Splunk, Sentinel) are approved, versus ORCA's own connectors?
